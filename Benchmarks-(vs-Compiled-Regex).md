The following set of benchmarks compare `DotNetGlob` in relation to a Compiled `Regex` with respect to:

- Parsing / Compiling an initial glob pattern string.
- Performing various kinds of successful matches.
- Performing various kinds of unsuccessful matches.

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


