# Mini-SIEM

## Elasticsearch 실행 안내

Elasticsearch 8.17.3을 Docker에서 단일 노드로 실행한다. AWS S3 로그 5종은 Logstash가 정규화하여 Elasticsearch로 전송한다. Elasticsearch만 기동하고 저장·검색을 확인하는 데는 AWS 자격 증명이 필요 없다.

### 1. 준비

Docker Desktop 또는 Docker Engine과 Docker Compose v2를 준비한다. Docker에 메모리를 최소 4 GB 할당한다. 아래 명령은 macOS·Linux 터미널 또는 Windows의 Git Bash를 기준으로 한다. `docker-compose.yml`이 있는 프로젝트 루트에서 실행한다.

```sh
docker compose version
docker compose config --quiet
```

Elasticsearch 이미지는 [Dockerfile](elasticsearch/Dockerfile)에서 빌드한다. [공통 인덱스 템플릿](elasticsearch/templates/mini-siem-aws-common.json)은 Compose의 `elasticsearch-init` 서비스가 읽는다.

### 2. Elasticsearch 기동 및 템플릿 등록

```sh
docker compose up -d --build --wait elasticsearch
docker compose run --rm --no-deps elasticsearch-init
curl -fsS 'http://127.0.0.1:9200/?pretty'
```

첫 명령은 이미지를 빌드하고 Elasticsearch가 헬스체크를 통과할 때까지 기다린다. 두 번째 명령은 템플릿 등록 서비스를 한 번 실행한다. `{"acknowledged":true}`가 출력되면 등록 성공이다. 마지막 명령의 `version.number`가 `8.17.3`인지 확인한다. 등록용 컨테이너는 작업을 마치면 종료된다.

맥이나 PC의 터미널에서는 `http://127.0.0.1:9200`으로 접속한다. 같은 Compose 네트워크의 Logstash와 Kibana는 `http://elasticsearch:9200`을 사용한다.

### 3. 샘플 문서 저장 및 검색

아래 명령은 로컬 검증용 인덱스에 가짜 WAF 로그 한 건을 저장한다. 테스트 인덱스 이름이 `mini-siem-waf-20*`에 맞으므로, 새로 생성될 때 등록된 템플릿이 적용된다.

```sh
curl -fsS -X PUT 'http://127.0.0.1:9200/mini-siem-waf-2099.01.01-local-test/_doc/1?refresh=true&pretty' \
  -H 'Content-Type: application/json' \
  -d '{"@timestamp":"2099-01-01T00:00:00Z","source":{"ip":"192.0.2.10"},"event":{"dataset":"aws.waf","action":"BLOCK","outcome":"failure","id":"local-test-1"}}'

curl -fsS 'http://127.0.0.1:9200/mini-siem-waf-2099.01.01-local-test/_mapping/field/source.ip?pretty'

curl -fsS -X POST 'http://127.0.0.1:9200/mini-siem-waf-2099.01.01-local-test/_search?filter_path=hits.total&pretty' \
  -H 'Content-Type: application/json' \
  -d '{"query":{"term":{"source.ip":"192.0.2.0/24"}}}'
```

매핑 조회에서 `source.ip`의 타입이 `ip`이고, 검색 응답의 `hits.total.value`가 `1`이면 검증 성공이다. 최초 저장 응답은 `created`, 같은 명령을 다시 실행하면 `updated`다. 이 테스트 인덱스는 실제 AWS 수집 건수에서 제외한다.

### 4. 실제 AWS 로그 연동

팀에서 발급한 S3 읽기 전용 자격 증명을 테스트할 셸에 설정한다. 값은 채팅, 소스 파일, `.env`, Git에 기록하지 않는다. 아래 입력 명령은 한 줄씩 실행하고, 각 프롬프트에서 해당 값을 입력한다.

```sh
printf 'AWS Access Key ID: '; IFS= read -r AWS_ACCESS_KEY_ID
printf 'AWS Secret Access Key: '; IFS= read -rs AWS_SECRET_ACCESS_KEY; printf '\n'
export AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY
```

현재 Compose는 이 두 환경 변수 값을 전달한다. 팀에서 세션 토큰이 있는 임시 자격 증명을 발급한 경우에는 담당자와 `AWS_SESSION_TOKEN` 전달 설정을 먼저 맞춘다. 자격 증명을 설정한 같은 터미널에서 실행한다.

```sh
docker compose --profile aws up -d --build logstash
docker compose --profile aws ps -a
curl -fsS 'http://127.0.0.1:9200/_cat/indices/mini-siem-*?v&h=index,docs.count&s=index'
```

Compose 의존성에 따라 **Elasticsearch 정상 기동 → 템플릿 등록 성공 → Logstash 시작** 순서로 진행된다. Logstash는 S3에서 읽은 이벤트를 정규화하여 Elasticsearch에 전송한다. 최초 수집에는 시간이 걸릴 수 있다. 인덱스가 생성되지 않으면 `docker compose --profile aws logs --tail 80 logstash`로 S3 접근 및 색인 오류를 확인한다.

| AWS 로그 | 정상 인덱스 패턴 |
|---|---|
| WAF | `mini-siem-waf-20*` |
| CloudTrail | `mini-siem-cloudtrail-20*` |
| VPC Flow | `mini-siem-vpcflow-20*` |
| Route 53 Resolver | `mini-siem-resolver-20*` |
| ALB | `mini-siem-alb-20*` |

실제 인덱스의 공통 매핑은 아래처럼 확인한다. 목록에 다섯 정상 인덱스가 있고, 필드별로 예상 타입 하나만 나오는지 확인한다. 예상 타입은 `@timestamp`가 `date`, `source.ip`가 `ip`, 나머지 네 필드가 `keyword`다.

```sh
curl -fsS 'http://127.0.0.1:9200/mini-siem-waf-20*,mini-siem-cloudtrail-20*,mini-siem-vpcflow-20*,mini-siem-resolver-20*,mini-siem-alb-20*,-mini-siem-*-local-test/_field_caps?fields=@timestamp,source.ip,event.dataset,event.action,event.outcome,event.id&include_unmapped=true&pretty'
```

Kibana 담당자는 실제 로그의 공통 시간 필드로 `@timestamp`를 사용한다. 인덱스 이름의 날짜는 이벤트 발생일 기준이다. 과거 로그를 조회할 경우 해당 날짜가 검색 범위에 포함되어야 한다.

### 5. 중지 및 다시 시작

```sh
docker compose --profile aws stop logstash elasticsearch
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY
```

`stop`은 Elasticsearch 데이터·템플릿과 Logstash의 S3 읽기 기록을 볼륨에 보존한다. `unset`은 현재 셸에 입력한 변수만 제거한다. 다시 시작할 때는 2단계 또는 4단계의 기동 명령을 사용한다. 기존 데이터를 보존해야 한다면 `down -v`를 피한다. 이 명령은 Compose 볼륨을 삭제한다.

### 확인된 범위

2026년 11월 28일에 로컬 Docker 환경에서 Elasticsearch 빌드 및 기동, 템플릿 등록, 가짜 WAF 문서의 IP 대역 검색을 확인했다. 실제 S3 로그 5종 수집과 종류별 대표 인덱스의 공통 필드 타입도 확인했다. 빈 볼륨에서의 전체 재수집과 동일 S3 객체 재처리 시 중복 방지는 별도 검증이 남아 있다.

---

# 추가 작업 내역

이하 내용은 기존 Elasticsearch 실행 안내와 별도로, 프로젝트 진행 중 변경·확인한 사항을 기록한다. 기존 본문은 수정하지 않았다.

## 1. Kibana 구축 및 대시보드

### 1.1 Kibana 실행 환경

- Kibana Docker 이미지 빌드 및 컨테이너 실행을 확인했다.
- Kibana는 로컬 `127.0.0.1:5601` 포트로 접속한다.
- Kibana 컨테이너는 Compose 네트워크에서 Elasticsearch에 `http://elasticsearch:9200`으로 연결한다.
- Elasticsearch 주소는 `ELASTICSEARCH_HOSTS` 환경 변수로 전달한다.

### 1.2 데이터 뷰 및 통합 대시보드

- AWS 로그 5종을 통합 조회하는 데이터 뷰를 구성했다.
- 인덱스 패턴은 다음과 같다.

  `mini-siem-waf-20*,mini-siem-cloudtrail-20*,mini-siem-vpcflow-20*,mini-siem-resolver-20*,mini-siem-alb-20*,-mini-siem-*-local-test`

- 시간 필드: `@timestamp`
- 통합 대시보드 이름: `Mini-SIEM (Integrated)`
- 통합 대시보드 저장을 완료했다.

### 1.3 Kibana 시각화 및 Maps

Kibana는 Elasticsearch에 저장된 AWS 로그를 검색하고 시각화하는 분석 화면으로 사용한다.

- **접속 주소:** `http://127.0.0.1:5601`
- **Elasticsearch 연결 주소:** `http://elasticsearch:9200`
- **연결 설정:** Compose 환경변수 `ELASTICSEARCH_HOSTS`로 전달한다.
- **시간 기준 필드:** `@timestamp`
- **통합 데이터 뷰:** WAF, CloudTrail, VPC Flow, Route 53 Resolver, ALB 인덱스를 하나의 데이터 뷰에서 조회하도록 구성했다.
- **테스트 인덱스 제외:** `mini-siem-*-local-test` 패턴은 실제 로그 통합 조회에서 제외한다.

통합 데이터 뷰의 인덱스 패턴은 다음과 같다.

```text
mini-siem-waf-20*,mini-siem-cloudtrail-20*,mini-siem-vpcflow-20*,mini-siem-resolver-20*,mini-siem-alb-20*,-mini-siem-*-local-test
```

통합 대시보드 이름은 **`Mini-SIEM (Integrated)`**이다. 다섯 AWS 로그 유형을 동일한 시간 범위에서 함께 살펴볼 수 있도록 구성하고 저장했다. Discover에서는 동일한 데이터 뷰와 `@timestamp`를 기준으로 실제 이벤트를 검색한다.

Maps 시각화는 IP 주소에 대응하는 지리 좌표 필드가 실제 문서에 있어야 위치를 표시할 수 있다.

- 위치 필드 후보로 `source.geo.location`을 사용한다.
- 테스트 인덱스 `mini-siem-dashboard-dev`의 좌표 포함 문서 3건으로 `geo_point` 매핑과 검색·집계 가능 여부를 확인했다.
- 실제 WAF 문서 중에는 `source.ip`와 국가 코드가 있어도 `source.geo.location`이 없는 문서가 확인됐다. 이런 문서는 좌표 기반 Maps에 표시되지 않는다.
- 따라서 테스트 인덱스에서의 검증과 실제 AWS 로그를 이용한 Maps 표시 검증은 구분한다. 실제 로그의 좌표 생성 및 지도 표시 확인은 남은 작업이다.

## 2. Logstash 및 AWS 환경변수 설정 변경

AWS 계정 ID, S3 버킷 이름, Resolver VPC ID를 파이프라인 설정 파일에 직접 기록하지 않도록 환경변수 참조 방식으로 변경했다.

### 2.1 환경변수 파일

프로젝트 루트에 로컬 설정 파일 `.env`와 예시 파일 `.env.example`을 둔다.

- `.env`: 실제 AWS 환경에 맞는 값을 저장하는 로컬 전용 파일이며 Git 제외 대상이다.
- `.env.example`: 필요한 환경변수 이름을 안내하는 예시 파일이다. 실제 자격 증명이나 인프라 식별값은 넣지 않는다.
- AWS 액세스 키와 시크릿 키는 선택 항목으로 Compose에 전달하며, 실제 값은 저장소에 포함하지 않는다.

필요한 환경변수는 다음과 같다.

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_ACCOUNT_ID`
- `S3_BUCKET_ALB`
- `S3_BUCKET_CLOUDTRAIL`
- `S3_BUCKET_RESOLVER`
- `S3_BUCKET_VPCFLOW`
- `S3_BUCKET_WAF`
- `RESOLVER_VPC_ID`

### 2.2 파이프라인 설정

다음 5개 파이프라인에서 S3 버킷 및 prefix에 사용하던 환경별 값을 환경변수 참조로 변경했다.

| 파이프라인 파일 | 버킷 환경변수 | prefix에 사용하는 환경변수 |
|---|---|---|
| `alb.conf` | `S3_BUCKET_ALB` | `AWS_ACCOUNT_ID` |
| `cloudtrail.conf` | `S3_BUCKET_CLOUDTRAIL` | `AWS_ACCOUNT_ID` |
| `resolver.conf` | `S3_BUCKET_RESOLVER` | `AWS_ACCOUNT_ID`, `RESOLVER_VPC_ID` |
| `vpcflow.conf` | `S3_BUCKET_VPCFLOW` | `AWS_ACCOUNT_ID` |
| `waf-s3.conf` | `S3_BUCKET_WAF` | `AWS_ACCOUNT_ID` |

기존 파이프라인의 나머지 처리 로직과 sincedb 설정은 이 변경의 대상이 아니다.

## 3. Docker Compose 구성 및 검증

- `docker-compose.fixed.yml`에서 누락되어 있던 `elasticsearch` 서비스 정의를 복원했다.
- Logstash가 Elasticsearch의 정상 기동을 기다리도록 Compose 의존성을 확인했다.
- 두 Compose 파일에서 Logstash에 필요한 AWS 환경변수를 전달하도록 설정했다.
- 다음 두 명령으로 Compose 구성을 검증했다.

  ```powershell
  docker compose -f docker-compose.fixed.yml config --quiet
  docker compose -f docker-compose.yml config --quiet
  ```

- 두 파일 모두 구성 검증을 통과했다.
- Logstash 설정 구문 검사도 `Configuration OK` 결과를 확인했다.
- 위 검증은 설정 파일 검사이며, 이 기록만으로 전체 환경을 새로 구성한 뒤 처음부터 재수집하는 테스트까지 완료했다고 보지는 않는다.

## 4. GitHub 공개 및 저장소 관리

프로젝트 소스는 GitHub 공개 저장소에 업로드했다.

- **저장소:** [dy2325/Mini-SIEM-Project](https://github.com/dy2325/Mini-SIEM-Project)
- **기본 브랜치:** `main`
- **Git 객체 형식:** SHA-256
- **업로드 파일:** 21개
- **업로드 확인:** 로컬 `main` 브랜치가 `origin/main`과 동기화되고 작업 트리가 깨끗한 상태임을 확인했다.

공개 저장소에 실제 자격 증명과 로컬 테스트 설정이 포함되지 않도록 `.gitignore`를 구성했다.

주요 제외 항목은 다음과 같다.

- `.env` 및 기타 `.env.*` 로컬 환경 파일
- 인증서·개인 키 파일(`*.pem`, `*.key`, `*.p12`, `*.pfx`)
- 로그·백업 파일(`*.log`, `*.bak`, `*.backup`, `*before-*`)
- Logstash sincedb 파일(`sincedb*`)
- 로컬 환경에 맞춘 테스트 파이프라인 `logstash/pipeline/waf-geoip-test.conf`

`.env.example`은 실제 자격 증명이나 인프라 식별값을 포함하지 않는 예시 파일로 저장소에 포함했다. 공개 전 파일 검사에서 AWS 액세스 키와 개인 키 패턴은 발견되지 않았으며, README의 Elasticsearch 조회 명령에서 검색된 인증정보 URL 패턴은 `@timestamp`에 의한 오탐으로 확인했다.

## 5. 남은 확인 작업

- 실제 AWS 로그에서 `source.geo.location` 좌표가 생성되는지 확인한다.
- 실제 로그를 이용한 Kibana Maps 표시를 검증한다.
- Discover에서 실제 로그 조회와 `Mini-SIEM (Integrated)` 대시보드의 통합 표시를 최종 확인한다.
- 실제 로그의 과거 날짜를 포함한 시간 범위 조회와 시각화 결과를 점검한다.
- 빈 볼륨에서의 전체 재수집과 동일 S3 객체 재처리 시 중복 방지는 별도 검증한다.

