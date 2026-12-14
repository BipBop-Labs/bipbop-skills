## Junk patterns

All modes use this checklist.

- assertion-free coverage probes;
- self-comparisons and identity copiers;
- copied fixtures, inventories, manifests, or export lists;
- exact source, import, or string greps;
- tests of a private predicate or call shape that duplicate tests at real
  boundaries;
- duplicate invocations of the same contract;
- provider-local replays of shared helpers;
- tests that only keep test-only exports, globals, or wrappers alive;
- dead production code that only tests call;
- expected values that the helper or renderer under test produces;
- mocks that implement the asserted behavior, or one identical mock that stands
  in for different APIs;
- fixtures that supply the receipt, the admission, or the callback order that
  the owner must produce;
- persistence asserted against a store that the path never writes;
- capability tests that restate declared flags, and do not exercise the
  delivery or the acknowledgement that the flag promises;
- negative controls that pass for an unrelated reason, such as a denial from a
  different guard or a rejection that the production path never reaches;
- names or fixtures that promise more than the input exercises, such as a
  "retires the window" test that asserts that the window was not cleared.
