# CSE4186 Capstone Design — 4D Radar Tools

4D Radar Tools는 RETINA-4SN 레이더의 3차원 포인트 클라우드를 수집하고 재생하는 Windows용 도구다. Radar Studio로 센서 데이터를 확인하고 녹화한 뒤 Radar Emulator로 녹화 파일(`.pcr`)을 TCP로 송출한다. 같은 장면을 반복 재생할 수 있어 센서가 없는 환경에서도 수신 프로그램을 시험할 수 있다.

2026년 2학기 서강대학교 캡스톤디자인 [ElevSafe](https://github.com/jin-1031/CSE4186_ElevSafe_4D_Radar)에서 승객의 탑승과 낙상 장면을 녹화하고, 인식 알고리즘과 문 모형의 동작을 검증하는 데 사용하였다.

**김진 담당 업무**

[기존 Radar Studio와 Emulator](https://github.com/dandevlog0206/sg-radar-tools)의 통신 및 녹화 개선, PCR 변환·증강 도구 개발, ElevSafe 시연용 재생 제어 구현

[빠른 시작](#빠른-시작) · [담당 구현](#담당-구현) · [검증 결과](#검증-결과) · [병합된 PR](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pulls?q=is%3Apr+author%3Ajin-1031+is%3Amerged)

| 목적 | 사용할 도구 | 사용 순서 |
| --- | --- | --- |
| 실제 센서로 녹화 | [Radar Studio](#실제-레이더-연결과-녹화) | 센서 연결 → 포인트 확인 → Record → Pause → Save |
| 센서 없이 수신 시험 | [Radar Emulator](#센서-없이-재생하기) | PCR 폴더 선택 → 기본 파일 지정 → Studio 또는 백엔드 연결 |
| 포인트별 수치 분석 | [PCR → CSV 변환](#csv-export) | 녹화 세션 선택 → 포인트당 한 행으로 저장 |
| 데이터 손실에 대한 강건성 시험 | [PCR 증강](tools/pcr/AUGMENTATION.md) | 원본과 변형 조건 지정 → 별도 PCR 생성 → 결과 검증 |

<details>
<summary>Radar Studio와 Radar Emulator 화면</summary>

![Radar Studio](docs/radar-studio.png)

![Radar Emulator](docs/radar-emulator.png)

</details>

## 세부 구현 내용

원본 Studio는 센서 탐색, 3D 시각화, 통계 조회와 녹화 세션 편집을 지원한다. 원본 Emulator는 녹화 데이터를 센서와 호환되는 TCP 패킷으로 송출한다.

### TCP 연결 복구와 녹화 데이터 보존

실측 중 TCP 연결이 간헐적으로 끊겼으나 기존 로그로는 사용자가 연결을 종료한 경우와 통신 오류를 구분하기 어려웠다. 오류 코드와 연결 유지 시간, 마지막 데이터 및 정상 프레임 수신 시각, 사용자 종료 요청 여부를 로그에 추가하였다.

비정상 종료 시 마지막 센서 IP로 최대 5회 재접속하고 첫 정상 프레임을 수신하면 연결이 복구된 것으로 판정하도록 하였다. 녹화 중이던 세션은 메모리에 보존하고, 재연결 후 사용자가 녹화를 시작하면 새 세션에 기록하도록 하였다. [연결 복구와 세션 보존 #3](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/3)

### 화면 갱신과 녹화 분리

Studio를 최소화하거나 포인트 클라우드 창을 접어도 녹화가 계속되도록 수신과 화면 표시를 분리하였다. 수신 콜백에서 파싱한 프레임을 FIFO에 넣고 메인 루프에서 화면을 그리기 전에 녹화 세션에 반영한다. 큐 한도를 초과하면 이미 받은 프레임을 보존하고 녹화를 중단한다.

패킷 길이와 Target 영역의 경계를 검사하고, 손상된 패킷을 수신한 경우 다음 패킷의 시작 위치를 다시 찾도록 수정하였다. [파서 및 녹화 경로 개선 #4](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/4)

### PCR 변환과 증강

신호처리 담당자가 녹화 데이터를 분석할 수 있도록 기존 PCR 로더에 CSV 변환 기능을 추가하였다. 프레임 번호와 포인트 순서를 유지하고, 프레임 간 시간차를 누적하여 세션 시작 이후의 경과 시간을 마이크로초 단위로 기록하였다. [CSV 변환 #1](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/1) · [시간 단위 수정 #2](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/2)

같은 장면에서 포인트 손실과 프레임 누락이 인식 결과에 미치는 영향을 비교하기 위해 PCR 증강 도구를 개발하였다. 원본 파일의 해시, 난수 시드와 변형 조건을 기록하고 결과를 별도 PCR에 저장한다. 승객의 위치나 방향을 변경할 때는 검토된 마스크와 공간 명세가 필요하다. [증강 도구 #6](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/6)

증강 파일을 생성하는 작업은 이 저장소에서 수행하며, 낙상 및 부동 감지 결과는 [ElevSafe 자동 평가 도구](https://github.com/Whfflekdy/ElevSafe/pull/77)에서 실측 결과와 구분하여 집계한다.

### ElevSafe 시연 재생 제어

문 모형이 초기 위치에 도달하기 전에 녹화 장면이 재생되는 문제를 방지하기 위해 런처의 승인을 받은 후 첫 프레임을 송출하도록 구현하였다. 장면을 선택하거나 다시 재생할 때마다 요청 번호를 갱신하고, 마지막 선택 번호를 백엔드에 전달하여 장면 전환과 통신 장애를 구분하였다. [재생 승인 #7](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/7) · [장면 전환 처리 #9](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/9)

### Windows 파일 경로 및 실행 오류 처리

한글 파일명을 입력할 때 발생하는 오류를 줄이기 위해 UI의 UTF-8 문자열을 Windows 파일 경로 형식으로 변환하고 저장 전에 파일명을 검사하도록 하였다. Emulator는 실행 파일 위치를 기준으로 폰트를 탐색하며, 서버 시작에 실패하면 오류가 발생한 단계와 주소, 포트, 오류 코드를 기록한다. [경로 처리 및 진단 #8](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/8)

## 검증 결과

| 시험 | 확인한 결과 |
| --- | --- |
| 실측 PCR을 CSV로 변환 | 426프레임에 포함된 포인트 397,558개의 값과 순서가 원본과 일치하였다. |
| Emulator 종료 후 재시작 | 재연결 후에도 이전 세션이 유지되었다. 새 세션을 녹화한 뒤 저장한 PCR을 다시 열어 재생하였다. |
| Studio 최소화 및 창 접기 | 화면을 갱신하지 않는 동안에도 녹화가 이어졌다. |
| ElevSafe 시연 모드 | `S4-3_t02`의 0번부터 1460번 프레임까지 송출한 뒤 같은 승인으로 추가 송출되지 않았다. |

자동 재연결 시험에는 Radar Emulator를 사용하였다. 실제 센서에서 연결이 끊긴 원인은 특정하지 못하였으며, 장시간 운용 시의 복구 동작은 별도 검증이 필요하다.

## 빠른 시작

### 요구사항

- Windows 10/11 x64와 OpenGL을 지원하는 그래픽 드라이버
- Visual Studio 2022 17.14 계열: **C++를 사용한 데스크톱 개발**, MSVC v143, Windows SDK
- Git for Windows: 저장소 다운로드용
- Python: PCR 읽기·CSV 변환·증강 CLI에 필요

C++ 프로젝트는 C++20을 사용한다. Asio, GLFW, Dear ImGui, ImPlot/ImPlot3D, zstd는
`common/thirdparty/`에 포함되어 있으며 CMake나 별도 패키지 설치 없이 빌드한다.
Python 로더는 Python 3.14 이상의 `compression.zstd` 또는 별도로 설치한 `zstandard` 패키지를 사용한다.

Studio와 Emulator는 Visual Studio 솔루션에서 빌드한다. PCR 증강 도구의 C++ 실행 파일은 [CMake로 별도 빌드](tools/pcr/AUGMENTATION.md)한다.

### 다운로드와 빌드

일반 PowerShell에서 저장소를 내려받는다.

```powershell
git clone https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools.git CSE4186_ElevSafe_Radar_Tools
Set-Location .\CSE4186_ElevSafe_Radar_Tools
```

이미 내려받은 경우에는 로컬 변경 사항을 보존한 후 `main` 브랜치에서 `git pull --ff-only origin main`으로 갱신한다.

Visual Studio에서 `sg-radar-tools.slnx`를 열고 **Release | x64**로 솔루션을 빌드한다.
명령줄에서는 **Developer PowerShell for VS 2022**를 열고 저장소 루트에서 실행한다.

```powershell
MSBuild .\sg-radar-tools.slnx /p:Configuration=Release /p:Platform=x64
```

출력 파일은 `bin/radar-studio/radar-studio.exe`와 `bin/radar-emulator/radar-emulator.exe`이다.
Debug 구성은 같은 폴더에 이름 끝이 `-debug.exe`인 파일을 생성한다.
재빌드 전에는 필요한 녹화를 저장하고 해당 프로그램을 정상 종료한다.

### 프로그램 실행

각 명령은 저장소 루트에서 실행한다. 두 프로그램을 함께 사용할 경우 PowerShell 창을 두 개 연다.

```powershell
Push-Location .\bin\radar-studio
.\radar-studio.exe
Pop-Location
```

```powershell
Push-Location .\bin\radar-emulator
.\radar-emulator.exe
Pop-Location
```

### 센서 없이 재생하기

1. Radar Emulator에서 **Open Folder**로 녹화 폴더를 연다. 입력 파일은 `.pcr` 형식으로 준비한다.
2. **Default record**에서 재생할 파일을 고르고 **FPS**와 **Loop mode**를 설정한다. 일반 모드에서는 Launchpad 버튼을 누르는 동안만 해당 파일이 송출된다.
3. Radar Studio의 **Auto Connect**로 연결한 뒤 **Point Cloud → Source → Sensor**에서 포인트가 갱신되는지 확인한다. 같은 PC의 ElevSafe 백엔드로 시험할 때는 `127.0.0.1:29172`에 연결한다.

[ElevSafe 시연 모드](#elevsafe-시연-모드)에서는 런처가 재생을 승인하므로 위의 일반 모드와 조작 방식이 다르다.

<details>
<summary>폰트, 한글 경로 및 포트 문제 해결</summary>

Studio의 작업 디렉터리는 실행 파일이 있는 폴더로 지정한다. Emulator는 저장소 루트에서도 실행할 수 있다. 두 프로그램은 작업 디렉터리에 `imgui.ini`를 저장한다.

Emulator는 실행 파일이 있는 폴더부터 상위 폴더를 탐색하여 `asset/font/fa-solid-900.ttf`를 찾는다. 배포할 때는 `bin/radar-emulator/`와 `asset/font/`의 상대 위치를 유지한다. 아이콘이 표시되지 않으면 콘솔에서 폰트 경로와 병합 오류를 확인한다. 영문과 한글 표시에 각각 Consolas와 맑은 고딕을 사용할 수 있다.

일반 모드에서는 한글과 공백이 포함된 경로를 사용할 수 있다. Windows 폴더 선택 창에서 일부 문자가 손실되는 경우 **Folder**에 경로를 직접 입력한다. 입력 버퍼보다 긴 경로는 사용할 수 없다.

서버 시작에 실패하면 콘솔의 `stage`, `address`, `port`, `code`, `category`, `message`를 확인한다. 일반 모드는 모든 IPv4 인터페이스에서 HTTP 8000과 레이더 TCP 29172를 사용한다. 시연 모드에서는 HTTP 8000을 유지하고 TCP 29172와 승인 채널 19800의 접속을 로컬 PC로 제한한다.

</details>

## 실제 레이더 연결과 녹화

PC와 센서를 같은 네트워크에 연결한다. Studio에서 **Auto Connect**를 선택하면 로컬 서브넷에서 TCP 29172와 HTTP 8000의 응답을 검사한다. 각 탐색 요청의 제한 시간은 1초다.

### 센서를 찾지 못하는 경우

Windows에서 처음 발견한 활성 IPv4 어댑터가 WSL 또는 VPN용일 수 있다. 콘솔의 로컬 IP와 서브넷 마스크, 탐색 범위를 센서의 네트워크 설정과 비교한다. 탐색 범위가 맞으면 센서의 HTTP 서비스와 허용 IP, 방화벽 규칙을 확인한다. 최초 연결 시 IP를 직접 지정하는 기능은 없다.

### 녹화 및 저장

1. 센서 연결 후 **Source > Sensor**에서 실시간 데이터가 계속 갱신되는지 확인한다.
2. **Recording**에서 녹화할 세션을 선택한다.
3. Point Cloud의 **Source > Current Session**으로 전환한다.
4. **Record**로 녹화를 시작하고 프레임 수가 증가하는지 확인한다. 이 단계에서는 녹화 데이터가 메모리에만 저장된다.
5. **Pause**로 녹화를 마친 뒤 **Recording**에서 폴더·파일명을 설정하고 **Save**를 누른다.
6. 저장 파일과 콘솔의 성공 로그를 확인하고, 필요하면 **Open**으로 다시 연다.

**Save**를 누르면 모든 세션이 한 파일에 저장된다. 녹화 중에 저장하면 해당 시점까지의 데이터만 기록되며 녹화는 계속된다.

**Open**은 현재 녹화 내용을 교체하고 **Import**는 세션을 추가한다. 파일을 열거나 세션을 편집하기 전에 녹화를 일시 정지하고 필요한 데이터를 저장한다.

### 연결 종료 및 불완전 녹화 확인

연결 오류로 녹화가 중단되면 프로그램을 종료하기 전에 **Save**로 메모리에 남아 있는 세션을 저장한다. 재접속 간격은 2초, 4초, 8초, 15초, 30초다. 사용자가 직접 연결을 해제하거나 연결이 유지된 채 데이터만 들어오지 않는 경우에는 재접속하지 않는다.
재연결 후 녹화는 자동으로 재개되지 않는다. **Record**를 누르면 새 세션이 시작된다.

녹화 큐는 대기 및 처리 중인 프레임 512개 또는 데이터 64MiB까지 허용한다. 완료된 세션의 메모리는 별도로 누적된다.

콘솔의 `capture result`에서 `eligible`, `accepted`, `applied`, `enqueueFailed`, `pending`, `complete`, `error`를 확인한다.
파일 저장에 성공해도 `complete=0`이면 녹화가 불완전하다. 이 상태는 콘솔에만 기록되며 PCR 1.0 파일에는 저장되지 않는다.

### 녹화 시간 기준

새 세션의 첫 `deltaUs`는 0이다. 이후에는 PC에서 프레임 파싱에 성공한 시점 사이의 경과 시간을 기록한다. 중간에 파싱에 실패한 경우에도 다음 정상 프레임까지의 시간은 포함한다. 일시 정지한 세션에 이어서 녹화할 때는 정지 시간 전체를 더하지 않으므로 세션 길이와 실제 경과 시간이 다를 수 있다.

<a id="csv-export"></a>

## PCR → CSV 변환

저장소 루트에서 PowerShell을 실행하고 예시의 PCR 경로를 실제 파일 경로로 변경한다.
`compression.zstd`를 사용할 수 없는 Python 환경에서만 의존성을 설치한다.

```powershell
python -m pip install zstandard
```

세션이 하나인 PCR은 해당 세션을 자동으로 선택한다. 출력 경로에는 새 파일명을 지정한다.

```powershell
python tools/pcr/pcr_to_csv.py "recordings/sample.pcr" "recordings/sample.csv"
```

여러 세션이 있으면 `--session`에 0부터 시작하는 목록 순번을 입력한다. 이 값은 세션 ID와 다를 수 있다.

```powershell
python tools/pcr/pcr_to_csv.py "recordings/sample.pcr" "recordings/session0.csv" --session 0
```

CSV의 각 행은 포인트 하나에 해당한다.

```csv
frame,timestamp_us,x,y,z,doppler,power,target_id
```

원본 프레임 번호와 포인트 순서, 좌표, 단위, Target ID를 유지한다. `float32` 값은 `.9g` 형식으로 출력한다. Target 레코드 전체는 내보내지 않는다.

`timestamp_us`는 선택한 세션의 첫 프레임을 0으로 두고 두 번째 프레임부터 `delta_us`를 누적한 값이다. 포인트가 없는 프레임도 시간 계산에 포함하되 CSV 행은 생성하지 않는다. 이전 형식의 `timestamp_ms`를 사용한 분석 코드는 시간 단위를 확인한다.

Python 사용 예제는 `tools/pcr/example.py`, C++ 읽기 및 쓰기 코드는 `common/pcr/point_cloud_recorder.{h,cpp}`에 있다.

## PCR 증강

[증강 도구 빌드와 실행 안내](tools/pcr/AUGMENTATION.md)에 따라 실행 파일과 Python 환경을 준비한다. 아래 예시는 첫 번째 세션의 포인트와 프레임을 일부 제거하는 조건을 미리 확인한다. `--dry-run`을 빼면 결과 파일을 생성한다.

```powershell
$source = 'C:\data\raw\take.pcr'
python -B tools/pcr/pcr_augment.py inspect $source
python -B tools/pcr/pcr_augment.py augment $source --output C:\data\run-01 --session 0 --seed 1127 --step point:30 --step frame:5 --dry-run
```

## ElevSafe 시연 모드

[ElevSafe 실행 가이드](https://github.com/jin-1031/CSE4186_ElevSafe_4D_Radar/blob/main/deploy/exhibit/RUNBOOK.md)에 따라 시연 패키지를 준비한다. 일반 모드로 실행한 Emulator는 먼저 종료한다.

런처가 `radar-emulator.exe --exhibit`를 실행하면 회차별 PCR이 상대 경로로 표시된다. **Default record** 또는 **Launchpad**에서 장면을 선택한다. 시연 모드에서는 버튼을 놓아도 선택이 유지된다.

시연 모드는 로컬 TCP 29172로 레이더 데이터를 송출하고 HTTP 8000으로 상태를 제공한다. 런처는 로컬 포트 19800의 인증된 `/v1` API로 재생을 승인한다. 일반 모드에서는 이 제어 포트를 열지 않는다.

`GET /v1/state`는 요청 번호, 선택한 PCR 경로, 재생 단계, TCP 클라이언트 수, 마지막 장면 선택 번호를 반환한다. `streaming` 단계에서만 프레임을 송출한다. 승인은 현재 요청에만 유효하며 기한이 만료되면 TCP 연결을 종료하고 새 승인을 기다린다.

### 재생 종료 및 재시작

시연 모드의 기본 설정은 `Stop at end`이다. 마지막 프레임을 한 번 송출한 후 재생을 종료한다. 같은 장면을 다시 보려면 **Replay selected scenario**를 누른다. 새 TCP 연결과 런처 승인을 거쳐 0번 프레임부터 재생한다. 일반 모드의 기본 반복 설정은 유지된다.

## 라이선스와 원본 출처

원본: [dandevlog0206/sg-radar-tools](https://github.com/dandevlog0206/sg-radar-tools)
포크: [jin-1031/CSE4186_ElevSafe_Radar_Tools](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools)

코드는 [MIT License](LICENSE)를 따르며 원본 저작권 `Copyright (c) 2026 www.dandevlog.com`을 유지한다.
서드파티 라이선스는 [common/thirdparty/NOTICE.txt](common/thirdparty/NOTICE.txt)에 정리돼 있다.
Font Awesome 폰트는 SIL OFL 1.1이며 [폰트 라이선스](asset/font/LICENSE.txt)를 함께 제공한다.
