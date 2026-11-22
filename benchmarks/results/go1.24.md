# Benchmark Results

**Generated:** 2026-11-22 14:15 UTC  
**Go:** 1.24  
**Platform:** linux/amd64  
**CPU:** AMD EPYC 9V45 96-Core Processor                  

## Field Read

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Reflect | 40.1 | 0 | 0 | — |
| ReflectFast | 2.01 | 0 | 0 | 19.9× faster |
| SafeRefl | 29.9 | 0 | 0 | 1.3× faster |
| Offset | 7.01 | 0 | 0 | 5.7× faster |
| Accessor | 0.518 | 0 | 0 | 77.4× faster |
| Native | 0.274 | 0 | 0 | 146.0× faster |

## Slice At

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.783 | 0 | 0 | — |
| Direct | 0.847 | 0 | 0 | 1.1× slower |
| Reflect | 2.32 | 0 | 0 | 3.0× slower |

## Map Len

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.319 | 0 | 0 | — |
| Builtin | 0.272 | 0 | 0 | 1.2× faster |
| Reflect | 2.94 | 0 | 0 | 9.2× slower |

## Kind Of

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.627 | 0 | 0 | — |
| Reflect | 1.46 | 0 | 0 | 2.3× slower |

## Is Nil_ptr

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 1.67 | 0 | 0 | — |
| Reflect | 1.62 | 0 | 0 | 1.0× faster |

## Each Field

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 28.5 | 0 | 0 | — |
| Reflect | 90.9 | 56 | 5 | 3.2× slower |
| ReflectFull | 93.0 | 56 | 5 | 3.3× slower |
| Reflect2 | 15.0 | 0 | 0 | 1.9× faster |

## Copy Fields

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 163 | 0 | 0 | — |
| Manual | 0.258 | 0 | 0 | 629.4× faster |
| Reflect | 316 | 0 | 0 | 1.9× slower |

## To Map

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 131 | 336 | 2 | — |
| Reflect | 284 | 392 | 7 | 2.2× slower |
| JSON | 1541 | 776 | 25 | 11.8× slower |

## Map For Each

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 524 | 0 | 0 | — |
| Range | 585 | 0 | 0 | 1.1× slower |

## Get_int

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 29.5 | 0 | 0 | — |
| Reflect | 40.3 | 0 | 0 | 1.4× slower |
| ReflectFast | 1.99 | 0 | 0 | 14.8× faster |
| Offset | 7.25 | 0 | 0 | 4.1× faster |
| Accessor | 0.326 | 0 | 0 | 90.5× faster |
| AccFrom | 1.84 | 0 | 0 | 16.0× faster |
| Direct | 0.281 | 0 | 0 | 104.8× faster |

## Set_string

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 29.6 | 0 | 0 | — |
| Reflect | 40.1 | 0 | 0 | 1.4× slower |
| ReflectFast | 3.14 | 0 | 0 | 9.4× faster |
| Offset | 8.32 | 0 | 0 | 3.6× faster |
| Accessor | 0.559 | 0 | 0 | 53.0× faster |
| AccOn | 1.88 | 0 | 0 | 15.7× faster |
| Direct | 0.278 | 0 | 0 | 106.4× faster |

## DI Resolve

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 0.396 | 0 | 0 | — |
| SafeRefl | 89.6 | 0 | 0 | 226.6× slower |
| Accessor | 1.56 | 0 | 0 | 3.9× slower |
| Reflect2 | 13.0 | 0 | 0 | 32.9× slower |
| Reflect | 146 | 0 | 0 | 368.6× slower |

## JSON Decode

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| StdlibJSON | 1501 | 392 | 10 | — |
| SafeRefl | 297 | 0 | 0 | 5.0× faster |
| Reflect | 1006 | 0 | 0 | 1.5× faster |
| Reflect2 | 49.7 | 0 | 0 | 30.2× faster |
| Accessor | 4.11 | 0 | 0 | 364.9× faster |

## ORM Scan

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 9.53 | 0 | 0 | — |
| SafeRefl | 300 | 0 | 0 | 31.5× slower |
| Accessor | 8.10 | 0 | 0 | 1.2× faster |
| Reflect2 | 50.6 | 0 | 0 | 5.3× slower |
| Reflect | 592 | 0 | 0 | 62.1× slower |
| Copier | 4149 | 640 | 28 | 435.1× slower |

## Struct Copy

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 5.15 | 0 | 0 | — |
| Accessor | 5.47 | 0 | 0 | 1.1× slower |
| Reflect2 | 24.9 | 0 | 0 | 4.8× slower |
| Offset | 108 | 0 | 0 | 20.9× slower |
| Reflect | 449 | 0 | 0 | 87.3× slower |
| SafeRefl | 304 | 0 | 0 | 59.1× slower |
| Copier | 1736 | 432 | 17 | 337.3× slower |

