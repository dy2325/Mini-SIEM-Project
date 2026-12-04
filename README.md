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
