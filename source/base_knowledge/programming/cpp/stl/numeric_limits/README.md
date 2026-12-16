# numeric_limits

## infinity,max,min,lowest

### 役割

1. infinity
   floatやdoubleなどの浮動小数点において正の無限表現を習得する。
   つまり、そのある型の最大値よりも大きな値を習得することができる。

2. max
   ある型の取りえる最大値をとる。

3. min
   ある型の取りえる最小値をとる。
   ただし、float,doubleなどの浮動小数点の型では取りえる正の最小値をとる。

4. lowest
   ある型の取りえる最小値をとる。

### sample code

```cpp
#include <iostream>
#include <cmath>
#include <limits>
#include <stdexcept>

int main() {
    constexpr float inf = std::numeric_limits<float>::infinity();
    constexpr float max_v = std::numeric_limits<float>::max();
    constexpr float low_v = std::numeric_limits<float>::lowest();

    // 1. 出力値の確認
    std::cout << "inf: " << inf << ", max: " << max_v << ", lowest: " << low_v << "\n";

    // 2. 大小比較の確認
    std::cout << std::boolalpha;
    std::cout << "inf > max     : " << (inf > max_v) << '\n';
    std::cout << "-inf < lowest : " << (-inf < low_v) << '\n';
    std::cout << "inf == inf    : " << (inf == inf) << '\n';

    try {
        float sensor_val = inf; // 未受信・異常値の想定
        if (!std::isfinite(sensor_val)) {
            throw std::runtime_error("value is inf or NaN");
        }
    } catch (const std::exception& e) {
        std::cout << "caught: " << e.what() << "\n";
    }
}

```

### 実行結果

```bash
inf: inf, max: 3.40282e+38, lowest: -3.40282e+38
inf > max     : true
-inf < lowest : true
inf == inf    : true
caught: value is inf or NaN
```

### このあと書くこと

Cマクロとの違い」「ROS 2（REP 117）での使い分け」「特殊値の識別方法」

```{toctree}
:maxdepth: 1
:glob:
:hidden:

```
