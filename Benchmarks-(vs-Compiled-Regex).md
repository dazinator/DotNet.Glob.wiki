The following set of benchmarks compare `DotNetGlob` in relation to a Compiled `Regex` with respect to:

- Performing various kinds of successful matches.
- Performing various kinds of unsuccessful matches.
- Parsing / Compiling an initial glob pattern string.

Thank you to @genbox for running these benchmarks on his machine, and uploading the results!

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

## Unsuccessful Matching

The following compares `DotNetGlob` to `Regex` in how efficiently they can find unsuccessful matches of globbing patterns. Comparisons are made for multiple types of glob pattern (some more simple, others more complex) as well as different levels of stress.

Before each test is performed, a volume of test strings is generated that don't match the particular glob pattern, and have some random variation. The Compiled Regex or DotNetGlob, is then tested at how efficiently it can return `False` when seeing if the pattern matches those strings.

``` ini

BenchmarkDotNet=v0.10.5, OS=Windows 10.0.15063
Processor=Intel Core i7-2600 CPU 3.40GHz (Sandy Bridge), ProcessorCount=8
Frequency=3420548 Hz, Resolution=292.3508 ns, Timer=TSC
dotnet cli version=1.0.3
  [Host] : .NET Core 4.6.25009.03, 64bit RyuJIT
  Clr    : Clr 4.0.30319.42000, 64bit RyuJIT-v4.7.2046.0
  Core   : .NET Core 4.6.25009.03, 64bit RyuJIT


```
 |                 Method |  Job | Runtime | NumberOfMatches |                                        Pattern |            Mean |          Error |         StdDev |          Median |             Min |             Max | Scaled | ScaledSD | Allocated |
 |----------------------- |----- |-------- |---------------- |----------------------------------------------- |----------------:|---------------:|---------------:|----------------:|----------------:|----------------:|-------:|---------:|----------:|
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |               **1** |                          **p?th/a[bcd]b[e-g].txt** |       **113.01 ns** |      **0.5673 ns** |      **0.5029 ns** |       **113.07 ns** |       **112.27 ns** |       **113.60 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |               1 |                          p?th/a[bcd]b[e-g].txt |        20.79 ns |      0.0825 ns |      0.0731 ns |        20.78 ns |        20.68 ns |        20.93 ns |   0.18 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |               1 |                          p?th/a[bcd]b[e-g].txt |        68.71 ns |      0.4001 ns |      0.3547 ns |        68.71 ns |        68.15 ns |        69.32 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |               1 |                          p?th/a[bcd]b[e-g].txt |        21.07 ns |      0.1081 ns |      0.0903 ns |        21.04 ns |        20.96 ns |        21.22 ns |   0.31 |     0.00 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |               **1** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |       **111.31 ns** |      **0.6703 ns** |      **0.6270 ns** |       **111.35 ns** |       **110.30 ns** |       **112.76 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |               1 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |        11.32 ns |      0.0929 ns |      0.0869 ns |        11.33 ns |        11.19 ns |        11.45 ns |   0.10 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |               1 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |        70.35 ns |      1.3979 ns |      2.2172 ns |        70.39 ns |        67.70 ns |        75.48 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |               1 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |        20.89 ns |      0.3271 ns |      0.3060 ns |        20.80 ns |        20.43 ns |        21.39 ns |   0.30 |     0.01 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |               **1** |                                **p?th/a[e-g].txt** |       **109.84 ns** |      **0.7923 ns** |      **0.7411 ns** |       **109.65 ns** |       **109.03 ns** |       **111.36 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |               1 |                                p?th/a[e-g].txt |        20.92 ns |      0.1525 ns |      0.1352 ns |        20.91 ns |        20.74 ns |        21.19 ns |   0.19 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |               1 |                                p?th/a[e-g].txt |        68.00 ns |      0.3796 ns |      0.3551 ns |        67.94 ns |        67.46 ns |        68.70 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |               1 |                                p?th/a[e-g].txt |        20.76 ns |      0.1803 ns |      0.1687 ns |        20.77 ns |        20.50 ns |        21.06 ns |   0.31 |     0.00 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |              **10** |                          **p?th/a[bcd]b[e-g].txt** |     **1,127.33 ns** |      **7.1531 ns** |      **6.6910 ns** |     **1,125.38 ns** |     **1,120.16 ns** |     **1,144.50 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |              10 |                          p?th/a[bcd]b[e-g].txt |       186.25 ns |      0.4235 ns |      0.3536 ns |       186.35 ns |       185.68 ns |       186.83 ns |   0.17 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |              10 |                          p?th/a[bcd]b[e-g].txt |       674.24 ns |      3.9950 ns |      3.7369 ns |       673.61 ns |       669.96 ns |       681.98 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |              10 |                          p?th/a[bcd]b[e-g].txt |       156.39 ns |      0.9610 ns |      0.8989 ns |       156.68 ns |       154.70 ns |       158.31 ns |   0.23 |     0.00 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |              **10** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |     **1,106.46 ns** |      **6.1511 ns** |      **5.7537 ns** |     **1,103.80 ns** |     **1,100.47 ns** |     **1,116.22 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |              10 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |       201.93 ns |      0.8481 ns |      0.7082 ns |       201.89 ns |       201.08 ns |       203.48 ns |   0.18 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |              10 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |       690.87 ns |      4.4188 ns |      4.1333 ns |       689.72 ns |       685.87 ns |       699.98 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |              10 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |       201.94 ns |      0.8067 ns |      0.6299 ns |       201.87 ns |       200.54 ns |       202.88 ns |   0.29 |     0.00 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |              **10** |                                **p?th/a[e-g].txt** |     **1,109.45 ns** |      **7.3827 ns** |      **6.5445 ns** |     **1,112.03 ns** |     **1,098.68 ns** |     **1,117.85 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |              10 |                                p?th/a[e-g].txt |       157.79 ns |      0.7147 ns |      0.5968 ns |       157.65 ns |       157.04 ns |       159.18 ns |   0.14 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |              10 |                                p?th/a[e-g].txt |       691.90 ns |      8.1672 ns |      7.2400 ns |       689.50 ns |       683.84 ns |       709.82 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |              10 |                                p?th/a[e-g].txt |       202.54 ns |      3.9571 ns |      3.8864 ns |       202.90 ns |       196.09 ns |       208.16 ns |   0.29 |     0.01 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **100** |                          **p?th/a[bcd]b[e-g].txt** |    **11,343.88 ns** |     **63.8457 ns** |     **59.7213 ns** |    **11,342.28 ns** |    **11,235.72 ns** |    **11,432.98 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             100 |                          p?th/a[bcd]b[e-g].txt |     1,987.35 ns |     35.7448 ns |     29.8485 ns |     1,983.69 ns |     1,948.40 ns |     2,033.66 ns |   0.18 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             100 |                          p?th/a[bcd]b[e-g].txt |     6,906.21 ns |    134.3339 ns |    125.6560 ns |     6,850.75 ns |     6,791.36 ns |     7,142.05 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             100 |                          p?th/a[bcd]b[e-g].txt |     1,990.04 ns |     16.6785 ns |     15.6011 ns |     1,992.73 ns |     1,956.09 ns |     2,017.68 ns |   0.29 |     0.01 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **100** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |    **11,174.54 ns** |    **113.6106 ns** |     **94.8700 ns** |    **11,153.66 ns** |    **11,046.07 ns** |    **11,407.68 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             100 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |     2,070.11 ns |     13.7994 ns |      9.9779 ns |     2,069.08 ns |     2,048.00 ns |     2,080.75 ns |   0.19 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             100 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |     7,109.66 ns |     79.1722 ns |     74.0577 ns |     7,118.90 ns |     6,978.60 ns |     7,252.49 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             100 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |     2,129.59 ns |     56.6441 ns |    160.6900 ns |     2,064.49 ns |     1,977.03 ns |     2,607.47 ns |   0.30 |     0.02 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **100** |                                **p?th/a[e-g].txt** |    **10,877.80 ns** |    **309.2196 ns** |    **433.4826 ns** |    **10,726.53 ns** |    **10,654.96 ns** |    **12,685.80 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             100 |                                p?th/a[e-g].txt |     1,965.26 ns |     16.1021 ns |     15.0620 ns |     1,965.84 ns |     1,944.19 ns |     1,993.41 ns |   0.18 |     0.01 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             100 |                                p?th/a[e-g].txt |     6,669.20 ns |     51.2951 ns |     47.9814 ns |     6,653.59 ns |     6,615.87 ns |     6,780.44 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             100 |                                p?th/a[e-g].txt |     1,890.75 ns |     16.2338 ns |     13.5560 ns |     1,887.65 ns |     1,874.40 ns |     1,925.39 ns |   0.28 |     0.00 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **500** |                          **p?th/a[bcd]b[e-g].txt** |    **54,879.30 ns** |    **256.1716 ns** |    **239.6231 ns** |    **54,752.21 ns** |    **54,648.41 ns** |    **55,264.68 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             500 |                          p?th/a[bcd]b[e-g].txt |    10,326.80 ns |     36.2707 ns |     28.3178 ns |    10,326.65 ns |    10,294.42 ns |    10,382.51 ns |   0.19 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             500 |                          p?th/a[bcd]b[e-g].txt |    32,557.95 ns |     54.1743 ns |     48.0241 ns |    32,560.68 ns |    32,470.52 ns |    32,660.02 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             500 |                          p?th/a[bcd]b[e-g].txt |     9,830.39 ns |     11.0254 ns |      9.2067 ns |     9,830.44 ns |     9,814.65 ns |     9,841.76 ns |   0.30 |     0.00 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **500** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |    **53,917.35 ns** |     **90.7304 ns** |     **65.6040 ns** |    **53,910.20 ns** |    **53,815.70 ns** |    **54,023.15 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             500 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    10,222.08 ns |    112.8589 ns |    105.5683 ns |    10,222.95 ns |    10,088.90 ns |    10,445.64 ns |   0.19 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             500 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    34,156.79 ns |    585.7078 ns |    547.8713 ns |    33,898.87 ns |    33,463.97 ns |    35,280.04 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             500 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    10,499.21 ns |     87.8626 ns |     82.1867 ns |    10,493.92 ns |    10,395.46 ns |    10,671.51 ns |   0.31 |     0.01 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |             **500** |                                **p?th/a[e-g].txt** |    **54,539.60 ns** |    **442.5511 ns** |    **413.9625 ns** |    **54,414.34 ns** |    **54,008.09 ns** |    **55,352.17 ns** |   **1.00** |     **0.00** |       **0 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |             500 |                                p?th/a[e-g].txt |    10,228.01 ns |    170.4019 ns |    159.3940 ns |    10,196.20 ns |    10,031.05 ns |    10,507.46 ns |   0.19 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |             500 |                                p?th/a[e-g].txt |    33,145.20 ns |    145.7829 ns |    136.3654 ns |    33,112.33 ns |    32,974.36 ns |    33,377.00 ns |   1.00 |     0.00 |       0 B |
 |     DotNetGlob_IsMatch | Core |    Core |             500 |                                p?th/a[e-g].txt |    10,412.41 ns |    245.7158 ns |    705.0046 ns |    10,071.74 ns |     9,730.45 ns |    12,647.24 ns |   0.31 |     0.02 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |            **1000** |                          **p?th/a[bcd]b[e-g].txt** |   **111,961.76 ns** |  **1,198.0922 ns** |  **1,120.6961 ns** |   **111,447.00 ns** |   **110,647.67 ns** |   **114,171.62 ns** |   **1.00** |     **0.00** |       **1 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |            1000 |                          p?th/a[bcd]b[e-g].txt |    20,842.48 ns |    114.1533 ns |    101.1939 ns |    20,840.93 ns |    20,663.47 ns |    20,987.77 ns |   0.19 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |            1000 |                          p?th/a[bcd]b[e-g].txt |    65,729.03 ns |    174.0156 ns |    162.7743 ns |    65,691.82 ns |    65,410.03 ns |    65,995.27 ns |   1.00 |     0.00 |       1 B |
 |     DotNetGlob_IsMatch | Core |    Core |            1000 |                          p?th/a[bcd]b[e-g].txt |    20,768.48 ns |    410.2718 ns |    488.3994 ns |    20,490.71 ns |    20,269.53 ns |    21,807.31 ns |   0.32 |     0.01 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |            **1000** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** |   **110,109.05 ns** |  **1,781.1173 ns** |  **1,666.0581 ns** |   **109,906.87 ns** |   **107,582.74 ns** |   **113,014.67 ns** |   **1.00** |     **0.00** |       **1 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |            1000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    20,239.94 ns |     44.8217 ns |     41.9262 ns |    20,229.97 ns |    20,146.76 ns |    20,305.28 ns |   0.18 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |            1000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    68,295.97 ns |  1,625.5026 ns |  1,596.4607 ns |    67,523.06 ns |    67,044.01 ns |    72,524.73 ns |   1.00 |     0.00 |       1 B |
 |     DotNetGlob_IsMatch | Core |    Core |            1000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |    20,870.57 ns |    175.3314 ns |    146.4097 ns |    20,897.31 ns |    20,606.21 ns |    21,088.37 ns |   0.31 |     0.01 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |            **1000** |                                **p?th/a[e-g].txt** |   **107,065.76 ns** |    **466.5910 ns** |    **413.6207 ns** |   **107,015.26 ns** |   **106,549.29 ns** |   **107,908.55 ns** |   **1.00** |     **0.00** |       **1 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |            1000 |                                p?th/a[e-g].txt |    20,459.82 ns |     54.0330 ns |     50.5425 ns |    20,477.54 ns |    20,363.22 ns |    20,562.59 ns |   0.19 |     0.00 |       0 B |
 | Compiled_Regex_IsMatch | Core |    Core |            1000 |                                p?th/a[e-g].txt |    67,500.87 ns |  1,799.9763 ns |  2,276.3937 ns |    66,809.71 ns |    65,362.62 ns |    73,377.86 ns |   1.00 |     0.00 |       1 B |
 |     DotNetGlob_IsMatch | Core |    Core |            1000 |                                p?th/a[e-g].txt |    20,831.33 ns |    208.5932 ns |    195.1182 ns |    20,722.67 ns |    20,632.05 ns |    21,296.79 ns |   0.31 |     0.01 |       0 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |           **10000** |                          **p?th/a[bcd]b[e-g].txt** | **1,115,336.86 ns** | **18,023.3511 ns** | **16,859.0522 ns** | **1,107,118.38 ns** | **1,102,477.31 ns** | **1,161,450.52 ns** |   **1.00** |     **0.00** |      **14 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |           10000 |                          p?th/a[bcd]b[e-g].txt |   212,053.23 ns |    653.0845 ns |    545.3551 ns |   212,032.66 ns |   211,471.23 ns |   213,429.82 ns |   0.19 |     0.00 |       2 B |
 | Compiled_Regex_IsMatch | Core |    Core |           10000 |                          p?th/a[bcd]b[e-g].txt |   665,828.95 ns |  2,105.5341 ns |  1,969.5177 ns |   665,134.97 ns |   663,452.53 ns |   669,732.08 ns |   1.00 |     0.00 |       7 B |
 |     DotNetGlob_IsMatch | Core |    Core |           10000 |                          p?th/a[bcd]b[e-g].txt |   209,902.10 ns |    674.5054 ns |    630.9327 ns |   209,985.44 ns |   209,034.23 ns |   211,087.68 ns |   0.32 |     0.00 |       2 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |           **10000** | **p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt** | **1,093,388.12 ns** |  **2,496.0516 ns** |  **2,212.6845 ns** | **1,093,029.41 ns** | **1,090,918.72 ns** | **1,098,129.28 ns** |   **1.00** |     **0.00** |      **14 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |           10000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |   212,830.97 ns |  2,560.4008 ns |  2,269.7284 ns |   211,870.70 ns |   210,857.07 ns |   217,600.70 ns |   0.19 |     0.00 |       2 B |
 | Compiled_Regex_IsMatch | Core |    Core |           10000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |   674,812.90 ns |  1,310.1881 ns |  1,225.5507 ns |   674,625.59 ns |   672,351.59 ns |   677,021.50 ns |   1.00 |     0.00 |       7 B |
 |     DotNetGlob_IsMatch | Core |    Core |           10000 | p?th/a[bcd]b[e-g]a[1-4][!wxyz][!a-c][!1-3].txt |   214,303.84 ns |    422.7581 ns |    374.7640 ns |   214,305.60 ns |   213,612.98 ns |   214,870.96 ns |   0.32 |     0.00 |       2 B |
 | **Compiled_Regex_IsMatch** |  **Clr** |     **Clr** |           **10000** |                                **p?th/a[e-g].txt** | **1,090,911.84 ns** | **16,704.0538 ns** | **14,807.7072 ns** | **1,084,108.28 ns** | **1,072,249.80 ns** | **1,121,305.35 ns** |   **1.00** |     **0.00** |      **14 B** |
 |     DotNetGlob_IsMatch |  Clr |     Clr |           10000 |                                p?th/a[e-g].txt |   209,510.11 ns |  3,068.6065 ns |  2,870.3761 ns |   208,175.46 ns |   207,223.83 ns |   215,882.29 ns |   0.19 |     0.00 |       2 B |
 | Compiled_Regex_IsMatch | Core |    Core |           10000 |                                p?th/a[e-g].txt |   666,498.17 ns |  4,993.7422 ns |  4,170.0005 ns |   665,757.65 ns |   659,986.86 ns |   674,318.62 ns |   1.00 |     0.00 |       7 B |
 |     DotNetGlob_IsMatch | Core |    Core |           10000 |                                p?th/a[e-g].txt |   208,610.57 ns |  2,673.1347 ns |  2,500.4516 ns |   207,578.96 ns |   206,272.45 ns |   213,421.05 ns |   0.31 |     0.00 |       2 B |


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


