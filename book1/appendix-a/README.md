# 설치 상세와 문제 해결 복사용 입력

입력 위치와 선행 조건은 같은 번호의 본문을 따른다.

- `CA-01.txt` — Core VM · VMware 콘솔 — 설치된 운영체제와 이름·주소를 확인한다.
- `CA-02.txt` — Core VM · VMware 콘솔 — / 파티션이 가상 디스크 전체를 쓰는지 확인한다.
- `CA-03.txt` — Core VM · VMware 콘솔 — 볼륨 그룹의 남은 공간을 / 파티션에 더한다.
- `CA-04.txt` — Core VM · VMware 콘솔 — 현재 네트워크 설정 파일을 확인한다.
- `CA-05.txt` — Core VM · VMware 콘솔 — 설정을 백업하고 고친 뒤 시험 적용한다.
- `CA-06.txt` — Core VM · VMware 콘솔 — Core의 Ed25519 호스트 키 지문을 출력한다.
- `CA-07.txt` — 공격자 VM · ccc 터미널 — 공격자 VM의 이름·주소와 Core까지의 연결을 확인한다.
- `CA-08.txt` — Core VM · ccc 터미널 — 최근 설치 기록의 마지막 부분을 확인한다.
- `CA-09.txt` — 공격자 VM · ccc 터미널 — 공격자 VM에서 웹 경로 전체가 동작하는지 확인한다.
- `CA-10.txt` — Core VM · ccc 터미널 — 수집 상태와 대기 중인 기록 수를 확인한다.
