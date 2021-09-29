# 기능



# 설치/구성
## 설치 방식
- Elasticsearch와 동일하게 `tar.gz`, `zip`, `deb`, `rpm`, 도커 이미지 등을 모두 지원
- 바이너리 다운로드 및 실행 :
```
curl -O https://artifacts.elastic.co/downloads/kibana/kibana-7.15.0-linux-x86_64.tar.gz
curl https://artifacts.elastic.co/downloads/kibana/kibana-7.15.0-linux-x86_64.tar.gz.sha512 | shasum -a 512 -c - 
tar -xzf kibana-7.15.0-linux-x86_64.tar.gz
cd kibana-7.15.0-linux-x86_64/
./bin/kibana
```
바이너리로 설치한 놈은 기본적으로 foreground로 동작하며, 로그는 stdout으로 떨어짐.

## 설정
기동시 `kibana.yml` 파일에서 설정을 읽어서 적용함.
- 설치 방법에 따라 설정 파일 위치가 달라지는데, 바이너리 아카이브로 설치한 경우 `$KIBANA_HOME/config`, 패키지 매니저로 설치한 경우 `/etc/kibana`가 기본 위치임.
- 환경변수 `KBN_PATH_CONF`의 값에 따라 컨피그 파일 위치 변경 가능
- 기본적으로 `localhost:5601`로 기동되므로 해당 설정에 대한 변경 필요
- 환경변수는 ${} 문법을 통해 설정에 적용 가능

|설정|설명|디폴트 값|
|---|---|---|
|console.enabled:|콘솔 enable 여부. 변경하면 재기동시 asset을 재생성하므로 각 페이지 나오는 데 딜레이 생길 수 있음.|true
|csp.rules:|컨텐츠 보안 정책 설정이며, 디폴트 값을 유지하는 것이 권고됨.||
|csp.*_src:|각 지시자별 컨텐츠 보안 정책 소스 추가||
|csp.strict:|CSP 룰을 강제하지 않는 옛날 브라우저에서 kibana 접속을 차단함.|true|
|csp.warnLegacyBrowsers:|csp.strict가 false인 경우 동작함. 옛날 브라우저에서 접속시 경고 메시지를 띄움.|true|
|elasticsearch.hosts:|엘라스틱서치 URL|`[ "http://localhost:9200" ]`|
|elasticsearch.requestHeaderWhitelist:|키바나에서 엘라스틱서치로 보내는 HTTP 헤더 목록. 안 보내려면 []로 설정하면 되고, 이렇게 하면 키바나의 basic authentication 사용 불가|'authorization'|
|elasticsearch.*Timeout:|엘라스틱서치에서의 응답을 기다리는 시간 (밀리세컨드)|30000|
|elasticsearch.ssl.*:|엘라스틱서치 SSL 인증서 관련 설정. PEM 인코딩 된 X.509 클라이언트 인증서 사용함||
|elasticsearch.username & elasticsearch.password:|(엘라스틱서치를 basic authentication으로 사용하는 경우) 유저네임 및 패스워드||
|interpreter.enableInVisualize:|Visualize에서 번역기 사용 (?)|true|
|data.autocomplete.*:|Autocomplete 관련 설정||
|logging.*:|로깅 관련 설정||
|map.*:|Elastic Maps 관련 설정||
|migrations.*:|마이그레이션 관련 설정??||
|newsfeed.enabled:|키바나 UI 공지 센터의 뉴스피드 시스템 enable|true|
|path.data:|키바나 데이터 저장 경로 (Elasticsearch의 데이터 제외)|data|
|pid.file:|키바나 프로세스 ID 파일 경로||
|ops.interval:|시스템 및 프로세스 성능 메트릭 샘플링 인터벌 (최소 100)|5000|
|ops.cGroupOverrides.*:|cgroup 관련 설정?||
|savedObjects.maxImportExportSize:|임포트/익스포트할 수 있는 저장된 오브젝트 갯수. 메모리 저장 공간이 충분하다고 생각할 때만 올릴 것.|10000|
|savedObjects.maxIOmportPayloadBytes:|임포트 가능한 저장된 오브젝트의 최대 바이트 크기.|262314400|
|server.basePath:|앞단에 Proxy를 두는 구성인 경우, 키바나 마운트 경로(?) 지정하는 옵션. 슬래쉬(/)로 끝날 수 없음.||
|server.publicBaseUrl:|엔드유저가 키바나를 접속하는 퍼블릭 URL(?). 프로토콜, 호스트네임(as in uri), 포트(80/443이 아닌 경우), server.basePath(설정시) 포함. 슬래쉬로 끝날 수 없음||
|server.compression.enabled:|응답시 HTTP 압축 여부|true|
|server.compression.referrerWhitelist:|신뢰할 수 있는 호스트네임 목록 특정하기. 이 설정에 따라 Referer 헤더별로 HTTP 압축을 사용할지 여부를 결정하게 되며, server.compression.enabled: false인 경우 동작하지 않을 수 있음.|none|
|server.cors.*:|(experimental) CORS 허용 설정. 크로스 오리진 API 콜을 허용하고 싶으면 true로 변경.|false|
|server.securityResponseHeaders.*:|Strict-Transport-Security, X-Content-Type-Options, Permissions-Policy 등의 헤더 사용 여부||
|server.shutdownTimeout:|SIGTERM이나 SIGINT된 경우, 셧다운되기 전까지 HTTP request를 얼마나 오랫동안 처리해줄 지 설정. 이 기간 동안 새로 들어오는 리퀘스트는 503 에러로 처리됨.|30s|
|server.host:|외부 사용자 접속을 위해서는 키바나 서버의 IP나 DNS 네임으로 설정|"localhost"|
|server.keepaliveTimeout:|server.socketTimeout 카운터 재시작 전까지 추가 데이터를 기다리는 시간. (밀리세컨드)|"120000"|
|server.maxPayload:|서버로 들어오는 리퀘스트 페이로드의 최대 바이트 수.|1048576|
|server.name:|이 키바나 인스턴스를 나타내는 human-readable 이름|"your-hostname"|
|server.port:|키바나 서버 포트|5601|
|server.requestId.*:|X-Opaque-Id 헤더 관련 설정.||
|server.socketTimeout:|이거 지나면 소켓 닫음.|"120000"|
|server.ssl.*:|키바나 SSL 인증서 관련 설정. 엘라스틱서치 SSL 인증서와 사용하는 놈은 똑같은듯.||
|server.uuid:|키바나 인스턴스의 유니크 ID||
|server.xsrf.*:|크로스사이트 레퍼런스 관련 설정||
|telemetry.optIn:|텔레메트리 데이터를 엘라스틱으로 보낼지 설정. 아마 false 해야할 듯.|true|
|telemetry.enabled:|텔레메트리 enable 옵션. 끄자. 엘라스틱한테 데이터 왜 보내줌.|true|
