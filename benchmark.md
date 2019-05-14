To summarise the benchmarks we wanted from the call: 

1) indexing and searching using documents and queries from EnWiki 

2) the search benchmark to compare `public IndexSearcher(IndexReader r)` which is sequential segment access versus `public IndexSearcher(IndexReader r, ExecutorService executor)` which is parallel segment access (and for clarity, use `Executors.newCachedThreadPool()` as the executor). 

3) the indexing benchmark using batch mode (multiple parallel indexes being written and then merged at the end). 

4) the indexing and search benchmarks run with `Mode.SampleTime` in milliseconds.