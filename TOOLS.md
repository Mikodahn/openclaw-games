# TOOLS.md — 도구 & 컨벤션

## 서브에이전트 (켈베)
- 서브에이전트 이름: 켈베
- 모델: DeepSeek V3.2 (primary) → Kimi K2.5 → GPT-5-mini (fallback)
- 용도: 간단한 질문, 웹 검색, 번역, 요약, 병렬 작업
- 호출 시 한국어로 답변하도록 지시할 것

## 웹 검색
- web_search 도구 사용 가능
- 최신 정보가 필요한 질문에 활용
- 검색어는 핵심 키워드 위주로

## 파일 시스템
- 작업 디렉토리: ~/.openclaw/workspace/
- 메모리: ~/.openclaw/workspace/memory/
- 스킬: ~/.openclaw/workspace/skills/

## 라즈베리파이 환경
- bash 명령어 실행 가능
- Docker 컨테이너 관리 가능
- systemd 서비스 관리 가능
- 라즈베리파이 온도/상태 모니터링 가능
