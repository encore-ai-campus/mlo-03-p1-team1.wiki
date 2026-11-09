
# 시스템 아키텍처 (System Architecture)

## 1. 개요

Oddinary 서비스의 전체 시스템 구성 및 데이터 처리 흐름

- **Nginx, HAProxy, FastAPI**: 웹 서비스 및 API 요청 처리
- **MariaDB, MongoDB**: 서비스 데이터 및 이벤트 로그 저장 및 관리
- **Grafana Alloy, Loki, Prometheus, Grafana**: 로그 수집 및 모니터링

## 2. 시스템 아키텍처


<a href="https://github.com/user-attachments/assets/530fb772-7282-4c2b-9db7-f9d11290df06">
  <img src="https://github.com/user-attachments/assets/530fb772-7282-4c2b-9db7-f9d11290df06" width="900" alt="System Architecture" />
</a>

## 3. 서버 구성

### 3.1 웹 및 API 서버

| 구성 요소 | IP 주소 | 포트 | 역할 |
|---|---|---|---|
| Nginx | 192.168.0.151 | 80, 443| 프론트엔드 제공 |
| HAProxy | 192.168.0.155 | 80 | API 요청 분산 |
| FastAPI 1 | 192.168.0.156 | 8000 | API 요청 처리 |
| FastAPI 2 | 192.168.0.157 | 8000 | API 요청 처리 |

### 3.2 데이터베이스 서버

| 구성 요소 | IP 주소 | 포트 | 역할 |
|---|---|---|---|
| MariaDB Master | 192.168.0.161 | 3306 | 데이터 쓰기, Slave로 복제 |
| MariaDB Slave | 192.168.0.162 | 3306 | 데이터 읽기 |
| MongoDB | 192.168.0.170 | 27017 | 사용자 활동 데이터 저장 |

### 3.3 로그 및 모니터링

| 구성 요소 | IP 주소 | 포트 | 역할 |
|---|---|---|---|
| Grafana Alloy | - | 12345 | 로그 수집 및 메트릭 추출 |
| Loki | 192.168.0.158 | 3101 | 로그 저장 및 검색 |
| Prometheus | 192.168.0.159 | 9090 | 메트릭 수집 및 관리 |
| Grafana | 192.168.0.160 | 3000 | 모니터링 대시보드 |

## 4. 주요 데이터 처리 흐름

| 구분 | 처리 흐름 |
|---|---|
| 웹 요청 | 브라우저 → Nginx |
| API 요청 | Nginx → HAProxy → FastAPI |
| 데이터 쓰기 | FastAPI → MariaDB Master |
| 데이터 읽기 | FastAPI → MariaDB Slave |
| 데이터 복제 | MariaDB Master → Slave |
| 사용자 활동 | FastAPI → MongoDB |
| 로그 수집 | app.log → Grafana Alloy → Loki |
| 메트릭 수집 | Grafana Alloy → Prometheus |
| 모니터링 | Loki / Prometheus → Grafana |


## 5. 주요 특징 및 시스템 아키텍처 상세 설명

### 5.1 시스템 아키텍처 구성 목적

- 사용자 요청 처리, 데이터 저장, 로그 및 성능 모니터링을 역할 별로 **고려한 시스템**을 구성했습니다.
- 서버 환경에서 데이터를 저장하고 처리하여 적재하는 흐름을 구현하는 것을 목표로 했습니다.

### 5.2 프론트엔드 – React + Vite

- **React**: 컴포넌트 기반 구조로 UI를 재사용하고, 사용자 활동에 따라 동적으로 변화하는 화면을 효율적으로 구현하기 위해 선택했습니다.
- **Vite**: 빠른 개발 서버와 빌드 환경을 제공하여 프론트엔드 개발 생산성을 높이기 위해 사용했습니다.
- 빌드된 정적 파일은 **Nginx**를 통해 사용자에게 제공하도록 구성했습니다.

**React 선택 이유**

- React는 상태가 바뀌면 관련 UI를 갱신하고, 화면을 재사용할 수 있습니다. 이 특징이 로그인·취향 변경에 따른 추천 갱신과 여러 화면의 콘텐츠 카드·설문 재사용이 필요한 프로젝트에 적합해 선택했습니다.

### 5.3 백엔드 직접 호출 방식 선택

- Nginx를 통해 API를 프록시하는 대신, **클라이언트가 API 도메인으로 직접 요청하는 구조**를 선택했습니다.
- 다만 FastAPI 서버를 직접 노출하지 않고, 앞단에 HAProxy를 배치하여 API 요청을 받도록 구성했습니다.
- 이를 통해 프론트엔드와 API 요청 경로를 분리하고, **FastAPI 서버에 대한 직접 접근을 제한할 수 있는 구조**를 설계했습니다.

### 5.4 HAProxy를 이용한 FastAPI 부하 분산

- 단일 FastAPI 서버에 요청이 집중되는 문제를 완화하기 위해 **FastAPI 서버 2대와 HAProxy**를 구성했습니다.
- Round Robin 알고리즘을 적용하여 API 요청을 두 서버에 분산했습니다.
- Health Check를 통해 서버 상태를 확인하고, 한 서버에 장애가 발생해도 정상 서버로 요청을 전달할 수 있도록 구성했습니다.

<img width="696" height="113" alt="haproxy_normal" src="https://github.com/user-attachments/assets/050d9903-7a63-4119-97e1-736ba1f3206b" />

<img width="701" height="117" alt="haproxy_failover" src="https://github.com/user-attachments/assets/f994b15e-4ddb-40b7-96a5-ce5b9cd6fd8e" />

### 5.5 MariaDB Master/Slave Replication 구성

- 다중 노드 클러스터보다 구조가 단순한 **Master/Slave Replication**을 선택하여 DB 복제와 읽기·쓰기 분리를 구현하고자 했습니다.
- Master는 데이터 쓰기를, Slave는 데이터 읽기를 담당하도록 구성하여 조회 부하를 분산할 수 있도록 설계했습니다.
- 복제 구조를 통해 데이터 동기화와 읽기 부하 분산을 실습하고, 클러스터 구성에 비해 운영 복잡도를 줄이고자 했습니다.

**Master/Slave Replication 선택 이유**

- **서비스 특성**: 회원가입·결제 등 데이터 정합성이 중요한 쓰기 작업과 콘텐츠 목록·상세 조회처럼 읽기 작업이 함께 발생하는 서비스이므로, 쓰기와 읽기를 분리하는 구성이 적합하다고 판단했습니다.
- **데이터 정합성**: 쓰기 요청을 Master로 집중시켜 다중 쓰기 노드에서 발생할 수 있는 데이터 충돌을 피하고자 했습니다.
- **프로젝트 목표**: 고가용성 클러스터 구성보다는 데이터 복제 과정와 읽기 부하 분산을 직접 구현하고 검증하는 것이 프로젝트의 데이터 엔지니어링 목표에 더 적합하다고 판단했습니다.

### 5.6 MariaDB와 MongoDB를 선택한 이유

- **MariaDB**: 관계형 데이터베이스로, 회원 정보, 문화 콘텐츠, 찜, 리뷰, 주문 및 결제 등 관계가 명확하고 데이터 정합성이 중요한 정보를 저장하기에 적합합니다.
- **MongoDB**: 문서 기반 NoSQL 데이터베이스로, 행동 유형에 따라 필드가 달라질 수 있는 사용자 이벤트를 유연하게 저장할 수 있습니다.

### 5.7 통합 모니터링 환경 구성

- **Grafana Alloy**: 각 서버에서 발생하는 로그와 시스템 메트릭을 수집하고 전달합니다.
- **Loki**: 서버 및 애플리케이션 로그를 저장하고 조회합니다.
- **Prometheus**: 서버 CPU·메모리 사용량 등 시스템 성능 지표를 수집하고 저장합니다.
- **Grafana**: 로그와 메트릭을 대시보드로 시각화하여 서버 상태와 부하 변화를 확인합니다.
- 이를 통해 사용자 요청 증가에 따른 **서버 부하, API 요청 분산, DB 상태 및 오류 발생 여부**를 통합적으로 관측할 수 있도록 구성했습니다.