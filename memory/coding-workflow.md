# 코딩 워크플로우 가이드

## 개요
코딩 요청이 들어오면 Codex CLI로 직접 처리한다.

## Codex CLI 사용법
작업 디렉토리: ~/test-codex (GitHub: Mikodahn/test-codex)

### 코드 수정 + 테스트 + PR
```bash
cd ~/test-codex && git checkout master && git pull
codex exec '작업 내용. Then create branch feature/브랜치명, commit, and push to origin' --sandbox danger-full-access
gh pr create --title "PR 제목" --body "설명" --base master
```

## 중요 사항
- Codex는 GPT-5.3-Codex 모델 사용 (코딩+테스트+Git 한번에 처리)
- sandbox는 항상 danger-full-access (Pi에서 landlock 미지원)
- Codex가 코딩, Grok은 일반 대화/지시 담당
