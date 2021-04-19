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
StrLenTest.panama_strlen_memsegmentpool_allocator       5  avgt   30   38.764 ?  0.933  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator      20  avgt   30   45.876 ?  0.998  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator     100  avgt   30   63.319 ?  1.602  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct          5  avgt   30   69.381 ?  0.369  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct         20  avgt   30   77.827 ?  0.387  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct        100  avgt   30  110.775 ?  1.403  ns/op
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
StrLenTest.panama_strlen_memsegmentpool_allocator       5  avgt   30   38.764 ?  0.933  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator      20  avgt   30   45.876 ?  0.998  ns/op
StrLenTest.panama_strlen_memsegmentpool_allocator     100  avgt   30   63.319 ?  1.602  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct          5  avgt   30   69.381 ?  0.369  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct         20  avgt   30   77.827 ?  0.387  ns/op
StrLenTest.panama_strlen_memsegmentpool_direct        100  avgt   30  110.775 ?  1.403  ns/op
```