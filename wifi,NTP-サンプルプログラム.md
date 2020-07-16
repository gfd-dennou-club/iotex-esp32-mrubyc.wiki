### はじめに  
wifi接続して、時刻をNTPで取得する。得られた時刻でRTCを初期化し、LCDに時刻表示を行う。

### プロジェクトの準備  
基本的にESP-IDF環境と同じなので、ESP-IDF環境がインストールされているディレクトリ（ここでは$HOMR/esp）以下にプロジェクト用のディレクトリを作る。GitHubからcloneする。  
```
$ cd ~/esp
$ git clone https://github.com/gfd-dennou-club/iotex-esp32-mrubyc.git mrubyc-05-wifi
$ cd mrubyc-05-wifi
```