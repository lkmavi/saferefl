# Benchmark Results

**Generated:** 2026-11-08 12:55 UTC  
**Go:** 1.22  
**Platform:** linux/amd64  
**CPU:** AMD EPYC 7763 64-Core Processor                  

## Field Read

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Reflect | 68.3 | 8 | 1 | — |
| ReflectFast | 3.22 | 0 | 0 | 21.2× faster |
| SafeRefl | 45.8 | 0 | 0 | 1.5× faster |
| Offset | 11.6 | 0 | 0 | 5.9× faster |
| Accessor | 0.938 | 0 | 0 | 72.8× faster |
| Native | 0.314 | 0 | 0 | 217.3× faster |

## Slice At

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 1.01 | 0 | 0 | — |
| Direct | 1.000 | 0 | 0 | 1.0× faster |
| Reflect | 3.74 | 0 | 0 | 3.7× slower |

## Map Len

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.624 | 0 | 0 | — |
| Builtin | 0.313 | 0 | 0 | 2.0× faster |
| Reflect | 4.68 | 0 | 0 | 7.5× slower |

## Kind Of

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 0.936 | 0 | 0 | — |
| Reflect | 2.19 | 0 | 0 | 2.3× slower |

## Is Nil_ptr

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 3.43 | 0 | 0 | — |
| Reflect | 2.50 | 0 | 0 | 1.4× faster |

## Each Field

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 51.5 | 0 | 0 | — |
| Reflect | 157 | 56 | 5 | 3.0× slower |
| ReflectFull | 159 | 56 | 5 | 3.1× slower |
| Reflect2 | 25.0 | 0 | 0 | 2.1× faster |

## Copy Fields

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 285 | 0 | 0 | — |
| Manual | 0.312 | 0 | 0 | 912.4× faster |
| Reflect | 591 | 80 | 10 | 2.1× slower |

## To Map

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 232 | 336 | 2 | — |
| Reflect | 514 | 432 | 12 | 2.2× slower |
| JSON | 2779 | 776 | 25 | 12.0× slower |

## Map For Each

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 963 | 0 | 0 | — |
| Range | 985 | 0 | 0 | 1.0× slower |

## Get_int

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 45.2 | 0 | 0 | — |
| Reflect | 69.6 | 8 | 1 | 1.5× slower |
| ReflectFast | 3.12 | 0 | 0 | 14.5× faster |
| Offset | 11.6 | 0 | 0 | 3.9× faster |
| Accessor | 0.936 | 0 | 0 | 48.3× faster |
| AccFrom | 3.12 | 0 | 0 | 14.5× faster |
| Direct | 0.312 | 0 | 0 | 144.8× faster |

## Set_string

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| SafeRefl | 45.9 | 0 | 0 | — |
| Reflect | 71.9 | 8 | 1 | 1.6× slower |
| ReflectFast | 5.01 | 0 | 0 | 9.2× faster |
| Offset | 13.7 | 0 | 0 | 3.3× faster |
| Accessor | 1.25 | 0 | 0 | 36.6× faster |
| AccOn | 3.44 | 0 | 0 | 13.4× faster |
| Direct | 0.628 | 0 | 0 | 73.1× faster |

## DI Resolve

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 0.628 | 0 | 0 | — |
| SafeRefl | 153 | 0 | 0 | 244.0× slower |
| Accessor | 3.22 | 0 | 0 | 5.1× slower |
| Reflect2 | 21.1 | 0 | 0 | 33.7× slower |
| Reflect | 241 | 24 | 3 | 384.4× slower |

## JSON Decode

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| StdlibJSON | 2687 | 392 | 10 | — |
| SafeRefl | 524 | 0 | 0 | 5.1× faster |
| Reflect | 1724 | 160 | 20 | 1.6× faster |
| Reflect2 | 81.5 | 0 | 0 | 33.0× faster |
| Accessor | 9.54 | 0 | 0 | 281.7× faster |

## ORM Scan

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 14.1 | 0 | 0 | — |
| SafeRefl | 540 | 0 | 0 | 38.3× slower |
| Accessor | 12.3 | 0 | 0 | 1.1× faster |
| Reflect2 | 82.0 | 0 | 0 | 5.8× slower |
| Reflect | 982 | 80 | 10 | 69.6× slower |
| Copier | 7217 | 880 | 58 | 511.8× slower |

## Struct Copy

| Variant | ns/op | B/op | allocs/op | vs first |
|---|---|---|---|---|
| Manual | 9.69 | 0 | 0 | — |
| Accessor | 10.5 | 0 | 0 | 1.1× slower |
| Reflect2 | 40.6 | 0 | 0 | 4.2× slower |
| Offset | 185 | 0 | 0 | 19.1× slower |
| Reflect | 780 | 80 | 10 | 80.5× slower |
| SafeRefl | 521 | 0 | 0 | 53.8× slower |
| Copier | 3211 | 552 | 32 | 331.4× slower |

