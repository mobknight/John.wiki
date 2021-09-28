> All Guide from https://www.elastic.co/guide/index.html

> from https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html

> 한글 가이드 북 : https://esbook.kimjmin.net/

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

### 설정 방법
- 현재 동작 중인 클러스터 단위 동적 세팅은 cluster update settings API를 통해 할 수 있음.
- 로컬 노드는 엘라스틱서치가 동작하고 있지 않은 경우에 한하여 `elasticsearch.yml`을 수정하여 할 수 있음.
- 동일 설정을 여러 방식으로 할 경우, `Transient` → `Persistent` → `elasticsearch.yml` → 디폴트값 순으로 설정이 먹음.
- **`elasticsearch.yml`은 로컬 설정에만 사용하고, API를 통해서 클러스터 레벨에서 동적으로 세팅을 하는 것이 베스트라고 함. (노드별로 다르게 설정되는 것을 방지)**

### 중요 설정
- `path` : 데이터와 로그가 쌓이는 디렉토리 위치 지정
  - 필요할 경우 data 위치를 여러 개 지정 가능 (yml에서 리스트 형태로) : 7.13에서 deprecated됨. 디스크 공간이 더 필요하면 그냥 노드를 늘리세여.
- `cluster.name` : 클러스터 이름. 디폴트는 elasticsearch. 노드는 설정된 클러스터 이름 기준으로 클러스터에 붙으므로 동일한 이름을 여기저기 사용 불가.
- `node.name` : 노드 이름. 디폴트는 호스트네임이며, `elasticsearch.yml` 파일 수정을 통해 변경 가능.
- `network.host` : 기본은 루프백(127.0.0.1, [::1])이나, 한 서버에 디플로이/테스트할때 사용하는 설정임. 운영에서는 바꿔야 함.
  - :warning: 이거 바꾸는 순간 엘라스틱서치는 현재 상태가 production이라고 인식하고 설정에 문제 있으면 익셉션이 뜸.
  - https://www.elastic.co/guide/en/elasticsearch/reference/current/system-config.html#dev-vs-prod 참조
- `discovery.seed_hosts` : 다중 서버로 구성된 경우, 해당 서버들의 IP나 도메인을 입력.
  - https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-hosts-providers.html 참조
- `cluster.initial_master_nodes` : 
  - 엘라스틱서치 클러스터를 처음 실행할 경우 **cluster bootstrapping` 스텝이 실행되어 마스터가 될 수 있는 노드들을 찾으며, 이 노드들의 vote가 최초 1회 선거에 카운팅됨. (쿼럼)
  - 이걸 자동으로 하는 게 안전하지 않으므로 처음에는 이 설정을 넣어 줌. (:warning: 최초 1회 쿼럼 끝나면 빼야한다고 하는구만)
  - https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-quorums.html 참조
- 힙 사이즈는 디폴트가 자동 설정이며, 운영 환경에서는 디폴트를 권장. (번들되어 있는 JDK가 있어야 하며, 없으면 Java 14나 그 이후 버전의 JRE 필요)
- 힙 덤프는 디폴트로 데이터 디렉토리에 떨어짐. jvm.options 파일에서 `-XX:HeapDumpPath=` 값을 수정해서 바꿀 수 있음.
- 가비지콜렉션 로그는 디폴트로 최대 2GB까지 쌓이며 바꿀 수 있음. ($ES_HOME/config/jvm.options.d/gc.options를 만들고 옵션 넣어서...)
- 임시 파일 디렉토리 설정해 줘야 함. $ES_TMPDIR. 퍼미션은 600.

### 백업
- **클러스터 백업 최선의 방법은 스냅샷 남기기임**
- 파일시스템 레벨 백업한 데이터를 리스토어하는 방식은 존재하지 않음. 모든 파일을 복구한다고 해도 없어진 파일이나 데이터 inconsistency로 인한 에러가 뜰 수 있음.

### 중략
- 세부 설정은 너무 많으니 생략. 그냥 읽어보기만 할 것.
***

# Discovery and Cluster Formating
### Discovery
#### 공식문서 기준
마스터를 알 수 없을 때, 즉 하나의 노드가 방금 실행되었거나 이전 마스터에 장애가 발생했을 때 노드들이 서로를 찾는 프로세스. 마스터 노드가 발견되거나 새로운 마스터 노드가 선출될 때까지 동작함.
1. 각 노드는 seed hosts providers에 명시된 주소에 연결하고, 마스터가 될 수 있는(master-eligible) 노드인지 확인함
   - seed hosts provider는 세팅 베이스와 파일 베이스가 있으며, 세팅 베이스는 `discovery.seed_hosts` 세팅에서 리스트를 확인.
   - 파일 베이스는 `discovery.seed_providers: file` 설정이 있는 경우이며, 도커로 돌리는 등 시드 노드가 동적으로 변해야 할 때 사용함.
2. 성공하면, 리모트 노드에 자신이 알고 있는 master-eligible 노드 리스트를 전달하고, 리모트 노드도 자신이 알고 있는 리스트로 응답.
3. 리턴 온 내용을 바탕으로 새로운 노드에 연결하고 노드 리스트 전달... 반복
- 해당 노드가 master-eligible이 아닌 경우, 선출된 마스터 노드를 찾을 때까지 이 행동을 반복. 선출된 마스터 노드를 찾지 못하면 `discovery.find_peers_interval`의 설정에 따라 특정 인터벌 후 반복 (디폴트 1초)
- 해당 노드가 master-eligible인 경우, 선출된 마스터 노드를 찾거나, 혹은 선출을 완료할 수 있는 충분한 숫자의 master-eligible 노드를 찾을 때까지 이 행동을 반복.

#### 가이드북 기준
노드가 최초 실행될 때 같은 서버, 혹은 `discovery.seed_hosts`에 설정된 다른 노드들을 찾아 클러스터로 바인딩하는 과정
1. 설정에 있는 리스트 주소 순서대로 노드 있는지 확인
   - 노드가 있으면 `cluster.name` 확인하고, 일치하면 같은 클러스터로 바인딩하고 끝
   - 노드가 없거나 클러스터 이름이 일치하지 않으면 다음 주소 확인
2. 주소가 끝날 때까지 노드를 찾지 못하면 자체적으로 새로운 클러스터 시작

### 쿼럼 기반 의사결정
