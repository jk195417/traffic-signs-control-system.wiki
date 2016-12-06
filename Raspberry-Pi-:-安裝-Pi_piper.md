pi_piper 的 github : [https://github.com/jwhitehorn/pi_piper](https://github.com/jwhitehorn/pi_piper)

pi_piper這支ruby lib，其實是調用 c 的 lib bcm2835 製作而成，bcm2835 可以控制 Pi 的 GPIO

# 安裝 :  
首先先下載 pi_piper gem

```sh
$ gem install pi_piper
```

# 使用方法 :

```rb
# 在 lights.rb 程式中 require 它
require 'pi_piper'
include PiPiper

# 宣告新的 GPIO pin4
pin4 = PiPiper::Pin.new(:pin => 4, :direction => :out)

# pin4 高電位
pin4.on

# pin4 低電位
pin4.off
```

這裡的 GPIO pin 角位是 Raspberry Pi 的官方 GPIO 角位 ，不是 wiringpi 的角位