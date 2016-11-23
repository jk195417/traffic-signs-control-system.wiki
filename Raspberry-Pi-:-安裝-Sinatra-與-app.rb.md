# 安裝 :  
首先先安裝Sinatra

```sh
$ gem install sinatra
```
# 使用方法 :  
接著在 app.rb 中 require 它

```ruby
require 'sinatra'

get 'some/path' do
    # something
end
```

接著設定我們能夠接受的路由路徑

```rb
get '/' do
end

get '/start' do
end

get '/stop' do
end

get '/restart' do
end

get '/config' do
end

post '/config' do
end

get '/config/default' do
end
```
並在do end中執行當路由匹配時想執行的程式