# Avocet Tutor 주단위 세부 개발 계획서 (`weekly-plan.md`)

- **프로젝트명**: `avocet-tutor`
- **기준 문서**: [`docs/development-plan.md`](development-plan.md) (§8 단계별 개발 로드맵)
- **라이선스**: Apache License, Version 2.0
- **기반 환경**: Avocet (`edition = "2026"`), `avocet-terminal` (`v0.1.0`)

---

## 1. 버전 명명 규칙 및 운영 원칙

### 1.1. 주간 마일스톤 버전 체계 (`0.<Phase>.<Week>`)

모든 주단위 작업 마일스톤은 **`0.<Phase번호>.<Phase내 주차>`** 형식의 버전 식별자를 갖습니다.

- **`0`**: 정식 `1.0.0` 릴리즈 이전의 사전 개발 메이저 버전
- **`<Phase>`**: [`docs/development-plan.md`](development-plan.md) §8에 정의된 개발 단계 번호 (`1` ~ `6`)
- **`<Week>`**: 해당 Phase 내부에서의 주차 번호 (`1`부터 시작하여 매주 1씩 증가, 다음 Phase 진입 시 `1`로 초기화)
  - 예: **Phase 1**의 첫째 주 = **`0.1.1`**, 셋째 주 = **`0.1.3`**
  - 예: **Phase 3**의 첫째 주 = **`0.3.1`**, 넷째 주 = **`0.3.4`**

### 1.2. 주간 완료 게이트 (Weekly Definition of Done)

매주 마일스톤(`0.P.W`)을 완료 처리하기 전에 반드시 다음 공통 품질 기준을 통과해야 합니다.

1. **정규 포매팅 유지**: `avocet fmt src --check` 무오류 통과
2. **정적 타입·계약·MVS 검증**: `avocet check` 에러 0건
3. **단위 테스트 통과**: 해당 주차 신규 기능에 대한 인라인 `test "..." { ... }` 블록 작성 및 `avocet test` 100% 통과
4. **빌드 가능 상태 유지**: 임시 플레이스홀더 없이 프로젝트가 항상 `avocet build`로 실행 바이너리를 생성할 수 있는 상태 유지

---

## 2. 전체 일정 요약 (총 6개 Phase · 19주)

| Phase | 마일스톤 버전 | 누적 주차 | 주간 핵심 목표 요약 | 주요 산출물 |
| :--- | :---: | :---: | :--- | :--- |
| **Phase 1**<br>외부 도움말 규격(`.avhc`)<br>로더 및 빌더 기반 | `0.1.1` | Week 1 | AHF v1 데이터 스키마 및 `.avhc` 로더·무결성 검증기 | `src/format/schema.avo`, `loader.avo` |
| | `0.1.2` | Week 2 | 저작용 확장 마크다운(`book.json` + `.md`) 컴파일러 | `src/format/md_compiler.avo` |
| | `0.1.3` | Week 3 | `avocet doc`(`llms.txt`) 임포터 및 `build-help` CLI 빌더 | `src/format/doc_importer.avo`, `main.avo` |
| **Phase 2**<br>다중 볼륨 카탈로그 및<br>TUI 코어 내비게이션 | `0.2.1` | Week 4 | 볼륨 자동 탐색(Discovery), 다중 마운트 카탈로그 및 히스토리 스택 | `src/catalog/discovery.avo`, `collection.avo`, `history.avo` |
| | `0.2.2` | Week 5 | `app.Session` 런타임, 3종 컬러 테마 및 상단 고정 메뉴 바 | `src/ui/theme.avo`, `menubar.avo`, `src/app/*` |
| | `0.2.3` | Week 6 | 전체 통합 목차(TOC) 홈 화면, 접기/펼치기 및 기본 키·마우스 탐색 | `src/ui/toc_view.avo` |
| **Phase 3**<br>리치 컨텐츠 리더,<br>좌측 개요 패널 & 링크 | `0.3.1` | Week 7 | 가상 줄(Visual Line) 줄바꿈 레이아웃 엔진 및 행/페이지/휠 스크롤 | `src/ui/reader_view.avo` |
| | `0.3.2` | Week 8 | Avocet/TOML/CLI 구문 강조기 및 코드·API 시그니처 카드 렌더러 | `src/highlight/avocet_lexer.avo`, `cli_toml_lexer.avo` |
| | `0.3.3` | Week 9 | 표·콜아웃·금지 패턴 비교 카드 및 볼륨 간 `avhelp://` 하이퍼링크 | `src/ui/reader_view.avo`, `collection.avo` |
| | `0.3.4` | Week 10 | 토글형 좌측 전체 개요 패널(Outline Sidebar) 및 반응형 레이아웃 | `src/ui/outline_panel.avo` |
| **Phase 4**<br>검색·색인 엔진(`/`, `?`, `i`)<br>및 TUI 편의 기능 | `0.4.1` | Week 11 | 본문 실시간 검색(`/`), 셀 하이라이트 및 입력 우선순위 상태 머신 | `src/search/local_search.avo`, `keymap.avo` |
| | `0.4.2` | Week 12 | 전 볼륨 통합 검색(`?`) 및 CHM 스타일 심볼·키워드 색인(`i`) | `src/search/global_index.avo`, `modals.avo` |
| | `0.4.3` | Week 13 | 클립보드 코드 복사(OSC 52 폴백), 북마크·진도 저장 및 관리 모달 | `src/storage/user_state.avo`, `modals.avo` |
| **Phase 5**<br>공식 외부 도움말 3대 볼륨<br>& 패키지 레퍼런스 구축 | `0.5.1` | Week 14 | `avocet-lang.avhc` 전반부 집필 (Part I ~ III: 기초 문법·타입·모듈) | `help-src/avocet-lang/*`, `help/avocet-lang.avhc` |
| | `0.5.2` | Week 15 | `avocet-lang.avhc` 후반부 집필 (Part IV ~ VII: MVS·계약·FFI·진단) | `help-src/avocet-lang/*`, `help/avocet-lang.avhc` |
| | `0.5.3` | Week 16 | `avocet-stdlib.avhc` 18개 표준 라이브러리 전 모듈 레퍼런스 구축 | `help-src/avocet-stdlib/*`, `help/avocet-stdlib.avhc` |
| | `0.5.4` | Week 17 | `avocet-tools.avhc` 공식 도구 매뉴얼 완결 및 `avocet-terminal.avhc` 검증 | `help-src/avocet-tools/*`, `help/*.avhc` |
| **Phase 6**<br>크로스 플랫폼 통합 검증<br>및 릴리즈 패키징 | `0.6.1` | Week 18 | 대용량 볼륨 로딩·검색 성능 최적화 및 Windows/Linux 실환경 호환성 검증 | 성능 벤치마크, 플랫폼 호환성 패치 |
| | `0.6.2` | Week 19 | 최종 품질 게이트 점검, 배포 디렉터리 패키징 및 정식 릴리즈 준비 | 릴리즈 바이너리 + `help/*.avhc` 번들 |

---

## 3. Phase별 주단위 세부 실행 계획

---

### Phase 1 — 외부 도움말 파일 규격(`.avhc`) 로더 및 빌더 기반 구축

컨텐츠를 실행 파일에 하드코딩하지 않고 외부 `.avhc` 파일로 로드·생성하기 위한 데이터 계층과 컴파일 파이프라인을 구축합니다.

#### `0.1.1` (Phase 1 · 1주차 / Week 1) — AHF v1 데이터 스키마 및 `.avhc` 로더·무결성 검증기

- **목표**: Avocet 표준 `std.json`으로 즉시 직렬화·역직렬화 가능한 비순환 평탄화 레코드 스키마와 안전한 파일 로더를 완성한다.
- **대상 파일**: `src/format/schema.avo`, `src/format/loader.avo`
- **세부 작업**:
  1. `HelpBookFile`, `TocNodeRecord`, `TopicRecord`, `BlockRecord`, `SymbolRecord` 구조체 및 비음수 순서·버전 `invariant` 선언 (`std.json` 디코딩 호환을 위해 구체적 비순환 필드 타입 준수).
  2. `HelpFormatError` 에러 타입 및 `Display` 구현(파일 입출력 실패, JSON 구문 오류, 지원하지 않는 `format_version`, 참조 무결성 오류 구분).
  3. `.avhc` 파일 로더(`load_book(path: str) -> Result<HelpBookFile, HelpFormatError>`) 및 세이버(`save_book`) 구현.
  4. 무결성 검증기 구현:
     - `format == "avocet-help-v1"` 및 `format_version == 1` 확인
     - `toc_nodes`의 중복 `id` 검사, 존재하지 않는 `parent_id` 및 부모 체인 순환(Cycle) 탐지
     - `toc_nodes.topic_id`, `blocks.topic_id`, `symbols.topic_id`가 실제 `topics` 테이블에 존재하는지 검증
- **검증 및 완료 기준**:
  - `avocet test`로 정상 `.avhc` 왕복(encode → decode) 동등성 테스트, 손상된 JSON 에러 반환 테스트, 순환 목차 및 누락 `topic_id` 거부 테스트 100% 통과.

#### `0.1.2` (Phase 1 · 2주차 / Week 2) — 저작용 확장 마크다운(`book.json` + `.md`) 컴파일러

- **목표**: 사람이 집필하기 쉬운 디렉터리 기반 도움말 소스(`book.json` + `topics/*.md`)를 단일 `.avhc` 구조체로 컴파일한다.
- **대상 파일**: `src/format/md_compiler.avo`
- **세부 작업**:
  1. `book.json` 볼륨 매니페스트 파서 구현: 볼륨 메타데이터 추출, 계층형 목차 정의를 평탄화된 `[TocNodeRecord]`로 변환, 리프 토픽 간 `prev_topic_id` / `next_topic_id` 순차 링크 자동 생성.
  2. 토픽 `.md` 상단 프론트매터(`---`) 파서(`id`, `number`, `title`, `summary`, `tags`) 구현.
  3. 마크다운 본문 블록 파서 구현:
     - `#`~`###` 헤딩 및 명시적 앵커(`{#anchor}`) 추출 → `BlockRecord(kind="heading")`
     - 일반 문단, 글머리(`-`/`*`) 및 번호(`1.`) 목록, 언어별 펜스드 코드 블록(```` ```avocet ```` 등), 파이프(`|`) 테이블 파싱
  4. TUI 전용 시맨틱 펜스 디렉티브 파서 구현:
     - `:::signature` → `BlockRecord(kind="signature")` 및 `SymbolRecord` 자동 등록
     - `:::callout`, `:::antipattern`, `:::see-also`(`kind="crosslink"`) 변환
- **검증 및 완료 기준**:
  - 9종 `BlockRecord.kind`를 모두 포함한 샘플 마크다운 번들을 컴파일한 뒤 `0.1.1`의 무결성 검증기를 통과하는 단위 테스트 완료.

#### `0.1.3` (Phase 1 · 3주차 / Week 3) — 사용자 패키지(`avocet doc`) 임포터 및 `build-help` CLI 빌더 완성

- **목표**: 사용자가 작성한 패키지(및 표준 라이브러리)의 `avocet doc` 산출물로부터 `.avhc` 레퍼런스 매뉴얼을 자동 생성하는 CLI 파이프라인을 완성한다.
- **대상 파일**: `src/format/doc_importer.avo`, `src/main.avo`
- **세부 작업**:
  1. 패키지 디렉터리의 `Avocet.toml` 리더(패키지명, 버전, `[package].exports` 추출) 구현.
  2. `avocet doc`이 생성하는 `llms.txt` 파서 구현:
     - 모듈 섹션(`##`) → 모듈별 `TopicRecord` 및 목차 노드 생성
     - 공개 심볼 섹션(`###`) → 선언 코드 블록, 필드/메서드 목록, 계약 절(`Invariant:`, `Requires:`, `Ensures:`), `Example:` 예제를 `BlockRecord`와 `SymbolRecord`로 정밀 변환
  3. 패키지 내 `README.md` 및 `docs/*.md` 가이드 문서를 API 레퍼런스 목차 상단에 자동 병합하는 하이브리드 패키지 빌더 구현.
  4. `src/main.avo` CLI 인자 분기 구현:
     - `avocet-tutor build-help <input-dir> -o <output.avhc>`
     - `avocet-tutor build-all-help` (`help-src/*` 일괄 빌드)
- **검증 및 완료 기준**:
  - 실제 의존 패키지인 `.avocet/deps/avocet-terminal`을 입력으로 실행하여 `avocet-terminal.avhc`가 정상 생성되고 `loader.load_book` 검증을 통과함.

---

### Phase 2 — 다중 볼륨 카탈로그 및 TUI 코어 내비게이션 구현

여러 외부 `.avhc` 파일을 하나의 컬렉션으로 마운트하고, `avocet-terminal` 기반의 상단 메뉴 바와 전체 목차 화면 탐색을 완성합니다.

#### `0.2.1` (Phase 2 · 1주차 / Week 4) — 볼륨 자동 탐색(Discovery), 다중 마운트 카탈로그 및 히스토리 엔진

- **목표**: 외부 도움말 경로를 스캔하여 여러 볼륨을 단일 통합 목차로 병합하고 화면 이동 히스토리를 관리한다.
- **대상 파일**: `src/catalog/discovery.avo`, `src/catalog/collection.avo`, `src/catalog/history.avo`
- **세부 작업**:
  1. 6단계 탐색 경로(`--open`, `--help-dir`, `AVOCET_HELP_PATH`, `./.avocet/help` & `./help`, `~/.avocet/help`, `<exe_dir>/help`) 디렉터리 스캐너 및 중복 `book_id` 우선순위 해소기 구현.
  2. `HelpCollection` 레지스트리 구현: `category`(`language` → `stdlib` → `tooling` → `package`) 및 `mount_order` 순 볼륨 정렬, 볼륨/폴더 노드별 접기·펼치기 상태 맵 관리, 현재 펼쳐진 항목만 순서대로 추출하는 평탄화 가시 행(`VisibleTocRow`) 생성기 구현.
  3. 탐색 히스토리 스택(`HistoryStack`) 구현: 화면 전환 시 `(screen_kind, book_id, topic_id, scroll_row, toc_cursor)` 저장, `Esc`/`Backspace` 시 직전 상태 복원, `Home` 이동, `F5` 핫 리로드 시 현재 열람 중인 `(book_id, topic_id)` 위치 유지 로직 구현.
- **검증 및 완료 기준**:
  - 다중 볼륨 마운트 정렬, 중첩 노드 접기/펼치기 시 가시 행 인덱스 계산, 다단계 히스토리 `push`/`pop` 복원에 대한 `avocet test` 통과.

#### `0.2.2` (Phase 2 · 2주차 / Week 5) — `app.Session` 런타임, 적응형 테마 및 상단 고정 메뉴 바

- **목표**: 안전한 터미널 세션 생명주기와 모든 화면 상단에 공통 표시되는 메뉴 바 UI를 구축한다.
- **대상 파일**: `src/app/state.avo`, `src/app/msg.avo`, `src/app/update.avo`, `src/ui/theme.avo`, `src/ui/menubar.avo`
- **세부 작업**:
  1. `app.begin(AppConfig { alternate_screen: true, mouse_capture: true, bracketed_paste: true })` 및 `defer app.end(sess)` 기반 메인 루프 구성 (기존 `src/main.avo`의 프로토타입 쇼케이스 코드 교체).
  2. `terminal.capabilities().color_support` 자동 감지 기반 3종 테마(`TrueColor Dark`, `Ansi256`, `Ansi16 High-Contrast`) 스타일 팔레트 구현.
  3. 상단 고정 메뉴 바(`row = 0`) 렌더러 및 마우스 클릭 히트 영역 계산기 구현:
     - 메뉴 항목: `≡ 목차(Home)`, `← 이전(Esc)`, `◧ 개요(o)`, `🔍 본문(/)`, `🌐 통합검색(?)`, `🔤 색인(i)`, `📂 볼륨(F5)`, `★ 북마크(B)`, `🎨 테마`, `? 도움말(F1)`, `✕ 종료(q)`
     - 키보드(`m` / `F10` → 좌우 방향키 → `Enter`) 및 마우스 클릭을 통한 메뉴 실행과 드롭다운 서브메뉴 오버레이 표시.
- **검증 및 완료 기준**:
  - 터미널 실행 및 종료(`q`, `Ctrl+C`, 에러 경로 포함) 시 콘솔 상태가 100% 정상 복원되고 상단 메뉴 클릭/키 조작 및 테마 실시간 전환 동작 확인.

#### `0.2.3` (Phase 2 · 3주차 / Week 6) — 전체 통합 목차(TOC) 홈 화면 및 기본 키·마우스 탐색 완성

- **목표**: 앱 실행 즉시 표시되는 전체 목차 화면과 요구된 모든 목차 조작 UX를 완성한다.
- **대상 파일**: `src/ui/toc_view.avo`, `src/app/keymap.avo`
- **세부 작업**:
  1. 전체 통합 목차 트리 뷰 렌더러 구현:
     - 볼륨 카테고리 배지, 트리 들여쓰기 가이드선, 접힘(`▶`)/펼쳐짐(`▼`) 아이콘, 우측 시각적 스크롤바 렌더링
     - 터미널 폭 `>= 100 cols`일 때 우측에 선택된 볼륨/토픽 요약 정보(버전, 파일 경로, 토픽·심볼 수, 개요 설명) 프리뷰 패널 분할 표시
  2. 목차 조작 인터랙션 연결:
     - `↑`/`↓`(`k`/`j`) 커서 이동, `PageUp`/`PageDown` 페이지 이동, 마우스 휠 스크롤, 마우스 좌클릭 항목 선택
     - `Space` / `Enter`: 폴더 노드는 접기/펼치기 토글, 토픽 노드는 컨텐츠 화면 진입(히스토리 푸시)
     - `←` / `→`: 트리 접기·부모 이동 / 펼치기·자식 이동, `e` / `E`: 전체 펼치기 / 전체 접기
     - 컨텐츠 화면(초기 기본 뷰)에서 `Esc`/`Backspace`로 이전 화면 복귀 및 `Home` 키로 전체 목차 즉시 복귀 연결
  3. 마운트된 `.avhc` 파일이 0개일 때 탐색 경로 목록과 `build-all-help` 실행 안내를 보여주는 Empty State 화면 구현.
- **검증 및 완료 기준**:
  - 샘플 `.avhc` 볼륨들을 마운트하여 마우스와 키보드만으로 목차 스크롤, 접기/펼치기, 토픽 진입, `Esc`/`Backspace` 복귀, `Home` 복귀, `F5` 새로고침이 끊김 없이 동작함.

---

### Phase 3 — 리치 컨텐츠 리더, 좌측 전체 개요 패널 및 볼륨 간 링크

매뉴얼 본문을 높은 가독성으로 렌더링하고, 행/페이지/마우스 스크롤과 토글 가능한 좌측 전체 개요 패널을 완성합니다.

#### `0.3.1` (Phase 3 · 1주차 / Week 7) — 가상 줄(Visual Line) 문서 레이아웃 엔진 및 다중 입력 스크롤

- **목표**: 긴 레퍼런스 문서도 지연 없이 표시·스크롤할 수 있는 줄바꿈 캐시 엔진과 행/페이지/마우스 스크롤 뷰포트를 구현한다.
- **대상 파일**: `src/ui/reader_view.avo`
- **세부 작업**:
  1. 한글(전각 2셀)·영문(1셀)·기호 혼합 문자열을 가용 폭에 맞춰 정확히 분할하는 가상 줄(`RenderedLine`) 레이아웃 빌더 및 폭 기준 레이아웃 캐시(토픽 변경 또는 `Event.Resize` 시에만 재빌드) 구현.
  2. 컨텐츠 화면 상단 브레드크럼 바(`[볼륨명] > 상위 파트 > 토픽 제목`) 및 우측 스크롤 진행률(`% · 현재행/총행` + 스크롤바 트랙) 렌더링.
  3. 다중 입력 스크롤 및 클램핑(`0 <= scroll_row <= max_scroll`) 구현:
     - 마우스 휠: `ScrollUp` / `ScrollDown` (`±3`행)
     - 키보드 행 스크롤: `↑` / `↓` (및 `k` / `j`, `±1`행)
     - 키보드 페이지 스크롤: `PageUp` / `PageDown` (및 `Ctrl+U` / `Ctrl+D`, 문맥 유지용 2행 중첩 페이지 이동)
     - 문서 처음/끝 점프(`Ctrl+Home` / `Ctrl+End`, `g` / `G`) 및 볼륨 내 이전/다음 토픽 순차 이동(`[`, `]`)
- **검증 및 완료 기준**:
  - 다양한 터미널 폭(80열, 100열, 140열) 리사이즈 시 전각 문자 잘림이나 경계 패닉 없이 줄바꿈과 스크롤 위치 비율이 정확히 유지됨(`avocet test` 레이아웃 단위 테스트 포함).

#### `0.3.2` (Phase 3 · 2주차 / Week 8) — 구문 강조 토크나이저 및 코드·API 시그니처 카드 렌더러

- **목표**: 코드 예제와 표준 라이브러리/패키지 API 선언부를 구문 강조와 전용 카드로 시각화한다.
- **대상 파일**: `src/highlight/avocet_lexer.avo`, `src/highlight/cli_toml_lexer.avo`, `src/ui/reader_view.avo`
- **세부 작업**:
  1. `avocet_lexer.avo`: Avocet 키워드(`fn`, `pub`, `struct`, `enum`, `trait`, `impl`, `match`, `defer`, `async`, `await`, `ffi`, `and`, `or`, `not` 등), 계약 키워드(`requires`, `ensures`, `invariant`, `test`, `assert`), 내장 타입(`i8`..`u64`, `f32`, `f64`, `bool`, `str`, `Result`), 문자열/보간(`{...}`), 숫자, 주석(`//`) 스팬 토크나이저 구현.
  2. `cli_toml_lexer.avo`: `Avocet.toml` 섹션(`[package]`, `[native]`)·키·값 및 CLI 명령어(`avocet ...` 서브커맨드·`--flag`·주석) 스팬 토크나이저 구현.
  3. 리치 블록 렌더러 1차 구현:
     - `"heading"` (`H1`~`H3` 구분선·강조 및 `anchor -> line_idx` 매핑 기록)
     - `"paragraph"` (인라인 `` `코드` `` 및 `**굵게**` 스팬 파싱 포함)
     - `"list"` (다중 줄 들여쓰기 정렬 포함 글머리/번호 목록)
     - `"code"` (테두리 박스, 언어 캡션, 우상단 `[c: 복사 #N]` 클릭 히트 버튼)
     - `"signature"` (심볼 배지, 구문 강조된 선언부, `requires`/`ensures`/`invariant` 계약 절 하이라이트 행)
- **검증 및 완료 기준**:
  - 주석, 다중행 문자열(`"""`), 중첩 보간을 포함한 Avocet 코드 스니펫에서 토크나이저가 원문 손실 없이 정확한 스타일 스팬을 생성함을 단위 테스트로 검증.

#### `0.3.3` (Phase 3 · 3주차 / Week 9) — 표·콜아웃·금지 패턴 비교 카드 및 볼륨 간 `avhelp://` 하이퍼링크

- **목표**: 나머지 모든 복합 컨텐츠 블록 렌더링과 볼륨을 넘나드는 `avhelp://` 하이퍼링크 탐색을 완성한다.
- **대상 파일**: `src/ui/reader_view.avo`, `src/catalog/collection.avo`
- **세부 작업**:
  1. `"table"` 렌더러: 열 개수 및 셀 표시 폭 분석 기반 동적 열 너비 분배, 셀 내부 자동 줄바꿈, 유니코드 박스 테두리 표 그리기 구현.
  2. `"callout"` 렌더러: `Note`, `Tip`, `Important`, `Warning` 등급별 좌측 강조 바 및 타이틀 아이콘 박스 렌더링.
  3. `"antipattern"` 렌더러: 타 언어 금지 패턴(`✗`)과 올바른 Avocet 코드(`✓`) 및 에러 사유를 넓은 화면에서는 2열 나란히, 좁은 화면(`< 96 cols`)에서는 상하 카드로 자동 전환하여 렌더링.
  4. `"crosslink"` 및 `avhelp://` URI 리졸버 연결:
     - `avhelp://<book_id>/<topic_id>#<anchor>` 및 상대 경로 `avhelp://./<topic_id>#<anchor>` 파싱
     - 마우스 클릭 또는 링크 포커스 후 `Enter`/`Space` 시 현재 위치를 히스토리에 푸시하고 대상 볼륨·토픽의 해당 `#anchor` 줄로 즉시 점프(`Esc`/`Backspace`로 원래 읽던 볼륨·줄로 정확히 복귀)
     - 미마운트 볼륨 참조 시 안전한 상태 바 안내 토스트 출력
- **검증 및 완료 기준**:
  - 서로 다른 두 `.avhc` 볼륨 간 `avhelp://` 점프 → `#anchor` 오프셋 정렬 → `Esc` 복귀 시나리오 테스트 100% 통과.

#### `0.3.4` (Phase 3 · 4주차 / Week 10) — 토글형 좌측 전체 개요 패널(Outline Sidebar) 및 반응형 레이아웃 완성

- **목표**: 컨텐츠 열람 화면에서 원하는 섹션이나 다른 문서로 즉시 점프할 수 있는 토글형 좌측 개요 패널을 완성한다.
- **대상 파일**: `src/ui/outline_panel.avo`, `src/ui/reader_view.avo`
- **세부 작업**:
  1. 좌측 전체 개요 패널 토글(`o`, `Ctrl+B`, 상단 메뉴 `[◧ 개요(o)]` 클릭) 및 `Tab` / `Shift+Tab`을 통한 `좌측 개요 패널 ↔ 우측 본문 뷰어` 포커스 전환 구현.
  2. 개요 패널 상단 **「현재 토픽 개요」** 섹션 구현:
     - 현재 문서의 `heading` 블록과 주요 `signature` 심볼 목록을 추출하여 표시
     - 우측 본문을 스크롤하면 현재 뷰포트 상단에 위치한 섹션이 개요 패널에서 자동으로 활성(`>`) 하이라이트됨
     - 개요 항목을 마우스로 클릭하거나 커서 이동 후 `Space`/`Enter` 입력 시 본문이 해당 섹션 줄로 즉시 스크롤 이동
  3. 개요 패널 하단 **「전체 도움말 목차」** 섹션 구현:
     - 홈 화면으로 돌아가지 않고도 전체 마운트 볼륨 트리를 접고 펼치며 다른 토픽으로 즉시 이동 가능
  4. 반응형 레이아웃 마감:
     - 가로 `>= 100 cols`: 좌측 개요 패널(`32~36 cols`) + 우측 본문 분할(Split View)
     - 가로 `< 100 cols`: 기본 본문 전체 폭 표시, 개요 패널 토글 시 좌측 오버레이 드로어로 표시 후 항목 선택 시 자동 닫힘
- **검증 및 완료 기준**:
  - 좌측 개요 패널 토글 시 본문 줄바꿈이 즉시 새 폭에 맞게 재정렬되고, 섹션 점프·스크롤 동기화·마우스 휠 독립 스크롤(마우스 커서가 위치한 패널 기준 스크롤)이 정확히 동작함.

---

### Phase 4 — 검색·색인 엔진 (`/`, `?`, `i`) 및 TUI 편의 기능 완성

본문 검색(`/`), 전 볼륨 통합 검색(`?`), CHM 스타일 심볼 색인(`i`), 클립보드 복사 및 북마크·진도 저장 기능을 완성합니다.

#### `0.4.1` (Phase 4 · 1주차 / Week 11) — 본문 실시간 검색(`/`) 및 입력 우선순위 상태 머신 완성

- **목표**: 현재 화면 내 텍스트를 실시간 하이라이트 검색하고, 검색 입력 중 단축키 충돌을 완벽히 차단한다.
- **대상 파일**: `src/search/local_search.avo`, `src/app/keymap.avo`
- **세부 작업**:
  1. `/` 입력(또는 상단 메뉴 클릭) 시 하단 인라인 검색 바 활성화 및 `ui.TextInputState` 연동(한글/영문 입력, `Backspace`, `Delete`, 좌우 커서 이동, `Event.Paste` 붙여넣기 지원).
  2. 현재 화면(컨텐츠 본문의 `RenderedLine` 또는 전체 목차 화면의 `VisibleTocRow`) 대상 대소문자 무시 실시간 매칭 및 셀 부분 하이라이트(모든 매치 배경 강조 + 현재 선택 매치 반전 강조) 구현.
  3. `Enter`/`n`(다음 매치), `Shift+Enter`/`N`(이전 매치), 검색 바 `[▲ 이전]`/`[▼ 다음]` 마우스 클릭으로 순환 점프 및 뷰포트 중앙 자동 스크롤 구현.
  4. 입력 우선순위 상태 머신 엄격 검증: 텍스트 입력 포커스가 활성화된 동안 `Backspace`, `Space`, `/`, `?`, `i`, `q` 등이 화면 뒤로 가기나 종료를 유발하지 않고 오직 입력창 편집으로만 동작하며 `Esc`로 입력 모드를 빠져나오도록 격리.
- **검증 및 완료 기준**:
  - 모든 포커스 상태(일반 탐색 vs `/` 입력 중 vs 모달 열림)에 대한 키 라우팅 상태 전이 단위 테스트 100% 통과.

#### `0.4.2` (Phase 4 · 2주차 / Week 12) — 다중 볼륨 통합 검색(`?`) 및 CHM 스타일 심볼·키워드 색인(`i`)

- **목표**: 마운트된 모든 외부 도움말 볼륨을 가로지르는 통합 검색과 심볼 빠른 조회 시스템을 완성한다.
- **대상 파일**: `src/search/global_index.avo`, `src/ui/modals.avo`
- **세부 작업**:
  1. 볼륨 마운트(`F5` 리로드 포함) 시 구축되는 인메모리 통합 검색 인덱스 및 다중 키워드(공백 분리 AND 조건) 가중치 랭킹 엔진 구현:
     - 토픽 번호·제목(`+100`) > 심볼명·태그·CLI 플래그(`+70`) > 섹션 소제목(`+50`) > 코드 스니펫(`+30`) > 일반 본문·표(`+15`)
  2. `?` 전체 컨텐츠 검색 모달 UI 구현:
     - 상단 실시간 검색어 입력창 및 총 검색 건수 표시
     - 좌측 결과 목록(`[언어]`/`[표준라이브러리]`/`[도구]`/`[패키지명]` 배지 + 토픽 제목) 및 우측 매칭 문맥 스니펫 미리보기 패널
     - 결과 선택(`Enter` 또는 클릭) 시 해당 볼륨·토픽의 첫 매칭 줄로 즉시 이동하면서 검색어를 본문 하이라이트와 자동 연동
  3. `i` 심볼·키워드 색인(Index) 모달 구현:
     - 전 볼륨의 `SymbolRecord`(`fn`, `struct`, `enum`, `trait`, `cli`, `error`)를 통합 정렬하고 입력 즉시 접두사·부분 일치 필터링하여 한 줄 시그니처와 함께 표시, 선택 시 해당 `#anchor` 선언부로 직행
- **검증 및 완료 기준**:
  - 다중 볼륨 환경에서 키워드 조합 검색(예: `fs read_text`, `E2041 mut`, `emit-mlir spirv`) 정확도 및 심볼 색인 점프 단위 테스트 통과.

#### `0.4.3` (Phase 4 · 3주차 / Week 13) — 클립보드 코드 복사, 북마크·학습 진도 영속화 및 관리 모달

- **목표**: 코드 스니펫 복사, 북마크/학습 진도 로컬 저장, 볼륨 관리자 및 도움말 모달 등 모든 TUI 편의 기능을 완성한다.
- **대상 파일**: `src/storage/user_state.avo`, `src/ui/modals.avo`
- **세부 작업**:
  1. 코드 블록 및 API 시그니처 클립보드 복사(`c` 키로 현재 뷰포트 내 코드 선택/복사 또는 `[c: 복사 #N]` 마우스 클릭):
     - `clipboard.set_text` 우선 시도 후 `ClipboardUnavailable` 또는 원격 세션 시 `clipboard.set_text_osc52` 자동 폴백 + 하단 상태 바 2초간 토스트 메시지 표시
  2. 사용자 상태 영속화 모듈(`user_state.avo`) 구현:
     - `~/.avocet/tutor-state.json`에 북마크 목록(`[(book_id, topic_id, title)]`), 완료 체크한 토픽 집합, 선호 컬러 테마, 숨김 설정한 볼륨 ID를 `std.json`으로 저장·복원
  3. 보조 관리 모달 3종 완성:
     - **볼륨 관리자 모달 (`📂 볼륨` / `F5`)**: 마운트된 `.avhc` 파일 목록·경로·통계 확인, 개별 볼륨 활성/비활성 체크박스 토글, 외부 파일 다시 읽기
     - **북마크 & 진도 모달 (`b`: 토글 / `B`: 목록)**: 저장된 북마크 즉시 이동·삭제 및 볼륨별 학습 진도율(`ui.Gauge`) 확인
     - **도움말 모달 (`F1`)**: 전체 키보드·마우스 조작 요약표 및 사용자 패키지 `.avhc` 추가 명령어 안내
- **검증 및 완료 기준**:
  - 앱 종료 후 재실행 시 북마크·완료 진도·테마 설정이 정확히 복원되고, 클립보드 복사 및 모든 모달의 열기/닫기/마우스 클릭이 정상 작동함.

---

### Phase 5 — 공식 외부 도움말 3대 볼륨 & 패키지 레퍼런스 구축

완성된 뷰어·빌더 엔진 위에 외부 도움말 소스(`help-src/*`)를 집필하고 배포용 `.avhc` 볼륨들을 컴파일·검증합니다.

#### `0.5.1` (Phase 5 · 1주차 / Week 14) — `avocet-lang.avhc` 전반부 집필 (Part I ~ Part III: 기초 문법·타입·모듈)

- **목표**: Avocet 입문부터 구조화 타입·제네릭·모듈·에러 처리까지의 언어 문법 매뉴얼 전반부를 완성한다.
- **대상 산출물**: `help-src/avocet-lang/` (Part I ~ III), `help/avocet-lang.avhc`
- **세부 작업**:
  1. **Part I (시작하기 & 골든 룰)**: 이종 타겟(CPU/WASM/GPU) 설계 철학, 6대 골든 룰(`{}` 무세미콜론, `.` 구분자, `and`/`or`/`not`, 경계 타입 명시, 명시적 형변환 `f64(n)`, 나눗셈 정밀도 보존), `pub fn main() -> i32`, `#!` 첫 줄 셔뱅 규칙 집필.
  2. **Part II (기초 문법과 타입 시스템)**: `let`/`let mut`/`const`·튜플 구조 분해, 정수 오버플로/0 나눗셈 트랩(`E3020`/`E3021`), 다중행 문자열(`"""`)·보간 포맷 지정자(`E4016`)·이스케이프(`E1005`), `[T]`/`{K: V}`/`(A, B)`, 식으로서의 `if`/`match`, `for`/`while`, 함수·기본값 인자·람다·일급 함수값(`fn(A) -> B`) 집필.
  3. **Part III (데이터·모듈·에러 처리)**: `struct`, `enum` 소진형 매칭(`E4012`), 제네릭 양방향 타입 추론(`E4001`), `trait`/`impl`/`Display`, `T?`(`none`)·`Result<T, E>`·`?`/`??`·발산 `return` 식, `use`/`pub` 및 `[package].exports` 모듈 해석 규칙, `extern fn` 집필.
- **검증 및 완료 기준**:
  - 수록된 모든 `.avo` 예제 코드의 문법 유효성 검증 및 `avocet-lang.avhc` 빌드·열람 확인.

#### `0.5.2` (Phase 5 · 2주차 / Week 15) — `avocet-lang.avhc` 후반부 집필 (Part IV ~ Part VII: MVS·계약·동시성·FFI·진단)

- **목표**: Avocet의 핵심 차별점인 메모리 모델, 계약 프로그래밍, 이종 병렬성, C/Python FFI 및 에러 코드 사전을 완결한다.
- **대상 산출물**: `help-src/avocet-lang/` (Part IV ~ VII), `help/avocet-lang.avhc` 완결본
- **세부 작업**:
  1. **Part IV (메모리 모델 MVS + Perceus)**: 값 의미론과 1단계 얕은 복사 Copy-on-Write, 2급 참조 규칙(`&T`/`'a` 부재), `mut` 파라미터와 배타적 가변 접근(`E2041`/`E2042`), Perceus 참조 카운팅 & FBIP 제자리 재사용, 클로저 스냅샷 캡처, `std.arena.Pool<T>` & `Id<T>` 순환 그래프 모델링 집필.
  2. **Part V (계약 프로그래밍 & 인라인 테스트)**: `requires`, `ensures`(`old`, `result`), `invariant`(`E3014`), 계약 약화 경고(`W9001`), 인라인 `test` & `assert` 집필.
  3. **Part VI (동시성 · 병렬성 · FFI)**: `defer` LIFO 정리, `async`/`await` & `task.scope`(`E2044`) & `task.timeout`, `std.par` 데이터 병렬성 및 GPU 커널 순수성 규칙(`E5010`), Zero-Cost C FFI(`use c`, `ffi`, `defer ffi`, `ffi.Ptr<T>?`, `ffi.View<T>`, `ffi.pin`, `E6010`/`E6022`/`W6030`), Python FFI(`use py`, `.pyi` 스텁 타이핑, PEP 3118 `as_buffer` & DLPack 텐서 연동) 집필.
  4. **Part VII (진단 사전 & 금지 패턴)**: `E1xxx`~`E6xxx` 및 `W4019`/`W6030`/`W9001` 전체 코드 해설, 타 언어(Rust/Python/C/TS) 습관 대비 `:::antipattern` 카드, 현재 백엔드 제약(`E4017`) 우회 가이드 집필.
- **검증 및 완료 기준**:
  - `avocet-lang.avhc` 전 단원 컴파일 완료 및 심볼/에러 코드 색인(`i`) 조회 검증.

#### `0.5.3` (Phase 5 · 3주차 / Week 16) — `avocet-stdlib.avhc` 18개 표준 라이브러리 전 모듈 레퍼런스 구축

- **목표**: Avocet 표준 라이브러리 18개 전 모듈의 모든 공개 심볼·계약·에러 규약·실전 예제를 담은 독립 볼륨을 완성한다.
- **대상 산출물**: `help-src/avocet-stdlib/`, `help/avocet-stdlib.avhc` 완결본
- **세부 작업**:
  1. `avocet doc --stdlib` 추출 심볼 데이터와 모듈별 심층 해설·실전 예제를 결합하여 4개 대분류 18개 모듈 전체 작성:
     - **코어 & 컬렉션**: `std.core`(`str`·숫자 내장 메서드), `std.collections`(`[]` 리스트 메서드 및 `E4015` 클로저 규칙), `std.arena`(`Pool`, `ArenaSlot`, `Id`)
     - **시스템 & I/O**: `std.fs`(동기/비동기 파일·디렉터리 API 및 `NotFound:` 등 에러 접두사 표), `std.path`, `std.io`, `std.env`, `std.process`(`run` 비동기 타임아웃·출력 한도), `std.time`(`Instant`, `Duration`)
     - **데이터 & 네트워크**: `std.json`(`Serialize`/`Deserialize` 지원 타입 매트릭스 및 제약), `std.db`, `std.url`, `std.mime`, `std.net`(TCP/TLS), `std.http`(HTTP/1.1·HTTP/2 클라이언트·서버)
     - **동시성 · 병렬 · 텐서**: `std.task`, `std.par`(`map`, `zip_map`, `reduce`), `std.tensor`(`Tensor<T>` 연산 및 디바이스 배치)
  2. 각 모듈마다 네이티브 타겟 vs `wasm32-wasip2` 지원 여부 매트릭스와 `avocet-lang` 관련 문법으로 이어지는 `avhelp://` 교차 링크 추가.
- **검증 및 완료 기준**:
  - 18개 표준 모듈의 모든 공개 심볼이 `avocet-stdlib.avhc`의 `symbols` 색인에 누락 없이 등록되어 `i` 색인과 `?` 검색으로 즉시 조회됨.

#### `0.5.4` (Phase 5 · 4주차 / Week 17) — `avocet-tools.avhc` 공식 도구 매뉴얼 완결 및 사용자 패키지 통합 검증

- **목표**: 별도의 외부 매뉴얼이 필요 없는 공식 툴체인 완벽 가이드 볼륨을 완성하고 다중 볼륨 상호 참조를 완결한다.
- **대상 산출물**: `help-src/avocet-tools/`, `help/avocet-tools.avhc`, `help/avocet-terminal.avhc`
- **세부 작업**:
  1. **패키지 & 매니페스트 매뉴얼**: `Avocet.toml`(`package`, `exports`, `dependencies`, `[native]` 전이적 C 링크 설정, 워크스페이스) & `Avocet.lock` 상세 스키마, `avocet pkg` (`init`, `add`, `lock`, `tree`, `publish`) 전 옵션 및 워크플로 집필.
  2. **코어 CLI 매뉴얼**: `avocet check`(`--dump-mir`, `--error-format ai-json`, `AVOCET_STRICT_ALLOC_AUDIT`), `test`(`--filter`, `-p`), `build` & `run`(`--release`, `--target`, `--emit-obj`, `--fat`, `--strict-gpu`, `--emit-llvm-ir`, `--emit-wit`, `-I`/`-l`/`-L`, `-- <ARGS>`), `fmt`(`--check`, `--stdout`), `doc`(`--stdlib`, `-o`, `llms.txt`), `spec`, 그리고 환경 변수 총정리 집필.
  3. **IDE · AI · 이종 컴파일러 & 도움말 제작 매뉴얼**:
     - `avocet lsp` 에디터별(VS Code, Neovim, Helix, Zed) 연동 설정
     - `avocet mcp` (`stdio` / Streamable `http`) 설정 및 5단계 AI 자가 치유 프로토콜 상세 해설
     - `avocet emit-mlir` 다단계 로워링(`--pretty`, `--lower-scf`, `--lower-linalg`, `--simd`, `--emit-llvm-dialect`, `--emit-llvm`, `--gpu`, `--emit-ptx`, `--emit-nvvm`, `--emit-spirv`, `--emit-msl`, `--wasm`, `--emit-wit`, `--verify`) 완벽 해설
     - 사용자 패키지 개발자를 위한 `avocet-tutor build-help` `.avhc` 매뉴얼 제작·배포 가이드 집필
  4. 사용자 패키지 레퍼런스 실증 볼륨인 `avocet-terminal.avhc`를 최신 스키마로 빌드하고, 4개 볼륨 전체의 `avhelp://` 교차 링크 무결성 전수 검사 테스트 실행.
- **검증 및 완료 기준**:
  - `avocet --help` 및 모든 서브커맨드의 공개 플래그 100% 수록 확인, 전 볼륨 교차 링크 깨짐 0건 자동 검증 통과.

---

### Phase 6 — 크로스 플랫폼 통합 검증 및 릴리즈 패키징

Windows와 Linux 실환경에서의 안정성·성능을 최종 검증하고 배포 가능한 릴리즈 구성을 마감합니다.

#### `0.6.1` (Phase 6 · 1주차 / Week 18) — 대용량 볼륨 성능 최적화 및 Windows/Linux 터미널 호환성 검증

- **목표**: 다중 볼륨 마운트 환경의 응답 속도를 최적화하고 양대 OS 터미널 호스트 호환성을 확보한다.
- **대상 영역**: `src/format/`, `src/search/`, `src/ui/` 전반
- **세부 작업**:
  1. 성능 계측 및 최적화:
     - 4개 이상 볼륨 동시 로드·역색인 구축 시간 계측 및 불필요한 문자열 재할당 제거
     - 긴 토픽 스크롤 및 실시간 검색 입력 시 프레임당 차분 셀(`app.last_diff_count(sess)`) 최소화 점검
  2. 플랫폼별 실환경 호환성 테스트 및 보정:
     - **Windows**: Windows Terminal, PowerShell, CMD 콘솔 호스트에서 UTF-8 한글/박스 문자 폭 정렬, 마우스 클릭/휠, `Home`/`Esc`/`Backspace`/`PageUp`/`PageDown`, Win32 클립보드 동작 검증
     - **Linux**: POSIX 터미널(xterm, Kitty, WezTerm, Alacritty) 및 SSH 세션에서 `TrueColor`/`256색`/`16색` 폴백, SGR 마우스, OSC 52 원격 클립보드, `SIGWINCH` 리사이즈 동작 검증
  3. 비정상 입력 방어 테스트: 손상된 외부 `.avhc` 파일 혼입 시 해당 파일만 경고 표시 후 나머지 정상 볼륨은 계속 마운트되도록 격리 처리 강화.
- **검증 및 완료 기준**:
  - Windows 및 Linux 양쪽 환경에서 크래시·화면 잔상·터미널 복원 누락 0건 확인.

#### `0.6.2` (Phase 6 · 2주차 / Week 19) — 품질 게이트 최종 점검, 배포 패키징 및 정식 릴리즈 준비

- **목표**: 최종 릴리즈 바이너리와 외부 도움말 볼륨 번들의 배포 구성을 확정하고 모든 품질 게이트를 마감한다.
- **대상 영역**: 프로젝트 루트, `src/`, `help/`, `docs/`, `README.md`
- **세부 작업**:
  1. 전체 코드베이스 품질 게이트 일괄 실행:
     - `avocet fmt src --check`
     - `avocet check`
     - `avocet test`
     - `avocet build --release` (MLIR + LLVM `-O3` 릴리즈 최적화 바이너리 생성 및 동작 확인)
  2. 배포 번들 디렉터리(`dist/` — 실행 파일 + `help/avocet-lang.avhc`, `help/avocet-stdlib.avhc`, `help/avocet-tools.avhc`) 조립 및 기본 상대 경로 자동 탐색 검증.
  3. `README.md`, `docs/development-plan.md`, `docs/weekly-plan.md` 문서와 실제 구현된 CLI 옵션·단축키·파일 규격 간 최종 정합성 대조 및 Apache License 2.0 라이선스 고지 확인.
- **검증 및 완료 기준**:
  - 클린 디렉터리에서 배포 번들만으로 즉시 실행되어 전체 목차 열람, 본문/통합 검색, 심볼 색인, 외부 사용자 패키지 `.avhc` 추가 마운트까지 전 기능이 정상 동작함.
