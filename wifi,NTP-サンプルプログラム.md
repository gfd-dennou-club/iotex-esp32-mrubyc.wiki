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
[サンプルプログラム](https://github.com/gfd-dennou-club/iotex-esp32-mrubyc/blob/master/example/master.rb.wifi)  
  

  
コンパイルと実行を行います。
```
$ make
$ make flash monitor
```
ログに現在の New York や上海の現在時刻が表示されているのがわかると思います。