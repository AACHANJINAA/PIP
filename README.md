# Slay The Lord (S.T.L) : 구원자의 뒤틀린 웃음

DirectX 12 자체 엔진 클라이언트와 IOCP 권위 서버로 만든 3인칭 협동 소울류 액션 RPG입니다.
한국공학대학교 게임공학과 졸업작품(팀 PIP)입니다.

> 뒤틀린 타락한 마나의 세계, 잊힌 용사의 기억(무기)을 깨워 거짓된 신을 처단하라.

| 항목 | 내용 |
|---|---|
| 장르 | 3D MO, 3인칭 협동 액션 RPG |
| 플랫폼 | PC (Windows) |
| 클라이언트 | C++ / DirectX 12 자체 제작 엔진 |
| 서버 | C++ / Windows IOCP 기반 전용 서버 |
| 기획 및 아트 | https://s.craft.me/6oQYGiXJMdJI0Y |

## 게임 소개

플레이어는 기억을 잃은 이세계의 용사 '아웃랜더'입니다. 파티원과 함께 필드의 몬스터를 처치하고 퀘스트를 진행해 대검 스킬을 해금한 뒤, 성을 지키는 보스 '강철의 망령, 테이너'에 도전합니다.

- 회피와 공격 타이밍이 중요한 논타겟팅 근접 전투와 락온
- 퀘스트, 레버와 엘리베이터 같은 상호작용, 컷씬 연출
- 메인 필드 → 성 → 보스전으로 이어지는 스테이지

## 조작법

| 키 | 동작 |
|---|---|
| W, A, S, D | 이동 |
| 마우스 이동 | 카메라 |
| 마우스 왼쪽 버튼 | 공격 |
| 마우스 오른쪽 버튼 | 대검 스킬 (해금 후, 마나 80 소모) |
| 왼쪽 Shift | 대시 |
| Space | 점프 |
| Tab / 마우스 가운데 버튼 | 락온 |
| F | 상호작용 (NPC, 레버) |
| Q | 퀘스트 창 |
| E | 조작법 창 |
| F11 | 전체 화면 |

## 주요 기술

### 클라이언트

- **렌더링**: PBR/IBL, 캐스케이드 그림자(CSM), 프러스텀·오클루전 컬링, 인스턴싱, 지형·폴리지
- **GPU 파티클**: 컴퓨트 셰이더 기반 범용 파티클과 Lua 이펙트 프리셋(실행 중 다시 읽기)
- **엔진 구조**: GameObject-Component 구조, 씬 관리, 비동기 리소스 로딩
- **툴**: ImGui 기반 무기 소켓 편집 씬과 디버그 패널

### 서버

- **IOCP + 방 단위 로직**: IO 스레드와 로직 스레드를 분리하고, 방마다 잡 큐와 Jolt 물리 시스템을 따로 실행
- **AI**: 비헤이비어 트리와 Recast/Detour 내비메시 길찾기
- **데이터**: 몬스터·퀘스트·플레이어 수치를 Lua로 관리

### 네트워크 동기화

- 서버 시각 추정과 스냅샷 보간(에르미트, slerp)
- 과거 스냅샷을 이용한 서버 리와인드 피격 판정
- 셀 기반 관심 영역(AOI)과 NPC 이동 묶음 전송

더 자세한 구조는 [CODEMAP.md](CODEMAP.md)에 있습니다. 코드맵에 나오는 `기획 & 계획` 문서와 `TextureTools`는 이 저장소에 포함하지 않았습니다.

## 빌드와 실행

**필요한 것**: Windows 10/11, DirectX 12 지원 GPU, Visual Studio 2022(C++ 데스크톱 개발, v143), [Git LFS](https://git-lfs.com)

1. 저장소를 받습니다. 용량이 크니 여유 공간을 넉넉히 준비하세요.
   ```
   git lfs install
   git clone https://github.com/AACHANJINAA/PIP.git
   ```
2. `Server/Server.sln`과 `Client/Client.sln`을 각각 **Release | x64**로 빌드합니다. 클라이언트의 NuGet 패키지(Assimp, DirectXTex)는 빌드할 때 복원됩니다.
3. 서버를 먼저 실행합니다: `Server/x64/Release/STL_Server.exe`
4. 클라이언트를 실행합니다: `Client/x64/Release/STL_Client.exe`
5. 접속 창에 서버 주소와 이름을 입력합니다. 같은 PC에서 실행하면 기본값 `127.0.0.1`을 그대로 쓰면 됩니다. 서버는 TCP 19001 포트를 사용합니다.

## 폴더 구조

| 폴더 | 내용 |
|---|---|
| `Client` | DirectX 12 클라이언트와 게임 리소스 |
| `Server` | IOCP 게임 서버, Lua 데이터, 내비메시 |
| `Common` | 패킷, 시계, 경로 관리 등 공용 코드와 맵 데이터 |
| `Jolt` | Jolt Physics 소스, 라이브러리, 물리 기록 뷰어 |
| `StressTest` | 서버 부하 테스트 클라이언트 |
| `Tools` | 배포 폴더 생성 등 보조 스크립트 |

## 팀 PIP

| GitHub | 담당 |
|---|---|
| [@AACHANJINAA](https://github.com/AACHANJINAA) | 클라이언트 |
| [@DreamDaeWon](https://github.com/DreamDaeWon) | 클라이언트 |
| [@pkj7323](https://github.com/pkj7323) | 서버 |

## 사용한 라이브러리

[Jolt Physics](https://github.com/jrouwe/JoltPhysics), [FMOD](https://www.fmod.com), [Dear ImGui](https://github.com/ocornut/imgui), [Assimp](https://github.com/assimp/assimp), [DirectXTex](https://github.com/microsoft/DirectXTex), [Lua](https://www.lua.org), [Recast/Detour](https://github.com/recastnavigation/recastnavigation), [nlohmann/json](https://github.com/nlohmann/json), [stb_image](https://github.com/nothings/stb)

## 음원과 에셋 안내

- 개발 중 타이틀과 분수 연출에 몬스터 헌터 시리즈 OST(© CAPCOM)를 임시로 사용했습니다. 저작권 때문에 음원 파일은 저장소에 포함하지 않았으며, 파일이 없어도 해당 음악만 재생되지 않고 게임은 실행됩니다.
- 비상업적인 졸업작품입니다. 외부 라이브러리와 에셋의 권리는 각 저작권자에게 있습니다.
