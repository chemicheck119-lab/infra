# 케미체크119 인프라

GCP 개발 환경에서 신고 음성 API를 배포하고 고정된 평가셋으로 전사 모델을 시험하는 저장소

## 주요 구성

| 기술 | 역할 |
|:---|:---|
| Cloud Run | 백엔드 실행 계정만 호출할 수 있는 음성 API 호스팅 |
| Cloud Run Jobs | 필요할 때 CPU 평가 작업을 한 번씩 실행 |
| Cloud Storage | 접근 권한을 제한한 평가 자료 보관 |
| Artifact Registry | 배포할 컨테이너 이미지를 버전별로 보관 |
| IAM | 백엔드 실행 계정에 API 호출 권한 부여 |
| Secret Manager | 서비스 인증 정보 관리 |

## 요청 처리

![GCP에서 신고 녹음을 전사하거나 CPU 평가 작업을 수행하는 경로](docs/architecture/repository.png)

**전사 요청**　백엔드가 인증을 거쳐 비공개 Cloud Run 서비스에 녹음 파일 전송

**모델 평가**　데이터 목록을 고정한 뒤 지정한 컨테이너 이미지로 평가 작업 실행

## 측정 기록

| 개발 환경 실험 | 관찰 결과 |
|:---|:---|
| [CPU 음성 평가](https://github.com/chemicheck119-lab/infra/blob/3289d3c4663e66724d76a83a1cbe6000c011fc95/README.md#적용된-평가-증거) | 신고 음성 77건 모두 처리하는 데 45분 45초 소요 |
| [음성 API 동시 호출](docs/SPEECH_API_BURST_EVALUATION.md) | 5건씩 5회 호출해 성공 18건 기록　나머지 7건은 처리 한도에 도달해 HTTP 429 응답 |

측정 범위는 개발용 전사 API에서 수행한 시험　운영 환경의 최대 처리량은 미측정

## 운영 기록

[비공개 음성 API 배포](docs/SPEECH_API_CLOUD_RUN.md)　[Cloud SQL 점검](docs/CLOUD_SQL_HARDENING_AUDIT.md)　[이미지 정리 기준](docs/ARTIFACT_CLEANUP_AUDIT.md)　[결제 상태에 따른 서비스 가용성](docs/GCP_BILLING_AVAILABILITY_2026-09-09.md)
