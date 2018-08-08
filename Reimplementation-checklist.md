After removing `__setitem__` (0.0.3 → 0.0.4), I want to make a clean sweep through all of the array types to ensure consistency with the new assumptions. Here's a checklist.

_(The "init" doneness includes all properties; "mask" and "fancy" must allow for huge, chunked arrays; I don't plan to implement "SparseArray" anytime soon.)_

|                    | init | type | str | tuple | int | slice | mask | fancy | iter | ufunc |
|:-------------------|:-----|:-----|:----|:------|:----|:------|:-----|:------|:-----|:------|
| JaggedArray        |    ✔ |    ✔ |     |     ✔ |   ✔ |     ✔ |    ✔ |     ✔ |      |       |
| ByteJaggedArray    |      |      |     |       |     |       |      |       |      |       |
| Table              |      |      |     |       |     |       |      |       |      |       |
| NamedTable         |      |      |     |       |     |       |      |       |      |       |
| ChunkedArray       |      |      |     |       |     |       |      |       |      |       |
| PartitionedArray   |      |      |     |       |     |       |      |       |      |       |
| AppendableArray    |      |      |     |       |     |       |      |       |      |       |
| IndexedArray       |      |      |     |       |     |       |      |       |      |       |
| ByteIndexedArray   |      |      |     |       |     |       |      |       |      |       |
| IndexedMaskedArray |      |      |     |       |     |       |      |       |      |       |
| UnionArray         |      |      |     |       |     |       |      |       |      |       |
| MaskedArray        |      |      |     |       |     |       |      |       |      |       |
| BitMaskedArray     |      |      |     |       |     |       |      |       |      |       |
| VirtualArray       |      |      |     |       |     |       |      |       |      |       |
| VirtualObjectArray |      |      |     |       |     |       |      |       |      |       |
| SparseArray        |      |      |     |       |     |       |      |       |      |       |


