+++
date = '2026-11-28T13:26:49+08:00'
draft = false
title = 'Nginx代理URL追加参数'
+++

# 适用场景

利用Nginx配置在请求的参数后面追加参数

例如：


```
#访问
http://mywebsite.com/oneapi?field=22
#实际访问
https://api.somewhere.com/?field=22&apiKey=tiger
```

# 初始配置文件

```
server {
      listen   80;
      server_name  mywebsite.com;
      location /oneapi{
        proxy_pass         https://api.somewhere.com/;
      }
    }
```

# 解决方法

```
set $delimeter "";
if ($is_args) {
    set $delimeter "&";
}
set $args $args${delimeter}apiKey=tiger;
```

经过测试，这个可以用。且$ args为空，也有效。
