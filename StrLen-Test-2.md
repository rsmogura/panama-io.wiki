
https://github.com/rsmogura/panama-foreign/commit/fc603b9ba0b96a449f1172dda799b608149e44d4
```
Benchmark                                               (size)  Mode  Cnt    Score     Error  Units
StrLenTest.panama_strlen                                     5  avgt   10  115.965 ?   2.712  ns/op
StrLenTest.panama_strlen                                    20  avgt   10  119.080 ?   0.504  ns/op
StrLenTest.panama_strlen                                   100  avgt   10  150.020 ?   1.478  ns/op
StrLenTest.panama_strlen_arena                               5  avgt   10   35.022 ?   1.143  ns/op
StrLenTest.panama_strlen_arena                              20  avgt   10   53.832 ?   3.245  ns/op
StrLenTest.panama_strlen_arena                             100  avgt    3   96.496 ? 153.135  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator            5  avgt   10   54.298 ?   0.660  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator           20  avgt   10   58.157 ?   0.762  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator          100  avgt   10   81.924 ?   1.042  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator_copy       5  avgt   10   55.423 ?   0.577  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator_copy      20  avgt   10   63.220 ?   1.156  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator_copy     100  avgt   10   91.351 ?   1.099  ns/op
StrLenTest.panama_strlen_prefix                              5  avgt   10   27.807 ?   0.054  ns/op
StrLenTest.panama_strlen_prefix                             20  avgt   10   33.225 ?   0.347  ns/op
StrLenTest.panama_strlen_prefix                            100  avgt   10   49.646 ?   0.269  ns/op
StrLenTest.panama_strlen_unsafe                              5  avgt   10   41.242 ?   0.398  ns/op
StrLenTest.panama_strlen_unsafe                             20  avgt   10   45.360 ?   0.587  ns/op
StrLenTest.panama_strlen_unsafe                            100  avgt   10   60.493 ?   0.470  ns/op
StrLenTest.panama_strlen_unsafe_trivial                      5  avgt   10   27.545 ?   0.045  ns/op
StrLenTest.panama_strlen_unsafe_trivial                     20  avgt   10   34.416 ?   1.059  ns/op
StrLenTest.panama_strlen_unsafe_trivial                    100  avgt   10   62.618 ?   1.350  ns/op
Finished running test 'micro:StrLenTest.panama_strlen'
```