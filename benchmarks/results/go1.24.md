# Benchmark Results

**Generated:** 2026-12-13 21:01 UTC  
**Go:** 1.24  
**Platform:** linux/amd64  
**CPU:** INTEL(R) XEON(R) PLATINUM 8573C  

## Field Read

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Reflect | 53.8 | 0 | 0 | — |
| ReflectFast | 2.70 | 0 | 0 | 19.9× faster |
| SafeRefl | 41.8 | 0 | 0 | 1.3× faster |
| Offset | 9.19 | 0 | 0 | 5.9× faster |
| Accessor | 0.870 | 0 | 0 | 61.8× faster |
| Native | 0.617 | 0 | 0 | 87.2× faster |

## Slice At

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 1.09 | 0 | 0 | — |
| Direct | 1.13 | 0 | 0 | 1.0× slower |
| Reflect | 3.33 | 0 | 0 | 3.1× slower |

## Map Len

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.688 | 0 | 0 | — |
| Builtin | 0.684 | 0 | 0 | 1.0× faster |
| Reflect | 3.60 | 0 | 0 | 5.2× slower |

## Kind Of

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.802 | 0 | 0 | — |
| Reflect | 1.74 | 0 | 0 | 2.2× slower |

## Is Nil_ptr

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 2.37 | 0 | 0 | — |
| Reflect | 2.83 | 0 | 0 | 1.2× slower |

## Each Field

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 36.0 | 0 | 0 | — |
| Reflect | 130 | 56 | 5 | 3.6× slower |
| ReflectFull | 135 | 56 | 5 | 3.8× slower |
| Reflect2 | 17.8 | 0 | 0 | 2.0× faster |

## Copy Fields

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 230 | 0 | 0 | — |
| Manual | 0.341 | 0 | 0 | 675.2× faster |
| Reflect | 464 | 0 | 0 | 2.0× slower |

## To Map

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 193 | 336 | 2 | — |
| Reflect | 409 | 392 | 7 | 2.1× slower |
| JSON | 2318 | 776 | 25 | 12.0× slower |

## Map For Each

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 724 | 0 | 0 | — |
| Range | 728 | 0 | 0 | 1.0× slower |

## Get_int

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 42.1 | 0 | 0 | — |
| Reflect | 54.4 | 0 | 0 | 1.3× slower |
| ReflectFast | 2.70 | 0 | 0 | 15.6× faster |
| Offset | 9.15 | 0 | 0 | 4.6× faster |
| Accessor | 0.681 | 0 | 0 | 61.8× faster |
| AccFrom | 2.85 | 0 | 0 | 14.8× faster |
| Direct | 0.617 | 0 | 0 | 68.3× faster |

## Set_string

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 41.6 | 0 | 0 | — |
| Reflect | 57.9 | 0 | 0 | 1.4× slower |
| ReflectFast | 4.39 | 0 | 0 | 9.5× faster |
| Offset | 11.0 | 0 | 0 | 3.8× faster |
| Accessor | 1.28 | 0 | 0 | 32.5× faster |
| AccOn | 2.75 | 0 | 0 | 15.1× faster |
| Direct | 0.594 | 0 | 0 | 70.1× faster |

## DI Resolve

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 0.678 | 0 | 0 | — |
| SafeRefl | 134 | 0 | 0 | 198.0× slower |
| Accessor | 2.29 | 0 | 0 | 3.4× slower |
| Reflect2 | 16.0 | 0 | 0 | 23.7× slower |
| Reflect | 220 | 0 | 0 | 324.0× slower |

## JSON Decode

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| StdlibJSON | 2456 | 392 | 10 | — |
| SafeRefl | 421 | 0 | 0 | 5.8× faster |
| Reflect | 1356 | 0 | 0 | 1.8× faster |
| Reflect2 | 55.4 | 0 | 0 | 44.3× faster |
| Accessor | 7.17 | 0 | 0 | 342.4× faster |

## ORM Scan

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 13.2 | 0 | 0 | — |
| SafeRefl | 434 | 0 | 0 | 32.9× slower |
| Accessor | 12.2 | 0 | 0 | 1.1× faster |
| Reflect2 | 57.3 | 0 | 0 | 4.3× slower |
| Reflect | 842 | 0 | 0 | 63.8× slower |
| Copier | 6504 | 640 | 28 | 493.0× slower |

## Struct Copy

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 8.11 | 0 | 0 | — |
| Accessor | 8.13 | 0 | 0 | 1.0× slower |
| Reflect2 | 27.8 | 0 | 0 | 3.4× slower |
| Offset | 138 | 0 | 0 | 17.0× slower |
| Reflect | 596 | 0 | 0 | 73.4× slower |
| SafeRefl | 506 | 0 | 0 | 62.4× slower |
| Copier | 2804 | 432 | 17 | 345.6× slower |

