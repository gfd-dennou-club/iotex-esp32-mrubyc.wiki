''' ruby
mruby/c IO API 仕様提案書
​
# GPIO
​
汎用デジタル入出力  
基本は1bitずつですが、機器によっては数ビットまとめて入出力ができる場合もあるでしょう。
​
## コンストラクタ
### GPIO.new( machine dependent parameters )
​
例 (mruby/c devkit 02)
```
gpio1 = GPIO.new( 1 )	# param: grove pin number.
```
​
​
## 入出力方向設定
### setmode( machine dependent parameters )
​
例 (mruby/c devkit 02)
```
gpio1.setmode( GPIO::IN )	# GPIO::IN or GPIO::OUT
```
​
​
## 出力
### write( value )
​
例 (mruby/c devkit 02)
```
gpio1.write( 1 )
```
​
## 入力
### read() -> Integer
​
例 (mruby/c devkit 02)
```
val = gpio1.read()			# val = 0 or 1
```
​
​
​
# ADC
​
電圧入力  
汎用の電圧入力です。入力範囲などは、機器によって異なります。
​
## コンストラクタ
### ADC.new( machine dependent parameters )
​
例 (mruby/c devkit 02)
```
adc1 = ADC.new( 1 )	# param: grove pin number.
```
​
## 入力
### read() -> Float
​
例 (mruby/c devkit 02)
```
val = adc1.read()		# val = 0.0 - 2.048
```
​
​
​
# シリアル通信 UART
UARTシリアルインターフェースを扱います。
​
## コンストラクタ
### UART.new( machine dependent parameters )
​
例 (mruby/c devkit 02)
```
uart1 = UART.new( 1 )	# param: grove pin number.
```
​
## 出力
### write( string )
指定された文字列を出力します。
​
例 (mruby/c devkit 02)
```
uart1.write("Output string¥r¥n")
```
​
## 入力
### read( n_bytes ) -> String, Nil
指定されたバイト数のデータを読み込みます。指定されたバイト数のデータが到着していない場合、nilを返します。
​
例 (mruby/c devkit 02)
```
val = uart1.read( 10 )
```
​
### read_nonblock( maxlen ) -> String
指定されたバイト数のデータを読み込みます。指定されたバイト数のデータが到着していない場合、到着している分のデータを返します。
​
例 (mruby/c devkit 02)
```
val = uart1.read_nonblock( 1024 )
```
​
## その他
### clear_tx_buffer()
読み込みバッファをクリアします。
​
例 (mruby/c devkit 02)
```
uart1.clear_tx_buffer()
```
​
### clear_rx_buffer()
書き込みバッファをクリアします。
​
例 (mruby/c devkit 02)
```
uart1.clear_rx_buffer()
```
​
​
​
# シリアル通信 I2C
I2Cシリアルインターフェースを扱います。
​
## コンストラクタ
### I2C.new( machine dependent parameters )
​
例 (mruby/c devkit 02)
```
i2c = I2C.new()
```
​
## 出力
### write( i2c_adrs_7, data1, data2,... )
指定されたバイトを順次出力します。
​
例 (mruby/c devkit 02)
```
i2c.write( ADRS, 0x02, 0x16, 0x00 )
```
​
### write( i2c_adrs_7, "string" )
指定された文字列を出力します。
​
例 (mruby/c devkit 02)
```
i2c.write( ADRS, "string" )
```
​
## 入力
### read( i2c_adrs_7, read_bytes, *params ) -> String
指定されたバイト数のデータを読み込みます。指定されたバイト数のデータが到着していない場合、ブロックします。  
paramsを指定することで、read前にparamsを出力します。すなわち、以下のシーケンスとなります。
​
```
	(S) - ADRS7 (W)(A) - [params ...] - (Sr) - ADRS7 (R)(A) - data_1 (A)... data_n (A|N) - (P)
	S : Start condition	P : Stop condition
	Sr: Repeated start condition
	A : Ack	N : Nack
```
​
例 (mruby/c devkit 02)
```
s = i2c.read( ADRS, 2, 0xfe )		# 0xfeレジスタから2バイト取得
```
​
​
# シリアル通信 SPI
SPIシリアルインターフェースを扱います。
​
## コンストラクタ
### SPI.new( machine dependent parameters )
​
例 (mruby/c devkit 02)
```
spi = SPI.new()
```
​
## 出力
### write( data1, data2,... )
指定されたバイトを順次出力します。
​
例 (mruby/c devkit 02)
```
spi.write( 0x02, 0x16, 0x00 )
```
​
### write( "string" )
指定された文字列を出力します。
​
例 (mruby/c devkit 02)
```
spi.write( "string" )
```
​
## 入力
### read( read_bytes )  -> String
指定されたバイト数のデータを読み込みます。
​
#### 戻り値
​
例 (mruby/c devkit 02)
```
s = spi.read( 2 )
```
​
## 汎用転送
### transfer( [d1, d2,...], recv_size ) -> String
d1,d2...を送信し、その後recv_size分の 0x00 を送信します。  
戻り値は、受信した長さ recv_size バイトの文字列となります。
'''