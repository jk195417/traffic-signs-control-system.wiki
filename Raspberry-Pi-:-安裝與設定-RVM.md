參考 rvm 官網 : [https://rvm.io/](https://rvm.io/)

# Install RVM :

```sh
$ sudo apt-get update
$ sudo apt-get upgrade
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys \
$ 409B6B1796C275462A1703113804BB82D39DC0E3
$ \curl -sSL https://get.rvm.io | bash -s stable
```

成功後重開終端機

# Install Ruby 2.3 with RVM :

```sh
$ rvm install 2.3
```
會有點久，還要等下載的Ruby編譯，在 Pi 這種效能不高的微電腦上可能需要1個小時,成功後重開終端機
將 RVM 的 Ruby 2.3 設為預設使用的 Ruby

```sh
$ rvm use 2.3 --default
```

再次重開終端機，完成!