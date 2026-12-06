<p align="center">
  <img src="docs/icon.png" width="128" alt="OnAir 아이콘">
</p>

<h1 align="center">OnAir</h1>

<p align="center">네이티브 C++로 만든 가볍고 깔끔한 다크 테마 Windows 화면 녹화 프로그램입니다.</p>

<p align="center">Author: <b>Manggdy</b></p>

<p align="center"><a href="README.md">English</a> | <b>한국어</b></p>

빨간 프레임으로 영역을 고르고 Record를 누르면, 화면과 시스템 소리를 MP4 또는 WMV로 저장합니다.

## 다운로드

[Releases](https://github.com/mrkim0118/OnAir_Release/releases/latest) 페이지에서 최신 버전을 받습니다.

- `OnAir-Setup-<버전>.exe`: 설치 파일 (`C:\Program Files\OnAir`에 설치하고 시작 메뉴와 바탕 화면에 바로 가기를 만듭니다)

## 주요 기능

- **원클릭 녹화**: Record / Stop 버튼 하나로 녹화를 시작하고 멈춥니다. 녹화 중에는 경과 시간이 표시됩니다.
- **녹화 영역 프레임**: 빨간 프레임의 상단 손잡이를 끌어 옮기고, 가장자리를 끌어 크기를 조절합니다. `Esc`로 숨길 수 있습니다. **Full**을 누르면 모든 모니터를 한 번에 녹화합니다.
- **해상도 직접 입력**: 해상도 표시를 더블클릭하면 너비와 높이를 숫자 칸 두 개에 직접 입력할 수 있습니다.
- **시스템 소리 녹음**: 스피커로 나오는 소리를 함께 녹음합니다(WASAPI 루프백). 소리가 없는 구간이 있어도 영상과 싱크가 어긋나지 않습니다.
- **설정 창**: 포맷, 화질, 프레임 레이트, 소리를 고를 수 있고 자동으로 저장됩니다.
- **다중 모니터 지원**: 배율이 서로 다른 모니터를 오가도 녹화 프레임이 정확한 픽셀 크기를 유지합니다. 인코더 한도(4096×2304)보다 큰 영역은 비율을 유지한 채 축소해 녹화합니다.
- **업데이트 확인**: 실행할 때 GitHub 최신 릴리스를 확인하고, 새 버전이 있으면 내려받아 설치할지 묻습니다.

## 요구 사항

- Windows 10 또는 11 (x64)

## 사용법

### 녹화 크기 입력

메인 창이나 빨간 프레임 손잡이에 표시된 해상도(예: `1920 × 1080`)를 더블클릭하면 **[너비] × [높이]** 두 칸이 열립니다. 가운데 `×`는 고정이고, 각 칸에는 숫자만 입력됩니다.

- `Tab`을 누르거나 너비 칸에서 `x`·공백·쉼표를 입력하면 높이 칸으로 넘어갑니다. 그래서 `1920x1080`을 그대로 입력해도 두 칸이 채워집니다.
- `Enter`는 적용, `Esc`는 취소입니다. 다른 곳을 클릭하면 올바른 값일 때 적용됩니다.
- 왼쪽 위 모서리 위치는 그대로 둡니다. 크기는 최소 64px, 최대 전체 화면 영역으로 제한되고, 화면 밖으로 나가면 프레임이 안쪽으로 이동합니다.
- 칸을 비워 두면 경고음이 나고, 입력란이 열린 채 그 칸이 선택됩니다.

### 설정

톱니바퀴 버튼으로 설정 창을 엽니다. 선택한 값은 자동으로 저장됩니다.

| 항목 | 선택지 | 기본값 |
|---|---|---|
| Format (포맷) | MP4 (H.264 + AAC), WMV (WMV9 + WMA) | MP4 |
| Quality (화질) | Low / Standard / High / Max | High |
| Frame rate (프레임 레이트) | 15 / 24 / 30 / 60 fps | 15 |
| System audio (시스템 소리) | On / Off | On |

## 데이터와 설정

| 데이터 | 위치 |
|---|---|
| 녹화 파일 | `동영상\OnAir` (기본값) |
| 설정 | `%LOCALAPPDATA%\OnAir\settings.ini` |

## 소스에서 빌드

Visual Studio 2022 (C++ 데스크톱 개발 워크로드)와 Windows 10/11 SDK가 필요합니다.

### 빌드

Visual Studio에서 OnAir.sln을 열고 `Release|x64`로 빌드하거나, 다음 명령을 실행합니다.

```powershell
msbuild OnAir.sln /p:Configuration=Release /p:Platform=x64
```

결과물은 `OnAir\build\Release\OnAir.exe`에 생성됩니다.

### 배포

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Build-Installer.ps1
```

이 스크립트는 `Release|x64`로 다시 빌드하고 `OnAir.exe`를 `CN=Manggdy` 인증서로 서명한 뒤, [Inno Setup 6](https://jrsoftware.org/isinfo.php)로 `artifacts\installer\OnAir-Setup-<버전>.exe`를 만듭니다. 인증서 없이 빌드하려면 `-NoSign`을 붙입니다.

### 버전 관리

버전 번호는 `OnAir/latest-version.txt` 한 곳에서만 관리합니다. 빌드할 때 이 값이 앱에 들어가고, 배포 스크립트도 같은 값을 릴리스 버전으로 사용합니다.

## 프로젝트 구조

| 경로 | 내용 |
|---|---|
| `OnAir/` | 실제로 배포되는 네이티브 Win32 앱 |
| `OnAir.WinUI/` | 실험용 WinUI 3 프런트엔드 (솔루션 빌드에는 포함되지 않음) |
| `installer/OnAir.iss` | Inno Setup 설치 스크립트 |
| `scripts/Build-Installer.ps1` | 릴리스 빌드와 설치 파일 생성 |
| `docs/` | README용 아이콘 |

## 사용한 라이브러리

- [Inno Setup](https://jrsoftware.org/isinfo.php): 설치 프로그램
