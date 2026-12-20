# Benchmark Results

**Generated:** 2026-12-20 11:46 UTC  
**Go:** 1.24  
**Platform:** linux/amd64  
**CPU:** INTEL(R) XEON(R) PLATINUM 8573C  

## Field Read

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Reflect | 55.1 | 0 | 0 | — |
| ReflectFast | 2.69 | 0 | 0 | 20.5× faster |
| SafeRefl | 42.1 | 0 | 0 | 1.3× faster |
| Offset | 9.23 | 0 | 0 | 6.0× faster |
| Accessor | 0.885 | 0 | 0 | 62.2× faster |
| Native | 0.646 | 0 | 0 | 85.3× faster |

## Slice At

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 1.07 | 0 | 0 | — |
| Direct | 1.12 | 0 | 0 | 1.0× slower |
| Reflect | 3.30 | 0 | 0 | 3.1× slower |

## Map Len

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.672 | 0 | 0 | — |
| Builtin | 0.675 | 0 | 0 | 1.0× slower |
| Reflect | 3.66 | 0 | 0 | 5.5× slower |

## Kind Of

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.817 | 0 | 0 | — |
| Reflect | 1.74 | 0 | 0 | 2.1× slower |

## Is Nil_ptr

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 2.42 | 0 | 0 | — |
| Reflect | 3.04 | 0 | 0 | 1.3× slower |

## Each Field

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 36.3 | 0 | 0 | — |
| Reflect | 123 | 56 | 5 | 3.4× slower |
| ReflectFull | 126 | 56 | 5 | 3.5× slower |
| Reflect2 | 17.7 | 0 | 0 | 2.0× faster |

## Copy Fields

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 223 | 0 | 0 | — |
| Manual | 0.340 | 0 | 0 | 657.2× faster |
| Reflect | 470 | 0 | 0 | 2.1× slower |

## To Map

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 190 | 336 | 2 | — |
| Reflect | 401 | 392 | 7 | 2.1× slower |
| JSON | 2274 | 776 | 25 | 11.9× slower |

## Map For Each

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 712 | 0 | 0 | — |
| Range | 716 | 0 | 0 | 1.0× slower |

## Get_int

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 41.5 | 0 | 0 | — |
| Reflect | 54.4 | 0 | 0 | 1.3× slower |
| ReflectFast | 2.67 | 0 | 0 | 15.5× faster |
| Offset | 9.13 | 0 | 0 | 4.5× faster |
| Accessor | 0.677 | 0 | 0 | 61.3× faster |
| AccFrom | 2.87 | 0 | 0 | 14.5× faster |
| Direct | 0.660 | 0 | 0 | 62.8× faster |

## Set_string

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 41.8 | 0 | 0 | — |
| Reflect | 57.8 | 0 | 0 | 1.4× slower |
| ReflectFast | 4.53 | 0 | 0 | 9.2× faster |
| Offset | 10.9 | 0 | 0 | 3.8× faster |
| Accessor | 1.27 | 0 | 0 | 33.0× faster |
| AccOn | 3.14 | 0 | 0 | 13.3× faster |
| Direct | 0.628 | 0 | 0 | 66.5× faster |

## DI Resolve

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 0.672 | 0 | 0 | — |
| SafeRefl | 135 | 0 | 0 | 200.3× slower |
| Accessor | 2.29 | 0 | 0 | 3.4× slower |
| Reflect2 | 15.8 | 0 | 0 | 23.5× slower |
| Reflect | 220 | 0 | 0 | 327.7× slower |

## JSON Decode

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| StdlibJSON | 2393 | 392 | 10 | — |
| SafeRefl | 433 | 0 | 0 | 5.5× faster |
| Reflect | 1348 | 0 | 0 | 1.8× faster |
| Reflect2 | 57.6 | 0 | 0 | 41.6× faster |
| Accessor | 7.52 | 0 | 0 | 318.2× faster |

## ORM Scan

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 13.0 | 0 | 0 | — |
| SafeRefl | 430 | 0 | 0 | 33.0× slower |
| Accessor | 12.0 | 0 | 0 | 1.1× faster |
| Reflect2 | 60.1 | 0 | 0 | 4.6× slower |
| Reflect | 834 | 0 | 0 | 64.0× slower |
| Copier | 6356 | 640 | 28 | 487.9× slower |

## Struct Copy

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 8.03 | 0 | 0 | — |
| Accessor | 7.99 | 0 | 0 | 1.0× faster |
| Reflect2 | 29.3 | 0 | 0 | 3.6× slower |
| Offset | 141 | 0 | 0 | 17.5× slower |
| Reflect | 595 | 0 | 0 | 74.1× slower |
| SafeRefl | 505 | 0 | 0 | 62.9× slower |
| Copier | 2754 | 432 | 17 | 343.1× slower |

