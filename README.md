# 에버메이든 Switch 한국어 패치

Nintendo Switch 일본판 《에버메이든 ~타락한 동산의 아가씨들~》 기본판 v0용 비공식 한국어 모드입니다. 타이틀 ID는 `01008DC019F7A000`입니다. 기존 게임에 모드 폴더를 추가해 사용합니다. 모드 설치에는 새 NSP 생성이나 `prod.keys` 입력이 필요하지 않습니다.

## 다운로드

사용하는 환경에 맞는 ZIP 하나를 받으세요.

| 환경 | 한국어 패치 1.0 |
| --- | --- |
| Switch 에뮬레이터 | [에뮬레이터용 ZIP](https://github.com/sirecoymarsh/evermaiden-switch-korean-patch/releases/download/v1.0.0/EverMaiden-KO-v1.0.0-Emulator.zip) |
| Atmosphère를 사용하는 Switch | [Switch SD 카드용 ZIP](https://github.com/sirecoymarsh/evermaiden-switch-korean-patch/releases/download/v1.0.0/EverMaiden-KO-v1.0.0-Atmosphere.zip) |

다운로드한 파일의 SHA-256은 [체크섬 목록](https://github.com/sirecoymarsh/evermaiden-switch-korean-patch/releases/download/v1.0.0/SHA256SUMS.txt)에서 확인할 수 있습니다.

## 설치

**에뮬레이터**에서 게임을 종료하고 게임 목록의 에버메이든을 우클릭해 **모드 폴더 열기**를 선택하세요. ZIP 안의 `EverMaidenKO` 폴더를 통째로 복사합니다. 설치 후 `EverMaidenKO` 바로 아래에 `romfs`와 `exefs`가 보여야 합니다.

**Atmosphère 사용 기기**에서는 게임을 완전히 종료한 뒤, ZIP 안의 `atmosphere` 폴더를 microSD 카드 최상위에 복사해 기존 폴더와 병합하세요. 다른 모드와 파일 경로가 겹치면 기존 파일을 먼저 보관하세요. 순정 Switch는 SD 카드의 게임 모드를 읽지 않습니다.

기존 게임을 실행해 타이틀에 **처음부터 · 이어하기 · 환경 설정 · 감상**이 표시되면 적용된 것입니다. 해제 방법은 각 ZIP의 `설치 안내.txt`에 있습니다.

## 수록 내용과 검증

본편과 EX 시나리오, 지도, 메뉴·도움말, 글꼴, 화자 이름과 대화 기록, 자막 영상 4편을 한국어화했습니다. EX는 원작의 개방 조건을 따릅니다.

일본판 v0 원본을 yuzu에서 실행해 한국어 타이틀·본문·화자 이름·대화 기록을 확인했습니다. 모드를 해제한 뒤 같은 롬이 일본어로 돌아오는 것도 확인했습니다. 실물 Switch와 Ryujinx에서의 실행은 아직 확인하지 않았습니다.

시나리오는 제미나이 번역과 Codex 교정본을 사용했습니다. 글꼴의 저작권 표기와 배포 조건은 [글꼴 라이선스](licenses/Font-OFL.txt)에 있습니다.
