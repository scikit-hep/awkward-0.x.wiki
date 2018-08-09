After removing `__setitem__` (0.0.3 → 0.0.4), I want to make a clean sweep through all of the array types to ensure consistency with the new assumptions. Here's a checklist.

|                    | init | type | str | tuple | int | slice | mask | fancy | iter | ufunc |
|:-------------------|:-----|:-----|:----|:------|:----|:------|:-----|:------|:-----|:------|
| JaggedArray        |    ✔ |    ✔ |     |     ✔ |   ✔ |     ✔ |    ✔ |     ✔ |    ✔ |     ✔ |
| Table              |      |      |     |       |     |       |      |       |      |       |
| ChunkedArray       |      |      |     |       |     |       |      |       |      |       |
| PartitionedArray   |      |      |     |       |     |       |      |       |      |       |
| IndexedArray       |      |      |     |       |     |       |      |       |      |       |
| UnionArray         |      |      |     |       |     |       |      |       |      |       |
| MaskedArray        |      |      |     |       |     |       |      |       |      |       |
| ByteJaggedArray    |      |      |     |       |     |       |      |       |      |       |
| NamedTable         |      |      |     |       |     |       |      |       |      |       |
| AppendableArray    |      |      |     |       |     |       |      |       |      |       |
| ByteIndexedArray   |      |      |     |       |     |       |      |       |      |       |
| IndexedMaskedArray |      |      |     |       |     |       |      |       |      |       |
| BitMaskedArray     |      |      |     |       |     |       |      |       |      |       |
| VirtualArray       |      |      |     |       |     |       |      |       |      |       |
| VirtualObjectArray |      |      |     |       |     |       |      |       |      |       |
| SparseArray        |      |      |     |       |     |       |      |       |      |       |

Possible `__getitem__` index types: str (`ArrayType` commutes with `TableType`), int, tuple (beware of the first item being a slice!), array of booleans (mask) or integers (fancy). It can be evaluated to Numpy in all cases except `ChunkedArray.__getitem__`, where it should be left as chunked assuming the chunks line up.

Chunk types are checked while iterating over chunks.