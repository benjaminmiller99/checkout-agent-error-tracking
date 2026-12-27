# API Error Tracking: Unhandled Exception and Rejection Capture Explained for Game Alerts

Capture notification failures at the delivery attempt, preserve request context through asynchronous work, and let fatal process errors terminate. The deciding constraint is incident reconstruction: an accepted API request does not establish that a game alert reached its destination.

Short answer: for a Node.js Express notification API, use request-scoped context and an explicit error boundary for awaited work. Record the stack trace with a stable notification identifier and an attempt number. Treat unhandled exceptions and unhandled rejections as process failures; observe them without turning a damaged process into a background retry worker.

This experiment note uses a proposed failure-injection exercise, not production measurements. Its pass condition is concrete: given a missing match reminder, an operator can distinguish request acceptance, a failed delivery attempt, and a process exit. There is no claimed latency win or measured delivery improvement. The result to aim for is an explainable timeline.

## How should an Express API capture an unhandled exception or rejection with request context?

Very little about delivery.

Consider a gaming service that accepts a match reminder and later sends it through a worker. A request log can establish that the API accepted work; it cannot, by itself, establish what happened after that work crossed a queue boundary. A stack trace from the worker supplies the failing code location, but without a notification identifier it leaves the operator searching for the affected reminder. These are separate pieces of evidence. The incident needs both.

The simple approach is to add a global exception listener and send every error to one destination. That gives failures a collection point, but it does not define which request or delivery attempt produced them. Worse, a listener that allows execution to continue changes the failure behavior of the process. The Node.js process documentation explicitly warns against resuming normal operation after an uncaught exception.

Use a small incident vocabulary instead. A request ID identifies an HTTP interaction. A notification ID identifies the intended alert across queueing and retries. An attempt number identifies one execution of delivery. A release identifier makes a stack trace useful against the code that actually ran. These are proposed application fields, not automatic framework features. For a synthetic test fixture, notification `match-reminder-demo` might have attempt 1 fail and attempt 2 succeed. Two events with different request IDs can still describe the same reminder. Two failures with the same notification ID can describe different attempts. Flattening either pair into a single error count loses the distinction needed to explain the incident.

Identity comes first.

Keep those identifiers out of metric labels. The metric naming guidance in References warns against labels with high cardinality, including user IDs. Individual notification identifiers belong in restricted event records; counters should use bounded dimensions such as operation and outcome. That choice limits telemetry volume without discarding the evidence needed for a particular missing alert.

## A minimal capture boundary with a deliberate fatal policy

The following TypeScript sketch builds an Express app around an injected delivery function. The function must return a promise covering the work that this endpoint owns. The example's route, field names, and identifiers are application choices. It deliberately waits for delivery before returning success. A queued implementation needs a separate worker boundary and explicit propagation of the notification ID.

```ts
import express, { type ErrorRequestHandler } from 'express';
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';
import { writeSync } from 'node:fs';

type Context = {
  requestId: string;
  notificationId?: string;
  attempt?: number;
};
type Deliver = (notificationId: string) => Promise<void>;
const scope = new AsyncLocalStorage<Context>();

function capture(error: unknown): void {
  const detail = error instanceof Error
    ? { name: error.name, stack: error.stack }
    : { name: 'NonErrorRejection' };
  writeSync(2, JSON.stringify({
    event: 'notification.delivery_failed',
    release: process.env.APP_RELEASE ?? 'unknown',
    ...scope.getStore(),
    ...detail,
  }) + '\n');
}

export function createApp(deliver: Deliver) {
  const app = express();
  app.use((_req, res, next) => {
    const requestId = randomUUID();
    res.setHeader('X-Request-Id', requestId);
    scope.run({ requestId }, next);
  });

  app.post('/notifications/:notificationId/deliver',
    async (req, res, next) => {
      const context = scope.getStore();
      if (context) {
        context.notificationId = req.params.notificationId;
        context.attempt = 1;
      }
      try {
        await deliver(req.params.notificationId);
        res.status(204).end();
      } catch (error) {
        next(error);
      }
    });

  const onError: ErrorRequestHandler = (error, _req, res, next) => {
    capture(error);
    if (res.headersSent) {
      next(error);
      return;
    }
    res.status(500).json({
      error: 'delivery_failed',
      requestId: scope.getStore()?.requestId,
    });
  };
  app.use(onError);
  return app;
}

// Register once in the executable entry point.
process.on('uncaughtExceptionMonitor', (error, origin) => {
  writeSync(2, JSON.stringify({
    event: 'process.fatal',
    origin,
    name: error.name,
    stack: error.stack,
  }) + '\n');
});
```

The error middleware has four arguments because Express uses that signature to identify error handlers. Explicitly forwarding the rejected operation with `next(error)` also makes ownership clear. Express 5 automatically forwards rejections from returned promises; detached asynchronous work still needs its own boundary.

Configure the executable with `--unhandled-rejections=strict`. Under that policy, an unhandled rejection is raised as an uncaught exception. The monitor observes the fatal event without overriding the default crash behavior; this sketch installs neither an `uncaughtException` recovery handler nor an `unhandledRejection` listener. A process supervisor must handle replacement.

This is a capture sketch, not a durable event pipeline. Synchronous writes are a deliberate simplification and can block. An external collector must preserve stderr records, and a failed write can itself prevent capture. The fatal path does not await an HTTP exporter because completing an asynchronous export during process failure is not a dependable shutdown plan.

The trade-off is blocking capture versus transport complexity. This limitation makes the sketch unsuitable for a latency-sensitive hot path with frequent failures; use bounded buffering for routine events and retain a minimal synchronous fatal breadcrumb. Neither path guarantees durable storage by itself.

Measure the stalls.

## Reconstruct the attempt before deciding to retry

The expensive mistake is treating every failure record as permission to send again. If delivery succeeds externally but the local acknowledgement is lost, the service has an uncertain outcome. An exception says where execution failed; it does not prove the recipient received nothing. Define an idempotency policy at the delivery boundary before connecting retries to error capture.

Don't retry blindly.

For a service shipping LLM-generated game alerts, keep text generation and delivery as separate operations in the timeline. A delivery retry should not automatically regenerate the message. Otherwise the reconstruction exercise has to account for another generation operation and potentially different text, as well as another send. Record available usage against the generation operation, without assuming a token count or a provider-specific response shape.

Request context has a boundary too. AsyncLocalStorage provides context through associated asynchronous execution inside a process; it is not a queue message format. When a worker receives a job, validate its correlation fields and establish a new context around that attempt. Do not assume a fatal process record can always be assigned to the currently interesting request. Require explicit evidence.

Keep payloads out.

The sketch excludes notification text, player identifiers, authorization headers, and arbitrary rejection values. Error stacks can still contain sensitive messages, so the collector needs redaction and access controls. Returning a request ID to the caller lets support find the internal event without returning its stack. Severity should describe operational meaning: RFC 5424 supplies named severity levels, while the application's delivery outcome remains a separate field. A severity label alone cannot explain whether a retry succeeded.

## What to measure before copying this choice

Start with reconstruction completeness. Inject an awaited delivery rejection and verify that its event contains the request ID, notification ID, attempt, release, and stack, while the HTTP response contains no stack. Then run concurrent requests with distinct fixture IDs and check for context crossover. A single clean request cannot test isolation.

Test the fatal path in a child process. Trigger an uncaught exception, then a separate unhandled rejection under the configured rejection policy. Check the fatal breadcrumb, nonzero exit, and supervisor replacement. Assert what survives in the collector, not merely what appeared in a local terminal. For queued delivery, add a fixture that crosses the API-to-worker boundary and verify the notification identity survives.

Finally, measure capture overhead and retained event volume under your own traffic. Count duplicate records for the same attempt. Check how long it takes an operator to answer whether a missing reminder was never accepted, failed during delivery, or had an uncertain outcome. Those measurements determine whether a synchronous sketch is adequate or whether capture needs a buffered transport with a separate fatal fallback.

Ship the smallest boundary that passes that exercise. Preserve enough evidence to explain one alert, give failed processes a clear exit policy, and make the next delivery attempt an explicit application decision.

## References

- Node.js asynchronous context tracking: https://nodejs.org/api/async_context.html
- Node.js process events and uncaught exception guidance: https://nodejs.org/api/process.html
- Node.js unhandled rejection configuration: https://nodejs.org/api/cli.html#--unhandled-rejectionsmode
- Express error handling: https://expressjs.com/en/guide/error-handling.html
- Metric naming and label guidance: https://prometheus.io/docs/practices/naming/
- RFC 5424 severity semantics: https://datatracker.ietf.org/doc/html/rfc5424
