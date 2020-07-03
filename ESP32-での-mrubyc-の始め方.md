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
IoTexの[mrubyc環境利用の基礎知識](http://www.gfd-dennou.org/arch/iotex/es/mrubyc_2020/lecture_mrubyc_00-basic.htm)を見ながらHello Warldを表示するプログラムを書く。   

### プロジェクトの作成　　
基本的に ESP-IDF 環境と同じなので, ESP-IDF 環境がインストールされているディレクトリ (ここでは $HOME/esp) 以下にプロジェクト用のディレクトリを作る. GitHub から clone する.
```
$ cd ~/esp  
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-00-hello-world  
$ cd mrubyc-00-hello-world  
```  
### プログラムの作成
mruby/c のコードはプロジェクトディレクトリ内の mrblib/loops 以下に置きます。  
mrblib/loops/master.rb というファイルを作成し, 以下のようなプログラムを書き込みます。  
このプログラムは 5 秒毎に "Hello World!" を延々と表示するものです。  
```
1 while true  
2   puts "Hello World!"  
3   sleep 5  
4 end  
```
### ビルドする前に
ビルドする前に、 ESP32 のデバイス名の確認を行います。  
ESP32 は /dev/tty* というデバイス名で認識されていることが一般的です。  
/dev/tty* を調べ, "USB" と付くもの or tty.<USB-Serial の型番> を探します。  
Linux の場合は /dev/ttyUSB0 となるのが一般的です。  

### ビルド  
make コマンドを用いてビルドする  
ESP32 のデバイス名を確認した後に、make コマンドを実行します。  
プロジェクトのディレクトリで最初に make コマンドを実行した時には 以下の例のように config menu が表示されます。  
TOP から Serial flasher config を選択し、"Default serial port" を先に調べたデバイス名にします。  
```
$ make  
```  
### マイコンへの書き込みと標準出力の表示  
マイコンに書き込むのは make flash コマンド、  
標準出力を表示するのは make monitor コマンドです。  
まとめて make flash monitor としても良いです。  
また、 puts や print で何らかの情報を書き出すようにしている場合は make monitor する必要があります。  
プログラムのマイコンへの書き込みが終了すれば, "Leaving...." "Hard resetting via RTS pin..." といった表示がなされます。  
プログラム中で "printf("Hello world!\n");" と書いたのを表示させたければ, make monitor する必要があります。  
monitor を終了するのは Ctrl̟+] です.