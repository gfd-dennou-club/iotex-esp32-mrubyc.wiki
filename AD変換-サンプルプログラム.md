## プロジェクトの準備  
基本的に ESP-IDF 環境と同じなので, ESP-IDF 環境がインストールされているディレクトリ (ここでは $HOME/esp) 以下にプロジェクト用のディレクトリを作る. GitHub から clone する.  
```
$ cd ~/esp
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-03-adc
$ cd mrubyc-03-adc
```
## サーミスタ温度計での測定
mrblib/loops/master.rb を以下のように変更します。
```
1  # A/D 変換 初期化
2  adc = ADC.new( 39, ADC::ATTEN_11DB, ADC::WIDTH_12BIT ) 
3  
4  #温度計測用変数初期化
5  B = 3435.0
6  To = 25.0
7  V = 3300.0
8  Rref = 10.0
9 
10 while true
11   voltage = adc.read()
12   temp = 1.0 / ( 1.0 / B * Math.log( (V - voltage) / (voltage/ Rref) / Rref) + 1.0 / (To + 273.0) ) - 273.0
13   puts "#{voltage} mV, #{temp} K"
14   sleep(10)
15 end
```