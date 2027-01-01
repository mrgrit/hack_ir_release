# 네트워크 흔적과 현재 상태 조사 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C10-01.txt` — 공격자 VM · ccc 터미널 — 창 A에서 내장 공격 단말에 접속한다.
- `C10-02.txt` — 내장 공격 단말 · student 셸 — 단말의 이름과 주소를 확인한다.
- `C10-03.txt` — 내장 공격 단말 · student 셸 — 창 A에서 실습 스크립트를 만들고 8000번 포트로 내준다.
- `C10-04.txt` — 공격자 VM · ccc 터미널 — 창 B에서 office-pc01에 로그인한다.
- `C10-05.txt` — office-pc01 · student SSH 셸 — 단말에서 스크립트를 내려받아 실행한다.
- `C10-06.txt` — office-pc01 · student SSH 셸 — 허용되지 않은 포트로 나가는 연결을 시도한다.
- `Q10-01.txt` — Windows · Discover · xoc-events-* — office-pc01에서 나간 연결의 방화벽 기록을 찾는다.
- `Q10-02.txt` — Windows · Discover · wazuh-alerts-* — 단말 주소가 명령줄에 든 프로세스를 찾는다.
- `C10-07.txt` — office-pc01 · student SSH 셸 — 4444번 포트에서 연결을 기다리는 프로세스를 띄운다.
- `Q10-03.txt` — Windows · Discover · wazuh-alerts-* — 포트 목록 변경 경보를 찾는다.
- `C10-08.txt` — Core VM · ccc 터미널 — office-pc 컨테이너의 root 셸을 연다.
- `C10-09.txt` — office-pc 컨테이너 · root 셸 — 수신 대기 포트와 프로세스를 함께 확인한다.
- `C10-10.txt` — office-pc 컨테이너 · root 셸 — office-pc 컨테이너 셸을 닫는다.
- `C10-11.txt` — Core VM · ccc 터미널 — 호스트 root로 office-pc의 네트워크 공간에서 수신 대기 포트와 프로세스를 본다.
- `C10-12.txt` — 내장 공격 단말 · student 셸 — 단말에서 office-pc01의 포트를 조사한다.
- `Q10-04.txt` — Windows · Discover · xoc-events-* — 포트 스캔이 방화벽에 남긴 차단 기록을 찾는다.
- `C10-13.txt` — office-pc01 · student SSH 셸 — office-pc01의 수신 대기 프로세스와 내려받은 파일을 지우고 나간다.
- `C10-14.txt` — 내장 공격 단말 · student 셸 — 단말의 실습 파일을 지우고 나간다.
