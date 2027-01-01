# xOC Range Core 실습 환경 준비 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다. 여러 명령을 일괄 실행하지 않는다.

- `C01-01.txt` — Core VM · ccc 터미널 — 설치한 운영체제·아키텍처와 할당한 메모리·디스크가 이 책의 기준과 같은지 확인한다.
- `C01-02.txt` — Core VM · ccc 터미널 — 브라우저와 SSH에 쓸 Core의 주소와 기본 경로를 확인한다.
- `C01-03.txt` — Windows · PowerShell — Windows PowerShell에서 Core의 터미널에 접속한다.
- `C01-04.txt` — Core VM · ccc 터미널 — Core 소스를 받을 Git을 준비한다.
- `C01-05.txt` — Core VM · ccc 터미널 — Core 저장소를 홈 디렉터리에 내려받는다.
- `C01-06.txt` — Core VM · ~/xocrange — 설치 소스를 책의 기준 커밋에 고정한다.
- `C01-07.txt` — Core VM · ~/xocrange — 실제 설치 전에 옵션과 작업 순서를 확인한다.
- `C01-08.txt` — Core VM · ~/xocrange — Core와 DVWA를 설치하고 설치기의 검사를 실행한다.
- `C01-09.txt` — Core VM · ccc 터미널 — 설치된 Core의 버전, 모듈, 서비스 상태를 확인한다.
- `C01-10.txt` — Core VM · ccc 터미널 — 공개 CA 인증서를 Windows로 옮길 수 있는 홈 디렉터리에 복사한다.
- `C01-11.txt` — Windows · PowerShell — Core의 공개 CA 인증서를 Windows로 복사하고 해시를 확인한다.
- `C01-12.txt` — Windows · PowerShell — 현재 Windows 사용자의 신뢰 목록에 Core의 CA 인증서를 등록한다.
- `C01-13.txt` — Core VM · ccc 터미널 — Core 관리 화면과 Wazuh의 접속 주소와 계정을 확인한다.
- `C01-14.txt` — Core VM · ccc 터미널 — DVWA 설치 여부와 hosts에 넣을 줄을 확인한다.
- `C01-15.txt` — Core VM · ccc 터미널 — DVWA가 없는 설치에 웹 대상을 추가한다.
- `C01-16.txt` — Windows · PowerShell — Windows가 DVWA 이름을 Core 주소로 찾는지 확인한다.
- `C01-17.txt` — Core VM · ccc 터미널 — Core 서비스와 센서의 실행, 수집과 전달 상태를 확인한다.
- `C01-18.txt` — Core VM · ccc 터미널 — 최근 웹 접속 기록이 Wazuh 처리까지 마쳤는지 확인한다.
- `C01-19.txt` — Core VM · ccc 터미널 — Core의 현재 시각과 시간 동기화 상태를 기록한다.
- `C01-20.txt` — Core VM · ccc 터미널 — 설치를 마친 Core VM을 정상 종료한다.
- `C01-21.txt` — Windows · PowerShell — Windows PowerShell에서 공격자 VM의 터미널에 접속한다.
- `C01-22.txt` — 공격자 VM · ccc 터미널 — 공격 실습에 쓸 도구를 설치한다.
- `C01-23.txt` — 공격자 VM · ccc 터미널 — 설치한 도구의 버전과 상태를 확인한다.
- `C01-24.txt` — 공격자 VM · ccc 터미널 — 공격자 VM의 시각을 확인하고 Core의 공개 CA 인증서를 가져온다.
- `C01-25.txt` — 공격자 VM · ccc 터미널 — 공격자 VM이 dvwa.xoc.range를 Core 주소로 찾게 한다.
- `C01-26.txt` — 공격자 VM · ccc 터미널 — Core CA를 공격자 VM의 시스템 신뢰 목록에 추가한다.
- `C01-27.txt` — 공격자 VM · ccc 터미널 — 이름 찾기와 인증서 검증이 함께 되는지 확인한다.

## 양식과 사례 자료

- `casebook.txt` — 사건 노트 양식
- `hosts-entry.txt` — hosts 파일에 추가할 줄
