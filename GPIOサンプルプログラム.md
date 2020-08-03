# プロジェクトの準備  
基本的に ESP-IDF 環境と同じなので, ESP-IDF 環境がインストールされているディレクトリ (ここでは $HOME/esp) 以下にプロジェクト用のディレクトリを作ります. GitHub から clone します.  
```
$ cd ~/esp  
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-01-gpio  
$ cd mrubyc-01-gpio  
```

# L チカ
電子工作における Hello World と言えるLEDライトの点滅を実行するためのプログラムを作成します.  
 mrblib/loops/master.rb に以下のように書く. これは1 番目の LED(GPIO 13) を1秒毎に点灯・消灯するプログラムです.
``` ruby {.line-number}
led1 = Pin.new( 13, Pin::OUT )  
  
while true  
  led1.on  
  sleep 1  
  
  led1.off  
  sleep 1  
end  
```
1行目ではインスタンスの作成を行っています.
LEDの接続されているピン（GPIO 13）を出力に設定.  
  
3行目以下では while 分を用いて led の on of を繰り返します。  
  
コンパイルと実行を行います。
```
$ make  
$ make flash monitor  
```
#Lチカとスイッチ
スイッチとLEDを連動させたプログラムです。
mrblib/loops/master.rb に以下のように書きます。
``` ruby
1  led1 = Pin.new( 13, Pin::OUT )
2  sw1  = Pin.new( 34, Pin::IN, Pin::PULL_UP )
3 
4  while true
5 
6    if (sw1.value == 1)
7      led1.on
8    else
9      led1.off
10   end
11 
12   sleep 1
13 end
```
スイッチをON/OFFするとLEDが点灯/消灯するプログラムです。  
1 行目: LED の接続されているピン (GPIO 13) を出力に設定。  
2 行目: スイッチの接続されているピン (GPIO 34) を入力に設定。 プルアップする。  
4~13 行目: while 文でスイッチがオン (値が1) の時に led を on にしている。  
  
コンパイルと実行を行う。
```
$ make

$ make flash monitor
```
