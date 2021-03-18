# Examples

### SSL Passthrough
- HTTP request를 받을 경우, nginx에서 TLS Termination을 수행하므로 SSL 암호화된 트래픽이 Passthrough 될 수 없음
- 따라서 stream 모듈에서 upstream 절과 server 절을 통해 아래와 같이 **TCP Loadbalancing**하는 구조 형성

```
stream {
    upstream kblife {
        server <TARGET IP #1>:443 max_fails=3 fail_timeout=10s;
        server <TARGET IP #2>:443 max_fails=3 fail_timeout=10s;
    }

    server {
        listen 443;
        proxy_pass kblife;
    }
}

http {
    server {
        listen 80;
        return 308 https://$host$request_uri;
        client_header_buffer_size 64k;
        large_client_header_buffers 4 64;
        client_max_body_size 5m;
    }
}
```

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

### connect() failed (No route to host)
```
[error] 77#0: *856 connect() failed (113: No route to host) while connecting to upstream, client: 10.255.104.23, server: , request: "GET / HTTP/1.1"...
```
- NGINX는 DNS resolution을 nginx.conf 로드시(기동/재기동)에만 수행. 요청이 있을 때마다 수행하지 않음.
- AWS ELB 사용시나 TAS for VM (CloudFoundry)의 컨테이너 네트워킹 사용시 등 IP 변경이 잦은 경우 상기한 문제 발생 (브라우저에서는 502 bad gateway)
- nginx를 재기동(혹은 nginx 컨테이너를 재기동)하면 DNS resolution을 다시 수행하므로 문제가 일시적으로 해결되나, 영구적인 해결책은 아님
- 아래 설정을 통해 nginx에서 request시마다 DNS resolution 수행하도록 변경해야 함

nginx.conf
```
server {
    ...
    resolver 127.0.0.1 valid=10s;
    set $backend "http://dynamic.example.com:80";
    proxy_pass $backend;
    ...
}
```

- `resolver`는 DNS 서버 IP를 입력 (default로 UDP 53번 포트 사용)
- `resolver`의 `valid` 패러미터는 해당 DNS 서버의 TTL (Time to Live)보다 낮게 설정하여, DNS의 IP가 변경되어도 문제가 없도록 설정
- `set`을 통해 변수로 선언하고 `proxy_pass`할 경우에는 해당 DNS를 lookup함
- `rewrite`와 변수 동시 사용으로 인해 `invalid URL prefix` 에러 발생시 아래 설정 형태로 적용
```
location /some/path/ {
  resolver        1.2.3.4;
  set $proxy_root  "other.host/foo";
  if ($request_uri ~* "/some/path(/.*$)") {
      set  $path_remainder  $1;
  }
  proxy_pass       http://$proxy_root$path_remainder;
}
```