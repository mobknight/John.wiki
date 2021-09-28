> from https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html

# What Is Elasticsearch
- 분산형 검색 및 분석 엔진
- 데이터 종류와 상관 없이 (structured or unstructured, numerical, geospatial) 근 실시간 검색 및 분석
- 자바로 만들어졌으며, 따라서 JVM으로 동작함

### Use cases
- 웹사이트나 앱에 검색 박스 만들기
- **로그, 메트릭, 보안 이벤트 데이터 저장 및 분석**
- 머신러닝을 통해 데이터 추세를 실시간으로 모델링
- 엘라스틱서치를 스토리지 엔진으로 사용하여 비즈니스 워크플로우 자동화 ??
- 엘라스틱서치를 GIS (Geographic Information system)으로 사용하여 공간 정보를 관리,통합,분석

# 설치/설정
## 설치

### 기본 정보
> 호환성 정보 : https://www.elastic.co/kr/support/matrix
- 대충 7.12부터는 어지간한 x86 OS 전부 호환됨
- RHEL, CentOS, Oracle Enterprise Linux, Ubuntu, SLES, openSUSE, Windows 2012~2019, Debian, Solaris(!), Amazon Linux
- 전용 호스트 사용할 것 (CPU나 메모리 개같이 처먹나봄. VM당 엘라스틱서치는 하나씩...)

### 설치 포맷
- `tar.gz` 아카이브 : 리눅스 및 맥OS용. OSS 아님. 
- `zip` 아카이브 : 윈도우용
- `deb`, `rpm`, `msi` : OS 유형별 패키지 설치파일들
- `docker` : 도커 이미지도 나옵니다 ㅎㅎ

### 디렉토리
- `$ES_HOME` : 엘라스틱서치 홈 디렉토리
- `bin` : 엘라스틱서치 노드 실행용 바이너리 파일 및 플러그인 설치용 `elasticsearch-plugin`
- `conf` : `elasticsearch.yml` 등 설정 파일
- `data` : 해당 노드에 배치된 인덱스별, 샤드별 데이터 파일
- `logs` : 로그 파일
- `plugins` : 플러그인 파일
- `repo` : 공유 파일시스템 리포지토리?

## 설정
### 설정 파일 at `$ES_HOME/config/`
- `elasticsearch.yml` : 엘라스틱서치 설정
- `jvm.options` : 엘라스틱서치 JVM 설정
- `log4j2.properties` : 엘라스틱서치 로그 설정

### `elasticsearch.yml`
- 아래와 같은 YAML 포맷
```
path:
    data: /var/lib/elasticsearch
    logs: /var/log/elasticsearch
```
