# 인증서 문제
- `.pem` 포맷
- Ops Manager > TAS for VM > Networking > 도메인별 인증서 넣는 위치에 Chain 인증서 형태로 포함 (해당 도메인 인증서 + Intermediate 인증서)
- CA 인증서 넣는 란에는 루트 CA만 포함 (Mutual TLS 하는 경우에 클라이언트 인증서 확인을 위해 사용되는 것으로 추정)
- HA Proxy는 어떤 식으로든 Intermediate 인증서를 가져와서 제공하는 것으로 추정되며, GoRouter는 Chain Certificate 필수

# cf ssh 불가
- 2222 포트 허용되어 있어야 함 (cloud controller가 cf cli의 다른 통신은 80/443으로 처리하나, cf ssh는 2222 통신임)
- DNS에 `ssh.sys.도메인`을 Diego Brain IP로 등록 (DNS 등록 불가시 hosts 파일에 포함)
- cf logout / login

# API Gateway와의 C2C Networking
- cf add-network-policy를 통해 모든 컨테이너에 대해 api gateway와의 C2C 통신 정책 설정 필요
- api gateway는 p-spring-cloud-gateway-service org, 서비스별 guid를 space로 하는 위치에 gateway라는 이름의 컨테이너로 존재함
- 따라서 admin으로 로그인해서 수행 필요
```
cf service <gateway 서비스 이름> --guid
cf add-network-policy {app 이름} {gateway 서비스 이름} -s {게이트웨이 GUID} -o p-spring-cloud-gateway-service --protocol tcp --port 8080
```