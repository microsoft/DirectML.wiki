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
|   6 | aten::adaptive\_avg\_pool2d                | [torch.float16, torch.float32]                                                                               |
|   7 | aten::\_adaptive\_avg\_pool2d              | [torch.float16, torch.float32]                                                                               |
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
|  54 | aten::can\_cast                            | [torch.float16, torch.float32]                                                                               |
|  55 | aten::cat                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  56 | aten::cdist                                | [torch.float32]                                                                                              |
|  57 | aten::\_cdist\_forward                     | [torch.float32]                                                                                              |
|  58 | aten::ceil                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
|  59 | aten::ceil\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
|  60 | aten::clamp                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
|  61 | aten::clamp\_                              | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
|  62 | aten::clamp\_max                           | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16]                                        |
|  63 | aten::clamp\_max\_                         | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16]                                        |
|  64 | aten::clamp\_min\_                         | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16]                                        |
|  65 | aten::clamp\_min                           | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16]                                        |
|  66 | aten::clone                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  67 | aten::conv2d                               | [torch.float32]                                                                                              |
|  68 | aten::convolution                          | [torch.float32]                                                                                              |
|  69 | aten::\_convolution                        | [torch.float32]                                                                                              |
|  70 | aten::convolution\_backward                | [torch.float32]                                                                                              |
|  71 | aten::convolution\_backward\_overrideable  | [torch.float32]                                                                                              |
|  72 | aten::convolution\_overrideable            | [torch.float32]                                                                                              |
|  73 | aten::copy\_                               | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16] |
|  74 | aten::cos                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  75 | aten::cos\_                                | [torch.float16, torch.float32]                                                                               |
|  76 | aten::cosh                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  77 | aten::cosh\_                               | [torch.float16, torch.float32]                                                                               |
|  78 | aten::cudnn\_is\_acceptable                | [torch.float32]                                                                                              |
|  79 | aten::cumsum                               | [torch.float16, torch.float32, torch.int32, torch.int64]                                                     |
|  80 | aten::detach                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
|  81 | aten::diag                                 | [torch.float16, torch.float32]                                                                               |
|  82 | aten::diag\_backward                       | [torch.float16, torch.float32]                                                                               |
|  83 | aten::div                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  84 | aten::div\_                                | [torch.float32, torch.float16, torch.float64]                                                                |
|  85 | aten::dropout                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  86 | aten::dropout\_                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  87 | aten::\_efficientzerotensor                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  88 | aten::embedding                            | [torch.int32, torch.int64, torch.float16, torch.float32, torch.float64]                                      |
|  89 | aten::empty                                | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16, torch.float32, torch.float64] |
|  90 | aten::empty\_like                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  91 | aten::empty\_strided                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  92 | aten::eq                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  93 | aten::eq\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  94 | aten::equal                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  95 | aten::erf                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
|  96 | aten::erf\_                                | [torch.float16, torch.float32, torch.float64]                                                                |
|  97 | aten::erfc                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
|  98 | aten::erfc\_                               | [torch.float16, torch.float32]                                                                               |
|  99 | aten::exp\_                                | [torch.float32, torch.float16, torch.float64]                                                                |
| 100 | aten::exp                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 101 | aten::exp2                                 | [torch.float16, torch.float32]                                                                               |
| 102 | aten::exp2\_                               | [torch.float16, torch.float32]                                                                               |
| 103 | aten::expand                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 104 | aten::expand\_as                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 105 | aten::expm1                                | [torch.float16, torch.float32, torch.float64]                                                                |
| 106 | aten::expm1\_                              | [torch.float16, torch.float32, torch.float64]                                                                |
| 107 | aten::fill\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 108 | aten::flatten                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 109 | aten::flip                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 110 | aten::floor                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
| 111 | aten::floor\_                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64]                                      |
| 112 | aten::floor\_divide                        | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 113 | aten::floor\_divide\_                      | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 114 | aten::frobenius\_norm                      | [torch.float16, torch.float32]                                                                               |
| 115 | aten::full                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 116 | aten::full\_like                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 117 | aten::gather                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 118 | aten::ge                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 119 | aten::ge\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 120 | aten::gelu                                 | [torch.float16, torch.float32]                                                                               |
| 121 | aten::gelu\_backward                       | [torch.float16, torch.float32]                                                                               |
| 122 | aten::group\_norm                          | [torch.float16, torch.float32]                                                                               |
| 123 | aten::gru                                  | [torch.float32]                                                                                              |
| 124 | aten::gt                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 125 | aten::gt\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 126 | aten::hardsigmoid                          | [torch.float16, torch.float32]                                                                               |
| 127 | aten::hardsigmoid\_                        | [torch.float16, torch.float32]                                                                               |
| 128 | aten::hardsigmoid\_backward                | [torch.float16, torch.float32]                                                                               |
| 129 | aten::hardswish                            | [torch.float16, torch.float32]                                                                               |
| 130 | aten::hardswish\_                          | [torch.float16, torch.float32]                                                                               |
| 131 | aten::hardswish\_backward                  | [torch.float16, torch.float32]                                                                               |
| 132 | aten::hardtanh                             | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 133 | aten::hardtanh\_                           | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 134 | aten::hardtanh\_backward                   | [torch.float16, torch.float32]                                                                               |
| 135 | aten::index\_put\_                         | [torch.float32, torch.float64]                                                                               |
| 136 | aten::\_index\_put\_impl\_                 | [torch.float32, torch.float64]                                                                               |
| 137 | aten::index\_select                        | [torch.int32, torch.int64, torch.float16, torch.float32, torch.float64, torch.int16, torch.int8, torch.bool] |
| 138 | aten::isfinite                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 139 | aten::isinf                                | [torch.float16, torch.float32]                                                                               |
| 140 | aten::isnan                                | [torch.float16, torch.float32]                                                                               |
| 141 | aten::is\_nonzero                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 142 | aten::is\_same\_size                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 143 | aten::item                                 | [torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16, torch.float64] |
| 144 | aten::layer\_norm                          | [torch.float16, torch.float32]                                                                               |
| 145 | aten::le                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 146 | aten::le\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 147 | aten::leaky\_relu                          | [torch.float16, torch.float32]                                                                               |
| 148 | aten::leaky\_relu\_backward                | [torch.float16, torch.float32]                                                                               |
| 149 | aten::less\_equal                          | [torch.float32]                                                                                              |
| 150 | aten::linear                               | [torch.float32]                                                                                              |
| 151 | aten::\_local\_scalar\_dense               | [torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16, torch.float64] |
| 152 | aten::log                                  | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 153 | aten::log\_                                | [torch.float32, torch.float16]                                                                               |
| 154 | aten::log10                                | [torch.float16, torch.float32]                                                                               |
| 155 | aten::log10\_                              | [torch.float16, torch.float32]                                                                               |
| 156 | aten::log1p                                | [torch.float16, torch.float32]                                                                               |
| 157 | aten::log1p\_                              | [torch.float16, torch.float32]                                                                               |
| 158 | aten::log2                                 | [torch.float16, torch.float32]                                                                               |
| 159 | aten::log2\_                               | [torch.float16, torch.float32]                                                                               |
| 160 | aten::logical\_and                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 161 | aten::logical\_and\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 162 | aten::logical\_not                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 163 | aten::logical\_not\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 164 | aten::logical\_or                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 165 | aten::logical\_or\_                        | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 166 | aten::logical\_xor                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 167 | aten::logical\_xor\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 168 | aten::\_log\_softmax                       | [torch.float16, torch.float32]                                                                               |
| 169 | aten::log\_softmax                         | [torch.float16, torch.float32]                                                                               |
| 170 | aten::\_log\_softmax\_backward\_data       | [torch.float16, torch.float32]                                                                               |
| 171 | aten::lt                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 172 | aten::lt\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 173 | aten::masked\_fill\_                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 174 | aten::masked\_scatter\_                    | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 175 | aten::masked\_select                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 176 | aten::max                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 177 | aten::maximum                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 178 | aten::max\_pool2d                          | [torch.float16, torch.float32]                                                                               |
| 179 | aten::max\_pool2d\_with\_indices           | [torch.float16, torch.float32]                                                                               |
| 180 | aten::max\_pool2d\_with\_indices\_backward | [torch.float16, torch.float32]                                                                               |
| 181 | aten::mean                                 | [torch.float16, torch.float32, torch.float64]                                                                |
| 182 | aten::meshgrid                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 183 | aten::min                                  | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 184 | aten::minimum                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 185 | aten::mm                                   | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 186 | aten::mse\_loss                            | [torch.float16, torch.float32]                                                                               |
| 187 | aten::mul\_                                | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 188 | aten::mul                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 189 | aten::narrow                               | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 190 | aten::native\_batch\_norm                  | [torch.float32, torch.float16]                                                                               |
| 191 | aten::native\_group\_norm                  | [torch.float16, torch.float32]                                                                               |
| 192 | aten::native\_layer\_norm                  | [torch.float16, torch.float32]                                                                               |
| 193 | aten::native\_layer\_norm\_backward        | [torch.float32]                                                                                              |
| 194 | aten::ne                                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 195 | aten::ne\_                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 196 | aten::neg                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 197 | aten::neg\_                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 198 | aten::new\_empty                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 199 | aten::new\_full                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 200 | aten::new\_ones                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 201 | aten::new\_zeros                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 202 | aten::nll\_loss                            | [torch.float32]                                                                                              |
| 203 | aten::nll\_loss\_forward                   | [torch.float32]                                                                                              |
| 204 | aten::nll\_loss\_nd                        | [torch.float32]                                                                                              |
| 205 | aten::nonzero                              | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 206 | aten::norm                                 | [torch.float16, torch.float32, torch.float64]                                                                |
| 207 | aten::normal\_                             | [torch.float16, torch.float32, torch.float64]                                                                |
| 208 | aten::ones                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 209 | aten::ones\_like                           | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 210 | aten::\_\_or\_\_                           | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 211 | aten::permute                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 212 | aten::pow                                  | [torch.float16, torch.float32, torch.bool]                                                                   |
| 213 | aten::pow\_                                | [torch.float16, torch.float32, torch.bool]                                                                   |
| 214 | aten::prelu                                | [torch.float32]                                                                                              |
| 215 | aten::prelu\_backward                      | [torch.float32]                                                                                              |
| 216 | aten::prod                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 217 | aten::random\_                             | [torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                                              |
| 218 | aten::randperm                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 219 | aten::reciprocal                           | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 220 | aten::reciprocal\_                         | [torch.float16, torch.float32]                                                                               |
| 221 | aten::relu                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 222 | aten::relu\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 223 | aten::remainder                            | [torch.int32, torch.int64, torch.int16, torch.int8]                                                          |
| 224 | aten::remainder\_                          | [torch.int32, torch.int64, torch.int16, torch.int8]                                                          |
| 225 | aten::repeat                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 226 | aten::reshape                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 227 | aten::\_reshape\_alias                     | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 228 | aten::reshape\_as                          | [torch.float32]                                                                                              |
| 229 | aten::resize\_                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 230 | aten::resize\_as\_                         | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 231 | aten::result\_type                         | [torch.float16, torch.float32]                                                                               |
| 232 | aten::round                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 233 | aten::round\_                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 234 | aten::rsqrt                                | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 235 | aten::rsqrt\_                              | [torch.float16, torch.float32]                                                                               |
| 236 | aten::rsub                                 | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 237 | aten::scalar\_tensor                       | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 238 | aten::scatter\_                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 239 | aten::scatter                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 240 | aten::select                               | [torch.float32]                                                                                              |
| 241 | aten::sgn                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 242 | aten::sigmoid                              | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 243 | aten::sigmoid\_                            | [torch.float32, torch.float16, torch.float64]                                                                |
| 244 | aten::sigmoid\_backward                    | [torch.float32]                                                                                              |
| 245 | aten::sign                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 246 | aten::silu                                 | [torch.float16, torch.float32]                                                                               |
| 247 | aten::silu\_                               | [torch.float16, torch.float32]                                                                               |
| 248 | aten::sin                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 249 | aten::sin\_                                | [torch.float16, torch.float32]                                                                               |
| 250 | aten::sinc                                 | [torch.float16, torch.float32]                                                                               |
| 251 | aten::sinc\_                               | [torch.float16, torch.float32]                                                                               |
| 252 | aten::sinh                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 253 | aten::sinh\_                               | [torch.float16, torch.float32]                                                                               |
| 254 | aten::slice                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 255 | aten::slice\_backward                      | [torch.float16, torch.float32, torch.float64]                                                                |
| 256 | aten::smooth\_l1\_loss                     | [torch.float16, torch.float32]                                                                               |
| 257 | aten::\_softmax                            | [torch.float16, torch.float32]                                                                               |
| 258 | aten::softmax                              | [torch.float16, torch.float32]                                                                               |
| 259 | aten::\_softmax\_backward\_data            | [torch.float16, torch.float32]                                                                               |
| 260 | aten::sort                                 | [torch.float16, torch.float32, torch.int32, torch.int16, torch.int8, torch.bool]                             |
| 261 | aten::split                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 262 | aten::split\_with\_sizes                   | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 263 | aten::sqrt                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 264 | aten::sqrt\_                               | [torch.float16, torch.float32]                                                                               |
| 265 | aten::squeeze                              | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 266 | aten::stack                                | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 267 | aten::sub                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 268 | aten::sub\_                                | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 269 | aten::sum                                  | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8]             |
| 270 | aten::t                                    | [torch.float32]                                                                                              |
| 271 | aten::tan                                  | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 272 | aten::tan\_                                | [torch.float16, torch.float32]                                                                               |
| 273 | aten::tanh                                 | [torch.float32, torch.float16, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                |
| 274 | aten::tanh\_                               | [torch.float32, torch.float16]                                                                               |
| 275 | aten::tanh\_backward                       | [torch.float32]                                                                                              |
| 276 | aten::threshold                            | [torch.float32]                                                                                              |
| 277 | aten::threshold\_backward                  | [torch.float16, torch.float32]                                                                               |
| 278 | aten::to                                   | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16] |
| 279 | aten::\_to\_copy                           | [torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool, torch.float16] |
| 280 | aten::topk                                 | [torch.float16, torch.float32, torch.int32, torch.int64, torch.int16, torch.int8]                            |
| 281 | aten::transpose                            | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 282 | aten::transpose\_                          | [torch.float32]                                                                                              |
| 283 | aten::triu                                 | [torch.float16, torch.float32, torch.float64, torch.int32]                                                   |
| 284 | aten::type\_as                             | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 285 | aten::unbind                               | [torch.float32, torch.float16, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 286 | aten::unfold                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 287 | aten::\_unique2                            | [torch.float32, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool]                               |
| 288 | aten::unsafe\_chunk                        | [torch.float32]                                                                                              |
| 289 | aten::unsafe\_split                        | [torch.float32]                                                                                              |
| 290 | aten::unsqueeze\_                          | [torch.float32]                                                                                              |
| 291 | aten::unsqueeze                            | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 292 | aten::upsample\_bilinear2d                 | [torch.float16, torch.float32]                                                                               |
| 293 | aten::upsample\_bilinear2d\_backward       | [torch.float16, torch.float32]                                                                               |
| 294 | aten::upsample\_nearest2d                  | [torch.float16, torch.float32]                                                                               |
| 295 | aten::upsample\_nearest2d\_backward        | [torch.float16, torch.float32]                                                                               |
| 296 | aten::var                                  | [torch.float16, torch.float32]                                                                               |
| 297 | aten::view                                 | [torch.int32, torch.int64, torch.float16, torch.float32, torch.float64, torch.int16, torch.int8, torch.bool] |
| 298 | aten::where                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 299 | aten::zero\_                               | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |
| 300 | aten::zeros                                | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int16, torch.int8, torch.bool, torch.int64] |
| 301 | aten::zeros\_like                          | [torch.float16, torch.float32, torch.float64, torch.int32, torch.int64, torch.int16, torch.int8, torch.bool] |