# 공격과 보안관제의 기초 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C02-01.txt` — Windows · PowerShell — 요청을 보낼 시각과 시간대를 기록한다.
- `C02-02.txt` — Core VM · ccc 터미널 — 실행 중인 웹 서버 컨테이너를 찾는다.
- `C02-03.txt` — Core VM · ccc 터미널 — Apache 로그를 읽을 계정으로 web 컨테이너의 셸을 연다.
- `C02-04.txt` — web 컨테이너 · www-data 셸 — 현재 계정과 읽을 로그 파일의 권한을 확인한다.
- `C02-05.txt` — web 컨테이너 · www-data 셸 — 브라우저에서 입력한 경로의 접속 기록을 찾는다.
- `C02-06.txt` — web 컨테이너 · www-data 셸 — web 컨테이너의 셸을 닫는다.
- `C02-07.txt` — web 컨테이너 · www-data 셸 — 정상 파일 요청의 응답 코드와 요청 식별자를 읽는다.

## 양식과 사례 자료

- `case-404.log` — 404 요청의 Apache 원문
- `case-404-alert.json` — 같은 요청의 Wazuh 경보
- `case-404-c1.json` — 같은 요청의 공통 이벤트
- `case-200.log` — 정상 요청의 Apache 원문
- `case-200-c1.json` — 같은 요청의 공통 이벤트
