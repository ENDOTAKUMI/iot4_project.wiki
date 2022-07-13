# 2022-06-28
## 参考😵‍💫
[LINEで送られてきた参考サイト](https://www.takeshi-1222.com/entry/ESP32-MAX30102)
(👆のサイトも[このリポジトリ](https://github.com/sparkfun/MAX30105_Particle_Sensor_Breakout/tree/master/Libraries/Arduino/Examples/Example5_HeartRate)を参考にしてるだけみたい)

[センサの仕組み](https://lastminuteengineers.com/max30102-pulse-oximeter-heart-rate-sensor-arduino-tutorial/)
発表とかの参考に...

[データシート](https://datasheets.maximintegrated.com/en/ds/MAX30102.pdf)

## ライブラリに関して😈
[ライブラリのダウンロード先](https://github.com/sparkfun/MAX30105_Particle_Sensor_Breakout/tree/master/Libraries/Arduino/src)
👆のリポジトリのうち
`MAX30105.cpp`、`MAX30105.h`、`heartRate.cpp`、`heartRate.h`を利用

`MAX30105.cpp`の
```
#include "MAX30105.h"
```
直下に以下のコードを追加。
```
#define BUFFER_LENGTH 32
```
このコードが無いと、`BUFFER_LENGTH `が定義されていないとエラーでコンパイルが通らない🤔


## プログラムに関して💁🏻
このデモは、心拍数または1分あたりの拍数（BPM）の読み取りを示すためのデモです。
PBA（Penpheral Beat Amplitude）アルゴリズムによる心拍数（BPM）の測定デモです。
  
> ⚠️センサーを指に装着する際は、輪ゴムなどの締め付け具を使用し、指に装着するのが最適です。
> 人間は一般的に、一定の圧力をかけることが苦手です。
> 指をセンサーに押し付けると、指の血液の流れが変わってしまい、センサーの数値が狂ってしまいます！！⚠️


## プログラム🎉
[▶こちらを参照](https://github.com/ENDOTAKUMI/iot4_project/blob/main/iot4_project.ino)

## 実行画像
![実行画像](https://user-images.githubusercontent.com/33868170/178632380-b5be4e11-1467-4ce9-96ca-a41be7b4e1fd.png)

## その他
### `checkForBeat`関数
心拍数が検出された場合、trueを返す