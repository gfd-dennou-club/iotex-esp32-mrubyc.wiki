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
1 led1 = Pin.new( 13, Pin::OUT )  
2   
3 while true  
4   led1.on  
5   sleep 1  
6   
7   led1.off  
8   sleep 1  
9 end  
```
1行目ではインスタンスの作成を行っています.
LEDの接続されているピン（GPIO 13）を出力に設定.  
  
3行目以下では while 分を用いて led の on of を繰り返します。  
  
コンパイルと実行を行います。
```
$ make  
$ make flash monitor  
```