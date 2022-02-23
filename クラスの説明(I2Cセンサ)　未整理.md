# VEML6070
UV光センサ
## コンストラクタ
VEML6070.new(i2c)

* i2c : I2Cクラスのオブジェクト

example
```
i2c = I2C.new(22, 21)
veml6070 = VEML6070.new(i2c)
```
## 初期化
VEML6070.init()

example
```
veml6070.init
```
## UVデータの取得
VEML6070.get_uv()

example
```
uv = veml6070.get_uv
```
## UVデータをUVインデックスに変換
VEML6070.get_uv_index()

example
```
uv_index = veml6070.get_uv_index
```
# TMP007
非接触温度センサ
## コンストラクタ
TMP007.new(i2c)

* i2c : I2Cクラスのオブジェクト

example
```
i2c = I2C.new(22, 21)
tmp007 = TMP007.new(i2c)
```
## センサの接続と初期化
TMP007.init(samplerate)

* samplerate : サンプルレートの指定(CFG_1SAMPLE、CFG_2SAMPLE、CFG_4SAMPLE、CFG_8SAMPLE、CFG_16SAMPLE)

戻り値はtrue or false

example
```
if !tmp007.init(TMP007::CFG_16SAMPLE)
  puts "No sensor found"
else
  ...
end
```
## ダイ温度(TDIE)を取得
TMP007.read_die_temp_c()

example
```
diet = tmp007.read_die_temp_c
```
## 計測対象の温度を取得
TMP007.read_obj_temp_c()

example
```
objt = tmp007.read_obj_temp_c
```
# Si7021
温湿度センサ
## コンストラクタ
Si7021.new(i2c)

* i2c : I2C class object

example
```
i2c = I2C.new(22, 21)
si7021 = Si7021.new(i2c)
```
## 初期化とセンサの接続確認
Si7021.begin()

example
```
if !si7021.begin
  puts "Did not find Si7021 sensor!"
else
  ...
end
```
## 気温の取得
Si7021.read_temp()

example
```
temp = si7021.read_temp
```
## 湿度の取得
Si7021.read_humid()

example
```
humid = si7021.read_humid
```
## ヒーターのレベルを設定
Si7021.set_heater_level()

* level : ヒーターのレベル(ハッシュHEAT_LEVELに定義)
### HEAT_LEVEL
  HEAT_LEVEL = {"LOWEST" => 0x00,
               "LOW" => 0x01,
               "MEDIUM" => 0x02,
               "HIGH" => 0x04,
               "HIGHER" => 0x08,
               "HIGHEST" => 0x0F
              }

example
```
si7021.set_heater_level(Si7021::HEAT_LEVEL["MEDIUM"])
```
## ヒーターの起動と停止
Si7021.heater(sw)

* sw : ヒーターの起動はtrue、停止はfalse

example
```
si7021.heater(true)
si7021.heater(false)
```
## ヒーターの状態を取得
Si7021.heater_status()

example
```
si7021.heater_status ? puts("ENABLED") : puts("DISENABLE")
```