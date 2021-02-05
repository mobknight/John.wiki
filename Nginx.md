# Examples

### 하나의 Nginx에서 여러 서버로 proxy_pass
- 아래 내용을 `conf.d/` 하위에 별도 conf 파일로 작성하고 `nginx.conf`의 `http` 블럭 안에서 include하거나, nginx.conf의 http 블럭 안에 직접 입력

nginx.conf
```
user nginx;
worker_process 1;

...

http {
  ...
  include /etc/nginx/conf.d/*.conf;
}
```

john.conf
```
upstream txten {
  server 192.168.10.125:7578 max_fails=3 fail_timeout=10s;
}

upstream uxten {
  server 192.168.10.99:7578 max_fails=3 fail_timeout=10s;
}

server {
  listen 80;
  server_name txten.kblife.co.kr;
  location / {
    proxy_pass http://txten;
  }
  access_log /var/log/nginx/t.access.log main;
}

server {
  listen 80;
  server_name uxten.kblife.co.kr;
  location / {
    proxy_pass http://uxten;
  }
  access_log /var/log/nginx/u.access.log main;
}
```

### Http to Https Redirect
301 redirect (Request를 모두 Get으로 변경함)
```
http {
  server {
    listen 80;
    return 301 https://$host$request_uri;
  }
}
```

308 redirect (Request Method 유지, Win 7 + IE일 경우 미지원)
```
    return 308 https://$host$request_uri;
```