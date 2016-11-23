# 基礎設定

設定檔放置在`/etc/apache2/apache2.conf`

~~~sh
$ sudo nano /etc/apache2/apache2.conf 
~~~

設定檔內容，把其他Directory註解掉

~~~
LoadModule passenger_module /home/pi/.rvm/gems/ruby-2.3.0/gems/passenger-5.0.30/buildout/apache2/mod_passenge$
<IfModule mod_passenger.c>
    PassengerRoot /home/pi/.rvm/gems/ruby-2.3.0/gems/passenger-5.0.30
    PassengerDefaultRuby /home/pi/.rvm/gems/ruby-2.3.0/wrappers/ruby
</IfModule>

# 把其他Directory註解掉並加上下面內容取代
<VirtualHost *:80>
    ServerName localhost

    # Tell Apache and Passenger where your app's 'public' directory is
    DocumentRoot /home/pi/Final-Project/app/public

    PassengerRuby /home/pi/.rvm/gems/ruby-2.3.0/wrappers/ruby

    # Relax Apache security settings
    <Directory /home/pi/Final-Project/app/public>
      Allow from all
      Options -MultiViews
      # Uncomment this if you're on Apache > 2.4:
      #Require all granted
    </Directory>
</VirtualHost>
~~~

設定完後執行

~~~sh
$ sudo apache2ctl restart
~~~

但是會報錯

~~~
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.0.1. Set the 'ServerName' directive globally to suppress this message
~~~

# 設定Servername

~~~sh
$ sudo nano /etc/apache2/conf-available/servername.conf
~~~

在`/etc/apache2/conf-available/servername.conf`寫入

~~~
ServerName localhost
~~~

讓apache啟用設定檔

~~~sh
$ sudo a2enconf servername
$ sudo service apache2 reload
~~~

這時候再重啟就不會報錯了

~~~sh
$ sudo apache2ctl restart
~~~
