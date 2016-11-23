這支程式內包含了一個 `Ibeacon` Class，能夠藉由傳入的參數設定 ibeacon，並且發出command 啟動/暫停/廣播 ibeacon

# 類別結構 :

```rb
class Ibeacon
  # 類別初始化
  def initialize
    # 宣告類別實例變數，並且調用 setting method 設定變數值
  end
  # 類別實例變數
  @config       # 以下實例變數的 hash 集合
  @ble_devise   # ble_devise
  @uuid         # uuid
  @major        # major
  @minor        # minor
  @power        # power
  # 類別實例方法
  def start
    # 發出 commands 準備廣播前初始化後開始廣播
  end
  def stop
    # 發出 command 暫停廣播
  end
  def broadcast
    # 發出 command 開始廣播
  end
  def minor=(new_minor)
    # @minor 的 setter
  end
  def setting
    # @config 的 setter
  end
end
```
# 使用方法 :

在 RYG.rb 中 require 這個類別，建立一個類別實例，傳入初始化所需的 hash 設定，並且在程式內適當的調用它

```rb
ibeacon = Ibeacon.new(my_config)
ibeacon.start
ibeacon.stop
```
