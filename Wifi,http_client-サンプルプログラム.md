## このサンプルプログラムの説明  
このサンプルプログラムではマイコンを用いてURLにアクセスし、結果がモニタに表示される  

## プロジェクトの準備  
基本的にESP-IDF環境と同じなので、ESP-IDF環境がインストールされているディレクトリ (ここでは $HOME/esp) 以下にプロジェクト用のディレクトリを作ります。GitHub から clone します。

## プログラムの書き方  
mrblib/loops/master.rb に以下のように書く。
``` ruby
1 # coding: utf-8
2 
3 WiFi.init()
4 #WiFi.setup_ent_peap("id", "ssid", "username", "password")
5 WiFi.setup_psk("ssid", "key")
6 WiFi.start()
7 
8 HTTPClient.init("http://foo.bar/)  #URL 指定
9 HTTPClient.invoke()
```
4行目で、使用するwi-fiのSSID及びパスワードをそれぞれ" "の中に入れる
8行目で、サイトのURLを(" ")の中に入れる
  
## プログラムの実行  
以下のように実行する
```
$ make 
$ make flash monitor
```
  
## プログラムの実行結果
URLにアクセスした結果としてhtml文が表示される
（例）
''' html
</html>
~中略~
</html>
'''