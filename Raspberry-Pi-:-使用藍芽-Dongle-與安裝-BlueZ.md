# BlueZ

官方 BlueZ 安裝網址：[http://www.bluez.org/download/](http://www.bluez.org/download/)  
>我們使用的版本是 **bluez-5.40**  

下載與解壓縮

~~~sh
$ cd ~
$ wget http://www.kernel.org/pub/linux/bluetooth/bluez-5.40.tar.xz`
$ unxz bluez-5.40.tar.xz && tar xvf bluez-5.40.tar
~~~

安裝 bluez 要求的 lib

~~~sh
$ sudo apt-get update
$ sudo apt-get install -y libusb-dev libdbus-1-dev libglib2.0-dev \
$ libudev-dev libical-dev libreadline-dev
~~~

進入解完壓縮的bluez資料夾，執行安裝前的設定檔

~~~sh
$ cd bluez-5.40
$ ./configure
~~~

產生安裝檔和安裝

~~~sh
$ make
$ sudo make install
~~~

確認安裝是否完成

~~~sh
$ systemctl status bluetooth
~~~    

得到以下結果：

~~~
● bluetooth.service - Bluetooth service
   Loaded: loaded (/lib/systemd/system/bluetooth.service; enabled)
   Active: active (running) since 一 2016-09-26 15:36:03 CST; 2 weeks 1 days ago
     Docs: man:bluetoothd(8)
 Main PID: 379 (bluetoothd)
   Status: "Running"
   CGroup: /system.slice/bluetooth.service
           └─379 /usr/local/libexec/bluetooth/bluetoothd
~~~
  
Active：active 表示藍芽成功啟動

沒啟動的話會像下面這樣：

~~~
● bluetooth.service - Bluetooth service
   Loaded: loaded (/lib/systemd/system/bluetooth.service; enabled)
   Active: inactive (dead) since 二 2016-10-11 23:17:58 CST; 1s ago
     Docs: man:bluetoothd(8)
  Process: 379 ExecStart=/usr/local/libexec/bluetooth/bluetoothd \
  (code=exited, status=0/SUCCESS)
 Main PID: 379 (code=exited, status=0/SUCCESS)
   Status: "Quitting"
~~~

>統整一下藍芽開關的指令

~~~sh
# 查看狀態
$ systemctl status bluetooth

# 啟動
$ sudo systemctl start bluetooth

# 關閉
$ sudo systemctl stop bluetooth

# 重啟
$ sudo systemctl restart bluetooth
~~~

# 藍芽 dongle

將 Bluetooth4.0 USB Dongle 插上 Pi  
我們使用的是 **SeeHot 嘻哈部落V4.0 藍牙傳輸器(SBD-40)**  
官方網站：[http://www.seehot.com.tw/products-detail.php?id=120](http://www.seehot.com.tw/products-detail.php?id=120)  
購買網站：[http://24h.pchome.com.tw/prod/DGBT33-A74355576](http://24h.pchome.com.tw/prod/DGBT33-A74355576)  

將藍芽Usb插入樹莓派後，確認目前USB裝置啟動：

~~~sh
$ lsusb

# 確認藍牙啟動
$ hciconfig
~~~

會得到下面這些資訊

~~~
hci0:	Type: BR/EDR  Bus: USB
BD Address: 00:15:83:EA:D0:79  ACL MTU: 310:10  SCO MTU: 64:8
DOWN 
RX bytes:742 acl:0 sco:0 events:58 errors:0
TX bytes:1954 acl:0 sco:0 commands:58 errors:0
~~~

可以看到系統已經啟動藍牙裝置，並且命名為 **hci0**

~~~sh
# 啟動 hci0
$ sudo hciconfig hci0 up

# 輸入下列指令來查看更多hciconfig指令
$ hciconfig -h

# 關閉掃描其他裝置的功能
$ sudo hciconfig hci0 noscan

# 啟動 BLE 訊息廣播功能
$ sudo hciconfig hci0 leadv

# 發送 iBeacon 廣播
$ sudo hcitool -i hci0 cmd 0x08 0x0008 1E 02 01 1A 1A FF 4C 00 02 15 \
$ E2 C5 6D B5 DF FB 48 D2 B0 60 D0 F5 A7 10 96 E0 \
$ 00 00 00 00 C8
~~~

封包結構是由 **iBeacon Prefix**(9bytes) + **UUID**(16bytes) + **Major**(2bytes) + **Minor**(2bytes) + **Tx Power**(1byte)
  
我們試著來解讀剛剛發送的封包內容

~~~sh
$ sudo hcitool -i hci0 cmd 0x08 0x0008 1E 02 01 1A 1A FF 4C 00 02 15 \
E2 C5 6D B5 DF FB 48 D2 B0 60 D0 F5 A7 10 96 E0 \
00 00 \
00 00 \
C8
~~~

- iBeacon固定格式 `02 01 1A 1A FF 4C 00 02 15`  
- UUID : `E2 C5 6D B5 DF FB 48 D2 B0 60 D0 F5 A7 10 96 E0`  
- Major : `00 00`  
- Minor : `00 00`  
- Tx Power : `C8`

再一個例子

~~~sh
$ sudo hcitool -i hci0 cmd 0x08 0x0008 1e 02 01 1a 1a ff 4c 00 02 15 \
aa aa aa aa bb bb cc cc dd dd ee ee ee ee ee ee \
01 00 \
01 00 \
c5
~~~

- iBeacon固定格式 `02 01 1A 1A FF 4C 00 02 15`
- UUID : `aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee`   
- Major : `01 00`
- Minor : `01 00` 
- Tx Power : c5
