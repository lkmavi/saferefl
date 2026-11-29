# Benchmark Results

**Generated:** 2026-11-29 15:15 UTC  
**Go:** 1.22  
**Platform:** linux/amd64  
**CPU:** Intel(R) Xeon(R) 6973P-C  

## Field Read

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Reflect | 48.4 | 8 | 1 | — |
| ReflectFast | 2.38 | 0 | 0 | 20.3× faster |
| SafeRefl | 29.6 | 0 | 0 | 1.6× faster |
| Offset | 6.85 | 0 | 0 | 7.1× faster |
| Accessor | 0.580 | 0 | 0 | 83.4× faster |
| Native | 0.227 | 0 | 0 | 213.6× faster |

## Slice At

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.893 | 0 | 0 | — |
| Direct | 0.895 | 0 | 0 | 1.0× slower |
| Reflect | 2.90 | 0 | 0 | 3.3× slower |

## Map Len

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.553 | 0 | 0 | — |
| Builtin | 0.355 | 0 | 0 | 1.6× faster |
| Reflect | 2.21 | 0 | 0 | 4.0× slower |

## Kind Of

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.657 | 0 | 0 | — |
| Reflect | 1.47 | 0 | 0 | 2.2× slower |

## Is Nil_ptr

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 1.62 | 0 | 0 | — |
| Reflect | 1.76 | 0 | 0 | 1.1× slower |

## Each Field

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 36.8 | 0 | 0 | — |
| Reflect | 106 | 56 | 5 | 2.9× slower |
| ReflectFull | 108 | 56 | 5 | 2.9× slower |
| Reflect2 | 15.3 | 0 | 0 | 2.4× faster |

## Copy Fields

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 192 | 0 | 0 | — |
| Manual | 0.140 | 0 | 0 | 1378.9× faster |
| Reflect | 400 | 80 | 10 | 2.1× slower |

## To Map

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 179 | 336 | 2 | — |
| Reflect | 376 | 432 | 12 | 2.1× slower |
| JSON | 1922 | 776 | 25 | 10.7× slower |

## Map For Each

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 662 | 0 | 0 | — |
| Range | 712 | 0 | 0 | 1.1× slower |

## Get_int

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 29.3 | 0 | 0 | — |
| Reflect | 46.7 | 8 | 1 | 1.6× slower |
| ReflectFast | 2.31 | 0 | 0 | 12.7× faster |
| Offset | 6.84 | 0 | 0 | 4.3× faster |
| Accessor | 0.517 | 0 | 0 | 56.8× faster |
| AccFrom | 1.94 | 0 | 0 | 15.2× faster |
| Direct | 0.221 | 0 | 0 | 132.9× faster |

## Set_string

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 30.2 | 0 | 0 | — |
| Reflect | 48.3 | 8 | 1 | 1.6× slower |
| ReflectFast | 3.00 | 0 | 0 | 10.0× faster |
| Offset | 8.19 | 0 | 0 | 3.7× faster |
| Accessor | 0.693 | 0 | 0 | 43.5× faster |
| AccOn | 2.01 | 0 | 0 | 15.0× faster |
| Direct | 0.284 | 0 | 0 | 106.2× faster |

## DI Resolve

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 0.530 | 0 | 0 | — |
| SafeRefl | 94.8 | 0 | 0 | 178.9× slower |
| Accessor | 1.94 | 0 | 0 | 3.7× slower |
| Reflect2 | 12.5 | 0 | 0 | 23.6× slower |
| Reflect | 163 | 24 | 3 | 308.3× slower |

## JSON Decode

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| StdlibJSON | 2010 | 392 | 10 | — |
| SafeRefl | 346 | 0 | 0 | 5.8× faster |
| Reflect | 1180 | 160 | 20 | 1.7× faster |
| Reflect2 | 48.1 | 0 | 0 | 41.8× faster |
| Accessor | 5.83 | 0 | 0 | 344.9× faster |

## ORM Scan

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 10.4 | 0 | 0 | — |
| SafeRefl | 366 | 0 | 0 | 35.3× slower |
| Accessor | 8.96 | 0 | 0 | 1.2× faster |
| Reflect2 | 47.3 | 0 | 0 | 4.6× slower |
| Reflect | 657 | 80 | 10 | 63.4× slower |
| Copier | 4845 | 880 | 58 | 467.1× slower |

## Struct Copy

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 6.04 | 0 | 0 | — |
| Accessor | 6.15 | 0 | 0 | 1.0× slower |
| Reflect2 | 24.8 | 0 | 0 | 4.1× slower |
| Offset | 106 | 0 | 0 | 17.6× slower |
| Reflect | 493 | 80 | 10 | 81.7× slower |
| SafeRefl | 356 | 0 | 0 | 58.9× slower |
| Copier | 2144 | 552 | 32 | 355.0× slower |

