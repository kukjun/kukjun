# 이국준 | AI, Data & Platform Engineer

금융 연구와 건강상담에 쓰이는 AI 에이전트, 데이터 파이프라인, 모델 서빙 환경을 개발해 왔습니다. 에이전트가 어떤 데이터를 읽고 어떤 도구를 호출했는지 추적하고, 실패한 작업을 어디서부터 다시 실행할지 설계합니다.

[기술 블로그](https://kukjun.github.io/blog/ko/) · [English blog](https://kukjun.github.io/blog/en/) · [블로그 소스](https://github.com/kukjun/blog)

## 퀀팃 · 금융 연구를 위한 AI와 데이터 플랫폼

- **AI 데이터 큐레이터** — 데이터베이스와 S3에서 샘플을 읽는 MCP 도구를 개발했습니다. 연구자가 미리 본 데이터와 실제 변환에 쓰이는 데이터가 달라지지 않도록 Apache Iceberg 테이블의 버전을 고정하고, 승인 후 전체 변환을 실행하도록 연결했습니다.
- **에이전트 평가** — 완성된 투자 전략만 채점하면 중간에 멈춘 실행이 평가에서 빠졌습니다. 실행 기록을 기준으로 실패 사례까지 포함해 평가 표본을 다시 구성했습니다. 도구 호출 규칙을 검증할 때는 앞선 대화를 고정하고 다음 한 턴만 재생하는 실험 도구를 만들었습니다.
- **Airflow 전환과 운영** — 연구팀과 같은 작업을 기존 플랫폼과 Airflow에서 나란히 실행해 로그 조회와 단계별 재시도를 검증하고 전환을 이끌었습니다. 전환 후에는 GitHub 장애에도 이미 배포한 작업이 지정된 코드 버전으로 실행되도록 S3에서 코드를 복원하는 경로를 구현했습니다.

## 사각 · 건강상담 AI와 백엔드

- **상담 에이전트** — 식단과 운동을 함께 묻는 질문에는 LangGraph로 필요한 에이전트만 병렬 실행하고 답변을 합쳤습니다. 상담 분야를 잘못 고른 경우와 사용자의 건강 상태에 맞는 답변을 주지 못한 경우를 구분해 평가했습니다.
- **LLM 서빙** — 32B급 4비트 모델로 동시 요청 수와 최대 생성 길이를 고정해 Ollama(GGUF)와 vLLM(AWQ)을 비교했습니다. 시험에서 처리량이 높고 평균 지연이 짧았던 vLLM 구성으로 이전했습니다. 생성 모델과 임베딩 서비스는 LiteLLM을 통해 한 경로로 호출하도록 연결했습니다.
- **API 운영과 결제** — 건강정보 수집 API에서 브라우저 작업을 분리하고 비동기 Playwright로 전환했습니다. 영업팀과 정기결제 절차를 설계하고 실패 알림을 구현해 모든 고객의 입금을 확인하던 업무를 실패 건 위주로 바꿨습니다.

## 오픈소스 기여

**Milvus–Haystack** · 검색할 때마다 메타데이터 조건을 바꿀 수 있도록 런타임 필터를 제안하고, dense·sparse·hybrid 검색 구현과 테스트에 기여했습니다.

[이슈 제안](https://github.com/milvus-io/milvus-haystack/issues/67) · [기여 커밋](https://github.com/milvus-io/milvus-haystack/commit/cd9fd513488ac6bf5a12f3d8f6620b4ef2608e0e) · [업스트림 병합 PR](https://github.com/milvus-io/milvus-haystack/pull/70)

## 개인 프로젝트

- **[놀러온](https://nolleoon.kukjun.com/travel)** · 여행 중 링크 하나로 모여 팀을 나누고 제비뽑기와 투표를 하는 웹앱입니다. [소스 코드](https://github.com/kukjun/nolleoon) · [MVP 검증 기록](https://github.com/kukjun/nolleoon/blob/main/docs/acceptance.md)
- **[퇴사펀치](https://toesa-punch.kukjun.com/)** · 퇴사 일정과 체크리스트를 정리하고 예상 퇴직금을 확인하는 웹앱입니다.
- **[퇴사섬](https://toesa-island.kukjun.com/)** · 퇴사를 고민할 때 감정을 돌아보고 잠시 쉬어 가는 웹앱입니다.
- **[안경벗어봐 (Glasses Off)](https://glasses-off.kukjun.com/)** · 시험장에서 AI 안경을 구별하는 관찰 게임입니다.
