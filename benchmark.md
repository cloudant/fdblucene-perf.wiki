To summarise the benchmarks we wanted from the call: 

1) indexing and searching using documents and queries from EnWiki 

```
Benchmark                                                        Mode  Cnt      Score     Error  Units
BasicSearchBenchmark.FDBSearchBenchmark.searchFDB               thrpt    3  10626.419 ? 853.438  ops/s
BasicSearchBenchmark.NioSearchBenchmark.searchNIOS              thrpt    3  19985.663 ? 423.869  ops/s
GroupSearchBenchmark.FDBGroupSearchBenchmark.searchFDBByGroup   thrpt    3   1451.925 ?  94.405  ops/s
GroupSearchBenchmark.NioGroupSearchBenchmark.searchNIOSByGroup  thrpt    3   1267.278 ?  38.461  ops/s
SortSearchBenchmark.FDBSortSearchBenchmark.searchFDBBySort      thrpt    3   3171.941 ?  32.098  ops/s
SortSearchBenchmark.NioSortSearchBenchmark.searchNIOSBySort     thrpt    3   2681.572 ? 197.088  ops/s
```

2) the search benchmark to compare `public IndexSearcher(IndexReader r)` which is sequential segment access versus `public IndexSearcher(IndexReader r, ExecutorService executor)` which is parallel segment access (and for clarity, use `Executors.newCachedThreadPool()` as the executor). 

3) the indexing benchmark using batch mode (multiple parallel indexes being written and then merged at the end). 

4) the indexing and search benchmarks run with `Mode.SampleTime` in milliseconds.
```

Benchmark                                                           (bigDocs)    Mode       Cnt   Score    Error  Units
IndexingBenchmark.FDBIndexingBenchmark.indexing                          true  sample    475132   0.001 ?  0.001   s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.00           true  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.50           true  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.90           true  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.95           true  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.99           true  sample             0.003            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.999          true  sample             0.030            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.9999         true  sample             3.068            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p1.00           true  sample             5.134            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing                         false  sample  11287502  ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.00          false  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.50          false  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.90          false  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.95          false  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.99          false  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.999         false  sample            ? 10??            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p0.9999        false  sample             0.001            s/op
IndexingBenchmark.FDBIndexingBenchmark.indexing:indexing?p1.00          false  sample             5.369            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing                        true  sample   1383485  ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.00         true  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.50         true  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.90         true  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.95         true  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.99         true  sample             0.003            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.999        true  sample             0.012            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.9999       true  sample             0.294            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p1.00         true  sample             0.395            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing                       false  sample   8366029  ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.00        false  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.50        false  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.90        false  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.95        false  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.99        false  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.999       false  sample            ? 10??            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p0.9999      false  sample             0.001            s/op
IndexingBenchmark.NIOFSIndexingBenchmark.indexing:indexing?p1.00        false  sample             0.244            s/op
```
