# Stem Lab

**Free Windows music practice and audio separation tool · 무료 Windows 음악 연습 도구**

Current stable version: **v0.9.1**  
Windows 10/11 x64 · MDI Soft

[Download Windows installer](https://github.com/Mankko/stem-lab-releases/releases/latest/download/StemLab-Setup-x64.exe) · [Latest release](https://github.com/Mankko/stem-lab-releases/releases/latest)

SHA256: `A1C0C942080EA13C42259A372096F066FA5DF46D0D6406DB43774C0CAE2E9D39`

## Features

- Unlimited full-song 4-stem and 6-stem separation (Vocals, Drums, Bass, Guitar, Piano, Other as available).
- Optional Lead/Backing Vocal separation and selected-segment extraction.
- Local audio import; YouTube import only for authorized content.
- NVIDIA compatibility checks and automatic CPU tuning.
- Selected-stem Player, per-stem gain, key/tempo/BPM changes, optional count-in, WAV/MP3 export.
- Editable chord sheets, manual lyrics, local saved library, TXT copy/file export, PDF and print.
- Optional Jamtronome and ScoreBinder recommendations with QR codes.

All supported features are free. No account, activation, purchase, subscription, song-count limit or expiration. Experimental metronome audio export is not available.

## Installation

Download and run `StemLab-Setup-x64.exe`. Python is not required separately. Setup offers recommended pre-download of the GPU/CPU runtime and AI models, using the detected GPU compatibility. Internet is required. Stem Lab launches automatically after preparation completes, without an extra Finish button. Missing components download on first use only if setup is skipped or incomplete. GPU acceleration is optional. For incompatible GPU mode, uncheck GPU acceleration and use CPU.

Back up `%LOCALAPPDATA%\StemLab\saved_sheets` before upgrading. This stable release replaces the former public Free Beta product; older versions remain available in [release history](https://github.com/Mankko/stem-lab-releases/releases). Real first-run behavior on non-NVIDIA computers and processing speed depend on hardware and have not been fully validated across systems.

## Uninstall

Use Windows Installed apps or the Uninstall Stem Lab Start menu shortcut. Full uninstall removes the private runtimes, models, caches, settings and saved chord sheets. Back up sheets before removal. Source audio and exports outside the private data directory remain. Updates preserve existing data.

## 한국어 안내

Stem Lab은 모든 지원 기능을 무료로 제공하는 Windows 음원 분리 및 연습 도구입니다.

- 4/6파트 분리, Lead/Backing Vocal 추가 분리, 특정 구간 분리
- BPM/Key 분석, 파트별 포함 여부 및 볼륨, Player, 속도/Key 변경
- WAV/MP3 저장, 코드악보 생성·편집, 직접 가사 입력, 로컬 악보 저장
- TXT 복사/파일 저장, PDF 저장, 인쇄 미리보기
- GPU 호환성 사전 검사 및 CPU 최적화
- Jamtronome/ScoreBinder 앱 소개 및 QR코드 (접기 가능)

회원가입, 결제, 라이선스 인증, 구독, 기간/횟수 제한이 없습니다.

[설치파일 다운로드](https://github.com/Mankko/stem-lab-releases/releases/latest/download/StemLab-Setup-x64.exe) 후 기존 공개 버전 설치 위치에 업데이트하세요. 업그레이드 전 저장 악보 폴더 `%LOCALAPPDATA%\StemLab\saved_sheets` 백업을 권장합니다. 설치 시 AI 환경 미리 준비(기본 선택)를 사용하면 GPU/CPU 런타임과 모델을 먼저 준비합니다. 인터넷이 필요합니다. AI 준비 완료 후 별도의 완료 버튼 없이 Stem Lab이 자동 실행되며, 건너뛰거나 준비에 실패한 구성 요소는 최초 사용 시 다운로드됩니다. 사용 권한이 있는 음원만 처리하세요.

### 완전 제거

Windows 설치된 앱 또는 시작 메뉴의 Stem Lab 완전 제거를 사용하세요. 프로그램과 전용 AI 런타임·모델·캐시·설정·저장 악보를 모두 제거합니다. 필요한 악보는 외부 폴더에 백업하세요. 전용 데이터 폴더 밖의 원본 음원 및 내보낸 파일은 유지됩니다. 업데이트 설치는 데이터를 유지합니다.

## More music tools / 다른 무료 음악 앱

- [Jamtronome](https://mdisoft.pages.dev/jamtronome/) — synchronized rehearsal metronome.
- [ScoreBinder](https://mdisoft.pages.dev/scorebinder/) — PDF/image sheet music organizer.

## Feedback / 오류 제보

[GitHub Issues](https://github.com/Mankko/stem-lab-releases/issues): include version, Windows version, GPU model and symptoms. Do not attach third-party copyrighted songs.

## Repository purpose / 소스코드

This repository distributes Windows installers and release information. The actual app source is maintained privately. GitHub's automatic Source code ZIP/TAR downloads contain only the files of this public distribution repository, not the application source.

© MDI Soft
