To summarise the benchmarks we wanted from the call: 

1) indexing and searching using documents and queries from EnWiki 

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
