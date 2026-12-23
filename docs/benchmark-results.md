# Benchmark results

These results are from local runs.

## Filter and sum

|       Rows | Columnar fused | Hand-written typed-array loop | Typed-array filter + reduce | Object filter + reduce |
| ---------: | -------------: | ----------------------------: | --------------------------: | ---------------------: |
|    100,000 |        0.70 ms |                       0.25 ms |                     1.98 ms |                1.23 ms |
|  1,000,000 |        3.23 ms |                       2.45 ms |                    19.13 ms |               10.47 ms |
| 10,000,000 |       29.67 ms |                      21.24 ms |                   190.91 ms |                      — |

At 10M rows, the fused Columnar query completes in 29.67 ms. The materialized typed-array pipeline takes 190.91 ms, while the hand-written loop takes 21.24 ms.

### Heap delta reported by the runner

|       Rows | Columnar fused | Hand-written typed-array loop | Typed-array filter + reduce | Object filter + reduce |
| ---------: | -------------: | ----------------------------: | --------------------------: | ---------------------: |
|    100,000 |     465.38 KiB |                         485 B |                   10.57 MiB |               1.36 MiB |
|  1,000,000 |       8.01 KiB |                         475 B |                   36.69 MiB |              13.61 MiB |
| 10,000,000 |     292.30 KiB |                         491 B |                  234.79 MiB |                      — |

The runner also reported `ArrayBuffer` delta as 0 B for each implementation in these runs. Heap and ArrayBuffer deltas are averaged across seven measured iterations using `process.memoryUsage()`.

## Advanced execution

The advanced benchmark uses a 1M-row dataset for query scenarios and a 10M-row validity bitmap for null counting. Results are medians after two warmups and five measured iterations.

### Selection and projection

The adaptive selection buffer estimates result size from an initial sample and grows when needed. The full-index reference allocates capacity for all one million rows.

| Selectivity | Adaptive index capacity | Full-index capacity | 1-column adaptive / full | 4-column adaptive / full | 8-column adaptive / full |
| ----------: | ----------------------: | ------------------: | -----------------------: | -----------------------: | -----------------------: |
|          1% |       12,085 (47.2 KiB) |         3,906.3 KiB |   3.27 / 1.60 ms (2.05×) |   3.11 / 2.08 ms (1.50×) |   3.22 / 2.34 ms (1.38×) |
|         10% |     120,850 (472.1 KiB) |         3,906.3 KiB |   2.83 / 2.01 ms (1.41×) |   4.57 / 3.51 ms (1.30×) |   7.76 / 6.73 ms (1.15×) |
|         50% |   575,684 (2,248.8 KiB) |         3,906.3 KiB |   3.32 / 2.63 ms (1.26×) |   5.48 / 4.93 ms (1.11×) |   8.70 / 7.81 ms (1.11×) |
|         90% | 1,000,000 (3,906.3 KiB) |         3,906.3 KiB |   4.18 / 3.28 ms (1.27×) |   8.08 / 7.14 ms (1.13×) | 13.59 / 12.31 ms (1.10×) |

At 1% selectivity, adaptive selection uses 47.2 KiB of index capacity compared with 3,906.3 KiB for the full index. The adaptive path reduces index capacity by 98.8% at 1% selectivity, 87.9% at 10%, and 42.4% at 50%.

### Predicate opcode representation

| Predicates | `Uint8Array` | 3-bit packed | Packed / byte time | Storage (`Uint8Array` / packed) |
| ---------: | -----------: | -----------: | -----------------: | ------------------------------: |
|          1 |      3.58 ms |      3.01 ms |              0.84× |                       1 B / 1 B |
|          2 |      3.73 ms |      4.26 ms |              1.14× |                       2 B / 1 B |
|          4 |      4.63 ms |      5.89 ms |              1.27× |                       4 B / 2 B |
|          8 |      4.53 ms |      5.91 ms |              1.30× |                       8 B / 3 B |

The 3-bit representation reduces opcode storage by 50% at four predicates and 62.5% at eight predicates. The `Uint8Array` representation executes faster for workloads with two or more predicates.

### Multi-aggregate execution

| Workload                              |    Median |
| ------------------------------------- | --------: |
| One fused query with seven aggregates |  15.35 ms |
| Seven independent aggregate queries   |  55.32 ms |
| Fused multi-aggregate speedup         | **3.60×** |

The fused query shares one scan across seven aggregate states.

### Streaming chunk-size sensitivity

| Rows per chunk |   Median |
| -------------: | -------: |
|          1,024 | 21.16 ms |
|         16,384 | 17.44 ms |
|         65,536 | 17.12 ms |
|        262,144 | 16.68 ms |

The 262,144-row chunk completes 21.2% faster than the 1,024-row chunk. The difference between 16,384 and 262,144 rows is 4.4%.

### Validity bitmap null counting

The benchmark counts nulls in a 10-million-row validity bitmap using SWAR population count and set-bit clearing.

| Method                |    Median |
| --------------------- | --------: |
| SWAR population count |   0.78 ms |
| Set-bit clearing      |   2.65 ms |
| SWAR speedup          | **3.40×** |

### Advanced benchmark summary

| Operation                       | Result                                              |
| ------------------------------- | --------------------------------------------------- |
| Fused multi-aggregate execution | 3.60× faster than seven independent queries         |
| Validity bitmap null counting   | 3.40× faster with SWAR population count             |
| Streaming chunk size            | 21.2% lower execution time at 262,144 vs 1,024 rows |
| Adaptive selection              | 98.8% lower index capacity at 1% selectivity        |
| Packed predicate opcodes        | 62.5% lower opcode storage at eight predicates      |
