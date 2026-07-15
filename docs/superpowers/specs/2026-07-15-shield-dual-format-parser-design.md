# Shield benchmark/eval parser: dual-format support

**Date:** 2026-07-15
**Component:** `.github/actions/collect_data/src/benchmark.py` — `ShieldBenchmarkDataMapper`
**Status:** Approved for implementation

## Problem

The tt-shield release report format changed. The parser (`ShieldBenchmarkDataMapper`)
currently understands only the **old** report shape (top-level `benchmarks[]`,
`benchmarks_summary[]`, `evals[]` arrays). New reports use a single `sections[]`
array whose entries are tagged by `kind`. The parser must support **both** shapes:
old reports still in circulation must keep parsing exactly as before, and new
reports must be parsed into the same `CompleteBenchmarkRun` model.

Sample new reports:
- `report_release_Qwen3.6-27B_bh-qb-ge_86463765906/report_86463765906.json` (LLM / vLLM engine)
- `report_release_FLUX.1-schnell_bh-qb-ge_86446473748/report_86446473748.json` (image / media engine)

## Format comparison

### Old format (top-level dict)
```
metadata: { model_name, device, ... }
benchmarks: [ { model_name, device, mean_ttft_ms, ... }, ... ]
benchmarks_summary: [ { ..., target_checks: { tier: {...} } }, ... ]
evals: [ { model, task_name, score, ... }, ... ]
acceptance_criteria: bool
acceptance_blockers / acceptance_criteria_metadata / acceptance_summary_markdown
```

### New format (top-level dict)
```
metadata: { model_name, device, generated_at, report_id, workflow, model_repo,
            model_id, inference_engine, tt_metal_commit, vllm_commit, ... }
sections: [ { kind, data, id, targets, title?, task_type? }, ... ]
acceptance_criteria: bool
acceptance_blockers / acceptance_criteria_metadata / acceptance_summary_markdown
```

`acceptance_*` and `metadata` are structurally identical across formats.

### Section kinds observed
- `vllm` — raw per-concurrency LLM benchmark. `data` is a flat metric dict:
  `concurrency, num_requests, input_sequence_length, output_sequence_length,
  mean_ttft_ms, p50_ttft, p99_ttft, mean_tpot_ms, mean_e2el_ms,
  tps_decode_throughput, request_throughput, error_request_count`.
  One section per concurrency level.
- `benchmarks` — benchmark summary with `target_checks`, nested under
  `data["Benchmarks"]`: `num_requests, num_inference_steps, ttft_ms,
  inference_steps_per_second, tput_user, target_check, target_checks: {functional,
  complete, target}`. Each tier holds `ttft_ms, ttft_ms_ratio, ttft_ms_check,
  tput_user, tput_user_ratio, tput_user_check`.
- `evals` — eval scores. `data`: `task_name, tolerance, published_score,
  published_score_ref, accuracy_check, score, fid_score, average_clip,
  deviation_clip_score`.
- `spec_tests` — **new; no old-format equivalent.** Health/unit/functional tests
  (device liveness, logger fork safety, image-generation load, image-generation
  param validation). `data` always carries `success` (bool), `status` ("pass"/…),
  `test_name`, `description`, `elapsed_seconds`, `attempts`, plus per-test numeric
  fields (`expected_devices`, `ready_count`, `alive_count`, `requests_duration`,
  `average_duration`, `target_time`, `num_concurrent_requests`,
  `num_inference_steps`, `num_responses`, `same_seed_ssim`, `diff_params_ssim`).

Different engines emit different kinds: the vLLM engine emits `vllm` sections; the
media engine emits `benchmarks` + `evals` + `spec_tests`. The design must tolerate
section kinds and metric keys not present in the two samples.

### Key-name drift (old → new)
- benchmark summary outer: old `ttft` → new `ttft_ms`; new `target_check` added.
- target_checks: old `ttft`/`ttft_ratio`/`ttft_check` → new
  `ttft_ms`/`ttft_ms_ratio`/`ttft_ms_check`.
- vllm adds `p50_ttft`, `p99_ttft`, `concurrency`, `error_request_count`.

## Design

### 1. Format detection (entry point)
In `ShieldBenchmarkDataMapper.map_benchmark_data`, branch on presence of a
`sections` list:

```python
if isinstance(report_data.get("sections"), list):
    section_runs = self._process_sections(pipeline, job, report_data, metadata, model_spec_data)
    acceptance_runs = self._process_acceptance_criteria(pipeline, job, report_data, metadata, model_spec_data)
    return section_runs + acceptance_runs
# else: existing old-format path, unchanged
```

The old-format branch (`_process_benchmarks` + `_process_benchmarks_summary` +
`_process_evals` + `_process_acceptance_criteria`) is left **byte-identical**.
`_process_acceptance_criteria` is shared: it already reads top-level
`acceptance_criteria` + `metadata`, which are identical in both formats.

### 2. Section dispatch
New `_process_sections(pipeline, job, report_data, metadata, model_spec_data)`
iterates `report_data["sections"]` and routes on `section["kind"]`:

| `kind`        | handler                              | `run_type`        | old equivalent        |
|---------------|--------------------------------------|-------------------|-----------------------|
| `vllm`        | `_process_vllm_section`              | `benchmark`       | `benchmarks[*]`       |
| `benchmarks`  | `_process_benchmark_summary_section` | `benchmark_summary` | `benchmarks_summary[*]` |
| `evals`       | `_process_eval_section`              | `eval`            | `evals[*]`            |
| `spec_tests`  | `_process_spec_test_section`         | `spec_test`       | *(new)*               |
| *unknown*     | —                                    | —                 | `logger.warning(...)` and skip |

- Unknown kinds are logged (never silently dropped) and skipped.
- The `benchmarks` payload is unwrapped by iterating `data`'s dict values (so a
  wrapper key other than `"Benchmarks"` still works); each value that is a dict is
  treated as one summary entry.
- Every handler returns a `list[CompleteBenchmarkRun]` (normally one) and reuses
  the existing `_create_measurements` and `_create_complete_benchmark_run`.

### 3. Field sourcing (new format)
- `model_name`: `metadata["model_name"]`, prefix before `/` stripped
  (`Qwen/Qwen3.6-27B` → `Qwen3.6-27B`); fallback `targets["model"]`. New helper
  `_new_format_model_name(metadata, targets)`.
- `device`: `metadata["device"]`.
- `model_type` / `docker_image`: from `model_spec_data` (as today;
  `docker_image` falls back to `job.docker_image`).
- `config_params`: `model_spec_data` (as today), except `spec_test` (see below).
- Per-kind extras:
  - `vllm`: `input_sequence_length` / `output_sequence_length` from `data`;
    `batch_size = data["concurrency"]`; `dataset_name = metadata["model_repo"]`.
  - `benchmarks` summary: `batch_size = data.get("max_concurrency")` if present
    else `None`; `dataset_name = model_name`.
  - `evals`: `dataset_name = data["task_name"]`.
  - `spec_tests`: `dataset_name = data["test_name"]`; `config_params` = a merge of
    `model_spec_data` (if any) plus `{test_name, description, task_type, status, targets}`.

### 4. Whitelists (extended, explicit)
New module-level constants, named and formatted like the existing whitelists so
the tt-shield metric-drift script (which AST-parses them) keeps working. Each new
whitelist is a **union of old + new key names**, so other engines (audio,
embedding) emitting old-style keys through the new `sections` shape still parse:

- `_VLLM_SECTION_KEYS` — existing LLM benchmark keys **+** `concurrency, p50_ttft,
  p99_ttft, error_request_count`. (`input_sequence_length` / `output_sequence_length`
  are consumed as sequence-length fields, not measurements.)
- `_BENCHMARK_SUMMARY_NEW_OUTER_KEYS` — existing outer summary set **+** `ttft_ms,
  target_check`.
- `_TARGET_CHECKS_NEW_KEYS` — existing target-checks set **+** `ttft_ms,
  ttft_ms_ratio, ttft_ms_check`.
- eval sections reuse the existing eval whitelist unchanged (already covers
  `fid_score`, `average_clip`, `deviation_clip_score`, `tolerance`, `score`,
  `published_score`, `accuracy_check`, …).
- `_SPEC_TEST_KEYS` — `elapsed_seconds, attempts, expected_devices, ready_count,
  alive_count, requests_duration, average_duration, target_time,
  num_concurrent_requests, num_inference_steps, num_responses, same_seed_ssim,
  diff_params_ssim`.

The old methods' inline whitelists stay byte-identical (no risk to backward compat
or the current drift check). New-format handlers reference the new constants.

### 5. spec_test measurement encoding
- Emit a `passed` measurement: `1.0` if `data["success"] is True`, else `0.0`;
  fallback to `status == "pass"` when `success` is absent.
- Plus every `_SPEC_TEST_KEYS` numeric field present in `data`.
- `step_name = "spec_test"`.

## Testing

Add to `.github/actions/collect_data/test/test_benchmark_mapper.py`:
- Old-format tests: unchanged, must stay green (regression guard for backward compat).
- New-format dispatch: one test per kind (`vllm`, `benchmarks`, `evals`,
  `spec_tests`) asserting `run_type`, `ml_model_name`, and measurement names.
- `spec_test` pass/fail: `success: true` → `passed == 1.0`; `success: false` →
  `passed == 0.0`; `status == "pass"` fallback when `success` absent.
- Unknown-kind section is skipped (produces no run) and does not raise.
- Whitelist-coverage tests mirroring the existing style
  (`test_*_whitelist_covers_all_*`) for the new whitelists.
- Round-trip tests loading the two sample reports:
  - Qwen: 10 `benchmark` runs (one per `vllm` section) + 1 `acceptance_criteria` run.
  - FLUX: 1 `eval` + 1 `benchmark_summary` + 6 `spec_test` + 1 `acceptance_criteria` runs.

## Scope guard (YAGNI)
- No changes to `_get_mapper` routing, `create_json_from_report`, or other mappers.
  New reports carry no `report_type`, so they already route to
  `ShieldBenchmarkDataMapper` via `_PROJECT_MAPPERS["tt-shield"]`.
- No new external dependencies.
- Unknown section kinds are logged and skipped, not modelled speculatively.
