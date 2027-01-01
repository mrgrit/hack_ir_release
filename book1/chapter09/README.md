# 지속성 흔적과 시스템 변경 조사 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C09-01.txt` — Core VM · ccc 터미널 — office-pc 컨테이너의 root 셸을 연다.
- `C09-02.txt` — office-pc 컨테이너 · root 셸 — 에이전트 설정에서 syscheck 부분만 출력한다.
- `C09-03.txt` — office-pc 컨테이너 · root 셸 — office-pc 컨테이너 셸을 닫는다.
- `C09-04.txt` — 공격자 VM · ccc 터미널 — 공격자 VM에서 키 쌍을 만들고 공개 키의 지문을 확인한다.
- `C09-05.txt` — 공격자 VM · ccc 터미널 — 공개 키를 office-pc01의 student 계정에 등록한다.
- `C09-06.txt` — 공격자 VM · ccc 터미널 — 암호 없이 로그인되는지 확인한다.
- `Q09-01.txt` — Windows · Discover · wazuh-alerts-* — authorized_keys의 변경 기록을 찾는다.
- `C09-07.txt` — office-pc01 · student SSH 셸 — sudo 규칙 파일을 하나 더 만든다.
- `Q09-02.txt` — Windows · Discover · wazuh-alerts-* — 새 sudo 규칙 파일의 기록을 찾는다.
- `C09-08.txt` — office-pc01 · student SSH 셸 — 5분마다 실행되는 예약 작업을 추가한다.
- `Q09-03.txt` — Windows · Discover · wazuh-alerts-* — 예약 작업 변경의 기록을 찾는다.
- `C09-09.txt` — office-pc01 · student SSH 셸 — 실행 파일 디렉터리에 새 파일을 둔다.
- `Q09-04.txt` — Windows · Discover · wazuh-alerts-* — 추가된 실행 파일의 기록을 찾는다.
- `C09-10.txt` — office-pc01 · student SSH 셸 — 계정을 만들고 sudo 그룹에 넣는다.
- `Q09-05.txt` — Windows · Discover · wazuh-alerts-* — /etc/group의 변경 내용을 찾는다.
- `C09-11.txt` — office-pc01 · student SSH 셸 — 로그 디렉터리에 파일을 만들었다가 지운다.
- `Q09-06.txt` — Windows · Discover · wazuh-alerts-* — 로그 파일의 추가·삭제 기록을 찾는다.
- `Q09-07.txt` — Windows · Discover · wazuh-alerts-* — 셸 종료 때 기록된 명령 목록을 찾는다.
- `C09-12.txt` — office-pc01 · student SSH 셸 — 지울 대상이 있는지 확인한다.
- `C09-13.txt` — office-pc01 · student SSH 셸 — 남긴 수단을 모두 지운다.
- `C09-14.txt` — office-pc01 · student SSH 셸 — 삭제 결과를 확인하고 셸을 닫는다.
- `C09-15.txt` — 공격자 VM · ccc 터미널 — 공격자 VM의 키와 실습 디렉터리를 지운다.
