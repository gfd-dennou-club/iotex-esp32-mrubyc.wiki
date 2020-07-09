### プロジェクトの準備  
基本的にESP-IDF環境と同じなので,ESP-IDF環境がインストールされているディレクトリ(ここでは $HOME/esp)以下にプロジェクト用のディレクトリを作る. GitHubからcloneする.
```
$ cd ~/esp
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-02-pwm
$ cd mrubyc-02-pwm
```
###  圧電ブザー
mrblib/loops/master.rb に以下のように書く.  
```
1 pwm0 = PWM.new( 15 )
2 
3 pwm0.freq(5000)
4 pwm0.duty(128)
```