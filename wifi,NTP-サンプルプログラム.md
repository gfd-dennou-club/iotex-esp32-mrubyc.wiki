# はじめに
wifi 接続して、 時刻を NTP で取得する。 得られた時刻で RTC を初期化し、LCD に時刻表示を行います。  
# プロジェクトの準備  
基本的に ESP-IDF 環境と同じなので、ESP-IDF 環境がインストールされているディレクトリ (ここでは $HOME/esp) 以下にプロジェクト用のディレクトリを作る。 GitHub から clone します。  
```
$ cd ~/esp
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-05-wifi
$ cd mrubyc-05-wifi
```
mrblib/loops/master.rb に以下のように書く。
``` ruby
# coding: utf-8

WiFi.init()
#WiFi.setup_ent_peap("id", "ssid", "username", "password")
WiFi.setup_psk("ssid", "key")
WiFi.start()
sleep 3
 
#I2C 初期化
i2c = I2C.new(0, 22, 21)
i2c.driver_install
 
# LCD 初期化
lcd = AQM0802A.new(i2c)
lcd.setup

# 時刻取得
SNTP.init()

#BCDコードへ変換. 
year = ((SNTP.year - 2000) / 10).to_i(2) << 4 | ((SNTP.year - 2000) % 10).to_i(2)
mon  = (SNTP.mon  / 10).to_i(2) << 4 | (SNTP.mon  % 10).to_i(2)
mday = (SNTP.mday / 10).to_i(2) << 4 | (SNTP.mday % 10).to_i(2)
hour = (SNTP.hour / 10).to_i(2) << 4 | (SNTP.hour % 10).to_i(2)
min  = (SNTP.min  / 10).to_i(2) << 4 | (SNTP.min  % 10).to_i(2)
sec  = (SNTP.sec  / 10).to_i(2) << 4 | (SNTP.sec  % 10).to_i(2)
 
# RTC 初期化
rtc = RC8035SA.new(i2c)
 
#RTCに時刻を与える.
rtc.write([year, mon, mday, SNTP.wday, hour, min, sec]) #年(下2桁), 月, 日, 曜日, 時, 分, 秒
 
while true
  # 1 秒毎に時刻表示 
  tt = rtc.read
  lcd.cursor(0, 0)
  lcd.write_string(sprintf("%02x-%02x-%02x", tt[0], tt[1], tt[2]))
  lcd.cursor(0, 1)
  lcd.write_string(sprintf("%02x:%02x:%02x", tt[4], tt[5], tt[6]))
  sleep(2)
end
```
コンパイルと実行を行います。
```
$ make
$ make flash monitor
```
ログに現在の New York や上海の現在時刻が表示されているのがわかると思います。