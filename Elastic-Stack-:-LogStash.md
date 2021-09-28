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
