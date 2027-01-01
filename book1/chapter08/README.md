# SSH 인증 공격과 계정 권한 조사 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C08-01.txt` — 공격자 VM · ccc 터미널 — 실습 디렉터리를 만들고 시작 시각을 기록한다.
- `C08-02.txt` — 공격자 VM · ccc 터미널 — Core에서 열린 포트를 찾는다.
- `C08-03.txt` — 공격자 VM · ccc 터미널 — 두 포트의 실제 서비스와 버전을 확인한다.
- `C08-04.txt` — 공격자 VM · ccc 터미널 — 두 포트의 호스트 키 지문을 비교한다.
- `C08-05.txt` — 공격자 VM · ccc 터미널 — student 계정으로 접속을 시도한다.
- `C08-06.txt` — 공격자 VM · ccc 터미널 — admin 계정으로 시도한다.
- `C08-07.txt` — 공격자 VM · ccc 터미널 — root 계정으로 시도한다.
- `Q08-01.txt` — Windows · Discover · wazuh-alerts-* — office-pc01의 인증 경보를 찾는다.
- `C08-08.txt` — Core VM · ccc 터미널 — 진입점이 받은 2222 연결의 원래 출발지를 확인한다.
- `C08-09.txt` — 공격자 VM · ccc 터미널 — 암호 후보 20개를 파일로 만든다.
- `C08-10.txt` — 공격자 VM · ccc 터미널 — student 계정에 후보 암호를 대입한다.
- `C08-11.txt` — 공격자 VM · ccc 터미널 — hydra가 멈춘 이유를 접속으로 확인한다.
- `Q08-02.txt` — Windows · Discover · wazuh-alerts-* — office-pc01의 대입 경보를 찾는다.
- `C08-12.txt` — Core VM · ccc 터미널 — office-pc 컨테이너의 root 셸을 연다.
- `C08-13.txt` — office-pc 컨테이너 · root 셸 — 자동 차단의 실행 기록과 현재 차단 규칙을 확인한다.
- `C08-14.txt` — office-pc 컨테이너 · root 셸 — office-pc 컨테이너 셸을 닫는다.
- `C08-15.txt` — Core VM · ccc 터미널 — office-pc01의 student 암호를 확인한다.
- `C08-16.txt` — 공격자 VM · ccc 터미널 — 유출된 암호로 로그인한다.
- `C08-17.txt` — office-pc01 · student SSH 셸 — 로그인한 호스트와 계정을 확인한다.
- `Q08-03.txt` — Windows · Discover · wazuh-alerts-* — 로그인 성공 경보를 찾는다.
- `C08-18.txt` — office-pc01 · student SSH 셸 — student가 sudo로 실행할 수 있는 명령을 확인한다.
- `C08-19.txt` — office-pc01 · student SSH 셸 — sudo 규칙 파일과 SSH 서버 설정을 확인한다.
- `C08-20.txt` — office-pc01 · student SSH 셸 — 새 계정을 만들고 sudo 그룹에 추가한다.
- `Q08-04.txt` — Windows · Discover · wazuh-alerts-* — 계정 생성과 sudo 사용 경보를 찾는다.
- `Q08-05.txt` — Windows · Discover · wazuh-alerts-* — 그룹 변경의 기록을 찾는다.
- `C08-21.txt` — office-pc01 · student SSH 셸 — 만든 계정을 지우고 SSH 셸을 닫는다.
- `C08-22.txt` — 공격자 VM · ccc 터미널 — 공격자 VM의 실습 디렉터리를 지운다.
