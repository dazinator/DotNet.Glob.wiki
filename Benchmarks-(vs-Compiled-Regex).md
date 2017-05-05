The following set of benchmarks compare `DotNetGlob` in relation to a Compiled `Regex` with respect to:

- Parsing / Compiling an initial glob pattern string.
- Performing various kinds of successful matches.
- Performing various kinds of unsuccessful matches.

## Successful Matching

The following compares `DotNetGlob` to `Regex` in how efficiently they can perform successful matches of globbing patterns. Comparisons are made for multiple types of glob pattern (some more simple, others more complex) as well as different levels of stress.

Before each test is performed, a volume of test strings is generated that match the particular glob pattern, but with random variations. The Compiled Regex or DotNetGlob, is then tested at how efficiently it can match all of those generated strings given the glob pattern.

``` ini

BenchmarkDotNet=v0.10.5, OS=Windows 10.0.15063
Processor=Intel Core i7-2600 CPU 3.40GHz (Sandy Bridge), ProcessorCount=8
Frequency=3420548 Hz, Resolution=292.3508 ns, Timer=TSC
dotnet cli version=1.0.3
  [Host] : .NET Core 4.6.25009.03, 64bit RyuJIT
  Clr    : Clr 4.0.30319.42000, 64bit RyuJIT-v4.7.2046.0
  Core   : .NET Core 4.6.25009.03, 64bit RyuJIT


```
 |                 Method |  Job | Runtime | NumberOfMatches |                                        Pattern |            Mean |          Error |         StdDev |             Min |             Max | Scaled | Allocated |
 |----------------------- |----- |-------- |---------------- |----------------------------------------------- |----------------:|---------------:|---------------:|----------------:|----------------:|-------:|----------:|
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |               **1** |                          **p?th/a[bcd]b[e-g].txt** |       **110.08 ns** |      **0.1523 ns** |      **0.1272 ns** |       **109.89 ns** |       **110.33 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |               1 |                          p?th/a[bcd]b[e-g].txt |        11.13 ns |      0.1584 ns |      0.1404 ns |        10.96 ns |        11.45 ns |   0.10 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |               1 |                          p?th/a[bcd]b[e-g].txt |        67.84 ns |      0.7638 ns |      0.5963 ns |        66.63 ns |        68.57 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |               1 |                          p?th/a[bcd]b[e-g].txt |        21.64 ns |      0.2125 ns |      0.1988 ns |        21.24 ns |        21.80 ns |   0.32 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |               **1** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |       **111.44 ns** |      **0.1941 ns** |      **0.1621 ns** |       **111.22 ns** |       **111.76 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |               1 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |        20.91 ns |      0.2257 ns |      0.2111 ns |        20.53 ns |        21.12 ns |   0.19 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |               1 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |        69.29 ns |      0.2162 ns |      0.2022 ns |        68.97 ns |        69.62 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |               1 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |        20.95 ns |      0.2029 ns |      0.1898 ns |        20.81 ns |        21.50 ns |   0.30 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |               **1** |                                **p?th/a[e-g].txt** |       **111.59 ns** |      **0.7661 ns** |      **0.6791 ns** |       **109.93 ns** |       **112.30 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |               1 |                                p?th/a[e-g].txt |        20.79 ns |      0.1254 ns |      0.1173 ns |        20.53 ns |        20.98 ns |   0.19 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |               1 |                                p?th/a[e-g].txt |        68.38 ns |      0.3440 ns |      0.2873 ns |        68.10 ns |        69.17 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |               1 |                                p?th/a[e-g].txt |        11.55 ns |      0.2845 ns |      0.3699 ns |        11.27 ns |        12.38 ns |   0.17 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |              **10** |                          **p?th/a[bcd]b[e-g].txt** |     **1,183.99 ns** |     **23.4307 ns** |     **28.7750 ns** |     **1,153.43 ns** |     **1,253.41 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |              10 |                          p?th/a[bcd]b[e-g].txt |       165.70 ns |      2.8564 ns |      2.6718 ns |       161.44 ns |       170.29 ns |   0.14 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |              10 |                          p?th/a[bcd]b[e-g].txt |       688.96 ns |      8.1885 ns |      7.2589 ns |       678.22 ns |       699.22 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |              10 |                          p?th/a[bcd]b[e-g].txt |       187.06 ns |      1.1880 ns |      0.9921 ns |       185.56 ns |       189.61 ns |   0.27 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |              **10** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |     **1,124.36 ns** |     **14.5605 ns** |     **13.6199 ns** |     **1,110.61 ns** |     **1,155.90 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |              10 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |       157.93 ns |      0.3728 ns |      0.3113 ns |       157.31 ns |       158.43 ns |   0.14 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |              10 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |       702.11 ns |      2.2800 ns |      1.7801 ns |       699.58 ns |       706.25 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |              10 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |       192.39 ns |      0.8542 ns |      0.7572 ns |       191.51 ns |       193.86 ns |   0.27 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |              **10** |                                **p?th/a[e-g].txt** |     **1,097.75 ns** |      **2.6496 ns** |      **2.3488 ns** |     **1,094.07 ns** |     **1,102.47 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |              10 |                                p?th/a[e-g].txt |       158.15 ns |      1.3097 ns |      1.1610 ns |       155.87 ns |       159.69 ns |   0.14 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |              10 |                                p?th/a[e-g].txt |       688.27 ns |      9.3476 ns |      8.2864 ns |       679.90 ns |       710.64 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |              10 |                                p?th/a[e-g].txt |       178.04 ns |      1.6272 ns |      1.3588 ns |       176.02 ns |       181.18 ns |   0.26 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **100** |                          **p?th/a[bcd]b[e-g].txt** |    **11,338.11 ns** |     **69.2091 ns** |     **54.0339 ns** |    **11,211.93 ns** |    **11,407.86 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             100 |                          p?th/a[bcd]b[e-g].txt |     1,871.09 ns |      4.3616 ns |      3.4052 ns |     1,865.82 ns |     1,876.94 ns |   0.17 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             100 |                          p?th/a[bcd]b[e-g].txt |     6,797.97 ns |    109.2182 ns |     96.8190 ns |     6,698.33 ns |     7,024.60 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             100 |                          p?th/a[bcd]b[e-g].txt |     1,919.35 ns |     36.9199 ns |     45.3410 ns |     1,853.96 ns |     2,010.91 ns |   0.28 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **100** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |    **11,376.26 ns** |    **209.1344 ns** |    **195.6245 ns** |    **11,062.19 ns** |    **11,691.75 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             100 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |     2,088.58 ns |     48.1482 ns |     59.1303 ns |     2,024.32 ns |     2,240.83 ns |   0.18 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             100 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |     6,934.50 ns |     29.7707 ns |     24.8599 ns |     6,885.87 ns |     6,973.32 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             100 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |     2,066.94 ns |     28.9172 ns |     27.0492 ns |     2,042.56 ns |     2,131.15 ns |   0.30 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **100** |                                **p?th/a[e-g].txt** |    **11,158.29 ns** |    **112.5941 ns** |    **105.3206 ns** |    **10,965.22 ns** |    **11,291.52 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             100 |                                p?th/a[e-g].txt |     1,966.38 ns |     10.2853 ns |      9.6209 ns |     1,952.99 ns |     1,985.88 ns |   0.18 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             100 |                                p?th/a[e-g].txt |     6,814.59 ns |     88.9100 ns |     74.2438 ns |     6,723.11 ns |     6,974.98 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             100 |                                p?th/a[e-g].txt |     2,085.44 ns |     41.5836 ns |     42.7033 ns |     2,025.85 ns |     2,166.71 ns |   0.31 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **500** |                          **p?th/a[bcd]b[e-g].txt** |    **56,832.07 ns** |    **900.0839 ns** |    **841.9390 ns** |    **55,929.01 ns** |    **58,400.66 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             500 |                          p?th/a[bcd]b[e-g].txt |    10,164.79 ns |     17.7243 ns |     14.8006 ns |    10,141.04 ns |    10,192.18 ns |   0.18 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             500 |                          p?th/a[bcd]b[e-g].txt |    34,472.21 ns |     54.0657 ns |     35.7611 ns |    34,425.12 ns |    34,525.28 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             500 |                          p?th/a[bcd]b[e-g].txt |    10,055.86 ns |     24.3945 ns |     19.0456 ns |    10,035.93 ns |    10,097.64 ns |   0.29 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **500** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |    **55,398.02 ns** |    **111.0656 ns** |     **98.4568 ns** |    **55,252.00 ns** |    **55,568.29 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             500 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    10,486.76 ns |     23.8742 ns |     22.3319 ns |    10,435.25 ns |    10,518.02 ns |   0.19 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             500 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    34,570.70 ns |    120.0324 ns |    112.2784 ns |    34,327.86 ns |    34,790.31 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             500 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    10,587.98 ns |     17.3537 ns |     15.3836 ns |    10,564.33 ns |    10,612.70 ns |   0.31 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **500** |                                **p?th/a[e-g].txt** |    **54,863.75 ns** |    **475.4896 ns** |    **444.7732 ns** |    **54,359.18 ns** |    **55,888.02 ns** |   **1.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             500 |                                p?th/a[e-g].txt |    10,398.64 ns |     29.1838 ns |     22.7848 ns |    10,347.82 ns |    10,422.22 ns |   0.19 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             500 |                                p?th/a[e-g].txt |    33,818.32 ns |    345.6896 ns |    306.4448 ns |    33,503.48 ns |    34,569.54 ns |   1.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             500 |                                p?th/a[e-g].txt |    10,214.93 ns |     38.2563 ns |     33.9132 ns |    10,170.93 ns |    10,288.03 ns |   0.30 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |            **1000** |                          **p?th/a[bcd]b[e-g].txt** |   **115,203.11 ns** |    **216.9359 ns** |    **169.3692 ns** |   **115,035.90 ns** |   **115,584.09 ns** |   **1.00** |       **1 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |            1000 |                          p?th/a[bcd]b[e-g].txt |    20,795.80 ns |     41.0756 ns |     36.4125 ns |    20,734.89 ns |    20,847.98 ns |   0.18 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |            1000 |                          p?th/a[bcd]b[e-g].txt |    66,905.61 ns |    165.9591 ns |    155.2382 ns |    66,742.04 ns |    67,345.48 ns |   1.00 |       1 B |
 |     DotNetGlob_IsMatch | Core |    Core |            1000 |                          p?th/a[bcd]b[e-g].txt |    20,614.06 ns |     90.8986 ns |     85.0266 ns |    20,431.07 ns |    20,686.16 ns |   0.31 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |            **1000** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |   **111,142.95 ns** |    **240.2203 ns** |    **212.9490 ns** |   **110,682.04 ns** |   **111,439.82 ns** |   **1.00** |       **1 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |            1000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    21,173.19 ns |     62.7370 ns |     52.3882 ns |    21,113.64 ns |    21,274.20 ns |   0.19 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |            1000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    68,945.27 ns |    170.4258 ns |    151.0780 ns |    68,668.52 ns |    69,143.23 ns |   1.00 |       1 B |
 |     DotNetGlob_IsMatch | Core |    Core |            1000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    21,247.25 ns |     96.3309 ns |     80.4407 ns |    21,179.03 ns |    21,449.00 ns |   0.31 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |            **1000** |                                **p?th/a[e-g].txt** |   **109,302.94 ns** |    **253.9501 ns** |    **198.2675 ns** |   **108,980.38 ns** |   **109,691.24 ns** |   **1.00** |       **1 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |            1000 |                                p?th/a[e-g].txt |    20,614.34 ns |     32.7560 ns |     29.0373 ns |    20,573.47 ns |    20,668.20 ns |   0.19 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |            1000 |                                p?th/a[e-g].txt |    67,310.10 ns |    225.9446 ns |    211.3487 ns |    66,960.45 ns |    67,785.08 ns |   1.00 |       1 B |
 |     DotNetGlob_IsMatch | Core |    Core |            1000 |                                p?th/a[e-g].txt |    20,441.00 ns |     70.5069 ns |     62.5026 ns |    20,378.97 ns |    20,572.20 ns |   0.30 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |           **10000** |                          **p?th/a[bcd]b[e-g].txt** | **1,120,575.83 ns** |  **2,439.1867 ns** |  **2,036.8312 ns** | **1,117,997.03 ns** | **1,124,785.62 ns** |   **1.00** |      **14 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |           10000 |                          p?th/a[bcd]b[e-g].txt |   224,913.23 ns |  4,469.7707 ns |  7,590.0098 ns |   214,618.16 ns |   243,855.81 ns |   0.20 |       2 B |
 | Compiled_Regex_IsMatch | Core |    Core |           10000 |                          p?th/a[bcd]b[e-g].txt |   664,190.58 ns |  5,532.4385 ns |  5,175.0459 ns |   657,563.64 ns |   673,451.37 ns |   1.00 |       7 B |
 |     DotNetGlob_IsMatch | Core |    Core |           10000 |                          p?th/a[bcd]b[e-g].txt |   211,333.95 ns |  4,142.8604 ns |  4,432.8138 ns |   206,585.04 ns |   223,344.89 ns |   0.32 |       2 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |           **10000** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** | **1,103,722.96 ns** |  **5,862.2689 ns** |  **5,483.5694 ns** | **1,096,676.89 ns** | **1,116,142.20 ns** |   **1.00** |      **14 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |           10000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |   208,282.32 ns |  2,368.6407 ns |  1,977.9221 ns |   205,083.58 ns |   212,924.17 ns |   0.19 |       2 B |
 | Compiled_Regex_IsMatch | Core |    Core |           10000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |   684,216.70 ns | 15,182.2208 ns | 13,458.6420 ns |   668,942.68 ns |   718,865.58 ns |   1.00 |       7 B |
 |     DotNetGlob_IsMatch | Core |    Core |           10000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |   218,068.68 ns |  2,928.0874 ns |  2,738.9345 ns |   215,872.41 ns |   225,495.87 ns |   0.32 |       2 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |           **10000** |                                **p?th/a[e-g].txt** | **1,090,374.37 ns** | **30,427.0475 ns** | **28,461.4764 ns** | **1,069,665.96 ns** | **1,155,834.08 ns** |   **1.00** |      **14 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |           10000 |                                p?th/a[e-g].txt |   208,101.14 ns |  2,144.1650 ns |  2,005.6531 ns |   205,596.26 ns |   212,290.06 ns |   0.19 |       2 B |
 | Compiled_Regex_IsMatch | Core |    Core |           10000 |                                p?th/a[e-g].txt |   670,833.63 ns | 13,170.5369 ns | 16,174.6021 ns |   657,487.88 ns |   709,609.69 ns |   1.00 |       7 B |
 |     DotNetGlob_IsMatch | Core |    Core |           10000 |                                p?th/a[e-g].txt |   205,935.86 ns |  1,261.1445 ns |  1,179.6752 ns |   204,425.94 ns |   208,342.20 ns |   0.31 |       2 B |


## Parsing a Pattern String

The following compares creation of a new compiled regex for glob pattern matching, to the creation of a new `DotNetGlob`, for glob pattern matching. 

This tests how efficiently Regex can parse a regex pattern string into a compiled Regex, versus how efficiently `DotNetGlob` can parse an equivalent glob pattern string, and tokenise it appropriately.

``` ini

BenchmarkDotNet=v0.10.5, OS=Windows 10.0.15063
Processor=Intel Core i7-2600 CPU 3.40GHz (Sandy Bridge), ProcessorCount=8
Frequency=3420548 Hz, Resolution=292.3508 ns, Timer=TSC
dotnet cli version=1.0.3
  [Host] : .NET Core 4.6.25009.03, 64bit RyuJIT
  Clr    : Clr 4.0.30319.42000, 64bit RyuJIT-v4.7.2046.0
  Core   : .NET Core 4.6.25009.03, 64bit RyuJIT


```
 |                  Method |  Job | Runtime |                                        Pattern |      Mean |     Error |    StdDev |       Min |       Max | Scaled |  Gen 0 | Allocated |
 |------------------------ |----- |-------- |----------------------------------------------- |----------:|----------:|----------:|----------:|----------:|-------:|-------:|----------:|
 | **New_Compiled_Regex_Glob** |  **Clr** |     **Clr** |                          **p?th/a[bcd]b[e-g].txt** | **56.552 us** | **0.4222 us** | **0.3296 us** | **56.209 us** | **57.240 us** |   **1.00** | **5.4484** |   **25.3 kB** |
 |         New_DotNet_Glob |  Clr |     Clr |                          p?th/a[bcd]b[e-g].txt |  2.437 us | 0.0079 us | 0.0070 us |  2.427 us |  2.450 us |   0.04 | 0.5030 |   2.28 kB |
 | New_Compiled_Regex_Glob | Core |    Core |                          p?th/a[bcd]b[e-g].txt |  8.138 us | 0.0145 us | 0.0105 us |  8.122 us |  8.162 us |   1.00 | 1.9948 |   8.97 kB |
 |         New_DotNet_Glob | Core |    Core |                          p?th/a[bcd]b[e-g].txt |  2.132 us | 0.0039 us | 0.0033 us |  2.125 us |  2.136 us |   0.26 | 0.5043 |   2.27 kB |
 | **New_Compiled_Regex_Glob** |  **Clr** |     **Clr** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** | **65.156 us** | **0.1884 us** | **0.1763 us** | **64.888 us** | **65.488 us** |   **1.00** | **6.0547** |  **30.29 kB** |
 |         New_DotNet_Glob |  Clr |     Clr | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |  3.616 us | 0.0230 us | 0.0215 us |  3.581 us |  3.638 us |   0.06 | 0.6589 |   2.91 kB |
 | New_Compiled_Regex_Glob | Core |    Core | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt | 10.582 us | 0.0772 us | 0.0722 us | 10.416 us | 10.677 us |   1.00 | 2.6912 |  11.58 kB |
 |         New_DotNet_Glob | Core |    Core | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |  3.093 us | 0.0081 us | 0.0072 us |  3.086 us |  3.112 us |   0.29 | 0.6559 |   2.89 kB |
 | **New_Compiled_Regex_Glob** |  **Clr** |     **Clr** |                                **p?th/a[e-g].txt** | **50.776 us** | **0.3155 us** | **0.2951 us** | **50.372 us** | **51.459 us** |   **1.00** | **5.0578** |  **23.43 kB** |
 |         New_DotNet_Glob |  Clr |     Clr |                                p?th/a[e-g].txt |  1.824 us | 0.0076 us | 0.0072 us |  1.810 us |  1.830 us |   0.04 | 0.3819 |   1.67 kB |
 | New_Compiled_Regex_Glob | Core |    Core |                                p?th/a[e-g].txt |  7.164 us | 0.0358 us | 0.0335 us |  7.113 us |  7.227 us |   1.00 | 1.8809 |   8.06 kB |
 |         New_DotNet_Glob | Core |    Core |                                p?th/a[e-g].txt |  1.568 us | 0.0087 us | 0.0081 us |  1.551 us |  1.577 us |   0.22 | 0.3805 |   1.66 kB |


