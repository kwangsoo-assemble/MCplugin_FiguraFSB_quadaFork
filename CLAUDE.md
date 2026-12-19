# FiguraFSB — Figura Server Backend 플러그인 (Paper/Purpur 1.21.8)

Figura 클라이언트의 아바타 업로드/다운로드/핑을 공식 클라우드 대신 **접속 서버가 중계**하는
Spigot/Paper 플러그인. 공식 FSB 포크(Figura 1.20.6 브랜치)의 server-common+spigot을 분리해
1.21.8로 포팅하고 자체 확장을 얹었다. 짝꿍 클라이언트: `../figura_core_internal`.

## 빌드

- `JAVA_HOME="C:\Program Files\Java\jdk-21"` 지정 후 `./gradlew build` (Gradle 8.8 래퍼)
- 산출물: `spigot/build/libs/figura-fsb-<버전>.jar` (server-common 셰이딩 포함).
  `spigot-*-unshaded.jar`는 중간 산출물 — 서버에 넣지 말 것
- plugin.yml: name=FiguraFSB (데이터 폴더 `plugins/FiguraFSB/`), 명령 `/fsb`

## ★ GitHub 저장소 — 이 작업본을 그대로 올린다 (2026-10-10 — 🙋 규칙 변경)

이 폴더가 GitHub `kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork` 의 **작업본**이다 — 한글 주석 · 이 CLAUDE.md 까지 그대로 올라간다.
옛 «공개판» 사본(`figura_fsbplugin_but_ai_edited` — 같은 코드에 주석만 영어)은 2026-10-10 에 없앴다 — 그 이력은 이 저장소에 합쳐 두었다.

- 매듭마다 로컬 커밋 → `python ../../../mc_content_production/projects/mc_repositories/tools/repos.py publish fsbplugin` 로 푸시한다
  (세션이 자동으로 한다 · `--force` 금지 · 원격이 앞서 있거나 README 동기가 빨가면 멈춘다 — 하네스 `CLAUDE.md` 「외부 저장소 — mc_repositories」).
- README.md 는 영어 겉장(짧게)이고 자세한 것은 GitHub 위키다 — 위키 원본은 하네스 `projects/mc_repositories/wiki/MCplugin_FiguraFSB_quadaFork/`. 기능을 바꾸면 그 장 · `History.md` 를 고치고
  `repos.py wiki fsbplugin`(README 는 표 · 기능 목록이 바뀔 때만).
- 레포 이름 규칙 — `MCmod_` / `MCplugin_` + 프로젝트 이름 (+ 포크는 `_quadaFork`). 버전은 `기본버전.N` — 업스트림 버전 뒤 넷째 자리가 포크 판 번호다(2026-10-23 M41 · 그 전 꼬리 `-but-ai-edited.N`).
- ★ **버전 · 릴리스** (🙋 2026-10-10 «기능 업데이트 할때마다 버전명 올리는 처리»): jar 에 들어가는 코드가 바뀌면 `gradle.properties` 의 `mod_version` 를 올린다 —
  포크는 `기본버전.N` 의 **N+1**(원본 버전이 바뀌면 원본을 따르고 `.1` 부터). 그 작업의 **첫 코드 수정과 함께** 올리고(같은 작업의
  시험 배포는 같은 버전) → 빌드 · 배포 · 이 PC 시험 통과 → 그 턴에 `repos.py release fsbplugin`(태그 + GitHub Release 에 jar). 문서만 바뀌면 안 올린다.
  안 올리면 `repos.py status` 가 `VERSION_STALE` · 올리고 안 내면 `UNRELEASED` 로 빨갛다.
- `LICENSE.md` — PolyForm Noncommercial 1.0.0 (원본 Figura 와 같다 · 옛 공개판에서 옮김).
- `API.md` 는 한글이다 — 옛 공개판의 영어 번역본은 이 레포 이력(2026-10-10 이전 커밋)에 남아 있다.
- `server-common/` 을 고쳤으면 코어 작업본(`../figura_core_internal`)으로 복사까지 해야 끝이다.

## 모듈

- `server-common/` — MC 의존 0(brigadier+gson만)인 프로토콜/로직 본체.
  **이 프로젝트가 원본(source of truth)** — 수정 후 클라 프로젝트
  `../figura_core_internal/server-common/src`로 통째 복사 동기화 필수 (불일치 = 와이어 파손)
- `spigot/` — Bukkit 플러그인(플러그인 메시지 채널 `figura:*`), 공개 API는 `api/` 패키지

## 원본 대비 자체 변경 (프로토콜/기능)

1. **CustomFSBPacket 확장**: `(avatarOwner UUID, id, data)` — 비호스트 아바타 통신 지원.
   공식 FSB 클라와 와이어 비호환. id = 패킷 이름의 Java String.hashCode()
2. **컨픽**: `allowNonHostPackets`(기본 false) — false면 avatarOwner≠sender인 C2S를 서버가 버림.
   S2C 방향은 스위치와 무관하게 항상 라우팅
3. **`/fsb reload`** (권한 figura.reload, 기본 OP) + `FiguraFSBApi.reloadConfig()`.
   핸드셰이크 전달 값(핑/아바타 제한)은 리로드 후 접속자부터 적용
4. **핑 레이트리밋 return 버그 수정** (원본은 에러 패킷만 보내고 차단 안 했음)
5. **타 플러그인 공개 API** (`org.figuramc.figura.server.api`, 원본에 없음):
   - `FiguraFSBApi`: sendPing/broadcastPing, sendServerPacket(receiver[,avatarOwner],name,data),
     onServerPacket(name,listener)(이름당 1개, 덮어씀), isConnected, reloadConfig
   - `FSBPingEvent`(Bukkit 이벤트, 취소 가능) — 핑 수신 감지
   - server-common `PingReceivedEvent`(내부 이벤트 버스)
6. **Spigot 신버전 호환**: `CraftPlayer.addChannel/removeChannel` 제거 대응 —
   `SpigotUtils`가 구메서드 → 신 `channels()` Set 직접 조작 순으로 폴백

## 컨픽 수치 의미 (플레이어당·초당)

`pingsRateLimit: 32` = 초당 32회, `pingsSizeLimit: 1024` = 초당 1KB (카운터 20틱 리셋).
핑 1개 하드캡 ~32,745B(플러그인 메시지 한계). 서버 패킷(`figura:ping/server`)엔 레이트리밋 없음
(패킷당 32,762B).

## CH(CommandHelper) 연동

CHFeatures 확장(`mc_repositories/plugins/CHFeatures`)이 이 플러그인 API를 MethodScript 함수로 노출:
`fsb_send_packet(receiver,[avatarOwner,]name,data)`, `fsb_register_packet(name)`,
`fsb_is_connected(player)`, 이벤트 `fsb_server_packet`. CHFeatures 빌드 시 이 플러그인 jar를
libs/에 복사해 install-file 해야 함 (provided 의존).

## 관련 문서

- **타 개발자/플러그인 연동 가이드**: `API.md` (핑·서버패킷 사용법, 리플레이 state/signal 설계 포함)
- 서버 CH↔아바타 브리지 규약: mc_content_production 하네스 `knowledge/shared/fsb_bridge_system.md`

## 26.4 가지 (시험 · 하네스 M79)

- Paper 26.4 용 시험 가지 `26.4` 는 **별도 작업 폴더** `../figura_fsbplugin_internal_26.4`(git worktree)에 있다 — 26.3 가지 끝(`caa9404`)에서 땄다 · 코드는 main 과 같고 빌드 설정만 26.4(JDK 25 · Gradle 9.5.1 · `paper-api 26.4.build.58-alpha`)
- 판은 26.3 가지에서 이어 센다(`0.1.6.2+26.4`) · 26.3 가지는 2026-12-10 에 멈췄다(아래 절은 이력)
- `server-common/` 을 고치면 main · 26.4 가지와 코어 두 가지(`../figura_core_internal` · `../figura_core_internal_26.4`)에 같게 — 다르면 통신이 깨진다
- 배포 `projects/mc_repositories/tools/deploy_264.py`(시험 서버) · 푸시 `repos.py publish fsbplugin_264` · 릴리스 `repos.py release fsbplugin_264`(«Latest» 아님)
- README 는 main 과 **같은 바이트**로 둔다

## 26.3 가지 (하네스 M43 · 2026-12-11 지원 끝 — 가지 · 원격 가지 · 작업 폴더를 지웠다 · 26.4 가 이어받았다 · 아래는 이력)

- Paper · Purpur 26.3 용 시험 가지 `26.3` 은 **별도 작업 폴더** `../figura_fsbplugin_internal_26.3`(git worktree)에 있다 — 코드는 main 과 같고 빌드 설정만 26.3(JDK 25 · Gradle 9.5.1 · `paper-api 26.3.build.214-stable`)
- `server-common/` 을 고치면 두 가지와 코어 두 가지(`../figura_core_internal` · `../figura_core_internal_26.3`)에 같게 — 다르면 통신이 깨진다
- 배포 `projects/mc_repositories/tools/deploy_263.py`(시험 서버) · 푸시 `repos.py publish fsbplugin_263` · 릴리스 `repos.py release fsbplugin_263`(«Latest» 아님)
- README 는 main 과 **같은 바이트**로 둔다 — main 에서 README 를 고치면 이 가지에도 복사한다
