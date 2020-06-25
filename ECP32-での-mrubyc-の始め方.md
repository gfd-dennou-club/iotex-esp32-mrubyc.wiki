## ESP32ボードをmrubycで動かすためのチュートリアル<br>

### まず必要なものは、ESP32チップを搭載したボードです。<br>
ボードについてはGPIOのピンのが外にどのように接続されているか、<br>
UARTをPCで使用できるようにする内臓USBシリアルコンバータが含まれているか<br>
を事前に確認しておきましょう。<br>

### 次にmruby/c環境の作成をする<br>
mrubyのビルドにはCRubyが必要となります。<br>
ここでは複数のRubyをシステム内に共存させるためのツール**rbenv**を使用する。<br>

### Rubyをインストール<br>
rbenv をインストールする.<br>

`$ cd $HOME` <br>
`$ git clone https://github.com/rbenv/rbenv.git $HOME/.rbenv`