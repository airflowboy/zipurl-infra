# zipurl 프로젝트 브리프

- 상태: 확정
- 날짜: 2026-06-11
- 작성: DevOps팀

## 1. 배경

신규 URL 단축 서비스 **zipurl**의 인프라 구축 업무를 DevOps팀이 담당한다.
애플리케이션은 개발팀이 소유하며([airflowboy/zipurl](https://github.com/airflowboy/zipurl)),
DevOps팀은 컨테이너화부터 클라우드 프로비저닝, CI/CD, 관측성 구축 및 운영 이관까지를 수행한다.
이 문서는 프로젝트의 요구사항, 핵심 가정, 범위, 로드맵을 합의된 형태로 기록하며,
이후 모든 설계 결정(아키텍처 설계서, ADR)의 기준이 된다.

## 2. 서비스 개요

| 항목 | 내용 |
|---|---|
| 서비스 | URL 단축 (긴 URL → 짧은 키 발급, 짧은 키 → 원본 URL 리다이렉트) |
| 핵심 API | 단축 생성 `POST /api/urls`, 리다이렉트 `GET /{key}` |
| 기술 스택 (앱) | Spring Boot, PostgreSQL — 개발팀 결정 사항 |
| 워크로드 특성 | 읽기(리다이렉트) 중심, 읽기:쓰기 ≈ 20:1 |

## 3. 요구사항 및 핵심 가정

### 3.1 트래픽

| 경로 | 피크 | 비고 |
|---|---|---|
| 리다이렉트 `GET /{key}` | **1,000 RPS** | 공개 서비스 수준 가정 |
| 단축 생성 `POST /api/urls` | **50 RPS** | 읽기:쓰기 ≈ 20:1 |

리다이렉트 1,000 RPS는 DB 단독 조회로 감당하기에 부담이 큰 수준이므로,
리다이렉트 경로의 캐시 레이어 도입 여부와 방식을 M1 아키텍처 설계에서 ADR로 결정한다.

### 3.2 SLO

| 지표 | 목표 | 비고 |
|---|---|---|
| 리다이렉트 가용성 | 99.9% | 월 허용 다운타임 약 43분 |
| 리다이렉트 지연시간 | p99 < 100ms | 캐시 히트 경로 기준 |

단축 생성 API는 리다이렉트보다 완화된 기준을 적용하며, 구체 수치는 M6 관측성 구축 시 확정한다.

### 3.3 제약 조건

| 항목 | 내용 |
|---|---|
| 예산 | 클라우드 비용 **월 5만원 이내** |
| 비용 규율 | 클라우드 리소스는 작업 세션 단위로 apply/destroy. 상시 운영 리소스 최소화 |
| 클라우드 | AWS (Terraform으로 프로비저닝) |

## 4. 범위

### In scope

- 앱 컨테이너화 (멀티스테이지 Dockerfile, 로컬 compose 환경)
- Kubernetes 기반 배포 환경 — 로컬 dev(kind), 클라우드(EKS)
- IaC — Terraform 기반 AWS 프로비저닝 (VPC, EKS, ECR, DB)
- CI/CD — GitHub Actions 빌드 + ArgoCD GitOps 배포
- 관측성 — 메트릭/로그 수집, SLO 기반 알람, 부하 테스트(k6)
- 운영 문서 — 아키텍처 설계서, ADR, 런북

### Out of scope

- 애플리케이션 기능 개발 (개발팀 소유 — 인수 시점의 MVP 기준으로 인프라 구축)
- 커스텀 도메인, 멀티 리전, DR 구성
- 사용자 인증/과금 등 서비스 확장 기능

## 5. 마일스톤

| 마일스톤 | 산출물 |
|---|---|
| M0 프로젝트 셋업 | 저장소 구성, 프로젝트 브리프 |
| M1 아키텍처 설계 | architecture.md, 핵심 ADR (오케스트레이션, DB 배치, 캐시 레이어, 환경 분리, IaC) |
| M2 워크로드 인수 & 컨테이너화 | 앱 MVP 인수, Dockerfile, compose |
| M3 K8s dev 환경 | kind 클러스터, Kustomize 오버레이 |
| M4 클라우드 프로비저닝 | Terraform AWS (VPC, EKS, ECR, DB) |
| M5 CI/CD | GitHub Actions 파이프라인, ArgoCD GitOps |
| M6 관측성 & 운영 이관 | Prometheus/Grafana/Loki, SLO 알람, k6, 런북 |

진행 상황은 [GitHub Milestones](https://github.com/airflowboy/zipurl-infra/milestones)로 추적한다.

## 6. 리스크

| 리스크 | 영향 | 대응 |
|---|---|---|
| 클라우드 비용 초과 | 예산 제약 위반 | apply/destroy 규율, 비용 알람 설정(M4) |
| 1,000 RPS 대비 DB 병목 | SLO 미달 | 캐시 레이어 설계를 M1에서 선제 결정 |
| 단일 담당자 운영 | 운영 공백 | 런북·문서화로 인수인계 가능 상태 유지(M6) |
