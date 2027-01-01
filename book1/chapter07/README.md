# 웹 서버 침투와 실행 흔적 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C07-01.txt` — Windows · PowerShell — 입력을 보내기 시작한 시각을 기록한다.
- `C07-02.txt` — Core VM · ccc 터미널 — 웹 방화벽 로그를 읽을 셸을 연다.
- `C07-03.txt` — web 컨테이너 · www-data 셸 — Command Injection 화면의 요청을 찾는다.
- `C07-04.txt` — web 컨테이너 · www-data 셸 — cat 입력을 막은 규칙과 일치한 값을 찾는다.
- `C07-05.txt` — web 컨테이너 · www-data 셸 — 업로드 요청과 파일 열람 요청을 찾는다.
- `C07-06.txt` — web 컨테이너 · www-data 셸 — PHP 파일 업로드를 막은 규칙을 찾는다.
- `C07-07.txt` — web 컨테이너 · www-data 셸 — 웹 방화벽 로그 셸을 닫는다.
- `Q07-01.txt` — Windows · Discover · wazuh-alerts-* — 두 화면의 요청이 만든 접속 로그 경보를 찾는다.
- `C07-08.txt` — Core VM · ccc 터미널 — DVWA 컨테이너의 셸을 연다.
- `C07-09.txt` — dvwa 컨테이너 · 셸 — DVWA에 도착한 요청을 확인한다.
- `C07-10.txt` — dvwa 컨테이너 · 셸 — 업로드 디렉터리에 저장된 파일을 확인한다.
- `C07-11.txt` — dvwa 컨테이너 · 셸 — 화면 7-1에서 ping 결과가 비어 있던 원인을 확인한다.
- `C07-12.txt` — dvwa 컨테이너 · 셸 — DVWA 컨테이너 셸을 닫는다.
- `Q07-02.txt` — Windows · Discover · wazuh-alerts-* — Command Injection 화면 디렉터리에서 생성된 프로세스를 찾는다.
- `Q07-03.txt` — Windows · Discover · wazuh-alerts-* — 셸이 만든 자식 프로세스만 다시 찾는다.
- `C07-13.txt` — 공격자 VM · ccc 터미널 — User-Agent에 Shellshock 형태의 문자열을 넣어 보낸다.
- `C07-14.txt` — 공격자 VM · 두 번째 터미널 — 서버가 보내는 LDAP 접속을 60초 동안 기다린다.
- `C07-15.txt` — 공격자 VM · ccc 터미널 — X-Api-Version 헤더에 Log4Shell 문자열을 넣어 보낸다.
- `C07-16.txt` — Core VM · ccc 터미널 — 웹 방화벽 로그 셸을 다시 연다.
- `C07-17.txt` — web 컨테이너 · www-data 셸 — 두 요청의 접속 로그와 Log4Shell 문자열의 기록 여부를 확인한다.
- `C07-18.txt` — web 컨테이너 · www-data 셸 — 웹 방화벽 로그 셸을 닫는다.
- `Q07-04.txt` — Windows · Discover · wazuh-alerts-* — Shellshock 요청의 경보를 찾는다.
- `Q07-05.txt` — Windows · Discover · wazuh-alerts-* — Log4Shell 문자열이 Wazuh 어디에든 남았는지 찾는다.
- `C07-19.txt` — Core VM · ccc 터미널 — DVWA 컨테이너의 셸을 연다.
- `C07-20.txt` — dvwa 컨테이너 · 셸 — 실습에서 올린 파일만 지우고 결과를 확인한다.
- `C07-21.txt` — dvwa 컨테이너 · 셸 — DVWA 컨테이너 셸을 닫는다.
- `C07-22.txt` — 공격자 VM · ccc 터미널 — 공격자 VM의 실습 디렉터리를 지운다.
