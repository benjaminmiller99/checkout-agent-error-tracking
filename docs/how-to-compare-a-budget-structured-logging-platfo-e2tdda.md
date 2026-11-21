# How to Compare a Budget Structured Logging Platform for SaaS Shipment Evidence

Retaining every application message can swell a logging budget without preserving the sequence that explains a disputed shipment. Start with a small, explicit evidence stream for each delivery operation, then choose a structured logging platform by testing whether that stream can reconstruct an incident. TL;DR: keep attempt identifiers, causal links, outcomes, and deployment versions; measure the bytes this contract produces before comparing hosted logging APIs.

For a small SaaS application, including one built with Next.js, this gives a budget discussion a concrete unit: the evidence required to explain one customer incident. There is no product ranking here. The proposed workload is a synthetic shipment notification with a failed attempt and a successful retry, and the decision axis is whether both remain discoverable together.

## How should a structured logging platform retain SaaS shipment evidence on a budget?

Keep the chain.

Don't sample these 2 events.

A customer asks why a shipment notification arrived late. A final success record cannot explain the preceding failure, while two disconnected request logs leave the retry relationship ambiguous. Define the operation as the notification being delivered, assign each attempt its own identifier, and connect the next attempt to the previous one. Preserve the release identifier too, so an investigation can distinguish retries made across deployments.

The data flow is deliberately small: application code constructs an allowed event, a sink acknowledges its receipt, and an investigator retrieves the events for one operation. A separate customer lookup resolves an authenticated support request to that operation. The following example uses memory so the reconstruction test can run without an account, credentials, or a logging service. Its records are invented test inputs, not a reported customer incident.

## Step 1 Capture an explicit evidence contract

Save this block as `evidence.mts` and execute it with a TypeScript-capable runtime. The next two blocks belong at the end of the same file, in order. Together they produce and check a complete fixture.

```ts
type Outcome = "retryable_failure" | "accepted";

type Evidence = {
  schemaVersion: 1;
  eventId: string;
  operationId: string;
  shipmentRef: string;
  attemptId: string;
  previousAttemptId: string | null;
  release: string;
  occurredAt: string;
  outcome: Outcome;
  reasonCode: "upstream_timeout" | "handoff_accepted";
};

interface EvidenceSink {
  append(event: Readonly<Evidence>): Promise<void>;
}

const records: Evidence[] = [];
const memorySink: EvidenceSink = {
  async append(event) {
    records.push({ ...event });
  },
};

async function record(
  sink: EvidenceSink,
  input: Evidence,
): Promise<void> {
  const event: Evidence = {
    schemaVersion: 1,
    eventId: input.eventId,
    operationId: input.operationId,
    shipmentRef: input.shipmentRef,
    attemptId: input.attemptId,
    previousAttemptId: input.previousAttemptId,
    release: input.release,
    occurredAt: input.occurredAt,
    outcome: input.outcome,
    reasonCode: input.reasonCode,
  };
  await sink.append(event);
}

await record(memorySink, {
  schemaVersion: 1,
  eventId: "event-001",
  operationId: "notify-042",
  shipmentRef: "shipment-demo-042",
  attemptId: "attempt-1",
  previousAttemptId: null,
  release: "release-a",
  occurredAt: "2026-11-01T10:00:00.000Z",
  outcome: "retryable_failure",
  reasonCode: "upstream_timeout",
});

await record(memorySink, {
  schemaVersion: 1,
  eventId: "event-002",
  operationId: "notify-042",
  shipmentRef: "shipment-demo-042",
  attemptId: "attempt-2",
  previousAttemptId: "attempt-1",
  release: "release-b",
  occurredAt: "2026-11-01T10:00:05.000Z",
  outcome: "accepted",
  reasonCode: "handoff_accepted",
});
```

The acceptance criterion is specific: both records share an operation and shipment reference, have distinct event and attempt identifiers, and preserve a link across the release change. The five-second interval is fixture data. It is not a latency measurement or a proposed retry policy.

Keep addresses, recipient names, prompts, and notification bodies outside this event contract. Explicit field construction also avoids accidentally copying an extra runtime property through an object spread. This is a narrow guardrail: it does not validate untrusted input or prevent someone from putting personal information inside an allowed string. Production inputs need validation at their trust boundary.

The example's `accepted` outcome means the notification handoff was accepted. It does not assert that a customer read a message or that a parcel arrived. That distinction matters during a complaint: evidence should describe the boundary actually observed.

## Step 2 Reconstruct the chain before comparing storage options

Append this check. It selects the fixture operation and verifies the relationship directly, without depending on timestamp sorting to establish causality.

```ts
function assert(
  condition: unknown,
  message: string,
): asserts condition {
  if (!condition) throw new Error(message);
}

const chain = records.filter(
  (event) => event.operationId === "notify-042",
);
const first = chain.find(
  (event) => event.attemptId === "attempt-1",
);
const retry = chain.find(
  (event) => event.attemptId === "attempt-2",
);

assert(chain.length === 2, "Expected two evidence events");
assert(first && retry, "Missing a notification attempt");
assert(first.eventId !== retry.eventId, "Duplicate event identity");
assert(
  retry.previousAttemptId === first.attemptId,
  "Retry lost its causal link",
);
assert(
  first.outcome === "retryable_failure" &&
    retry.outcome === "accepted",
  "Expected failure followed by accepted handoff",
);
assert(
  first.release !== retry.release,
  "Fixture must exercise a release change",
);

console.log("Shipment evidence reconstruction passed");
```

Use the same fixture when assessing a hosted logs API, a managed logging platform, or storage you operate yourself. Require retrieval by the exact operation identifier and inspect the returned fields. Ask how ingestion acknowledgment, duplicate delivery, query visibility, and retention work for the candidate configuration. These are acceptance questions, not claims that every service offers identical guarantees.

Then make the test harder. Remove the first event and confirm that reconstruction fails. Deliver an event twice and decide whether the retrieval layer should deduplicate by event identifier or explicitly report duplicates. Query across a release boundary. Repeat the exercise after a retention cutoff. A platform that makes these checks awkward creates recurring support work for a solo builder, even if its ingestion setup looks short.

Failure handling deserves an explicit choice. The sample awaits the sink and lets an append failure reach its caller. In a real request path, that policy can couple shipment processing to evidence storage availability. A durable application-side queue can move remote delivery out of that path, but it adds queue operation and replay work. Define when evidence is considered safely retained, and make a failed handoff visible. An in-memory buffer cannot serve as the retained record.

## Step 3 Measure the contract and rehearse its lifecycle

Append this measurement to inspect the UTF-8 size of the two serialized records. It includes a newline after each record and excludes transport envelopes, indexes, replicas, and any platform-specific accounting.

```ts
const encoder = new TextEncoder();
const serializedBytes = chain.reduce(
  (total, event) =>
    total + encoder.encode(JSON.stringify(event) + "\n").byteLength,
  0,
);

console.log({
  events: chain.length,
  serializedBytes,
  bytesPerOperation: serializedBytes,
});
```

This is a workload measurement, not a bill estimate. Run it against representative sanitized fixtures, including repeated failures, before setting a storage budget. Count attempts as well as completed operations. A single successful shipment notification and a notification with several retries should not silently share the same assumed evidence volume.

Start by retaining every event in the defined evidence stream during the chosen investigation window. Sample verbose diagnostic messages separately if the workload requires it. Sampling an intermediate attempt can leave an apparently complete success record with no explanation for the customer's delay. The trade-off: retain the causal chain because missing attempts defeat reconstruction, and give optional detail a tighter allowance.

Keep identifiers in searchable event fields. For aggregate metrics, use bounded categories such as outcome; avoid creating a metric label value for every shipment or operation. The instrumentation guidance in the references warns about the resource cost of high-cardinality labels. It does not establish that a logging platform's index is free or that a particular event field is cheap. Measure those separately.

Retention also needs an owner. Choose a window from support requirements and applicable obligations, then test both expiration and authorized deletion. A shipment reference may still be linkable to a person; omitting names is not proof of anonymity. Article 17 describes a right to erasure with conditions and exceptions, so a blanket promise to delete every record immediately would be misleading. Document which records and copies are covered, who approves a request, and how completion is verified.

Before deploying, replay the fixture against the actual sink and check its query result after acknowledgment. Exercise an unavailable sink, verify the chosen queue or failure policy, and confirm that a rollback can still read the previous schema. Keep schema changes additive until the old records leave their investigation window. Finally, have the support workflow retrieve a shipment's operation chain using authorized access and verify that the deletion procedure covers that same lookup path. Ship when the evidence can answer the customer question and its measured volume fits the operating budget.

## References

The sources below support the cardinality and erasure discussions. The event schema, fixture values, and acceptance checks are proposed implementation choices.

## Sources

- Prometheus instrumentation best practices, including guidance on label cardinality: https://prometheus.io/docs/practices/instrumentation/
- GDPR Article 17, including the conditions and exceptions for erasure: https://gdpr-info.eu/art-17-gdpr/
