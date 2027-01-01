# 아이리스 눈 조작 (IrisControl)

*[English below](#english)*

손이나 몸을 마음대로 움직이기 어려운 분이 **눈으로 PC를 혼자 쓰실 수 있게** 만든 Windows 프로그램입니다.
화면의 큰 버튼을 잠깐 바라보면 그 버튼이 눌립니다.

## ⬇ 내려받기

**[IrisControl.zip 내려받기 (최신판)](https://github.com/githumfirst/IrisControl/releases/latest/download/IrisControl.zip)**

지난 판과 바뀐 내용은 [Releases](https://github.com/githumfirst/IrisControl/releases)에 있습니다.
자세한 안내(그림 포함)는 블로그에 있습니다: https://glitchingant.blogspot.com

## 할 수 있는 일

| 기능 | 내용 |
|---|---|
| 유튜브 | 영상·쇼츠 고르기, 재생·멈춤, 소리 크게·작게, 검색 (건너뛸 수 있는 광고는 자동으로 넘김) |
| 카카오톡 | 가족 대화방 열기, 자주 쓰는 말 보내기, 지난 대화 넘겨 보기 |
| 자판 | 한글·영어·숫자·특수문자 자판 (화면 언어와 상관없이 모두 사용), 단어 예측(자주 쓰는 말, 한 번 쓴 낱말, 초성으로 찾기: ㅁㅈ → 물 주세요, 자주 쓰는 낱말 사전). 바라보기 어려운 가장자리·구석 키는 1.5배 크게, 단어 예측 줄은 맨 아래에 띄워서 |
| 날짜·시각 | 어느 화면에서나 년·월·일·요일과 시각이 보임 |
| 지도 | 네이버 지도·부동산·PC 지도, 확대·축소 버튼, 넓은 이동 키(위·아래·왼쪽·오른쪽 조각 + 가운데 마름모 [가운데로]), 바라본 곳을 3배로 키워 정확히 누르기, 장소를 쓰면 바로 그 위치로 이동 |
| 즐겨찾기 | 자주 가는 사이트·프로그램 열기, 글자 크기 조절, 위아래 넘기기 |
| 의사소통 | 아이리스 톡(눈으로 쓴 글을 크게 보여 주고 소리로 읽어 줌) 또는 Optikey 고르기. [메뉴로]로 돌아오면 Optikey는 저절로 꺼짐 |
| 호출 벨 | "딩동댕" + 말 읽어 주기로 보호자 부르기 (말은 가족이 바꿀 수 있음) |
| 잠시 쉬기 | 풍경 사진(또는 가족 사진)을 보며 쉬기, 화면을 봐도 아무것도 눌리지 않게 잠그기, 사진을 볼 때는 시선 점을 숨기고 버튼을 투명하게 |
| **잠시 내리기** | 설정 화면의 [잠시 내리기](눈으로도 누를 수 있음) 또는 **Ctrl + Alt + I** 로 화면을 내리고, 위쪽의 [아이리스 다시 열기]를 바라보거나 같은 단축키로 돌아오기 |
| **다시 시작** | 설정 화면의 [다시 시작]을 바라보면 프로그램을 껐다 켬 (이상할 때 사용하시는 분이 직접) |

화면 언어는 Windows 표시 언어를 따라갑니다 (표시 언어가 한국어면 한국어, 그 밖에는 영어).

## 준비물

- Windows 10 또는 11 PC
- **Tobii Eye Tracker 5**: 모니터 아래에 붙여 USB로 연결하는 막대 모양 장치로, 화면의 어디를 바라보는지 읽어 줍니다.
  Tobii Experience 설치와 사용하실 분의 눈으로 **보정**까지 마쳐 주세요.
- (선택) 카카오톡 PC 버전 (자동 로그인), Optikey

## 설치

1. `IrisControl.zip`을 내려받아 마우스 오른쪽 버튼 → **모두 압축 풀기**
2. 풀린 폴더의 **`install.cmd`** 두 번 누르기
3. "Windows의 PC 보호" 창이 뜨면 **[추가 정보] → [실행]**
4. "변경을 허용하시겠어요?" 창에서 **[예]**
5. "Installation complete!" → "Start it now? (Y/N)"에 **Y** (설치 안내는 영어로 나옵니다)

설치하면 `C:\Program Files\IrisControl`, 바탕화면 바로가기, 이 프로그램 전용 서명 확인용 인증서가 생깁니다.

**PC를 켜면 아이리스가 자동으로 실행됩니다** (1.2.5부터 기본 켜짐). 끄려면 설정 맨 위 "PC를 켤 때"의 체크를 풀고 [저장]을 누르세요.
(다른 프로그램 위에 버튼을 띄우고 누르려면 Windows가 서명을 확인하기 때문입니다. 서명용 비밀 키는 만들자마자 지워서 다른 곳에 쓸 수 없습니다.)
지우려면 같은 폴더의 `uninstall.cmd`를 실행하세요.

## 사용 조건

- **개인·가정: 무료**
- 병원·요양시설 등 이용료를 받는 기관: 기관당 월 29,900원 구독
- 이익을 내지 않는 단체나 꼭 필요한 경우: 메일로 신청하시면 무료

자세한 내용은 [LICENSE.md](LICENSE.md)를 보세요.

> 이 프로그램은 의료기기가 아니며, 호출 벨은 병원의 간호사 호출 장치나 응급 호출 장치를 대신하지 않습니다.

## 문의

WeListenToCustomer@gmail.com — 문제가 생기면 설정 화면의 [로그 폴더 열기]에서 그날 날짜 파일을 붙여 보내 주세요.

---

## English

**Iris Eye Control** is a Windows program that lets people who cannot freely move their hands or body **use a PC on their own with their eyes**.
Look at a large button on the screen for a moment, and it is pressed.
The screen language follows the Windows display language: Korean if it is Korean, English otherwise.

**[Download IrisControl.zip (latest)](https://github.com/githumfirst/IrisControl/releases/latest/download/IrisControl.zip)**

| Feature | What it does |
|---|---|
| YouTube | Pick videos and Shorts, play/pause, volume, search (skippable ads are skipped automatically) |
| KakaoTalk | Open family chats, quick phrases, scroll through earlier messages |
| Keyboard | Korean, English, number and symbol keyboards (all available whatever the screen language), word prediction (built-in phrases, words you have used, Korean initial-consonant search with a common-word list); keys at the edges and corners are 1.5x larger, and the prediction row sits apart at the bottom |
| Date and time | Always shown on every Iris screen |
| Maps | Open map sites; zoom buttons; large move keys (four wedge keys around a diamond [Center] key); a 3x magnifier for precise clicks; type a place to go straight there (Naver maps) |
| Favorites | Open favorite sites and programs, text size, scrolling |
| Talk | Choose Iris Talk (shows what you type in large letters and reads it aloud) or Optikey, which closes by itself when you return |
| Call bell | Chime plus a spoken message to call a caregiver (the messages can be changed) |
| Rest | Rest while viewing landscape (or family) photos; looking at the screen presses nothing; the gaze dot is hidden while you look at the photo |
| **Minimize** | Hide the screen with [Minimize] in Settings (also by looking at it) or **Ctrl + Alt + I**; come back by looking at [Open Iris again] at the top or with the same shortcut |
| **Restart** | Look at [Restart] in Settings to close and reopen the program (the user can do it alone if something looks wrong) |

**You need:** a Windows 10 or 11 PC and a **Tobii Eye Tracker 5** (a bar attached under the monitor that reads where you are looking), with Tobii Experience installed and calibrated for the user's eyes.

**Install:** unzip `IrisControl.zip` → double-click **`install.cmd`** → if "Windows protected your PC" appears, **[More info] → [Run anyway]** → **[Yes]** → "Installation complete!". To remove it, run `uninstall.cmd`. Iris **starts automatically when the PC starts** (on by default since 1.2.5); to turn this off, uncheck it at the top of Settings ("When the PC starts") and press [Save].

**Terms:** **free for individuals and families**; organizations that charge their users for services (hospitals, nursing homes, etc.): $30 per month per organization; non-profits or cases of real need: free on request. See [LICENSE-en.md](LICENSE-en.md).

> This program is not a medical device, and the call bell does not replace a hospital nurse-call or emergency call system.

**Contact:** WeListenToCustomer@gmail.com
