# Description
Results of StrLenTest benchamrks

# Results

## Initial
```
StrLenTest.jni_strlen                                   5  avgt   30  104.356 ?  1.177  ns/op
StrLenTest.jni_strlen                                  20  avgt   30  115.669 ?  0.894  ns/op
StrLenTest.jni_strlen                                 100  avgt   30  188.044 ?  2.946  ns/op
StrLenTest.panama_strlen                                5  avgt   30  113.901 ?  0.682  ns/op
StrLenTest.panama_strlen                               20  avgt   30  121.445 ?  1.850  ns/op
StrLenTest.panama_strlen                              100  avgt   30  150.086 ?  0.460  ns/op
StrLenTest.panama_strlen_arena                          5  avgt   30   35.880 ?  0.321  ns/op
StrLenTest.panama_strlen_arena                         20  avgt   30   49.218 ?  1.793  ns/op
StrLenTest.panama_strlen_arena                        100  avgt    9   96.807 ? 10.564  ns/op
StrLenTest.panama_strlen_prefix                         5  avgt   30   26.865 ?  0.756  ns/op
StrLenTest.panama_strlen_prefix                        20  avgt   30   32.657 ?  0.188  ns/op
StrLenTest.panama_strlen_prefix                       100  avgt   30   61.335 ?  0.169  ns/op
StrLenTest.panama_strlen_unsafe                         5  avgt   30   41.549 ?  0.233  ns/op
StrLenTest.panama_strlen_unsafe                        20  avgt   30   46.299 ?  0.295  ns/op
StrLenTest.panama_strlen_unsafe                       100  avgt   30   64.769 ?  2.515  ns/op
StrLenTest.panama_strlen_unsafe_trivial                 5  avgt   30   26.996 ?  0.134  ns/op
StrLenTest.panama_strlen_unsafe_trivial                20  avgt   30   32.601 ?  0.124  ns/op
StrLenTest.panama_strlen_unsafe_trivial               100  avgt   30   61.880 ?  1.491  ns/op
```
```
StrLenTest.panama_strlen_memsegmentpool_allocator       5  avgt   30   76.122 ? 5.651  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator      20  avgt   30   71.541 ? 0.546  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator     100  avgt   30   89.040 ? 0.912  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct          5  avgt   30   69.233 ? 0.585  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct         20  avgt   30   77.236 ? 0.355  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct        100  avgt   30  109.619 ? 0.458  ns/op
```

## Optimize bit bound
```
StrLenTest.panama_strlen_memsegmentpool_allocator       5  avgt   30   78.626 ? 12.261  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator      20  avgt   30   71.084 ?  0.490  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator     100  avgt   30   89.359 ?  0.774  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct          5  avgt   30   68.904 ?  0.706  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct         20  avgt   30   77.203 ?  0.383  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct        100  avgt   30  119.917 ?  0.323  ns/op
```

## Move size checks to queue
```
StrLenTest.panama_strlen_memsegmentpool_allocator       5  avgt   30   70.953 ? 0.376  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator      20  avgt   30   74.870 ? 0.308  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator     100  avgt   30   94.119 ? 2.161  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct          5  avgt   30   72.594 ? 0.403  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct         20  avgt   30   80.722 ? 0.516  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct        100  avgt   30  123.166 ? 0.384  ns/op
```