# 스레드 풀 수식 계산 서버 (G1HW3)

데이터통신 수업 팀 과제 · 3인 · 2024.10 · Python, TCP 소켓, 멀티스레드

클라이언트 4개가 각자 1,000개씩 보내는 사칙연산 수식을 서버가 스레드 풀로 나눠 계산해 돌려주는 프로그램입니다. 서버는 수식을 파싱 트리로 바꿔 연산자 우선순위대로 계산합니다.

데이터통신 과제 시리즈: [캐시 서버 파일 전송 (G1HW2)](https://github.com/1eodran/cache-file-server-G1HW2) · **스레드 풀 수식 계산 서버 (G1HW3)** · [청크 기반 파일 전송 (G1HW4)](https://github.com/1eodran/chunk-file-transfer-G1HW4)

[역할](#역할) · [구조](#구조) · [구현 내용](#구현-내용) · [실행 방법](#실행-방법) · [실행 결과](#실행-결과) · [한계](#한계)

## 역할

| | 이름 | 담당 |
| :---: | --- | --- |
| <a href="https://github.com/1eodran"><img src="https://github.com/1eodran.png?size=120" width="60" alt="권수현"></a> | 권수현 ([1eodran](https://github.com/1eodran)) | 서버 스레드 알고리즘, 재전송 알고리즘, 로그 작성, 디버깅 |
| <a href="https://github.com/skaxodls"><img src="https://github.com/skaxodls.png?size=120" width="60" alt="남태인"></a> | 남태인 ([skaxodls](https://github.com/skaxodls)) | 코드 작성, 오류 해결, README 작성 |
| <a href="https://github.com/mino0427"><img src="https://github.com/mino0427.png?size=120" width="60" alt="안민호"></a> | 안민호 ([mino0427](https://github.com/mino0427)) | 파싱 트리, 수식 파일 읽기, 오류 해결, README 작성 |

원본 저장소: [mino0427/G1HW3](https://github.com/mino0427/G1HW3)

## 구조

```mermaid
flowchart LR
    C["클라이언트 4개<br/>수식 1,000개씩"]
    subgraph S["서버 (Google Cloud)"]
        W["waiting 스레드<br/>클라이언트마다 1개"]
        WQ[("대기 큐")]
        M["management 스레드<br/>1개"]
        CQ[("계산 큐")]
        K["calc 스레드 풀<br/>10개"]
        RQ[("결과 큐")]
    end
    C -->|"SEND:순번:수식"| W
    W --> WQ --> M --> CQ --> K --> RQ --> M
    M -->|"계산 결과"| C
```

## 구현 내용

### 스레드 역할 분리

| 스레드 | 하는 일 |
| --- | --- |
| waiting | 수식을 받아 대기 큐에 넣고, 빠진 순번이 있으면 재전송을 요청 |
| management | 대기 큐의 수식을 들어온 순서대로 계산 큐에 넘기고, 결과 큐의 값을 클라이언트에 전송 |
| calc | 계산 큐에서 수식을 하나씩 가져와 계산하고 결과 큐에 저장 |

스레드끼리는 큐로만 데이터를 주고받습니다. 파이썬 `queue.Queue`가 내부에서 잠금을 처리해 여러 스레드가 함께 써도 안전합니다.

### 파싱 트리 계산

연산자와 피연산자를 스택 두 개로 나눠 담으며 트리를 만들고, 아래에서 위로 재귀 계산합니다. 곱셈과 나눗셈이 덧셈과 뺄셈보다 먼저 묶이고 괄호도 처리합니다.

### 재전송

수식마다 순번을 붙여 보냅니다. 서버는 지금까지 받은 개수와 순번이 다르면 `FAILED:순번`을 보내고, 클라이언트는 그 수식을 재전송 큐에 넣어 다음 수식보다 먼저 보냅니다.

## 실행 방법

Python 3만 있으면 됩니다. 과제에서는 서버를 Google Cloud(Debian, e2-micro)에, 클라이언트 4개를 로컬 PC에서 실행했습니다.

1. 서버가 다른 컴퓨터에 있으면 `client.py`의 `start_client(host=...)`를 서버 주소로 바꿉니다. 기본값은 `127.0.0.1`입니다.
2. 서버를 실행합니다.

   ```bash
   python server.py
   ```

3. 터미널 4개에서 클라이언트를 하나씩 실행합니다. 4개가 모두 연결되면 계산이 시작됩니다.

   ```bash
   python client.py
   ```

접속한 순서대로 `Expression1.txt`부터 `Expression4.txt`까지 하나씩 맡습니다. 로그 메시지 설명은 [AllDefinedLogs.txt](AllDefinedLogs.txt)에 있습니다.

## 실행 결과

한 PC에서 서버와 클라이언트 4개를 다시 실행해 확인했습니다(2026.12).

| 확인 | 결과 |
| --- | --- |
| 받은 결과 | 클라이언트 4개 모두 1,000개 |
| 계산값 | 수식 4,000개를 파이썬 계산값과 비교해 모두 일치 |
| 종료 | 서버와 클라이언트 모두 정상 종료 |

## 폴더 구성

| 위치 | 내용 |
| --- | --- |
| `server.py`, `client.py`, `Expression*.txt` | 제출한 코드와 수식 파일 |
| `logs/` | 과제 때 실행한 로그 |
| `dev/` | 개발 중 팀원별로 작업한 코드 |
| `HW3description.pdf` | 과제 설명서 |

## 한계

- **메시지 합쳐짐:** 서버가 `recv` 한 번을 메시지 하나로 처리합니다. 실제 네트워크에서는 메시지가 붙어 와 재전송이 필요했고, 과제 로그에는 클라이언트마다 250~270번의 재전송이 남아 있습니다. 클라이언트처럼 줄바꿈 단위로 나눠 읽으면 줄일 수 있습니다.
- **과제 조건과 다른 부분:** 계산 스레드는 200개 대신 10개를 쓰고, 대기 큐의 30개 제한과 가상 시스템 클락은 제출 코드에 없습니다. 시스템 클락은 `dev/ksh/server.py`에서 따로 시도했습니다.
