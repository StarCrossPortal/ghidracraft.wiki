The documentation (comments) of ghidra decompiler suffers from unreferenced term problem.
This doc is intended to resolve that problem by providing term references.

(This will be gradually added)

- `address tied` Vanorde: "High-level variable is tied to address". Documented in `varnode.h` within `Varnode` class. There's a flag called `addrtied` and a method `isAddrTied()`
- `merge`: Documented in `merge.hh`, before class `Merge`.
- `forced merge`: Documented in `merge.hh`, before class `Merge`.
- `speculative merge`: Documented in `merge.hh`, before class `Merge`.