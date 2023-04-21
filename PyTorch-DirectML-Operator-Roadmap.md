The table below lists PyTorch operators that either have a GPU kernel implemented or a default backend implementation that has been verified to work in our tests. 

Please note that this is not a comprehensive list of all PyTorch operators, and many operators have a default implementation that might not be listed here and still work. If you would require support for an operator that is not on this list, please file an [issue](https://github.com/microsoft/DirectML/issues).

|     | op_name                                    | supported_data_types                                                                                         |
|----:|:-------------------------------------------|:-------------------------------------------------------------------------------------------------------------|
|   0 | aten::abs                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|   1 | aten::abs\_                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|   2 | aten::acos                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|   3 | aten::acos\_                               | [torch.float16, torch.float32]                                                                               |
|   4 | aten::acosh                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|   5 | aten::acosh\_                              | [torch.float16, torch.float32]                                                                               |
|   6 | aten::\_adaptive\_avg\_pool2d              | [torch.float16, torch.float32]                                                                               |
|   7 | aten::adaptive\_avg\_pool2d                | [torch.float16, torch.float32]                                                                               |
|   8 | aten::\_adaptive\_avg\_pool2d\_backward    | [torch.float16, torch.float32]                                                                               |
|   9 | aten::add                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  10 | aten::add\_                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  11 | aten::addcdiv                              | [torch.float16, torch.float32, torch.float64]                                                                |
|  12 | aten::addcdiv\_                            | [torch.float16, torch.float32, torch.float64]                                                                |
|  13 | aten::addcmul                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  14 | aten::addcmul\_                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  15 | aten::addmm                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  16 | aten::alias                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  17 | aten::all                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  18 | aten::\_\_and\_\_                          | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  19 | aten::any                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  20 | aten::arange                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  21 | aten::argmax                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  22 | aten::argmin                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  23 | aten::asin                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  24 | aten::asin\_                               | [torch.float16, torch.float32]                                                                               |
|  25 | aten::asinh                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  26 | aten::asinh\_                              | [torch.float16, torch.float32]                                                                               |
|  27 | aten::as\_strided                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  28 | aten::as\_strided\_                        | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  29 | aten::atan                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  30 | aten::atan\_                               | [torch.float16, torch.float32]                                                                               |
|  31 | aten::atan2                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  32 | aten::atan2\_                              | [torch.float16, torch.float32]                                                                               |
|  33 | aten::atanh                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  34 | aten::atanh\_                              | [torch.float16, torch.float32]                                                                               |
|  35 | aten::avg\_pool2d                          | [torch.float16, torch.float32]                                                                               |
|  36 | aten::avg\_pool2d\_backward                | [torch.float16, torch.float32]                                                                               |
|  37 | aten::baddbmm                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  38 | aten::batch\_norm                          | [torch.float32]                                                                                              |
|  39 | aten::\_batch\_norm\_impl\_index           | [torch.float32]                                                                                              |
|  40 | aten::bernoulli                            | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  41 | aten::bernoulli\_                          | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  42 | aten::binary\_cross\_entropy\_with\_logits | [torch.float32]                                                                                              |
|  43 | aten::bitwise\_and                         | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  44 | aten::bitwise\_and\_                       | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  45 | aten::bitwise\_not                         | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  46 | aten::bitwise\_not\_                       | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  47 | aten::bitwise\_or                          | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  48 | aten::bitwise\_or\_                        | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  49 | aten::bitwise\_xor                         | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  50 | aten::bitwise\_xor\_                       | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
|  51 | aten::bmm                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  52 | aten::broadcast\_tensors                   | [torch.float16, torch.float32]                                                                               |
|  53 | aten::broadcast\_to                        | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  54 | aten::can\_cast                            | [torch.float32, torch.float16]                                                                               |
|  55 | aten::cat                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  56 | aten::cdist                                | [torch.float32]                                                                                              |
|  57 | aten::\_cdist\_forward                     | [torch.float32]                                                                                              |
|  58 | aten::ceil                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
|  59 | aten::ceil\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
|  60 | aten::clamp                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
|  61 | aten::clamp\_                              | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
|  62 | aten::clamp\_max                           | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16]                                        |
|  63 | aten::clamp\_max\_                         | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16]                                        |
|  64 | aten::clamp\_min                           | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16]                                        |
|  65 | aten::clamp\_min\_                         | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16]                                        |
|  66 | aten::clone                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  67 | aten::constant\_pad\_nd                    | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  68 | aten::conv2d                               | [torch.float32]                                                                                              |
|  69 | aten::convolution                          | [torch.float32]                                                                                              |
|  70 | aten::\_convolution                        | [torch.float32]                                                                                              |
|  71 | aten::convolution\_backward                | [torch.float32]                                                                                              |
|  72 | aten::convolution\_backward\_overrideable  | [torch.float32]                                                                                              |
|  73 | aten::convolution\_overrideable            | [torch.float32]                                                                                              |
|  74 | aten::conv\_transpose2d                    | [torch.float32]                                                                                              |
|  75 | aten::copy\_                               | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16] |
|  76 | aten::cos                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  77 | aten::cos\_                                | [torch.float16, torch.float32]                                                                               |
|  78 | aten::cosh                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  79 | aten::cosh\_                               | [torch.float16, torch.float32]                                                                               |
|  80 | aten::cudnn\_is\_acceptable                | [torch.float32]                                                                                              |
|  81 | aten::cumsum                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  82 | aten::detach                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  83 | aten::diag                                 | [torch.float16, torch.float32]                                                                               |
|  84 | aten::diag\_backward                       | [torch.float16, torch.float32]                                                                               |
|  85 | aten::div                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  86 | aten::div\_                                | [torch.float32, torch.float16, torch.float64]                                                                |
|  87 | aten::dot                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  88 | aten::dropout                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  89 | aten::dropout\_                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  90 | aten::\_efficientzerotensor                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  91 | aten::embedding                            | [torch.int32, torch.int64, torch.float16, torch.float32, torch.float64]                                      |
|  92 | aten::embedding\_backward                  | [torch.float16, torch.float32, torch.float64]                                                                |
|  93 | aten::embedding\_dense\_backward           | [torch.float16, torch.float32, torch.float64]                                                                |
|  94 | aten::empty                                | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16, torch.float32, torch.float64] |
|  95 | aten::empty\_like                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  96 | aten::empty\_strided                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  97 | aten::eq                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  98 | aten::eq\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  99 | aten::equal                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 100 | aten::erf                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 101 | aten::erf\_                                | [torch.float16, torch.float32, torch.float64]                                                                |
| 102 | aten::erfc                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 103 | aten::erfc\_                               | [torch.float16, torch.float32]                                                                               |
| 104 | aten::exp                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 105 | aten::exp\_                                | [torch.float32, torch.float16, torch.float64]                                                                |
| 106 | aten::exp2                                 | [torch.float16, torch.float32]                                                                               |
| 107 | aten::exp2\_                               | [torch.float16, torch.float32]                                                                               |
| 108 | aten::expand                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 109 | aten::expand\_as                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 110 | aten::expm1                                | [torch.float16, torch.float32, torch.float64]                                                                |
| 111 | aten::expm1\_                              | [torch.float16, torch.float32, torch.float64]                                                                |
| 112 | aten::fill\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 113 | aten::flatten                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 114 | aten::flip                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 115 | aten::floor                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
| 116 | aten::floor\_                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
| 117 | aten::floor\_divide                        | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 118 | aten::floor\_divide\_                      | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 119 | aten::frobenius\_norm                      | [torch.float16, torch.float32]                                                                               |
| 120 | aten::full                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 121 | aten::full\_like                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 122 | aten::gather                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 123 | aten::ge                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 124 | aten::ge\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 125 | aten::gelu                                 | [torch.float16, torch.float32]                                                                               |
| 126 | aten::gelu\_backward                       | [torch.float16, torch.float32]                                                                               |
| 127 | aten::group\_norm                          | [torch.float16, torch.float32]                                                                               |
| 128 | aten::gru                                  | [torch.float32]                                                                                              |
| 129 | aten::gt                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 130 | aten::gt\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 131 | aten::hardsigmoid                          | [torch.float16, torch.float32]                                                                               |
| 132 | aten::hardsigmoid\_                        | [torch.float16, torch.float32]                                                                               |
| 133 | aten::hardsigmoid\_backward                | [torch.float16, torch.float32]                                                                               |
| 134 | aten::hardswish                            | [torch.float16, torch.float32]                                                                               |
| 135 | aten::hardswish\_                          | [torch.float16, torch.float32]                                                                               |
| 136 | aten::hardswish\_backward                  | [torch.float16, torch.float32]                                                                               |
| 137 | aten::hardtanh                             | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 138 | aten::hardtanh\_                           | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 139 | aten::hardtanh\_backward                   | [torch.float16, torch.float32]                                                                               |
| 140 | aten::index\_put\_                         | [torch.float32, torch.float64, torch.float16]                                                                |
| 141 | aten::index\_put                           | [torch.float16, torch.float32, torch.float64]                                                                |
| 142 | aten::\_index\_put\_impl\_                 | [torch.float32, torch.float64, torch.float16]                                                                |
| 143 | aten::index\_select                        | [torch.int32, torch.int64, torch.float16, torch.float32, torch.float64, torch.int16, torch.int8, torch.bool] |
| 144 | aten::isfinite                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 145 | aten::isinf                                | [torch.float16, torch.float32]                                                                               |
| 146 | aten::isnan                                | [torch.float16, torch.float32]                                                                               |
| 147 | aten::is\_nonzero                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 148 | aten::is\_same\_size                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 149 | aten::item                                 | [torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16, torch.float64] |
| 150 | aten::layer\_norm                          | [torch.float16, torch.float32]                                                                               |
| 151 | aten::le                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 152 | aten::le\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 153 | aten::leaky\_relu                          | [torch.float16, torch.float32]                                                                               |
| 154 | aten::leaky\_relu\_backward                | [torch.float16, torch.float32]                                                                               |
| 155 | aten::less\_equal                          | [torch.float32]                                                                                              |
| 156 | aten::linear                               | [torch.float32]                                                                                              |
| 157 | aten::\_local\_scalar\_dense               | [torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16, torch.float64] |
| 158 | aten::log\_                                | [torch.float32, torch.float16]                                                                               |
| 159 | aten::log                                  | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 160 | aten::log10                                | [torch.float16, torch.float32]                                                                               |
| 161 | aten::log10\_                              | [torch.float16, torch.float32]                                                                               |
| 162 | aten::log1p                                | [torch.float16, torch.float32]                                                                               |
| 163 | aten::log1p\_                              | [torch.float16, torch.float32]                                                                               |
| 164 | aten::log2                                 | [torch.float16, torch.float32]                                                                               |
| 165 | aten::log2\_                               | [torch.float16, torch.float32]                                                                               |
| 166 | aten::logical\_and                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 167 | aten::logical\_and\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 168 | aten::logical\_not                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 169 | aten::logical\_not\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 170 | aten::logical\_or                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 171 | aten::logical\_or\_                        | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 172 | aten::logical\_xor                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 173 | aten::logical\_xor\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 174 | aten::log\_softmax                         | [torch.float16, torch.float32]                                                                               |
| 175 | aten::\_log\_softmax                       | [torch.float16, torch.float32]                                                                               |
| 176 | aten::\_log\_softmax\_backward\_data       | [torch.float16, torch.float32]                                                                               |
| 177 | aten::lt                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 178 | aten::lt\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 179 | aten::masked\_fill\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 180 | aten::masked\_scatter\_                    | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 181 | aten::masked\_select                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 182 | aten::matmul                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 183 | aten::max                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 184 | aten::maximum                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 185 | aten::max\_pool2d                          | [torch.float16, torch.float32]                                                                               |
| 186 | aten::max\_pool2d\_with\_indices           | [torch.float16, torch.float32]                                                                               |
| 187 | aten::max\_pool2d\_with\_indices\_backward | [torch.float16, torch.float32]                                                                               |
| 188 | aten::mean                                 | [torch.float16, torch.float32, torch.float64]                                                                |
| 189 | aten::meshgrid                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 190 | aten::min                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 191 | aten::minimum                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 192 | aten::mm                                   | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 193 | aten::mse\_loss                            | [torch.float16, torch.float32]                                                                               |
| 194 | aten::mul                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 195 | aten::mul\_                                | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 196 | aten::narrow                               | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 197 | aten::native\_batch\_norm                  | [torch.float32, torch.float16]                                                                               |
| 198 | aten::native\_batch\_norm\_backward        | [torch.float32]                                                                                              |
| 199 | aten::native\_group\_norm                  | [torch.float16, torch.float32]                                                                               |
| 200 | aten::native\_layer\_norm                  | [torch.float16, torch.float32]                                                                               |
| 201 | aten::native\_layer\_norm\_backward        | [torch.float32]                                                                                              |
| 202 | aten::ne                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 203 | aten::ne\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 204 | aten::neg                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 205 | aten::neg\_                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 206 | aten::new\_empty                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 207 | aten::new\_full                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 208 | aten::new\_ones                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 209 | aten::new\_zeros                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 210 | aten::nll\_loss                            | [torch.float32]                                                                                              |
| 211 | aten::nll\_loss\_forward                   | [torch.float32]                                                                                              |
| 212 | aten::nll\_loss\_nd                        | [torch.float32]                                                                                              |
| 213 | aten::nonzero                              | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 214 | aten::norm                                 | [torch.float16, torch.float32, torch.float64]                                                                |
| 215 | aten::normal\_                             | [torch.float16, torch.float32, torch.float64]                                                                |
| 216 | aten::ones                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 217 | aten::ones\_like                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 218 | aten::\_\_or\_\_                           | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 219 | aten::pad                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 220 | aten::permute                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 221 | aten::pow                                  | [torch.float32, torch.float16, torch.bool]                                                                   |
| 222 | aten::pow\_                                | [torch.float32, torch.float16, torch.bool]                                                                   |
| 223 | aten::prelu                                | [torch.float32]                                                                                              |
| 224 | aten::prelu\_backward                      | [torch.float32]                                                                                              |
| 225 | aten::prod                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 226 | aten::random\_                             | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 227 | aten::randperm                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 228 | aten::reciprocal                           | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 229 | aten::reciprocal\_                         | [torch.float16, torch.float32]                                                                               |
| 230 | aten::reflection\_pad1d                    | [torch.float16, torch.float32, torch.float64]                                                                |
| 231 | aten::reflection\_pad1d\_backward          | [torch.float16, torch.float32]                                                                               |
| 232 | aten::reflection\_pad2d                    | [torch.float16, torch.float32, torch.float64]                                                                |
| 233 | aten::reflection\_pad2d\_backward          | [torch.float16, torch.float32]                                                                               |
| 234 | aten::relu                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 235 | aten::relu\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 236 | aten::remainder                            | [torch.int32, torch.int64, torch.int16, torch.int8]                                                          |
| 237 | aten::remainder\_                          | [torch.int32, torch.int64, torch.int16, torch.int8]                                                          |
| 238 | aten::repeat                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 239 | aten::replication\_pad1d                   | [torch.float16, torch.float32, torch.float64]                                                                |
| 240 | aten::replication\_pad2d                   | [torch.float16, torch.float32, torch.float64]                                                                |
| 241 | aten::reshape                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 242 | aten::\_reshape\_alias                     | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 243 | aten::reshape\_as                          | [torch.float32]                                                                                              |
| 244 | aten::resize\_                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 245 | aten::resize\_as\_                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 246 | aten::result\_type                         | [torch.float32, torch.float16]                                                                               |
| 247 | aten::round                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 248 | aten::round\_                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 249 | aten::rsqrt                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 250 | aten::rsqrt\_                              | [torch.float16, torch.float32]                                                                               |
| 251 | aten::rsub                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 252 | aten::scalar\_tensor                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 253 | aten::scatter\_                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 254 | aten::scatter                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 255 | aten::select                               | [torch.float32]                                                                                              |
| 256 | aten::sgn                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 257 | aten::sigmoid                              | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 258 | aten::sigmoid\_                            | [torch.float32, torch.float16, torch.float64]                                                                |
| 259 | aten::sigmoid\_backward                    | [torch.float32]                                                                                              |
| 260 | aten::sign                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 261 | aten::silu                                 | [torch.float16, torch.float32]                                                                               |
| 262 | aten::silu\_                               | [torch.float16, torch.float32]                                                                               |
| 263 | aten::sin                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 264 | aten::sin\_                                | [torch.float16, torch.float32]                                                                               |
| 265 | aten::sinc                                 | [torch.float16, torch.float32]                                                                               |
| 266 | aten::sinc\_                               | [torch.float16, torch.float32]                                                                               |
| 267 | aten::sinh                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 268 | aten::sinh\_                               | [torch.float16, torch.float32]                                                                               |
| 269 | aten::slice                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 270 | aten::slice\_backward                      | [torch.float16, torch.float32, torch.float64]                                                                |
| 271 | aten::smooth\_l1\_loss                     | [torch.float16, torch.float32]                                                                               |
| 272 | aten::softmax                              | [torch.float16, torch.float32]                                                                               |
| 273 | aten::\_softmax                            | [torch.float16, torch.float32]                                                                               |
| 274 | aten::\_softmax\_backward\_data            | [torch.float16, torch.float32]                                                                               |
| 275 | aten::sort                                 | [torch.float16, torch.float32, torch.int32, torch.int16, torch.int8, torch.bool]                             |
| 276 | aten::split                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 277 | aten::split\_with\_sizes                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 278 | aten::sqrt                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 279 | aten::sqrt\_                               | [torch.float16, torch.float32]                                                                               |
| 280 | aten::squeeze                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 281 | aten::stack                                | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 282 | aten::sub                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 283 | aten::sub\_                                | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 284 | aten::sum                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 285 | aten::t                                    | [torch.float32, torch.float16, torch.float64]                                                                |
| 286 | aten::tan                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 287 | aten::tan\_                                | [torch.float16, torch.float32]                                                                               |
| 288 | aten::tanh\_                               | [torch.float32, torch.float16]                                                                               |
| 289 | aten::tanh                                 | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 290 | aten::tanh\_backward                       | [torch.float32]                                                                                              |
| 291 | aten::threshold                            | [torch.float32]                                                                                              |
| 292 | aten::threshold\_backward                  | [torch.float16, torch.float32]                                                                               |
| 293 | aten::to                                   | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16] |
| 294 | aten::\_to\_copy                           | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16] |
| 295 | aten::topk                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 296 | aten::transpose                            | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 297 | aten::transpose\_                          | [torch.float32]                                                                                              |
| 298 | aten::triu                                 | [torch.float16, torch.float32, torch.float64, torch.int32]                                                   |
| 299 | aten::type\_as                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 300 | aten::unbind                               | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 301 | aten::unfold                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 302 | aten::\_unique2                            | [torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                               |
| 303 | aten::unsafe\_chunk                        | [torch.float32]                                                                                              |
| 304 | aten::unsafe\_split                        | [torch.float32]                                                                                              |
| 305 | aten::unsqueeze\_                          | [torch.float32]                                                                                              |
| 306 | aten::unsqueeze                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 307 | aten::upsample\_bilinear2d                 | [torch.float16, torch.float32]                                                                               |
| 308 | aten::upsample\_bilinear2d\_backward       | [torch.float16, torch.float32]                                                                               |
| 309 | aten::upsample\_nearest2d                  | [torch.float16, torch.float32]                                                                               |
| 310 | aten::upsample\_nearest2d\_backward        | [torch.float16, torch.float32]                                                                               |
| 311 | aten::var                                  | [torch.float16, torch.float32]                                                                               |
| 312 | aten::view                                 | [torch.int32, torch.int64, torch.float16, torch.float32, torch.float64, torch.int16, torch.int8, torch.bool] |
| 313 | aten::where                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 314 | aten::zero\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 315 | aten::zeros                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int16, torch.int8, torch.bool, torch.int64] |
| 316 | aten::zeros\_like                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |