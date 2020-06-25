## ESP32ボードをmrubycで動かすためのチュートリアル<br>
### まず必要なものは、ESP32チップを搭載したボードです。<br>
ボードについてはGPIOのピンのが外にどのように接続されているか、<br>

UARTをPCで使用できるようにする内臓USBシリアルコンバータが含まれているか

を事前に確認しておきましょう。

### 次にmruby/c環境の作成をする

mrubyのビルドにはCRubyが必要となります。

ここでは複数のRubyをシステム内に共存させるためのツール**rbenv**を使用する。

### Rubyをインストール

rbenv をインストールする.

`$ cd $HOME 
$ git clone https://github.com/rbenv/rbenv.git $HOME/.rbenv`