
# Security Automation

Python-based security automation and simulated firewall API integration.

## Overview

보안 이벤트 수집, 데이터 검증, 위협 탐지, 자동화 정책 판단,
모의 방화벽 API 연동 및 처리 이력 관리를 위한 개인 개발 프로젝트입니다.

시스템 설계부터 구현, 테스트 및 배포까지 단계적으로 진행하며,
각 개발 과정에서 사용한 기술의 동작 원리와 활용 방법을 학습합니다.

## Project Status

In Development

현재 초기 프로젝트 구성 및 요구사항 정의 단계입니다.

## Objectives

- Python 기반 보안 자동화 시스템 개발
- REST API 설계 및 구현
- 모의 방화벽 API 서버 및 클라이언트 개발
- 보안 이벤트 수집 및 데이터 검증
- 규칙 기반 보안 이벤트 처리
- 데이터베이스 설계 및 처리 이력 관리
- 관리자 웹 인터페이스 개발
- 머신러닝 기반 이상 탐지 기능 연구 및 구현
- 자동화 테스트 및 시스템 배포

## Planned Architecture

| Component | Description |
| :--- | :--- |
| Event Collector | 보안 이벤트 수집 |
| Data Validator | 입력 데이터 검증 |
| Detection Engine | 규칙 및 AI 기반 위협 탐지 |
| Automation Engine | 자동화 정책 판단 및 작업 처리 |
| Mock Firewall API | 모의 방화벽 API 서버 |
| API Client | 외부 API 요청 및 응답 처리 |
| Database | 이벤트 및 처리 이력 저장 |
| Dashboard | 관리자 웹 인터페이스 |

## Planned Tech Stack

| Category | Technology |
| :--- | :--- |
| Programming | Python, TypeScript |
| Backend | FastAPI |
| Frontend | React |
| Database | PostgreSQL |
| Data Analysis | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Testing | Pytest |
| Infrastructure | Linux, Docker |
| Version Control | Git, GitHub |

## Development Roadmap

- [x] Create GitHub repository
- [x] Configure .gitignore
- [ ] Define project requirements
- [ ] Design system architecture
- [ ] Configure development environment
- [ ] Implement mock firewall API
- [ ] Implement API client
- [ ] Implement authentication and authorization
- [ ] Integrate database
- [ ] Implement security automation engine
- [ ] Implement automated tests
- [ ] Develop web dashboard
- [ ] Implement security data analysis
- [ ] Research and implement anomaly detection
- [ ] Configure containerized environment
- [ ] Deploy and validate system

## Technical Documentation

프로젝트 개발 과정에서 학습한 기술 개념, 동작 원리,
실습 예제 및 문제 해결 과정은 별도의 저장소에 기록합니다.

- [Tech Notes](https://github.com/kimhm97/tech-notes)

## Scope

본 프로젝트는 독립적으로 설계 및 구현하는 개인 프로젝트입니다.

실제 방화벽 장비 대신 모의 API 서버와 가상의 테스트 데이터를
사용하며, 실제 네트워크 차단은 수행하지 않습니다.

## References

- [Python Documentation](https://docs.python.org/3/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [React Documentation](https://react.dev/)
- [Git Documentation](https://git-scm.com/doc)
