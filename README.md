# TubeAmp

[English quick start](#english-quick-start)

**윈앰프 감성의 Windows 음악 플레이어 · 유튜브 MP3 변환기**

내 컴퓨터의 음악을 틀고, 가사를 따라 읽으며, 다음에 들을 곡을 유튜브에서 찾아보세요. 플레이어·재생목록·이퀄라이저(EQ)·가사 창을 원하는 자리에 붙여 쓸 수 있습니다. 작게 듣고 싶을 땐 앨범아트를 눌러 미니 모드로 바꾸세요. 개인이 제작해 무료로 배포합니다.

### [⬇ 최신 버전 다운로드](https://github.com/snowland213/TubeAmp-Releases/releases/latest)

**Windows 10/11 64비트 · 한국어 UI · 현재 버전 3.2.3**

[설치·변경 사항](https://github.com/snowland213/TubeAmp-Releases/releases/tag/v3.2.3) · [문제 제보 / 기능 제안](https://github.com/snowland213/TubeAmp-Releases/issues)

![클래식 스킨에서 ‘흰수염고래’를 재생하는 화면. 왼쪽에는 플레이어·EQ·재생목록이, 오른쪽에는 유튜브 검색과 동기 가사가 열려 있습니다.](./tubeamp-classic-desktop.png)

**클래식 스킨 · 베타판 촬영** — 왼쪽에서 ‘흰수염고래’를 재생하는 동안 오른쪽에서는 ‘윤도현’을 검색하고, 현재 부르는 가사 줄이 초록색으로 강조됩니다.

*Classic skin, captured in the beta. The player, EQ, and playlist are docked on the left. YouTube search and lyrics share the right side, with the current line highlighted in green.*

## English quick start

TubeAmp is a free, Winamp-inspired music player for 64-bit Windows 10 and 11. Drop a folder of music onto the playlist, double-click a track, and adjust the sound with the 10-band equalizer. You can dock the playlist and lyrics beside the player or switch to a compact album-art view. The app interface is in Korean.

1. Download and run `TubeAmp-Setup-3.2.3.exe`. The installer includes everything needed for playback and MP3 conversion. [Download the Windows installer](https://github.com/snowland213/TubeAmp-Releases/releases/download/v3.2.3/TubeAmp-Setup-3.2.3.exe)
2. To find music on YouTube, click the red YouTube button and choose **유튜브 검색** (YouTube search). Double-click a song to add just that track to the conversion queue. Open a playlist to choose individual tracks or import all displayed tracks, up to the first 100 entries.
3. New MP3 files use the song title. If a different file already has that name, TubeAmp adds a number such as `(2)`. Press **F1** for help or **F2** to check for updates.

You can paste long YouTube share links directly into search. If the playlist cannot be opened but the current video is available, choose **이 곡만 가져오기** to import just that track. [3.2.3 release notes in English](https://github.com/snowland213/TubeAmp-Releases/releases/tag/v3.2.3#english)

## 3.2.3 유튜브 공유 링크와 변환 대기열 수정

- 긴 유튜브 주소나 괄호로 감싼 링크도 검색창에 그대로 붙여넣을 수 있습니다.
- 재생목록을 열 수 없을 때 이유를 안내합니다. 현재 영상이 변환 가능하면 **이 곡만 가져오기**를 선택하세요.
- 유튜브가 숨긴 항목이 영상 ID만 있는 곡으로 다시 나타나던 문제를 고쳤습니다. **전체 가져오기**는 목록에서 확인된 삭제·비공개 영상, 진행 중이거나 예정된 라이브, 4시간을 넘는 영상을 건너뜁니다.
- 재시도를 기다리는 작업을 대기열에서 지우면 해당 영상에 다시 접속하지 않습니다.

## 3.2.2 변환 창 높이 조절

변환 창 하단 가장자리나 오른쪽 아래 **◢** 표시를 위아래로 끌어 대기열, 검색 결과, 가져올 곡 목록의 높이를 조절하세요. 창을 다시 열거나 앱을 재시작해도 선택한 높이가 유지됩니다.

## 3.2.1 검색 결과 더 보기와 목록 정리

- 유튜브 검색에서 **결과 더 보기**를 누르면 선택과 스크롤 위치를 유지하면서 최대 12개씩 더 불러옵니다.
- 경로가 사라진 곡을 재생하면 현재 재생목록의 누락 항목을 확인하고 정리할 수 있습니다. **Ctrl+Z**로 되돌릴 수 있습니다.
- 변환 대기열에서 **Del**로 선택 항목을 지우거나 **대기열 정리**에서 실패한 작업만 지울 수 있습니다. 전체를 비워도 저장된 MP3는 보존합니다.

## 3.2.0 유튜브 검색과 재생 경량화

- 앱 안에서 노래와 재생목록을 검색합니다. 노래를 더블클릭하면 한 곡을 바로 가져오고, 재생목록에서는 같은 화면에서 받을 곡을 고릅니다.
- 새 MP3는 곡 제목으로 저장합니다. 예전에 받은 파일 이름도 변환 대기열에서 정리할 수 있습니다.
- 변환 기록에서 남은 작업을 이어받거나 실패한 곡만 다시 시도할 수 있습니다. Node.js와 FFmpeg가 포함됩니다.
- 재생 엔진을 경량화하고 앨범 표지를 백그라운드에서 읽어 곡을 바꿀 때 화면이 더 빨리 반응합니다.

## 3.1.3 글꼴·가독성 개선

- 한글과 영문 글꼴을 Pretendard로 통일하고 작은 글씨, 줄 간격과 보조 글씨 대비를 개선했습니다.
- 글꼴은 앱에 포함되어 별도 설치 없이 표시되며, Windows 글꼴 설정은 바꾸지 않습니다.
- 긴 로그 경로 때문에 버튼이 밀려나던 문제를 수정했습니다.
- 아래 3.1.2의 보안·안정성 개선도 모두 포함합니다.

## 3.1.2 보안·안정성 업데이트

- 음악 재생·변환에 쓰는 내장 FFmpeg를 9.0.2로 갱신했습니다.
- 다른 실행 창에서 파일을 전달할 때 과도하거나 잘못된 요청으로 자원이 계속 늘어나지 않도록 제한했습니다.
- 빌드 구성요소를 갱신하고, 설치 안내의 Windows 보안 기능 해제 문구를 제거했습니다.

3.1.1 이상 정식판은 앱에서 **F2 → 업데이트 확인**으로 설치할 수 있습니다.

## 어떤 기능이 있나요?

| 기능 | 할 수 있는 일 |
| --- | --- |
| 음악 재생 | MP3, WAV, OGG, FLAC, M4A 파일 재생 · 셔플 · 반복 재생 |
| 소리 조절 | 10밴드 EQ와 프리셋 · 음소거 · 0.5~2.0배 재생 속도 |
| 재생목록 | 파일·폴더 끌어놓기 · 순서 변경 · 검색 · 즐겨찾기 |
| 가사 | LRC 동기 가사 표시 · 온라인 가사 검색 |
| 화면 꾸미기 | 4가지 스킨 · UI 배율 조절 · 창 분리와 붙이기 · 앨범아트 미니 모드 |
| 유튜브 → MP3 | 곡·재생목록 검색 또는 주소 붙여넣기 · 곡 선택 · 128 / 192 / 320 kbps · 저장 폴더 지정 |
| 온라인 업데이트 | 하루 한 번 새 버전 확인 · 앱에서 다운로드·검증·설치 |

## 처음 설치하기

1. [최신 릴리스](https://github.com/snowland213/TubeAmp-Releases/releases/latest)를 엽니다.
2. **Assets**에서 `TubeAmp-Setup-3.2.3.exe`를 다운로드합니다.
3. 설치 파일을 실행하고 안내에 따라 설치한 뒤 TubeAmp를 켭니다.
4. 음악 파일이나 폴더를 재생목록에 끌어다 놓고, 원하는 곡을 더블클릭합니다. `Ctrl + O`로 파일을 추가해도 됩니다.

음악 재생을 위해 Python이나 ffmpeg를 따로 설치할 필요는 없습니다. 필요한 구성요소가 설치 파일에 포함됩니다.
`.sha256`은 파일 검증용이며, GitHub가 표시하는 `Source code (zip / tar.gz)`는 실행·설치 파일이 아닙니다.

### 유튜브 MP3 변환을 쓰려면

인터넷에 연결한 뒤 빨간 유튜브 버튼을 누르세요. 변환에 필요한 Node.js가 포함되어 있습니다.
**유튜브 검색**에서 노래를 더블클릭하면 한 곡이 대기열에 들어갑니다. 재생목록에서는 전체 또는 선택한 곡을 가져옵니다. 긴 목록은 앞 100개 항목까지 표시합니다.
영상이나 재생목록 주소를 직접 붙여 넣을 수도 있습니다. 저장 위치와 음질은 변환 화면에서 고르세요.
온라인 가사 검색과 업데이트 확인에도 인터넷 연결이 필요합니다.

![TubeAmp 3.2.2의 재생목록 가져오기 화면. 브란덴부르크 협주곡 1번과 3번에 체크 표시가 있고 ‘선택한 2곡 가져오기’ 버튼이 보입니다.](./tubeamp-playlist-picker.png)

**재생목록에서 원하는 곡만 가져오기 · 3.2.2 정식판** — 위 화면처럼 곡을 클릭해 표시한 뒤 **선택한 2곡 가져오기**를 누르세요. 목록의 일곱 곡을 모두 받으려면 옆의 **전체 가져오기**를 누르면 됩니다.

*Choose tracks from a playlist in 3.2.2. Here, concertos No. 1 and No. 3 are checked. The bottom-right button imports those two tracks. The button beside it imports all seven.*

## 자주 쓰는 조작

| 키 / 조작 | 동작 |
| --- | --- |
| `Space` | 재생 / 일시정지 |
| `←` / `→` | 10초 뒤로 / 앞으로 |
| `Ctrl + ←` / `Ctrl + →` | 이전 곡 / 다음 곡 |
| `↑` / `↓`, 마우스 휠 | 음량 조절 |
| `M` | 음소거 |
| `Ctrl + O` | 음악 파일 추가 |
| `Ctrl + F` | 재생목록 검색 |
| `Ctrl + Z` | 재생목록에서 제거·비우기 되돌리기 |
| 앨범아트 클릭 / `Esc` | 미니 모드 열기 / 닫기 |
| `F1` / `F2` | 도움말 / 업데이트 확인 |

마우스 휠은 플레이어·EQ·미니 모드에서 음량만 5%씩 바꿉니다. 곡이나 재생 위치는 바뀌지 않습니다.
재생목록·가사·로그 위에서는 목록을 스크롤합니다. 더 많은 조작은 앱의 **?** 버튼 또는 `F1`에서 확인하세요.

## 업데이트

3.1.1부터 공식 배포 주소가 기본으로 연결되어 있습니다. 자동 확인을 켜 두면 하루 한 번 새 버전을 확인합니다.
직접 확인하려면 `F2`를 누르세요. 새 버전을 다운로드한 뒤 **설치하고 다시 실행**을 선택하면 됩니다.
변환 작업이 남아 있으면 작업을 마친 뒤 업데이트하세요.

- **3.0.2 이하:** 이번 설치 파일을 한 번 직접 설치해야 합니다.
- **3.1.0:** 업데이트 화면에 `snowland213/TubeAmp-Releases`를 한 번 등록하거나, 최신 설치 파일로 업데이트하세요.

## 궁금한 점 / 문제 해결

**변환이 안 돼요.**  
인터넷 연결과 영상이 유튜브에서 재생되는지 확인하세요. 계속 실패하면 `F2`로 최신 버전을 확인한 뒤 `LOG`에서 오류를 확인해 주세요. 유튜브 변경이나 영상별 제한에 따라 변환이 실패할 수 있습니다.

**가사가 없거나 곡과 맞지 않아요.**  
음악 파일과 같은 폴더에 같은 이름의 `.lrc` 파일을 넣거나, 가사 창의 온라인 검색을 사용하세요. 검색 결과와 동기 가사의 제공 여부는 곡마다 다릅니다.

**설치 파일에 ‘알 수 없는 게시자’가 표시돼요.**  
현재 배포본에는 코드 서명이 없습니다. 공식 릴리스의 파일 이름과 SHA256을 확인할 수 있습니다. Windows가 실행을 차단하면 설치를 중단하고 공식 릴리스 안내를 확인하세요. 보안 기능을 끄지 마세요. SHA256은 파일 일치 여부를 확인하는 값이며 게시자의 신원을 보증하지는 않습니다.

**설정은 어디에 저장되나요?**  
설정·재생목록·로그는 기본적으로 `%LOCALAPPDATA%\TubeAmp`에 저장됩니다. `F1 → 로그 폴더 열기`로 확인할 수 있습니다.

**어떻게 제거하나요?**  
Windows 설정의 **앱 → 설치된 앱 → TubeAmp → 제거**를 사용하세요.

## 문제 제보와 기능 제안

[Issues](https://github.com/snowland213/TubeAmp-Releases/issues/new)에 아래 내용을 남겨주시면 확인에 도움이 됩니다.

- 사용 중인 TubeAmp 버전과 Windows 버전
- 어떤 동작을 했는지, 기대한 결과와 실제 결과
- 오류 메시지 또는 문제가 보이는 화면
- 필요하면 `F1 → 진단 정보 복사` 내용과 관련 로그

진단 정보·로그·화면에 사용자 이름, 개인 폴더 경로 등이 보이면 가린 뒤 올려주세요.

---

이 저장소는 TubeAmp 설치 파일, 변경 사항, 사용 안내를 배포하는 곳입니다.
