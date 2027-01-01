# 해킹과침해대응 with Wazuh 독자 공유 파일

교재 독자가 받는 파일을 이 저장소의 [Releases](https://github.com/mrgrit/hack_ir_release/releases)에 둔다. 1권의 복사용 명령과 사례 자료는 [book1](book1/)에 있다.

## 1권 예제

[book1](book1/)의 장별 디렉터리에 본문의 명령 블록과 같은 번호의 파일이 있다. 예를 들어 본문의 C02-05는 `book1/chapter02/C02-05.txt`이다.

## xOC Range Core 릴리스 파일

| 파일 | 내용 |
|---|---|
| `xocrange-core-<날짜>-<커밋>.tar.gz` | xOC Range Core 소스 스냅숏 |
| `xocrange-core-<날짜>-<커밋>.tar.gz.sha256` | 위 파일의 SHA-256 |

태그는 `core-<날짜>-<커밋 7자리>`이다. Core VM에서 받는 순서는 다음과 같다. 자세한 설명은 교재 2권 1.1절에 있다.

```bash
mkdir -p ~/xoc-release && cd ~/xoc-release
V=xocrange-core-20261205-6625b74
U=https://github.com/mrgrit/hack_ir_release/releases/download/core-20261205-6625b74
curl -fLO "$U/$V.tar.gz"
curl -fLO "$U/$V.tar.gz.sha256"
sha256sum -c "$V.tar.gz.sha256"
tar -xzf "$V.tar.gz"
sudo xoc update --source "$PWD/$V"
```

`sha256sum -c`가 `OK`를 출력하지 않으면 압축을 풀지 않는다.
