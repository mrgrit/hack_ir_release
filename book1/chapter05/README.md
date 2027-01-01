# 웹 입력 공격과 결과 분석 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C05-01.txt` — Windows · PowerShell — 입력을 보내기 시작한 시각을 기록한다.
- `C05-02.txt` — Core VM · ccc 터미널 — 웹 방화벽 로그를 읽을 셸을 연다.
- `C05-03.txt` — web 컨테이너 · www-data 셸 — SQL Injection 화면으로 보낸 최근 요청을 찾는다.
- `Q05-01.txt` — Windows · Discover · wazuh-alerts-* — 정상 요청이 경보가 되었는지 확인한다.
- `C05-04.txt` — web 컨테이너 · www-data 셸 — 작은따옴표가 든 두 입력의 접속 로그를 비교한다.
- `Q05-02.txt` — Windows · Discover · wazuh-alerts-* — 403을 받은 SQL 인젝션 입력의 경보를 찾는다.
- `C05-05.txt` — web 컨테이너 · www-data 셸 — OR 입력을 막은 CRS 규칙과 이상 점수를 찾는다.
- `Q05-03.txt` — Windows · Discover · wazuh-alerts-* — 한 요청의 접속 로그·오류 로그·감사 로그 경보를 모두 찾는다.
- `C05-06.txt` — web 컨테이너 · www-data 셸 — 세 XSS 입력의 접속 로그를 비교한다.
- `Q05-04.txt` — Windows · Discover · wazuh-alerts-* — XSS 입력의 경보를 찾는다.
- `C05-07.txt` — web 컨테이너 · www-data 셸 — File Inclusion 요청을 비교한다.
- `Q05-05.txt` — Windows · Discover · wazuh-alerts-* — 경로 조작 입력의 경보를 찾는다.
- `C05-08.txt` — web 컨테이너 · www-data 셸 — 웹 방화벽 로그 셸을 닫는다.
- `C05-09.txt` — Core VM · ccc 터미널 — DVWA 컨테이너의 셸을 연다.
- `C05-10.txt` — dvwa 컨테이너 · 셸 — DVWA에 도착한 실습 요청을 확인한다.
- `C05-11.txt` — dvwa 컨테이너 · 셸 — DVWA 컨테이너 셸을 닫는다.
- `C05-12.txt` — 공격자 VM · ccc 터미널 — 실습 디렉터리를 만들고 curl에 반복해서 줄 쿠키 옵션을 변수로 정한다.
- `C05-13.txt` — 공격자 VM · ccc 터미널 — 로그인 화면과 일회용 토큰을 받는다.
- `C05-14.txt` — 공격자 VM · ccc 터미널 — 토큰을 넣어 로그인한다.
- `C05-15.txt` — 공격자 VM · ccc 터미널 — 정상 입력과 UNION 입력을 보낸다.
