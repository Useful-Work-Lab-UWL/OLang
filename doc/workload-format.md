# Workload and Event Log Format (v1)

This document defines the versioned file formats for deterministic benchmark replay and event logging in OLang.

## Overview

A benchmark run is modeled as a pure transformation over three immutable artifacts:

```text
Output Event Log (*.events.jsonl) = Engine(Workload Trace (*.workload.jsonl), Run Manifest (*.manifest.toml))
```

| Artifact | Format | Role | Mutable? |
|---|---|---|---|
| **A. Input Workload Trace** | JSONL (`.workload.jsonl`) | Client-side requests and cancellations, generated once with a fixed seed (e.g., `210`). Engine-agnostic. | Immutable (hashed) |
| **B. Run Manifest** | TOML (`.manifest.toml`) | Model, tokenizer/dtype pins, engine limits, hardware/software metadata, and the SHA-256 of the workload trace. | Immutable (hashed) |
| **C. Output Event Log** | JSONL (`.events.jsonl`) | Timestamped execution events, lifecycle outcomes, cancellation acks, and a closing conservation summary. | Append-only per run |

Using JSONL (one JSON object per line) keeps logs streamable in constant memory, crash-safe (partial runs keep valid completed lines), and line-diffable. Using TOML keeps human-edited configuration compact and readable.

## Common Rules

- **Versioning:** Every artifact carries `schema_version = 1`. Consumers must reject unknown major versions loudly.
- **Time representation:** All event timestamps use `at_us`, an exact signed 64-bit integer offset in **microseconds** from monotonic `t = 0` (`std::chrono::steady_clock` / `time.monotonic_ns()`). Wall-clock time appears only once as `started_at_utc` in the manifest.
- **Ordering:** Events in JSONL files must have non-decreasing `at_us`. Equal timestamps preserve file line order (FIFO tie-breaking).
- **Single source of truth:** Cancellations exist only as `cancel` events in the input trace (never duplicated as `cancel_at_ms`/`cancel_at_us` on `submit`). Fast inspection comes from the output log's `summary` record and in-memory indexing.
- **Pre-tokenized inputs:** Prompts are stored as integer token IDs rather than raw strings to isolate engine execution from chat templates and tokenizer differences.

---

## A. Input Workload Trace (`*.workload.jsonl`)

### Line 1: `header`

```json
{"type":"header","schema_version":1,"workload_id":"tiny-mixed-v1","seed":210,"tokenizer_id":"fake-tiny","tokenizer_rev":"v0","vocab_size":128,"prompt_type":"distinct_prefix","time_unit":"us"}
```

| Field | Type | Notes |
|---|---|---|
| `type` | `"header"` | Must be line 1. |
| `schema_version` | integer | `1`. |
| `workload_id` | string | Stable identifier for this trace. |
| `seed` | integer | PRNG seed used by the offline generator. |
| `tokenizer_id` | string | Identifier of the tokenizer that produced the token IDs. |
| `tokenizer_rev` | string | Exact pinned revision/hash of the tokenizer. |
| `vocab_size` | integer | Exclusive upper bound for valid token IDs (`> 0`). |
| `prompt_type` | string | e.g., `"distinct_prefix"` (baseline) or `"multi_turn"` (shared prefix). |
| `time_unit` | `"us"` | Always `"us"` in v1. |

### `submit` event

```json
{"type":"submit","at_us":0,"request_id":"r1","prompt_token_ids":[11,12,13,14],"max_new_tokens":6,"ignore_eos":true,"class":"short"}
```

| Field | Type | Required | Constraints |
|---|---|---|---|
| `type` | `"submit"` | yes | — |
| `at_us` | int64 | yes | `>= 0`, non-decreasing across file. |
| `request_id` | string | yes | Non-empty, unique across all `submit` events. |
| `prompt_token_ids` | int[] | yes | Non-empty; every ID in `[0, vocab_size)`. |
| `max_new_tokens` | int | yes | `>= 1`. |
| `ignore_eos` | bool | yes | `true` for controlled benchmarks (conserves total work). |
| `class` | string | no | Optional label (e.g., `"short"`, `"long"`) carried to output for per-class reporting. |

### `cancel` event

```json
{"type":"cancel","at_us":20000,"request_id":"r2"}
```

| Field | Type | Required | Constraints |
|---|---|---|---|
| `type` | `"cancel"` | yes | — |
| `at_us` | int64 | yes | `>= 0`, non-decreasing across file. |
| `request_id` | string | yes | Must match a previously submitted `request_id` (so `cancel.at_us >= submit.at_us`). |

---

## B. Run Manifest (`*.manifest.toml`)

```toml
schema_version = 1
started_at_utc = "2027-01-02T00:00:00Z"

[workload]
path = "workloads/tiny_mixed.workload.jsonl"
sha256 = "<hex sha256>"

[model]
id = "fake-executor"
revision = "cpu-v0"
base_dtype = "none"
kv_dtype = "none"
max_context_length = 64

[engine]
max_slots = 2
max_queue = 2
token_budget = 8
prefill_chunk_size = 8
prefix_caching = false
```

Separating `[workload]` from `[model]` and `[engine]` ensures that sweeping engine parameters (such as `prefill_chunk_size`, `max_slots`, or `kv_dtype`) cannot mutate the incoming traffic.

---

## C. Output Event Log (`*.events.jsonl`)

### Event types

- `header`: `schema_version`, `workload_sha256`, `manifest_sha256`, `time_unit: "us"`.
- `admit`: `at_us`, `request_id`, `slot`, `queue_wait_us`, `live_kv_blocks`.
- `token`: `at_us`, `request_id`, `token_index` (0-based), `token_id`, `is_first` (`true` iff `token_index == 0`).
- `reject`: `at_us`, `request_id`, `reason` — **strictly for `submit` events that were never admitted**.
  - Recommended v1 reasons: `"queue_full"`, `"exceeds_context_length"`, `"invalid_token_id"`.
- `cancel_ack`: `at_us`, `request_id`, `applied` (bool), optional `had_inflight_work` (bool), optional `reason` (when `applied` is `false`, e.g., `"already_finished"`, `"unknown_request"`).
- `finish`: `at_us`, `request_id`, `status` (`"max_tokens"`, `"eos"`, `"cancelled"`, `"exceeded_max_length"`, `"error"`), `output_tokens`, `kv_released_at_us`.
- `summary`: closing record containing `submitted`, `completed`, `cancelled`, `rejected`, `unfinished`, `cancelled_ids`, `rejected_ids`.

### Core invariants

1. **Line 1** of both `*.workload.jsonl` and `*.events.jsonl` is `header` with `schema_version == 1`.
2. **Monotonicity:** `at_us` is non-decreasing across all timed events.
3. **Single terminal event per request:** Every submitted `request_id` ends with **exactly one** terminal event (`finish` or `reject`). Control-command responses (`cancel_ack`) never count as terminal events, keeping late cancels idempotent and avoiding double counting.
4. **Conservation:** In `summary`,
   ```text
   submitted == completed + cancelled + rejected + unfinished
   ```
5. **Safe KV reuse:** For any cancelled request with in-flight work, `kv_released_at_us >= at_us` of the cancellation acknowledgment and no block is reused until in-flight reads/writes finish.
6. **Preemptive context bounds:** Requests with `len(prompt_token_ids) + max_new_tokens > max_context_length` are rejected at admission (`reason = "exceeds_context_length"`) rather than silently truncated.
