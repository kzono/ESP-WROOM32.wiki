# ことの起こり
WiFi と Bluetooth 付きマイコンで、大変安価。チップ単体で600円程度、開発ボードでも 1、600円で購入できる。
 * [WiFiモジュール ESP-WROOM-32D](http://akizukidenshi.com/catalog/g/gM-13318/)
 * [ESP32-DevKitC ESP-WROOM-32開発ボード](http://akizukidenshi.com/catalog/g/gM-11819/)

Interface 紙でも度々特集されている。
 * [Interface 2018年9月号](https://interface.cqpub.co.jp/magazine/201809/)
 * [Interface 2018年11月号](https://interface.cqpub.co.jp/magazine/201811/)
## pin配置
[ESP32 DevkitCのピン配置](https://components101.com/microcontrollers/esp32-devkitc)
# 開発環境
Ubuntu 上に開発環境を構築する。

## 参考URL
 * 本家[ESP-IDF Programming Guide](https://dl.espressif.com/doc/esp-idf/latest/get-started/index.html)

[platformIO IDE](https://platformio.org/platformio-ide/) も ESP32 に対応している。Visual Studio Code の extention として使える。
 * [PlatformIO IDE for VSCode でESP32のプログラム開発](https://kunsen.net/2018/07/28/post-618/)

この記事のとおりにして、hello world なサンプルコードをビルドできた。感謝！
ただし、 ESP32 DevkitC ボードに書き込もうとしたところ、 /dev/ttyUSB0 の permission denied なエラーになった。
デバイスファイルに対してユーザが書き込み許可がないためのエラーなのでユーザを dialout グループに追加する。

```
$ sudo usermod -a -G dialout $(whoami)
```

# 作りたいアプリケーション
## bluetooth speaker
 * [ESP32でBluetoothスピーカーを作ってみた (I2S編)](https://qiita.com/Tw_Mhage/items/7473d694a31ca6bd9592)
 * [ESP32の内蔵DACを利用してBluetoothスピーカーとして動かしてみた](http://asukiaaa.blogspot.com/2018/08/esp32dacbluetooth.html)
 * [ESP32で外付け回路不要のオーディオ出力](https://makezine.jp/blog/2017/06/esp32_bt_speaker.html)
 * [ESP32 とスピーカーをつないで音を出してみた](http://kghr.blog.fc2.com/blog-entry-126.html)
 * [ESP32(M5Stackも)にマイクとスピーカーを付けるだけでAlexaになっちゃうんだよ〜〜](https://togetter.com/li/1220337)
## Internet Radio

 * [ESP32-Radio](http://ability.jp.net/wordpress/esp32-radio/)
 * [ESP-WROOM-02(ESP8266)でWebラジオ](https://qiita.com/Nabeshin/items/2a49b59e2a0c3a37e8c5)
 * [ESP32-Radio](https://github.com/Edzelf/ESP32-Radio)
 * [ESP32でWebRadioを作成](http://www.love-hokuto.com/?p=7228)
 * [ESP32とI2SアンプをつないでWebRadioを受信](https://jiwashin.blogspot.com/2017/05/receive-webradio-by-esp32-and-I2s-amplifier.html)
 * [ESP32でI2S+DACを使う](https://qiita.com/h_nari/items/b52c525f0c5b35aaf692)
