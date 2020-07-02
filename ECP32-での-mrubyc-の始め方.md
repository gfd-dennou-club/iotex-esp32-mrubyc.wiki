## ESP32ボードをmrubycで動かすためのチュートリアル<br>

### まず必要なものは、ESP32チップを搭載したボードです。  
ボードについてはGPIOのピンのが外にどのように接続されているか、  
UARTをPCで使用できるようにする内臓USBシリアルコンバータが含まれているか  
を事前に確認しておきましょう。  

### 次にmruby/c環境の作成をする<br>
mrubyのビルドにはCRubyが必要となります。  
ここでは複数のRubyをシステム内に共存させるためのツール**rbenv**を使用します。  

### Rubyをインストール<br>
rbenv をインストールする.  

```
$ cd $HOME
$ git clone https://github.com/rbenv/rbenv.git $HOME/.rbenv
```

パスを通す
```
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> $HOME/.bashrc  
$ echo 'eval "$(rbenv init -)"' >> $HOME/.bashrc  
$ source .bashrc  
```
ruby-build をインストール．  
```
$ mkdir -p "$(rbenv root)"/plugins  
$ git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build  
```
Ruby 本家のページで最新版の CRuby のバージョンを確認すると、2020/03/20 時点での最新版は 2.6.5 であったので、それをインストールする。
```
$ sudo apt-get install -y libssl-dev libreadline-dev zlib1g-dev　　
$ rbenv install 2.6.5　　
```
上のコマンドで、 ruby 2.6.2pXX (2019-XX-XX revision XXXXXX) [x86_64-linux] のように出力されれば大丈夫です。  

mruby のインストール  
mruby をインストールする。現状，mruby-2.x は mruby/c には使えないので、1.4.1 をインストールする。
```
$ rbenv install mruby-1.4.1
```

## 動作確認  
[ITOC の公開しているドキュメント (ハンズオン 1)](https://www.s-itoc.jp/activity/research/mrubyc/mrubyc_tutorial/ESP32/867)  
を元にPC上でHello World を実行する。  

mruby/cはマイコンだけでなく、パソコンでも動きます。
ここでは確認のためにPC上でmruby/cを用いたプログラミングによって**Hello World!**を出力します。  
Makefileやmain.cなどがすでにできているリポジトリを用意しました。git cloneしてください。  
*git clone  
```
cd $HOME/esp  
git clone https://github.com/hasumikin/hello-mrubyc-world-posix  
cd hello-mrubyc-world-posix  
```

* Rubyプログラムを書く  
mrblib/loops/master.rb をテキストエディタで開き、以下の内容にして保存します。
```
while true  
  puts "Hello World!"  
  sleep 1  
end  
```
* ビルド、実行
```
make && ./main
```
以下の画面になれば成功です！
1秒ごとにHello　World!が出力されます！
確認出来たら**ctrl+C**でプログラムを終了しましょう。

[ITOC の公開しているドキュメント (ハンズオン 2)](https://www.s-itoc.jp/activity/research/mrubyc/mrubyc_tutorial/ESP32/873)    
を元にESP32上で動作する Hello World プログラムを作成します。