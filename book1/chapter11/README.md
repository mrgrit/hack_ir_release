# 사건 재구성과 대응 판단 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C11-01.txt` — Core VM · ccc 터미널 — 증거 사본 디렉터리를 만들고 수집 시각을 기록한다.
- `C11-02.txt` — Core VM · ccc 터미널 — office-pc01의 인증 로그와 syslog를 복사한다.
- `C11-03.txt` — Core VM · ccc 터미널 — 웹 방화벽의 접속 로그와 오류 로그를 복사한다.
- `C11-04.txt` — Core VM · ccc 터미널 — 진입점 기록을 파일로 저장한다.
- `C11-05.txt` — Core VM · ccc 터미널 — 사본의 소유자를 바꾸고 해시 목록을 만든 뒤 검증한다.
- `C11-06.txt` — Windows · PowerShell — 사본과 해시 목록을 Windows로 복사한다.
- `C11-07.txt` — Windows · PowerShell — Windows에서 해시를 다시 계산해 목록과 비교한다.
- `C11-08.txt` — Core VM · ccc 터미널 — 사본에서 SSH 실패 수와 성공 로그인을 확인한다.
- `C11-09.txt` — Core VM · ccc 터미널 — 실패한 암호 입력을 분 단위로 센다.
- `C11-10.txt` — Core VM · ccc 터미널 — 계정을 만들고 바꾸고 지운 줄을 뽑는다.
- `C11-11.txt` — Core VM · ccc 터미널 — sudo로 root 권한을 쓴 명령을 뽑는다.
- `C11-12.txt` — Core VM · ccc 터미널 — 첫 암호 로그인의 원래 출발지를 진입점 사본에서 찾는다.
- `Q11-01.txt` — Windows · Discover · wazuh-alerts-* — 사례 B 시간 범위의 파일 변경 경보를 찾는다.
