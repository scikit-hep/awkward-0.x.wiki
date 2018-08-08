Try out the data type descriptors [on Binder](https://mybinder.org/v2/gh/scikit-hep/awkward-array/0.0.4?filepath=binder%2Farray-types.ipynb) or see the [static notebook](https://github.com/scikit-hep/awkward-array/blob/master/binder/array-types.ipynb).

The following are high-level types, i.e. distinguishable to users:

   * **Shapes and dtypes:** arrays are functions from fixed-size integer domains to dtypes (or to other such functions).
   * **Jaggedness:** variable-size integer domains.
   * **Tables:** enumerated string domains corresponding to column names.
   * **Unions:** enumerated types in a tagged union.
   * **Options:** tagged union of value or the singleton `numpy.ma.masked`.
   * **Cross-references:** explicit call-outs when the contents of one array is a cousin or ancestor in the tree.

Not all array types correspond to high-level types. Some exist to provide low-level features.

| Array type         | Purpose | High-level type |
|:-------------------|:--------|:----------------|
| AppendableArray    | adding data to the end of an array in chunks | _(same as content)_ |
| BitMaskedArray     | bit-masking elements of an array as N/A | **OptionType(X)** |
| ByteIndexedArray   | indexing elements of an array as a pointer by byte position | _(same as content)_ |
| ByteJaggedArray    | representing an array of different-length subarrays, indexed as bytes | **ArrayType(inf, X)** |
| ChunkedArray       | logically concatenating discontiguous but unknown-sized chunks into one big array | _(same as content)_ |
| IndexedArray       | indexing elements of an array as a pointer by index position | _(same as content)_ |
| IndexedMaskedArray | indexing elements of an array as N/A or as a pointer | **OptionType(X)** |
| JaggedArray        | representing an array of different-length subarrays, indexed as elements | **ArrayType(inf, X)** |
| MaskedArray        | byte-masking elements of an array as N/A | **OptionType(X)** |
| NamedTable         | representing a _named_ table of different-typed columns | **TableType(...)** |
| PartitionedArray   | logically concatenating discontiguous, known-sized chunks into one big array | _(same as content)_ |
| SparseArray        | representing an array with only non-zero elements stored | _(same as content)_ |
| Table              | representing a table of different-typed columns | **TableType(...)** |
| VirtualArray       | generating an array upon first access | _(same as content)_ |
| VirtualObjectArray | generating objects in an array upon access | **ArrayType(X, object)** |



