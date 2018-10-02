Try out the data type descriptors [on Binder](https://mybinder.org/v2/gh/scikit-hep/awkward-array/0.0.4?filepath=binder%2Farray-types.ipynb) or see the [static notebook](https://github.com/scikit-hep/awkward-array/blob/master/binder/array-types.ipynb).

The following are high-level types, i.e. distinguishable to users:

   * **Shapes and dtypes:** arrays are functions from fixed-size integer domains to dtypes (or to other such functions), as defined by Numpy.
   * **Jaggedness:** variable-size integer domains.
   * **Tables:** enumerated string domains corresponding to column names, which behaves like Numpy's recarray (though Tables do not need to be contiguous in memory or an array-of-structs like recarrays).
   * **Unions:** enumerated types in a tagged union, for polymorphism.
   * **Options:** tagged union of value or the singleton `numpy.ma.masked`.
   * **Cross-references:** explicit call-outs when the contents of one array is a cousin or ancestor in the tree.

Not all array types correspond to high-level types. Some exist to provide low-level features.

| Array type         | Done | Purpose | High-level type |
|:-------------------|:-----|:--------|:----------------|
| IndexedArray       |      | indexing elements of an array as a pointer by index position | _(content)_ |
| ByteIndexedArray   |      | indexing elements of an array as a pointer by byte position | _(content)_ |
| SparseArray        |      | representing an array with only non-zero elements stored | _(content)_ |
| ChunkedArray       |      | logically concatenating discontiguous but unknown-sized chunks into one big array (appendable) | _(content)_ |
| VirtualArray       |      | generating an array upon first access | _(content)_ |
| JaggedArray        |   ✓  | representing an array of different-length subarrays, indexed as elements | **[0, inf) → ...** |
| ByteJaggedArray    |   ✓  | representing an array of different-length subarrays, indexed as bytes | **[0, inf) → ...** |
| Table              |   ✓  | representing a table of different-typed columns | **TableType(...)** |
| UnionArray         |      | tagging and indexing elements in arrays to simulate a heterogeneous array | **UnionType(...)** |
| MaskedArray        |      | byte-masking elements of an array as N/A | **OptionType(X)** |
| BitMaskedArray     |      | bit-masking elements of an array as N/A | **OptionType(X)** |
| IndexedMaskedArray |      | indexing elements of an array as N/A or as a pointer | **OptionType(X)** |
| VirtualObjectArray |      | generating objects in an array upon access | **dtype=object** |
