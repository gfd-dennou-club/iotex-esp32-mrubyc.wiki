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
```
1  # coding: utf-8-hfs
2 
3  #I2C 初期化
4  i2c = I2C.new(0, 22, 21)
5  i2c.driver_install
6 
7  # LCD 初期化
8  lcd = AQM0802A.new(i2c)
9  lcd.setup
10 
11 # LCD に "Hello World" 表示
12 lcd.cursor(1, 0)
13 lcd.write_string("Hello!")
14 lcd.cursor(0, 1)
15 lcd.write_string("from ESP")
16 sleep(10)
17 
18 # RTC 初期化. 時刻設定
19 rtc = RC8035SA.new(i2c)
20 rtc.write([0x20, 0x03, 0x31, 1, 0x23, 0x59, 0x50]) #年(下2桁), 月, 日, 曜日, 時, 分, 秒
21 
22 while true
23   # 時刻表示
24   tt = rtc.read
25   lcd.cursor(0, 0)
26   lcd.write_string(sprintf("%02x-%02x-%02x", tt[0], tt[1], tt[2]))
27   lcd.cursor(0, 1)
28   lcd.write_string(sprintf("%02x:%02x:%02x", tt[4], tt[5], tt[6]))
29   sleep(1)
30 end
```
**mrblib/models/i2c.rb**を以下のように書く　　
```
1 class I2C
2   def initialize(port, scl, sda)
3     @port = port
4     @scl  = scl
5     @sda  = sda
6   end
7 end
```
# コンパイルと実行
コンパイルと実行を行う。
```
$ make
$ make flash monitor
```