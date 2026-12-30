# CSE4186 Capstone Design — 4D Radar Tools

RETINA-4SN 레이더가 보내는 3차원 포인트 클라우드를 Windows PC에서 확인하고 녹화하는 도구다. 녹화 파일(`.pcr`)을 다시 TCP로 송출하면 센서 없이도 같은 장면으로 수신 프로그램을 반복 시험할 수 있다.

2026년 2학기 서강대학교 캡스톤디자인 [ElevSafe](https://github.com/jin-1031/CSE4186_ElevSafe_4D_Radar)에서 엘리베이터 승객의 탑승과 낙상 장면을 수집하고 재현하는 데 사용했다. [원본 프로젝트](https://github.com/dandevlog0206/sg-radar-tools)의 Studio와 Emulator를 기반으로 김진이 녹화 안정성, 분석용 데이터 변환과 증강, 시연 재생 제어를 개선했다.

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

## 담당 구현

원본 Studio는 센서 탐색, 3D 시각화, 통계 조회, 여러 세션의 녹화와 편집을 지원한다. 원본 Emulator는 녹화 파일을 레이더와 호환되는 TCP 패킷으로 송출한다. 이 포크에서 변경한 부분은 다음과 같다.

### 연결이 끊겼을 때 녹화 데이터 보존

연결 종료 원인을 구분하기 위해 TCP 오류 코드, 연결 유지 시간, 마지막 데이터와 정상 프레임을 받은 시점, 사용자 종료 여부를 기록했다. 예기치 않은 종료에는 마지막 센서 IP로 최대 5회 재접속한다. 첫 정상 프레임을 받아야 복구로 판단한다.

녹화 도중 연결이 끊기면 그때까지의 세션을 메모리에 남긴다. 복구 후 사용자가 다시 Record를 누르면 새 세션에서 시작해 단절 전후의 데이터가 섞이지 않는다. [연결 복구와 세션 보존 #3](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/3)

### 화면 갱신과 녹화 분리

Studio를 최소화하거나 포인트 클라우드 창을 접어도 녹화가 이어지도록 수신 콜백에서 파싱한 프레임을 FIFO에 넣고 렌더링 전에 세션에 반영했다. 큐 한도를 넘으면 이미 받은 데이터를 보존하고 녹화가 불완전하다는 기록을 남긴다. 패킷 길이와 Target 영역의 경계 검사도 보강했다. [파서 및 녹화 경로 개선 #4](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/4)

### PCR 변환과 증강

팀원이 Python에서 측정값을 분석할 수 있도록 기존 PCR 로더에 CSV 변환 기능을 추가했다. 프레임 번호와 포인트 순서를 유지하고, 녹화된 시간 간격을 누적해 마이크로초 단위로 기록했다. [CSV 변환 #1](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/1) · [시간 단위 수정 #2](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/2)

포인트나 프레임이 일부 누락되는 조건을 같은 장면에서 비교할 수 있도록 증강 도구를 개발했다. 원본 해시, 난수 시드와 변형 조건을 기록하고 결과를 별도 PCR로 저장한다. 승객 이동이나 회전 등 공간 변형에는 검토된 마스크와 공간 명세가 필요하다. [증강 도구 #6](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/6)

### ElevSafe 시연 재생 제어

문 모형이 준비되기 전에 녹화가 시작되지 않도록 런처 승인 후 첫 프레임을 송출하게 했다. 장면 선택과 재생 요청마다 번호를 부여해 사용자가 장면을 바꾼 경우와 통신이 끊긴 경우를 백엔드가 구분할 수 있게 했다. [재생 승인 #7](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/7) · [장면 전환 처리 #9](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/9)

Windows에서는 한글 파일명 입력과 저장 경로 처리를 개선하고, 실행 위치가 달라져도 Emulator가 폰트 파일을 찾도록 수정했다. 포트 바인딩 실패 시 주소와 오류 코드도 출력한다. [경로 처리 및 진단 #8](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools/pull/8)

## 검증 결과

| 시험 | 확인한 결과 |
| --- | --- |
| 실측 PCR을 CSV로 변환 | 426프레임의 포인트 397,558개를 원본과 대조해 값과 순서가 일치했다. |
| Emulator 종료 후 재시작 | 재연결 후 이전 세션을 보존하고 새 세션을 녹화했다. 저장한 PCR을 다시 열어 재생했다. |
| Studio 최소화 및 창 접기 | 화면을 갱신하지 않는 동안에도 녹화가 이어졌다. |
| ElevSafe 시연 모드 | `S4-3_t02`의 0번부터 1460번 프레임까지 송출한 뒤 같은 승인으로 추가 송출되지 않았다. |

자동 재연결은 Emulator로 시험했다. 실제 센서와의 장시간 연결 안정성은 별도 검증이 필요하다.

## 빠른 시작

### 요구사항

- Windows 10/11 x64와 OpenGL을 지원하는 그래픽 드라이버
- Visual Studio 2022 17.14 계열: **C++를 사용한 데스크톱 개발**, MSVC v143, Windows SDK
- Git for Windows: 저장소 다운로드용
- Python: PCR 읽기·CSV 변환·증강 CLI에 필요

C++ 프로젝트는 C++20을 사용합니다. Asio, GLFW, Dear ImGui, ImPlot/ImPlot3D, zstd는
`common/thirdparty/`에 포함되어 있으며 CMake나 별도 패키지 설치 없이 빌드합니다.
Python 로더는 `compression.zstd`가 있는 Python 3.14 이상을 사용하거나 `zstandard` 패키지가 필요합니다.

Studio와 Emulator는 솔루션에서 빌드한다. PCR 증강용 C++ 실행 파일은 [별도 CMake 빌드](tools/pcr/AUGMENTATION.md)가 필요하다.

### 다운로드와 빌드

일반 PowerShell에서 사용자 포크를 내려받습니다.

```powershell
git clone https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools.git CSE4186_ElevSafe_Radar_Tools
Set-Location .\CSE4186_ElevSafe_Radar_Tools
```

기존 설치는 변경사항을 보존한 뒤 저장소 루트의 main 브랜치에서 `git pull --ff-only origin main`으로 갱신합니다.

Visual Studio에서 `sg-radar-tools.slnx`를 열고 **Release | x64**로 솔루션을 빌드합니다.
명령줄에서는 **Developer PowerShell for VS 2022**를 열고 저장소 루트에서 실행합니다.

```powershell
MSBuild .\sg-radar-tools.slnx /p:Configuration=Release /p:Platform=x64
```

출력 파일은 `bin/radar-studio/radar-studio.exe`와 `bin/radar-emulator/radar-emulator.exe`입니다.
Debug 구성은 같은 폴더에 이름 끝이 `-debug.exe`인 파일을 생성합니다.
재빌드 전에는 필요한 녹화를 저장하고 해당 프로그램을 정상 종료합니다.

### 프로그램 실행

다음 명령은 각각 저장소 루트에서 실행합니다. 두 프로그램을 함께 사용할 때는 PowerShell 창을 나눕니다.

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

Studio는 해당 실행 폴더를 작업 디렉터리로 사용합니다. Emulator는 저장소 루트에서 `.\bin\radar-emulator\radar-emulator.exe`로 실행해도 Font Awesome을 찾습니다. 두 프로그램 모두 `imgui.ini`는 작업 디렉터리 기준입니다.

Emulator는 EXE 폴더에서 시작해 상위 폴더의 `asset/font/fa-solid-900.ttf`를 찾습니다. 배포 시 `bin/radar-emulator/radar-emulator.exe`와 저장소의 `asset/font/`를 같은 트리 안에 유지합니다. 아이콘이 빠지면 Emulator Console의 폰트 경로, 탐색 실패 및 병합 오류를 확인합니다. Windows의 Consolas와 맑은 고딕을 사용할 수 있으면 영문과 한글에 사용합니다.

일반 모드의 Folder 입력과 PCR 이름은 UTF-8로 표시하고, 파일은 Windows 네이티브 경로로 엽니다. 한글·공백 경로를 사용할 수 있으며 입력 버퍼를 넘는 경로는 거부합니다. Windows 폴더 선택 대화상자는 시스템 코드 페이지에서 표현할 수 없는 문자를 잃을 수 있습니다. 이 경우 Folder 입력에 경로를 직접 붙여넣습니다.

서버 시작이 실패하면 Console에서 `stage`, `address`, `port`, `code`, `category`, `message`를 확인합니다. 일반 모드는 HTTP 8000과 Radar TCP 29172를 모든 IPv4 인터페이스에 바인드합니다. ElevSafe 실행기의 `--exhibit` 모드는 HTTP 8000을 유지하고 Radar TCP 29172와 승인 채널 19800을 루프백에 바인드합니다. 시연 재생은 아래의 승인 및 종료 규칙을 따릅니다.

</details>

## 실제 레이더 연결과 녹화

PC와 센서를 같은 네트워크에 연결하고 실제 IP·서브넷을 확인합니다. Studio의 **Auto Connect**는 선택된 로컬 서브넷에서 TCP 29172와 HTTP 8000 응답을 검사합니다.
각 탐색 probe의 제한시간은 1초이며 전체 서브넷 탐색 시간이 1초라는 뜻은 아닙니다.
TCP 연결 성공만으로 HTTP 탐색이나 정상 프레임 수신을 보장하지 않으므로 Console과 점 갱신을 함께 확인합니다.

Windows에서 처음 발견한 활성 비-loopback IPv4를 사용하므로 WSL·VPN 등 가상 어댑터가 선택될 수 있습니다.
Console의 로컬 IP·mask·탐색 범위를 센서 네트워크와 비교합니다. 최초 연결용 직접 IP 입력 UI는 없습니다.
네트워크가 맞는데 탐색이 실패하면 센서의 HTTP 서비스, 허용 IP, 방화벽 규칙을 확인합니다.

녹화와 저장은 다음 순서로 진행합니다.

1. 센서 연결 후 **Source > Sensor**에서 실시간 데이터가 계속 갱신되는지 확인합니다.
2. **Recording**에서 녹화할 Session을 선택합니다.
3. Point Cloud의 **Source > Current Session**으로 전환합니다.
4. **Record**로 녹화를 시작하고 프레임 수가 증가하는지 확인합니다. 데이터는 먼저 메모리 Session에 쌓입니다.
5. **Pause**로 녹화를 마친 뒤 **Recording**에서 폴더·파일명을 설정하고 **Save**를 누릅니다.
6. 저장 파일과 Console의 성공 로그를 확인하고, 필요하면 **Open**으로 다시 읽어 봅니다.

기본 저장 순서는 **Record → Pause → Save**입니다.
Save는 선택 Session만이 아니라 Recorder의 전체 Session을 저장합니다.
녹화 중 Save도 가능하지만 그 시점까지의 snapshot을 저장할 뿐 녹화를 끝내지는 않습니다.
Open은 현재 녹화를 교체하고 Import는 Session을 가져옵니다. Open/Import와 내용 편집은 Pause 후 수행합니다.

연결 오류 시 녹화를 중단하고 기존 Session을 메모리에 보존합니다. 파일 저장은 사용자가 해야 합니다.
재연결은 연결 종료 조건에 따라 2·4·8·15·30초 간격으로 최대 5회 시도하며 수동 Disconnect는 재시도하지 않습니다.
연결이 복구돼도 녹화는 자동 재개되지 않습니다. 다음 Record는 새 Session에서 시작합니다.
연결은 살아 있지만 데이터가 오지 않는 상황까지 자동 복구하는 기능은 없습니다.

파싱에 성공한 프레임은 callback에서 녹화 FIFO에 접수하고, 메인 루프가 렌더링 전에 Session에 반영합니다.
Studio가 최소화되거나 Point Cloud 창이 접혀도 이 경로는 유지됩니다.
FIFO 한도는 대기·처리 중 프레임 512개 또는 계산된 데이터 64MiB입니다.
한도를 넘으면 기존 접수분을 보존하고 불완전 상태로 녹화를 중단합니다. 완료된 Session 메모리는 별도로 누적됩니다.

Console의 `capture result`에서 `eligible`, `accepted`, `applied`, `enqueueFailed`, `pending`, `complete`, `error`를 확인합니다.
`complete=0`은 불완전 녹화입니다. Save 성공 로그만으로 수신·녹화 전체가 완료됐다고 판단하지 않습니다.
불완전 상태는 Console 진단으로 남고 PCR 1.0 파일에 별도 상태 필드를 추가하지 않습니다.

새 빈 Session의 첫 `deltaUs`는 0이고 이후 값은 파싱 성공 시점 사이의 경과 시간입니다.
파싱 실패가 있어도 다음 성공 프레임까지의 간격을 유지합니다. 센서 측정 시각이 아닌 PC 처리 시각입니다.
Pause 후 기존 Session에 이어 기록할 때 Pause 전체 시간을 새로 더하지 않으므로 Session 길이는 전체 벽시계 시간과 다를 수 있습니다.

<a id="csv-export"></a>

## PCR → CSV 변환

저장소 루트의 일반 PowerShell에서 실행합니다. 아래 입력 PCR은 준비한 파일 경로로 바꿉니다.
`compression.zstd`를 사용할 수 없는 Python 환경에서만 의존성을 설치합니다.

```powershell
python -m pip install zstandard
```

Session이 하나인 PCR은 자동으로 선택합니다. 출력 CSV는 기존 파일과 다른 이름을 사용합니다.

```powershell
python tools/pcr/pcr_to_csv.py "recordings/sample.pcr" "recordings/sample.csv"
```

여러 Session이 있으면 0부터 시작하는 목록 index를 지정합니다. Session ID와는 구분합니다.

```powershell
python tools/pcr/pcr_to_csv.py "recordings/sample.pcr" "recordings/session0.csv" --session 0
```

출력 컬럼은 다음과 같습니다.

```csv
frame,timestamp_us,x,y,z,doppler,power,target_id
```

포인트 하나가 한 행입니다. 원본 프레임 번호와 포인트 값·Target ID를 유지하고 좌표나 단위를 변환하지 않습니다.
float32 값은 `.9g`로 출력하며 Target 레코드 전체를 별도 CSV로 내보내는 기능은 아닙니다.
`timestamp_us`는 선택 Session의 첫 프레임을 0으로 두고 두 번째 프레임부터 `delta_us`를 누적한 정수 µs입니다.
첫 프레임 delta는 무시하고 Session마다 다시 0부터 시작합니다. 빈 프레임은 행을 만들지 않지만 시간 누적에는 포함합니다.
기존 `timestamp_ms` CSV와 단위가 다르므로 사용하는 분석 코드의 컬럼과 단위를 확인합니다.

PCR 자체를 읽는 Python 예시는 `tools/pcr/example.py`, C++ Reader/Writer는
`common/pcr/point_cloud_recorder.{h,cpp}`에 있습니다.

## PCR 증강

[증강 도구 빌드와 실행 안내](tools/pcr/AUGMENTATION.md)에 따라 실행 파일과 Python 환경을 준비한다. 아래 예시는 첫 번째 세션의 포인트와 프레임을 일부 제거하는 조건을 미리 확인한다. `--dry-run`을 빼면 결과 파일을 생성한다.

```powershell
$source = 'C:\data\raw\take.pcr'
python -B tools/pcr/pcr_augment.py inspect $source
python -B tools/pcr/pcr_augment.py augment $source --output C:\data\run-01 --session 0 --seed 1127 --step point:30 --step frame:5 --dry-run
```

## ElevSafe 시연 모드

[ElevSafe 실행 가이드](https://github.com/jin-1031/CSE4186_ElevSafe_4D_Radar/blob/main/deploy/exhibit/RUNBOOK.md)에 따라 시연 패키지를 준비한다. 일반 모드로 실행한 Emulator는 먼저 종료한다.

ElevSafe의 공통 실행기가 `radar-emulator.exe --exhibit`를 실행하면, 지정된 녹화 폴더의
회차별 PCR이 상대 경로 이름으로 표시됩니다. Default record 또는 Launchpad에서 선택하고,
같은 파일을 다시 처음부터 재생하려면 **Replay selected scenario**를 누릅니다. Launchpad의
선택은 시연 모드에서 유지됩니다.

시연 모드에서는 레이더 TCP 29172를 loopback에 바인딩합니다. 8000의 기존 상태 확인과
레이더 패킷은 그대로 사용하며, 별도 loopback 19800의 인증된 `/v1` 제어로 송출을 승인합니다.
`GET /v1/state`는 요청 번호, 선택된 PCR 경로, 단계, TCP 클라이언트 수, 마지막 명시적 선택 번호를 반환합니다.
`streaming` 단계에서만 해당 PCR이 송출 중입니다. 승인과 갱신은 현재 요청 번호에 한하며,
승인 전에는 프레임을 보내지 않습니다. 제어권이 만료되면 TCP 세션을 끊고 새 승인을 기다립니다.
일반 실행 중에는 이 제어 포트를 열지 않습니다.

### 시연 모드 재생 종료

`--exhibit`는 기본으로 `Stop at end`를 사용합니다. 마지막 프레임을 한 번 전송한 뒤
현재 승인으로는 더 이상 재생하지 않습니다. 같은 PCR을 다시 보려면 `Replay selected scenario`를 누르세요. 새 TCP 연결과 ElevSafe 런처의 승인을 거쳐 0번 프레임부터 시작합니다.
일반 실행의 기본 루프는 그대로입니다.

## 라이선스와 원본 출처

원본: [dandevlog0206/sg-radar-tools](https://github.com/dandevlog0206/sg-radar-tools)
포크: [jin-1031/CSE4186_ElevSafe_Radar_Tools](https://github.com/jin-1031/CSE4186_ElevSafe_Radar_Tools)

코드는 [MIT License](LICENSE)를 따르며 원본 저작권 `Copyright (c) 2026 www.dandevlog.com`을 유지합니다.
서드파티 라이선스는 [common/thirdparty/NOTICE.txt](common/thirdparty/NOTICE.txt)에 정리돼 있습니다.
Font Awesome 폰트는 SIL OFL 1.1이며 [폰트 라이선스](asset/font/LICENSE.txt)를 함께 제공합니다.
