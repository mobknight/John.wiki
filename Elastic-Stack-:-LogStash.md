> from https://www.elastic.co/guide/en/logstash/current/index.html

## Choose Your Stash
- 분석 : Elasticsearch
- 아카이빙 : HDFS, S3
- **장기보관 로그는 S3에 이동 보관하는 방법을 사용할 수 있을 것으로 보임**

# Installing Logstash
## 버전
- Java 8, 11, 15 버전을 지원하며, OpenJDK 사용 가능. JAVA_HOME에 설정된 Java를 사용함.

## 설치
- 바이너리 다운로드 방식, 패키지 리포지토리에서 설치하는 방식 (apt, yum), 도커로 실행하는 방식이 있음.
- 농협 진행시 바이너리 다운로드를 선택하는 것이 바람직할 것으로 생각됨.
- 바이너리 다운로드시 순수 OSS 버전과 커머셜 버전이 있으니, 커머셜 버전으로 다운로드 필요
- 무료 30일 트라이얼이 있음. 지나가면 어떻게 되는지는 추가 확인필요

# 아키텍처
- 데이터 소스 → [Inputs → Filter → Outputs] → 엘라스틱서치 ([] 구간이 Logstash)
## Inputs, Filters, Outputs
### Inputs
- `file` : 유닉스에서 tail -0F 형태로 파일을 읽음
- `syslog` : 514 포트로 시스로그를 받아 RFC3164 포맷으로 파싱
- `redis` : 레디스 채널, 레디스 리스트를 둘 다 사용하여 레디스 서버에서 데이터를 읽음
- `beats` : Filebeat 등에서 읽음

### Filters
- `grok` : 텍스트 파싱 및 구조화. 가장 많이 씀. 빌트인 패턴이 있어 아마 자동으로 돌 거라고 예상됨.
- `mutate` : 이벤트 필드에 대한 변형을 가함
- `drop` : 특정 이벤트를 없애버림 (e.g. debug 이벤트 삭제)
- `clone` : 이벤트 복사
- `geoip` : IP 주소에 대한 지정학적 위치 정보를 추가

### Outputs
- `elasticsearch` : 이벤트 데이터를 엘라스틱서치로 보냄.
- `file` : 이벤트 데이터를 파일로 내림.
- `graphite`, `statsd` : 그래파이트나 statsd로 보냄

### Codecs
- Input이나 Output의 일부로 동작하는 스트림 필터
- `json`, `msgpack`, `plain`(text) 등이 있음.
- 자바 익셉션이나 파이썬 스택트레이스 등을 위한 `multiline`도 있음. 여러 줄을 한 이벤트로 처리해 줌

## 실행 방법
- 로그스태시 파이프라인에서 각 input stage는 자체 스레드를 돌림.
- input은 중앙 queue에 이벤트를 작성 (디폴트 설정으로는 in-memory이며, 디스크로 변경 가능)
- 각 파이프라인 워커 스레드는 이 queue에서 이벤트 배치를 가져가서 설정된 filter에 돌리고, 이 결과물을 output으로 돌림.
- 배치 사이즈, 파이프라인 워커 스레드 갯수는 설정 가능.
> 인풋 → 필터, 필터 → 아웃풋 사이의 queue는 인메모리로 동작하므로 로그스태시가 갑자기 꺼지면 날아감. 이걸 방지하려면 Persistent Queue를 설정해서 디스크에 기록하도록 하면 됨.

### ECS
Elastic Common Schema 참조

