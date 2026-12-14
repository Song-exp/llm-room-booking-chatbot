# RAG 기반 교내 공간 대여 챗봇

> 전화와 수기 장부로 처리하던 교내 공간 대여를 자동화한 LLM 챗봇. 실시간 예약 현황을 조회해 조건에 맞는 강의실을 추천하고 예약 절차를 안내한다.

| 기간 | 형태 | 내 역할 |
|---|---|---|
| 2024.09–11 | 경희대학교 × 원티드 프롬프톤 출품작 | 팀장 · 프로젝트 기획, 시스템 설계, 프롬프트 엔지니어링 |

## 문제

수동 예약은 누락과 중복이 잦았고, 사용자는 예약 가능 여부를 확인하려고 행정실에 직접 가야 했다.

## 결과

- 날짜·인원·시간을 말하면 조건에 맞는 강의실을 추천하고 예약 절차를 안내하는 챗봇을 구현했다.
- 예약 절차를 간소화해 관리자의 수기 업무 부담을 **80% 이상** 줄일 수 있음을 보였다.

## 접근 방법

1. **실시간 예약 현황 조회**: 관리자가 갱신하는 강의실 대여 시간표를 Google Sheets API로 연동했다.
2. **강의실 추천**: 사용자가 입력한 날짜·인원·시간에 맞는 강의실을 시트 데이터에서 검색(RAG)하고, 수용 인원이 가장 가까운 순서로 최대 3개 후보를 추천한다.
3. **대화 흐름 제어**: 대여할 수 없는 시간대를 요청하거나 후보 밖의 강의실을 묻는 경우에도 대응하도록 프롬프트를 설계했다.

## 기술 스택

Python · Flask · Google Sheets API · gpt-4o (원티드 LaaS API) · RAG · HTML/JS

## 폴더 구조

```
├── googlesheet_call/
│   ├── app.py            # 챗봇 웹 서버: 시트 조회 + LLM 호출
│   ├── app1.py           # 로그인 세션과 시트 기록을 붙인 버전
│   ├── templates/        # 로그인·채팅 화면
│   └── requirements.txt
├── api/index.py          # 시트 조회 API
├── app_sheet.py          # 시트 조회 API (단독 실행본)
├── excel_to_csv.ipynb    # 시간표 엑셀 → CSV 변환
└── load_sheet_api.ipynb  # 시트 API·대화 테스트
```

## 실행 방법

```bash
cd googlesheet_call
pip install -r requirements.txt
python app.py             # http://localhost:3000
```

`.env`에 `GOOGLE_SHEET_ID`, `SERVICE_ACCOUNT_KEY`(구글 서비스 계정 키), 원티드 LaaS용 `PROJECT_CODE`·`API_KEY`·`API_HASH`가 있어야 한다.

## 데이터 & 라이선스

- 강의실 시간표 데이터와 서비스 계정 키는 저장소에 포함하지 않는다.
