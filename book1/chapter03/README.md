# Wazuh 기본 운용 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `Q03-01.txt` — Windows · Discover · xoc-events-* — Apache 접속 로그에서 만든 공통 이벤트만 고른다.
- `Q03-02.txt` — Windows · Discover · wazuh-alerts-* — 원문을 분석한 경보 중 실습 경로를 요청한 기록을 찾는다.
- `Q03-03.txt` — Windows · Discover · xoc-events-* — 같은 Apache 요청에서 만든 공통 이벤트를 찾는다.
- `Q03-04.txt` — Windows · Discover · xoc-events-* — 두 실습 요청의 공통 이벤트를 함께 고른다.
- `Q03-05.txt` — Windows · Discover · xoc-events-* — 두 요청 중 자원을 찾지 못한 요청을 고른다.
- `Q03-06.txt` — Windows · Discover · xoc-events-* — 응답 코드가 있는 기록 중 404를 뺀다.
- `Q03-07.txt` — Windows · Discover · xoc-events-* — 공통 이벤트에 경보 필드 data.url이 있는지 확인한다.
- `Q03-08.txt` — Windows · Discover · wazuh-alerts-* — 정상 요청이 원본 분석 경보로 저장되었는지 확인한다.
- `C03-01.txt` — Core VM · ccc 터미널 — 원본을 저장할 디렉터리를 준비한다.
- `C03-02.txt` — Core VM · ccc 터미널 — 복사한 원본 참조를 셸 변수에 넣는다.
- `C03-03.txt` — Core VM · ccc 터미널 — 참조한 원본과 메타데이터를 JSON 파일로 저장한다.
- `C03-04.txt` — Windows · PowerShell — Windows에 증거 저장 디렉터리를 준비한다.
- `C03-05.txt` — Windows · PowerShell — Core의 원본 JSON을 현재 디렉터리로 복사한다.
- `C03-06.txt` — Windows · PowerShell — JSON의 참조와 원본 정보를 읽는다.
- `C03-07.txt` — Windows · PowerShell — Base64 값을 원본 바이트로 복원해 로그 파일로 저장한다.
- `C03-08.txt` — Windows · PowerShell — 복원한 파일의 크기와 SHA-256을 대조한다.

## 양식과 사례 자료

- `http404.json` — Core의 원문 조회 결과 사례
- `http404.log` — 복원한 원문 사례
- `investigation.txt` — 경보 조사 기록 양식
