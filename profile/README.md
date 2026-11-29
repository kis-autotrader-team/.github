# 📈 KIS Stock Autotrader

> **한국투자증권 Open API 기반 국내·미국주식 자동매매 Windows 프로그램** | 2인 팀 | 포트폴리오 프로젝트

내가 정한 매매 규칙을 감정 없이, 밤에도 대신 지켜 주는 자동매매 프로그램입니다.

---

## 프로젝트 개요

국내주식과 미국주식 시세를 함께 수집하고, 여러 기술적 지표를 각각 평가한 뒤 조합해서, 미리 정한 위험 한도 안에서만 주문을 실행합니다. 기능 개수보다 **밤새 돌려도 멈추지 않고 돈을 잘못 쓰지 않는 것**을 품질 기준으로 잡았습니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2주 |
| 상태 | 설계 단계 |
| 대상 | Windows PC, 한국투자증권 계좌 보유 개인투자자 |
| 저장소 | [`kis-stock-autotrader`](https://github.com/kis-autotrader-team/kis-stock-autotrader) |

### 팀 구성 및 역할

2인 팀으로 진행합니다.

| 역할 | 담당 영역 |
|---|---|
| **A · 엔진** | API 인증·시세 수집, 지표 신호 엔진, 위험 한도 가드, 주문 실행, 장애 복구 |
| **B · 제품** | GUI(대시보드·설정·로그), 설정·DB, 텔레그램 알림, 장 시간 스케줄, 배포, 테스트 자동화 |

---

## 🔗 바로가기

| 문서 | 내용 |
|---|---|
| [README (팀 규칙)](https://github.com/kis-autotrader-team/kis-stock-autotrader#readme) | 커밋·PR·주석·명세서·작업보고·비밀값 규칙 |
| [설계 정리](https://github.com/kis-autotrader-team/kis-stock-autotrader/blob/main/docs/설계_정리_송승현.md) | 클라이언트, MVP, 시나리오, 기술스택, 일정, 참고 샘플 조사 |
| [개발 환경](https://github.com/kis-autotrader-team/kis-stock-autotrader/blob/main/docs/개발환경_송승현.md) | 두 사람이 맞추는 버전, 설치 순서, 공통 코딩 규칙 |
| [역할 분담](https://github.com/kis-autotrader-team/kis-stock-autotrader/blob/main/docs/역할분담_송승현.md) | 모듈별 담당과 완료 기준, 인터페이스 합의 목록 |
| [명세서](https://github.com/kis-autotrader-team/kis-stock-autotrader/tree/main/docs/명세서) | 모듈별 입력·출력·예외 명세 |
| [작업보고](https://github.com/kis-autotrader-team/kis-stock-autotrader/tree/main/docs/작업보고) | 서로에게 남기는 작업 기록 |

---

## 📌 프로젝트 소개

미국장은 한국 시간으로 밤에 열립니다. 직장인 투자자는 매수 타이밍을 보려고 새벽까지 깨어 있거나, 지표 하나만 믿고 들어갔다가 정해 둔 손절 원칙을 감정 때문에 지키지 못합니다. 국내와 미국 계좌도 앱 두 개와 엑셀로 따로 관리합니다.

이 프로그램은 사용자가 정한 규칙을 대신 지킵니다. 수익을 대신 내 주는 도구가 아니라 **원칙을 지키게 해 주는 도구**입니다.

---

## ✨ MVP

| MVP | 내용 |
|---|---|
| **1. 통합 계좌 대시보드** | 국내·미국 잔고, 평가손익, 원화 환산 비중을 한 화면에 |
| **2. 다중 지표 합의 자동매매** | RSI, 이동평균, MACD 등이 정해 둔 개수 이상 동의할 때만 주문. 모의투자 모드가 기본 |
| **3. 위험 한도 가드 + 알림** | 일일 손실·종목 비중·손절 한도를 넘으면 주문 차단 또는 정지. 텔레그램 알림, 매매 근거 로그 |

---

## 🏗️ 시스템 구조

```
한국투자증권 Open API (REST + WebSocket, 국내·해외)
        │
        ▼
  시세 수집 ──► 지표 신호 엔진 ──► 위험 한도 가드 ──► 주문 실행
  (국내·미국)    (N개 중 M개 합의)    (통과해야만 주문)    (중복 주문 방지)
        │                                                   │
        └──────────────┬────────────────────────────────────┘
                       ▼
          SQLite (주문·체결·매매 근거)  ──►  PySide6 GUI / 텔레그램 알림
```

**설계에서 지키는 세 가지**

1. **위험 한도 가드를 거치지 않은 주문은 나갈 수 없습니다.** 코드 구조상 우회 경로를 두지 않습니다.
2. **끊겨도 다시 일어납니다.** 토큰 만료, 웹소켓 끊김, PC 재시작 뒤 자동으로 재접속하고 잔고·미체결을 다시 맞춥니다.
3. **모의투자로 먼저 검증합니다.** 국내장·미국장 연속 운영을 통과한 뒤에만 실전으로 넘어갑니다.

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|---|---|
| 언어 | Python 3.12 |
| 증권 API | 한국투자증권 Open API (REST, WebSocket) |
| 데이터·지표 | pandas, pandas-ta |
| GUI | PySide6 |
| 스케줄 | APScheduler, zoneinfo + tzdata (미국 서머타임) |
| 저장 | SQLite, SQLAlchemy |
| 알림 | Telegram Bot API |
| 보안 | keyring (Windows 자격 증명) |
| 개발 도구 | uv, Ruff, pytest, GitHub Actions |
| 배포 | PyInstaller (exe) |

---

## 🤝 협업 방식

- 모든 변경은 PR로 올리고 상대 승인 후 merge commit으로 머지합니다. `main` 직접 push는 막혀 있습니다.
- 모든 공개 함수에 docstring을 달고, 인터페이스가 바뀌면 명세서를 같은 PR에서 고칩니다.
- 작업이 끝날 때마다 작업보고를 md로 남겨 서로 확인합니다.
