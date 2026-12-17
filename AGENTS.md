# Standalone Pyne runtime

The `pyne-runtime` wheel runs Python with Pine-inspired conventions and
computation semantics. It works independently with supplied data such as CSV.
Direct execution of TradingView `.pine` source is outside its scope.

## Runtime and host responsibilities

The package owns parsing, validation, execution, runtime state, public APIs,
capability declarations and generic extension points. Keep the wheel usable
and testable without CandleScope. Use host-neutral fixtures in package tests.

Hosts depend on the runtime through adapters. Keep concrete integrations
outside this package, including data acquisition and storage, charts, network
transport, brokerage, account and order management, permissions, lifecycle
and deployment. For changes spanning both sides, separate the reusable
runtime contract from the host implementation and its integration tests.

## Snapshot compatibility

- Incompatible changes to incremental committed state or replay semantics must bump `INCREMENTAL_SEMANTICS_VERSION` in `incremental/checkpoint.py`, with upgrade rejection and same-version continuation tests.
- Keep computation semantics identity separate from package and wire-format versions. Never relabel old snapshots to bypass incompatibility; document rebuilding from authoritative host-supplied OHLCV.

## Standalone execution and host policy

- Independent computation defaults to full Python in the caller process, with no
  imposed execution deadline or input/output/collection/state quotas. `None`
  denotes unlimited computation budgets; do not substitute large sentinel numbers.
- Hosts select restricted imports, process isolation, deadlines, concurrency and
  display/transport budgets explicitly. Generic enforcement hooks may live here;
  CandleScope-specific policy and orchestration remain outside the package.
- Keep input admission, retained result/state history and replay recording budgets
  independent. Bounded caches may evict recoverable entries without rejecting a
  valid computation; history truncation must be explicit and disclosed.
- Snapshot compatibility checks computation semantics separately from resource
  policy. Operational changes must not require recalculation when existing state
  fits the new budget. Rebind restored runtime objects to the selected budget.
- Reject invalid input before mutation without poisoning a healthy session.
  Preserve preview isolation, confirmed-history immutability and atomic restore.
