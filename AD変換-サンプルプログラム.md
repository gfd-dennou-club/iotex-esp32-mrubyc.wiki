## プロジェクトの準備  
基本的に ESP-IDF 環境と同じなので, ESP-IDF 環境がインストールされているディレクトリ (ここでは $HOME/esp) 以下にプロジェクト用のディレクトリを作る. GitHub から clone する.  
```
$ cd ~/esp
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-03-adc
$ cd mrubyc-03-adc
```
  
[サンプルプログラム](https://github.com/gfd-dennou-club/iotex-esp32-mrubyc/blob/master/mrblib/loops/master.rb.adc)
  
クラスの定義は [mrblib/models/adc.rb](https://github.com/gfd-dennou-club/iotex-esp32-mrubyc/blob/master/mrblib/models/adc.rb)  
　第 1 引数: サーミスタが接続されているピンを指定。  
　第 2 引数: 計測可能範囲を 0 ~ 3.6 V に設定 (ADC::ATTEN_11DB)。  
　第 3 引数: AD 変換の解像度を 12 bit => 0 ~ 3.6 V の範囲を 0 ~ 4095 を対応させて計測 (ADC::WIDTH_12BIT)。  

コンパイルと実行を行う。  
```
$ make
$ make flash monitor
```