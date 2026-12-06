# Benchmark Results

**Generated:** 2026-12-06 15:23 UTC  
**Go:** 1.24  
**Platform:** linux/amd64  
**CPU:** Intel(R) Xeon(R) 6973P-C  

## Field Read

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Reflect | 36.1 | 0 | 0 | — |
| ReflectFast | 1.94 | 0 | 0 | 18.6× faster |
| SafeRefl | 26.3 | 0 | 0 | 1.4× faster |
| Offset | 5.94 | 0 | 0 | 6.1× faster |
| Accessor | 0.421 | 0 | 0 | 85.8× faster |
| Native | 0.241 | 0 | 0 | 150.1× faster |

## Slice At

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.811 | 0 | 0 | — |
| Direct | 0.782 | 0 | 0 | 1.0× faster |
| Reflect | 2.29 | 0 | 0 | 2.8× slower |

## Map Len

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.482 | 0 | 0 | — |
| Builtin | 0.379 | 0 | 0 | 1.3× faster |
| Reflect | 1.93 | 0 | 0 | 4.0× slower |

## Kind Of

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.586 | 0 | 0 | — |
| Reflect | 1.23 | 0 | 0 | 2.1× slower |

## Is Nil_ptr

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 1.37 | 0 | 0 | — |
| Reflect | 1.33 | 0 | 0 | 1.0× faster |

## Each Field

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 24.9 | 0 | 0 | — |
| Reflect | 92.2 | 56 | 5 | 3.7× slower |
| ReflectFull | 86.1 | 56 | 5 | 3.5× slower |
| Reflect2 | 14.5 | 0 | 0 | 1.7× faster |

## Copy Fields

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 134 | 0 | 0 | — |
| Manual | 0.121 | 0 | 0 | 1111.5× faster |
| Reflect | 282 | 0 | 0 | 2.1× slower |

## To Map

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 145 | 336 | 2 | — |
| Reflect | 287 | 392 | 7 | 2.0× slower |
| JSON | 1663 | 776 | 25 | 11.4× slower |

## Map For Each

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 611 | 0 | 0 | — |
| Range | 546 | 0 | 0 | 1.1× faster |

## Get_int

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 26.6 | 0 | 0 | — |
| Reflect | 38.3 | 0 | 0 | 1.4× slower |
| ReflectFast | 1.99 | 0 | 0 | 13.4× faster |
| Offset | 5.88 | 0 | 0 | 4.5× faster |
| Accessor | 0.402 | 0 | 0 | 66.2× faster |
| AccFrom | 1.81 | 0 | 0 | 14.7× faster |
| Direct | 0.301 | 0 | 0 | 88.3× faster |

## Set_string

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 26.0 | 0 | 0 | — |
| Reflect | 36.7 | 0 | 0 | 1.4× slower |
| ReflectFast | 2.81 | 0 | 0 | 9.3× faster |
| Offset | 6.89 | 0 | 0 | 3.8× faster |
| Accessor | 0.622 | 0 | 0 | 41.9× faster |
| AccOn | 1.92 | 0 | 0 | 13.5× faster |
| Direct | 0.288 | 0 | 0 | 90.3× faster |

## DI Resolve

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 0.482 | 0 | 0 | — |
| SafeRefl | 88.5 | 0 | 0 | 183.6× slower |
| Accessor | 1.69 | 0 | 0 | 3.5× slower |
| Reflect2 | 10.8 | 0 | 0 | 22.4× slower |
| Reflect | 154 | 0 | 0 | 319.3× slower |

## JSON Decode

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| StdlibJSON | 1756 | 392 | 10 | — |
| SafeRefl | 277 | 0 | 0 | 6.3× faster |
| Reflect | 1018 | 0 | 0 | 1.7× faster |
| Reflect2 | 43.9 | 0 | 0 | 40.0× faster |
| Accessor | 5.60 | 0 | 0 | 313.3× faster |

## ORM Scan

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 9.39 | 0 | 0 | — |
| SafeRefl | 311 | 0 | 0 | 33.1× slower |
| Accessor | 9.23 | 0 | 0 | 1.0× faster |
| Reflect2 | 44.5 | 0 | 0 | 4.7× slower |
| Reflect | 586 | 0 | 0 | 62.4× slower |
| Copier | 4333 | 640 | 28 | 461.2× slower |

## Struct Copy

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 5.77 | 0 | 0 | — |
| Accessor | 6.02 | 0 | 0 | 1.0× slower |
| Reflect2 | 20.2 | 0 | 0 | 3.5× slower |
| Offset | 88.1 | 0 | 0 | 15.3× slower |
| Reflect | 399 | 0 | 0 | 69.2× slower |
| SafeRefl | 320 | 0 | 0 | 55.5× slower |
| Copier | 1900 | 432 | 17 | 329.3× slower |

