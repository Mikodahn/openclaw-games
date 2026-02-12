# Cron Tool Usage Guide

## cron.add 올바른 파라미터 형식
```json
{
  "name": "작업 이름",
  "schedule": {
    "kind": "at",
    "at": "2026-02-12T00:00:00.000Z"
  },
  "sessionTarget": "main",
  "payload": {
    "kind": "systemEvent",
    "text": "알림 메시지 내용"
  }
}
```

## 중요 사항
- schedule은 반드시 객체: `{ "kind": "at", "at": "ISO8601" }`
- payload도 반드시 객체: `{ "kind": "systemEvent", "text": "메시지" }`
- sessionTarget은 반드시 문자열: `"main"`
- 단순 문자열로 넘기면 에러 발생함
- deleteAfterRun: true 추가하면 1회 실행 후 자동 삭제
