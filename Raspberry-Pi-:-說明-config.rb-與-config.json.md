# config.rb 模組結構 :

```rb
# 需要用到 json lib 幫我們解析 json 檔的資料
require "json"
module Config
  # 在此 block 內的成員，會變成模組的共享成員
  class << self             
    # 模組變數
    @path   # 放置要讀取的 json 檔位於電腦的哪個位置但不包含副檔名.json
    @config # 將json檔內的資料以hash存放於此變數
    # 模組方法
    def path(path)
      # @path 的 setter，並且若是找不到 檔名.json
      # 就會呼叫 get_default 方法改尋找 檔名_default.json
    end             
    def reset
      # 將 檔名.json 的內容還原成 檔名_default.json 的內容
    end
    def update
      # 將@config的值寫回 檔名.json 中
    end
    def get
      # @config 的 getter 
      # 如果 @config不存在就使用 get_default 方法的回傳值
    end
    def set(conf)
      # @config 的 setter，只會更新非空字串的值
    end
    private
    def get_default
      # 回傳檔名_default.json的值，若不存在回傳空hash
    end
  end
end
```

# config.json 資料結構 :

```json
{
  "ble_devise": "hci0",
  "uuid": "fc 00 00 ac e0 00 10 50 00 00 00 00 00 00 00 00",
  "major": "00 01",
  "minor": "00 00",
  "power": "c8",
  "Rs": "10",
  "Gs": "10",
  "Ys": "2"
}
```
- `ble_devise` 哪一個藍芽 devise
- `uuid` ibeacon UUID
- `major` ibeacon Major 
- `minor` ibeacon Minor 
- `power` ibeacon 功率 
- `Rs` 紅燈秒數  
- `Gs` 綠燈秒數
- `Ys` 黃燈秒數

# 使用方法 :

在 RYG.rb 與 app.rb 中 require 這個模組，使用此模組的第一步，設定要讀取的json檔的path

```rb
# config.json 在 app/config/config.json
# RYG.rb 與 app.rb 在app/下，所以正確的使用方法為
Config.path("./config/config")
Config.get # 可以取得 config.json 的資料內容 hash
```
