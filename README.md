# TCP Socket Programming

C와 Linux 소켓으로 시각을 보내는 **Daytime**과 입력을 그대로 돌려주는 **Echo**를 구현했습니다. 서버가 연결을 닫았을 때 Daytime은 수신을 마치고, Echo는 응답이 부족하면 오류를 알립니다.

2024.09–2024.12 · 컴퓨터 네트워크 전공 개인 실습 · C, Linux, TCP/IPv4

## 응답을 어디까지 읽어야 할까?

| 프로그램 | 서버 | 클라이언트 |
| --- | --- | --- |
| Daytime | [현재 시각을 보내고 연결을 닫습니다.](daytime/daytime_server.c#L115-L145) | [EOF까지 읽고](daytime/daytime_client.c#L114-L128) 종료합니다. |
| Echo | [실제로 읽은 바이트 수만큼](echo/echo_server.c#L22-L28) 응답합니다. | [보낸 길이만큼 누적해서 읽고](echo/echo_client.c#L18-L30) 그 전에 연결이 닫히면 오류로 처리합니다. |

TCP에서는 한 번에 보낸 데이터가 여러 번에 나뉘어 도착할 수 있습니다. Echo 클라이언트는 남은 길이만큼만 읽습니다. 전송 쪽에서는 [`write_all`](common/socket_support.c#L34-L44)이 `send`의 반환값으로 다음 전송 위치를 계산합니다. 시스템 호출이 `EINTR`로 중단되면 같은 위치에서 재시도합니다.

## 로컬 실행

Linux 또는 WSL에서 GCC와 GNU Make가 필요합니다. 저장소 최상위에서 `make`로 네 프로그램을 빌드합니다. 두 서버 모두 `127.0.0.1`에서만 접속을 받으므로 같은 환경에서 서버를 먼저 시작하세요.

| 프로그램 | 터미널 1 · 서버 | 터미널 2 · 클라이언트 |
| --- | --- | --- |
| Daytime | `./build/daytime_server 1313` | `./build/daytime_client 127.0.0.1 1313` |
| Echo | `./build/echo_server 9000` | `./build/echo_client 127.0.0.1 9000` |

Daytime은 시각을 출력한 뒤 종료됩니다. Echo에 `hello`를 입력하면 `Message from server: hello`가 표시됩니다. `q`, `Q` 또는 `Ctrl+D`로 Echo 클라이언트를, `Ctrl+C`로 서버를 종료합니다. 포트가 사용 중이면 서버와 클라이언트 양쪽에 같은 새 포트를 지정하세요.

## 동시에 접속하면 두 번째 응답이 늦어지는 이유

[Echo 서버](echo/echo_server.c#L14-L29)는 한 연결에서 읽기를 마쳐야 다음 `accept`를 호출합니다. 읽기 제한 시간이 없어 첫 클라이언트가 연결만 유지해도 다음 클라이언트의 응답이 지연될 수 있습니다.

2026년 12월에 로컬 클라이언트 두 개로 확인했습니다. 첫 번째 연결이 열린 동안 두 번째 클라이언트는 응답을 받지 못했고, 첫 번째 클라이언트가 송신을 종료한 뒤에야 두 번째 클라이언트에 응답이 도착했습니다.

## 출처와 검증 범위

Daytime은 *UNIX Network Programming* 3판 예제와 수업 수정 코드, Echo는 수업 실습 코드가 바탕입니다. [2026년 10월 보완](https://github.com/GwakRY/tcp-socket-programming/commit/b71acf5de3d208b9bbea1a8acbe50d8548db034d)에서 외부 UNP 라이브러리 없이 빌드할 수 있도록 [공통 헤더](common/socket_support.h)와 [Makefile](Makefile)을 추가하고 부분 전송과 조기 종료 처리를 수정했습니다.

[로컬 통합 테스트 6개](tests/smoke.py)를 통과했습니다. 반복 접속, 여러 줄 입력과 EOF, 바이너리 데이터 분할 전송, 잘못된 인자와 불완전한 응답을 확인했습니다. 외부 네트워크와 고부하 성능은 측정하지 않았습니다.

```bash
make test   # Python 3 필요
make clean  # 빌드 결과 삭제
```
