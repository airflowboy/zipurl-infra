# zipurl-infra

[zipurl](https://github.com/airflowboy/zipurl) 서비스의 인프라 저장소.
인프라 프로비저닝(IaC), 배포 구성, 설계/운영 문서를 관리한다.

## 문서

| 문서 | 설명 |
|---|---|
| [docs/project-brief.md](docs/project-brief.md) | 프로젝트 개요, 요구사항, 마일스톤 |
| [docs/adr/](docs/adr/) | Architecture Decision Records — 주요 기술 의사결정 기록 |

아키텍처 설계서와 런북은 해당 작업 진행 시 `docs/` 아래에 추가된다.

## 저장소 구조

```
docs/          설계·운영 문서 (project brief, ADR, architecture, runbook)
```

Terraform 코드, Kubernetes 매니페스트는 각 마일스톤에서 디렉토리가 추가될 때 이 표를 갱신한다.
