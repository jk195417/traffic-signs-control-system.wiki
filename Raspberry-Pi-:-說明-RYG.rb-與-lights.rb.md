`lights.rb` 這支程式 require 了 `pi_piper` 函式庫，將紅綠黃三燈集合成一組燈號。

`RYG.rb` 這支程式就是我們的專題的核心，require 的函式庫有 `lights`、`config`、`ibeacon`。  

1. 一開始先用 `config.rb` 讀取 `config.json`，取得紅綠黃燈的秒數與把ibeacon所需的參數傳給 `ibeacon.rb`。
2. 進入無窮迴圈，紅綠黃燈輪迴，透過 `lights.rb` 輸出燈號，與對應燈號的 ibeacon minor 值。
3. 捕捉 interrupt 訊號，如果程式被中斷，即將燈號電位歸零，ibeacon廣播終止。