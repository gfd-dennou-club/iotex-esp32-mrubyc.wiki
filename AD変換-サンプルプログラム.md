## プロジェクトの準備  
基本的に ESP-IDF 環境と同じなので, ESP-IDF 環境がインストールされているディレクトリ (ここでは $HOME/esp) 以下にプロジェクト用のディレクトリを作る. GitHub から clone する.  
```
$ cd ~/esp
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-03-adc
$ cd mrubyc-03-adc
```
## サーミスタ温度計での測定
mrblib/loops/master.rb を以下のように変更します。
``` ruby
# インスタンスの作成
# A/D 変換 初期化
adc = ADC.new( 39, ADC::ATTEN_11DB, ADC::WIDTH_12BIT ) 

#温度計測用変数初期化
B = 3435.0
To = 25.0
V = 3300.0
Rref = 10.0

while true
  voltage = adc.read() # 電圧値の読み込み
  temp = 1.0 / ( 1.0 / B * Math.log( (V - voltage) / (voltage/ Rref) / Rref) + 1.0 / (To + 273.0) ) - 273.0 #温度に変換 
  puts "#{voltage} mV, #{temp} K" 出力
  sleep(10)
end
```
クラスの定義は [mrblib/models/adc.rb](https://github.com/gfd-dennou-club/iotex-esp32-mrubyc/blob/master/mrblib/models/adc.rb)
　第 1 引数: サーミスタが接続されているピンを指定。  
　第 2 引数: 計測可能範囲を 0 ~ 3.6 V に設定 (ADC::ATTEN_11DB)。  
　第 3 引数: AD 変換の解像度を 12 bit => 0 ~ 3.6 V の範囲を 0 ~ 4095 を対応させて計測 (ADC::WIDTH_12BIT)。  

コンパイルと実行を行う。  
```
$ make
$ make flash monitor
```