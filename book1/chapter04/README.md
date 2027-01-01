# 로그 수집과 탐지 규칙 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C04-01.txt` — Core VM · ccc 터미널 — 원문 수집부터 경보 색인 전송까지의 처리 상태를 읽는다.
- `C04-02.txt` — Core VM · ccc 터미널 — Wazuh Manager가 실행되는 siem 컨테이너의 셸에 들어간다.
- `C04-03.txt` — siem 컨테이너 · 셸 — 아카이브 저장, 경보 저장 기준, 규칙 디렉터리 설정을 읽는다.
- `C04-04.txt` — siem 컨테이너 · 셸 — siem 셸을 닫고 Core 호스트로 돌아온다.
- `C04-05.txt` — Core VM · ccc 터미널 — Apache 로그를 읽을 계정으로 web 컨테이너의 셸을 연다.
- `C04-06.txt` — web 컨테이너 · www-data 셸 — 새 요청이 원본 파일에 기록됐는지 확인한다.
- `C04-07.txt` — web 컨테이너 · www-data 셸 — web 셸을 닫는다.
- `C04-08.txt` — Core VM · ccc 터미널 — siem 컨테이너의 셸에 다시 들어간다.
- `C04-09.txt` — siem 컨테이너 · 셸 — 복사한 요청 식별자를 셸 변수에 넣는다.
- `C04-10.txt` — siem 컨테이너 · 셸 — 요청 식별자로 Manager 아카이브에서 이번 요청을 찾는다.
- `C04-11.txt` — siem 컨테이너 · 셸 — 2장의 404 원문을 분석 시험에 넣는다.
- `C04-12.txt` — siem 컨테이너 · 셸 — Apache 원문에서 네 필드를 꺼내는 하위 디코더를 읽는다.
- `C04-13.txt` — siem 컨테이너 · 셸 — 웹 로그 분류 규칙과 4xx 규칙의 조건을 대조한다.
- `C04-14.txt` — siem 컨테이너 · 셸 — 실습 파일 이름과 규칙 번호가 이미 쓰이고 있는지 확인한다.
- `C04-15.txt` — siem 컨테이너 · 셸 — 새 사용자 규칙 파일을 작성한다.
- `C04-16.txt` — siem 컨테이너 · 셸 — 저장한 XML을 대조하고 Manager가 읽을 권한을 설정한다.
- `C04-17.txt` — siem 컨테이너 · 셸 — 규칙과 설정의 구문 오류를 검사한다.
- `C04-18.txt` — siem 컨테이너 · 셸 — siem 셸을 닫고 Core 호스트로 돌아온다.
- `C04-19.txt` — Core VM · ccc 터미널 — siem 컨테이너를 재시작해 새 규칙을 읽게 한다.
- `C04-20.txt` — Core VM · ccc 터미널 — Manager의 시작 기록과 수집 처리 상태를 확인한다.
- `Q04-01.txt` — Windows · Discover · wazuh-alerts-* — 사용자 규칙으로 만들어진 실제 경보를 찾는다.
- `C04-21.txt` — Core VM · ccc 터미널 — 실습 규칙을 지우기 위해 siem 셸에 들어간다.
- `C04-22.txt` — siem 컨테이너 · 셸 — 지울 파일이 이번 실습 규칙인지 확인한다.
- `C04-23.txt` — siem 컨테이너 · 셸 — 확인한 실습 파일 하나를 지운다.
- `C04-24.txt` — siem 컨테이너 · 셸 — 실습 규칙을 뺀 설정의 구문을 검사한다.
- `C04-25.txt` — siem 컨테이너 · 셸 — Core 호스트로 돌아온다.
- `C04-26.txt` — Core VM · ccc 터미널 — 규칙 삭제를 적용하고 시작 상태를 확인한다.
- `Q04-02.txt` — Windows · Discover · wazuh-alerts-* — 적용 전·적용 후·복구 후 세 요청의 경보를 시간순으로 비교한다.

## 양식과 사례 자료

- `test-404.log` — 404 원문
- `test-200.log` — 200 원문
- `test-other-path.log` — 경로 뒤에 -extra를 붙인 대조용 입력
- `test-same-path-200.log` — 응답 코드를 200으로 바꾼 대조용 입력
- `test-404-result.txt` — 사용자 규칙을 저장한 뒤의 시험 결과
- `test-200-result.txt` — 사용자 규칙을 저장한 뒤의 시험 결과
- `test-other-path-result.txt` — 사용자 규칙을 저장한 뒤의 시험 결과
- `test-same-path-200-result.txt` — 사용자 규칙을 저장한 뒤의 시험 결과
- `book04_rules.xml` — 실습용 사용자 규칙
- `investigation.txt` — 조사 기록 양식
