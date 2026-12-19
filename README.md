# Noticker

Windows 바탕화면에 스티커 메모를 붙여 두면 Notion 데이터베이스와 자동으로 동기화되는 앱입니다.

- 플랫폼: Windows 10 64비트 이상
- 최신 버전: [Releases](https://github.com/slpzjvl0102/Noticker/releases/latest)에서 `Noticker-win-Setup.exe`
- 상태: 직접 쓰면서 계속 다듬고 있는 앱입니다. 자동 업데이트로 새 버전이 바로 반영됩니다.

<!-- 스크린샷 자리: 바탕화면의 스티커 여러 장, Notion DB에 동기화된 모습, 포모도로 타이머 다이얼 -->

## 만든 이유

떠오른 생각은 바로 적지 않으면 사라지는데, 그때마다 Notion을 열면 생각의 흐름이 끊깁니다.
그래서 바탕화면 스티커에 빠르게 적기만 하면 Notion 워크스페이스로 알아서 모이는 메모 앱을 제가 쓰려고 만들었습니다.

## 주요 기능

- **스티커 메모:** 트레이 아이콘이나 단축키(기본 `Ctrl+Alt+N`)로 바로 새 스티커를 열어 적습니다. 위치·크기·내용은 재부팅 후에도 그대로이고, 모니터별로 위치를 기억합니다.
- **Notion 자동 동기화:** 입력을 멈추고 약 1.5초 뒤 Notion DB로 보냅니다. 스티커 왼쪽 위 점 색으로 상태를 보여 줍니다(초록 완료, 노랑 대기, 빨강 실패).
- **Notion에서 고친 내용 반영:** Notion에서 수정한 내용을 주기적으로 가져옵니다. 양쪽에서 동시에 고쳤을 때는 스티커 내용을 지키고 알려 줍니다.
- **Notion 페이지 가져오기:** 아직 스티커가 없는 Notion 페이지를 골라서 스티커로 가져옵니다.
- **서식과 목록:** 굵게·밑줄과 중첩 불릿 리스트를 지원하고, Notion과 양방향으로 맞춥니다.
- **카테고리 색:** Notion DB의 Select 속성을 카테고리로 써서 스티커 색을 Notion 색과 맞춥니다.
- **포모도로 타이머:** 남은 시간이 줄어드는 다이얼 타이머와 직접 시간을 정하는 모드. 타이머가 도는 동안 트레이 아이콘도 남은 시간만큼 줄어드는 모양으로 바뀝니다.
- **메모 목록·설정:** 모든 메모를 카드 목록으로 보고, 처음 실행 때 2단계 마법사로 Notion을 연결합니다. Windows 시작 시 자동 실행, 고배율 화면 대응.
- **자동 업데이트:** GitHub Release에서 새 버전을 확인해 적용합니다.

## 사용법

[최신 Release](https://github.com/slpzjvl0102/Noticker/releases/latest)에서 `Noticker-win-Setup.exe`를 받아 한 번 설치하세요.
이후에는 앱이 시작 1분 뒤와 6시간마다 새 버전을 확인해 받아 두고, 트레이 메뉴의 **재시작하여 업데이트**를 누르거나 다음 실행 때 자동 적용됩니다.
설치 위치는 `%LOCALAPPDATA%\Noticker`, 데이터(`%APPDATA%\Noticker\noticker.db`)는 업데이트·재설치와 무관하게 유지됩니다.
Notion 연결(API Token, Database) 방법은 `GUIDE.txt`를 참고하세요.

> 코드 서명이 없어 처음 설치할 때 SmartScreen 경고가 나옵니다 (추가 정보 → 실행). 업데이트 때는 나오지 않습니다.

## 기술 스택

- WPF (.NET 8)
- SQLite (Microsoft.Data.Sqlite)
- Notion REST API v1
- Velopack (설치·자동 업데이트), GitHub Actions (Release 배포)
- xUnit 테스트 (`Noticker.Tests`)

## 구조

| 경로 | 내용 |
|---|---|
| `Windows/` | 스티커, 메모 목록, 설정, 첫 실행 마법사, Notion 가져오기, 포모도로 창 |
| `Sync/` | Notion 클라이언트, 보내기 대기열·재시도, 가져오기(pull) 판정, Notion 블록 변환 |
| `Data/`, `Models/` | SQLite 저장소와 모델 |
| `Services/` | 포모도로 상태 머신 |
| `Styles/` | 공유 스타일과 색 토큰 ([DESIGN.md](DESIGN.md)) |
| `Noticker.Tests/` | 동기화 판정, 블록 변환, 포모도로, 다이얼 계산 등 테스트 |

## 개발 환경

**요구사항**: .NET 8 SDK, Windows

```bash
# 실행 (개발용)
dotnet run

# 단일 exe로 빌드 (배포용)
dotnet publish -c Release -r win-x64 --self-contained
```

publish 결과물은 `bin\Release\net8.0-windows\win-x64\publish\` 아래에 생성됩니다.

## 새 버전 배포

1. `Noticker.csproj`의 `<Version>`을 올립니다 (예: `2026.11.23` → `2026.11.30`, 항상 이전보다 커야 함).
2. main에 merge한 뒤 GitHub → **Actions → Release → Run workflow**를 누릅니다.
3. 테스트 → publish → Velopack 패키지 → Release `v<Version>` 생성까지 자동으로 진행됩니다. 설치된 앱은 이 Release를 보고 업데이트합니다.

## 다음에 할 일

예정 작업은 [TODOS.md](TODOS.md)에 있습니다. 포모도로 세션을 Notion에 기록하고, 스티커 하나를 할 일로 정해 집중 시간을 재는 기능을 고려하고 있습니다.
