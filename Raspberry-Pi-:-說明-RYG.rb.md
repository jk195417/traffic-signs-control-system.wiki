這支程式就是我們的專題的核心，require 的函式庫有 `pi_piper`、`config`、`ibeacon`。  

1. 一開始先用 `config.rb` 讀取 `config.json`，取得紅綠黃燈的秒數與把ibeacon所需的參數傳給 `ibeacon.rb`。
2. 進入無窮迴圈，紅綠黃燈輪迴，透過 PiPiper 函式庫輸出高電位至對應燈號角位，並且輸出對應燈號的 ibeacon minor 值。
3. 捕捉 interrupt 訊號，如果程式被中斷，即將燈號電位歸零，ibeacon廣播終止。