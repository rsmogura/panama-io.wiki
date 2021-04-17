
Using `getEntryWithScope`
```
Benchmark                          Mode  Cnt        Score       Error  Units                                                                                                                                
SocketReadPosix.teatRead4k        thrpt   15  1311645.007 ± 97305.168  ops/s                                                                                                                                
SocketReadPosix.testRead16b       thrpt   15  3312845.913 ± 21868.312  ops/s                                                                                                                                
SocketReadPosix.testRead8bOffset  thrpt   15  3279391.418 ± 21346.396  ops/s  
```
Without size, using `getSegmentEntry` methods
```
Benchmark                          Mode  Cnt        Score       Error  Units                                                                                                                                
SocketReadPosix.teatRead4k        thrpt   15  1383151.655 ± 27553.592  ops/s                                                                                                                                
SocketReadPosix.testRead16b       thrpt   15  3405944.671 ± 10410.959  ops/s                                                                                                                                
SocketReadPosix.testRead8bOffset  thrpt   15  3403598.362 ± 29437.785  ops/s 
```
With size as long atomic
```
SocketReadPosix.teatRead4k        thrpt   15  1364416.680 ± 72641.747  ops/s                                                                                                                                
SocketReadPosix.testRead16b       thrpt   15  3290027.744 ± 44895.135  ops/s                                                                                                                                
SocketReadPosix.testRead8bOffset  thrpt   15  3290988.557 ± 22847.110  ops/s 
```
With int atomic size
Benchmark                          Mode  Cnt        Score       Error  Units
SocketReadPosix.teatRead4k        thrpt   15  1380211.176 ± 91782.514  ops/s
SocketReadPosix.testRead16b       thrpt   15  3328696.520 ±  9871.284  ops/s
SocketReadPosix.testRead8bOffset  thrpt   15  3316655.814 ± 27043.856  ops/s
```
With volatile int size
```
Benchmark                          Mode  Cnt        Score       Error  Units
SocketReadPosix.teatRead4k        thrpt   15  1402224.057 ± 15503.478  ops/s
SocketReadPosix.testRead16b       thrpt   15  3316405.453 ± 26299.237  ops/s
SocketReadPosix.testRead8bOffset  thrpt   15  3328751.347 ± 14540.271  ops/s
```
With volatile long size
```
Benchmark                          Mode  Cnt        Score       Error  Units
SocketReadPosix.teatRead4k        thrpt   15  1381843.352 ± 31843.993  ops/s
SocketReadPosix.testRead16b       thrpt   15  3289760.754 ± 23207.043  ops/s
SocketReadPosix.testRead8bOffset  thrpt   15  3314582.051 ± 33720.340  ops/s
```