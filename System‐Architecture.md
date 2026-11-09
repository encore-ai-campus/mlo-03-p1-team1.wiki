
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

## 5. 주요 특징

- **로드 밸런싱**: HAProxy를 통한 FastAPI 서버 2대 요청 분산
- **DB 이중화**: MariaDB Master/Slave 기반 읽기·쓰기 분리
- **이벤트 로그**: MongoDB에 원본 저장 및 FastAPI의 이벤트 로그 사용
- **통합 모니터링**: Grafana 기반 로그 및 메트릭 시각화
