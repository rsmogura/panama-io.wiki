Polling allocation enabled
```
Benchmark                             Mode  Cnt        Score        Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  5636214.789 ±  40120.759  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15  2792451.053 ± 144190.295  ops/s
```
Pooling allocation enabled, but max size 0 (alloc with every request)
```
Benchmark                             Mode  Cnt        Score        Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  5560545.797 ± 126094.157  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15  2566678.176 ±  69453.835  ops/s
```
New scope + memsegment.allocNative
```
Benchmark                             Mode  Cnt        Score       Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  4187751.907 ± 55641.378  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15  1720301.560 ± 46458.645  ops/s
```
CLinker.allocateNative = address.asSegment(confinenScope)
```
Benchmark                             Mode  Cnt        Score       Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  5610699.984 ± 28645.620  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15    72127.550 ± 51050.494  ops/s
```

Final impl of Polling
```
Benchmark                             Mode  Cnt        Score       Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  5623520.623 ± 36187.115  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15  2702463.289 ± 93709.464  ops/s
Benchmark                             Mode  Cnt        Score       Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  5620167.730 ± 18082.062  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15  2656091.250 ± 39172.874  ops/s
```

```
SocketReadJdk.teatRead4k             thrpt   15  1393032.043 ±  32713.855  ops/s
SocketReadJdk.testRead16b            thrpt   15  3250359.736 ±  10780.221  ops/s
SocketReadJdk.testRead8bOffset       thrpt   15  3161114.428 ±  22637.528  ops/s
SocketReadPosix.teatRead4k           thrpt   15  1334455.965 ±  95685.208  ops/s
SocketReadPosix.testRead16b          thrpt   15  3306767.616 ±  22905.907  ops/s
SocketReadPosix.testRead8bOffset     thrpt   15  3308460.947 ±  10567.945  ops/s
```
When using poll with max sizes 0 - wow 16bytyes read is faster. why???
```
Benchmark                             Mode  Cnt        Score       Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  5730939.040 ± 38447.521  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15  2544398.207 ± 79331.720  ops/s
```
----
When using MemortSegmentPoll.allocatorForScope.allocate with confinedscope
```
Benchmark                             Mode  Cnt        Score       Error  Units
DevZeroReadCommonStatic.posixRead16  thrpt   15  5623520.623 ± 36187.115  ops/s
DevZeroReadCommonStatic.posixRead4k  thrpt   15  2702463.289 ± 93709.464  ops/s
```