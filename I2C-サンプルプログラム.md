# はじめに  
教育ボードに搭載されている液晶ディスプレイ(LCD)とリアルタイムクロック（RTC)を使います。  

# プロジェクトの準備  
基本的にESP-IDF環境と同じなので、ESP-IDF環境がインストールされているディレクトリ以下にプロジェクト用のディレクトリを作る。
GitHubからcloneする。  
```
$ cd ~/esp
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-04-i2c
$ cd mrubyc-04-i2c
```
# プログラムの作成  
LCDに最初の10秒間"Hello! from ESP"と表示させ、その後に時刻を表示させるようにする。  
**mrblib/loops/master.rb**を以下のように変える。
``` ruby
# coding: utf-8-hfs
 
#I2C 初期化
i2c = I2C.new(0, 22, 21)
i2c.driver_install
 
# LCD 初期化
lcd = AQM0802A.new(i2c)
lcd.setup

# LCD に "Hello World" 表示
lcd.cursor(1, 0)
lcd.write_string("Hello!")
lcd.cursor(0, 1)
lcd.write_string("from ESP")
sleep(10)
 
# RTC 初期化. 時刻設定
rtc = RC8035SA.new(i2c)
rtc.write([0x20, 0x03, 0x31, 1, 0x23, 0x59, 0x50]) #年(下2桁), 月, 日, 曜日, 時, 分, 秒 

while true
  # 時刻表示
  tt = rtc.read
  lcd.cursor(0, 0)
  lcd.write_string(sprintf("%02x-%02x-%02x", tt[0], tt[1], tt[2]))
  lcd.cursor(0, 1)
  lcd.write_string(sprintf("%02x:%02x:%02x", tt[4], tt[5], tt[6]))
  sleep(1)
end
```
**mrblib/models/i2c.rb**を以下のように書く　　
``` ruby
class I2C
  def initialize(port, scl, sda)
    @port = port
    @scl  = scl
    @sda  = sda
  end
end
```
# コンパイルと実行
コンパイルと実行を行う。
```
$ make
$ make flash monitor
```