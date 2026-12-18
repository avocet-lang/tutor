# Avocet Tutor 개발 계획서 (`development-plan.md`)

- **프로젝트명**: `avocet-tutor`
- **라이선스**: Apache License, Version 2.0
- **기반 언어 / 에디션**: Avocet (`edition = "2026"`, 언어 명세 `v0.4.14` 기준)
- **핵심 의존성**: [`avocet-terminal`](https://github.com/avocet-lang/avocet-terminal) (`v0.1.0`)
- **아키텍처 모델**: Windows Compiled HTML Help (`hh.exe` + `.chm`) 스타일의 **분리형 TUI 도움말 뷰어 & 외부 도움말 볼륨(`.avhc`) 시스템**
- **지원 플랫폼**: Windows (Windows Terminal, PowerShell/CMD 콘솔 호스트), Linux (POSIX TTY, xterm/Kitty/WezTerm/Alacritty 등)

---

## 1. 프로젝트 비전 및 아키텍처 철학

`avocet-tutor`는 과거 Windows 개발 환경의 표준 레퍼런스 뷰어였던 **Compiled HTML Help (`hh.exe` / `.chm`)** 와 같은 역할을 Avocet 생태계의 터미널(TUI) 환경에서 수행하는 **범용 대화형 도움말 뷰어 및 공식 레퍼런스 스위트**입니다.

### 1.1. 왜 외부 도움말 파일 아키텍처인가?

표시할 대상이 단순히 고정된 튜토리얼 몇 편에 그치지 않고 다음 네 가지 축으로 지속 확장되어야 하기 때문입니다.

1. **Avocet 언어 문법 가이드 (`avocet-lang.avhc`)**: 기초부터 고급(MVS + Perceus, 계약, 동시성, SIMD/GPU, C/Python FFI)까지의 방대한 언어 레퍼런스
2. **Avocet 표준 라이브러리 레퍼런스 (`avocet-stdlib.avhc`)**: `std.core`, `std.fs`, `std.http`, `std.par`, `std.tensor` 등 18개 표준 모듈(170개 이상 공개 심볼)의 상세 API 매뉴얼
3. **Avocet 공식 도구 완벽 매뉴얼 (`avocet-tools.avhc`)**: `avocet` CLI 전 서브커맨드, `Avocet.toml`, LSP, MCP, MLIR/GPU/WASI 빌드 도구 설명서
4. **사용자 및 서드파티 패키지 레퍼런스 (`<package>.avhc`)**: 사용자가 직접 작성한 패키지나 워크스페이스 의존성(예: `avocet-terminal.avhc`)의 API 매뉴얼

따라서 **실행 바이너리(`avocet-tutor`) 내부에 컨텐츠를 하드코딩하거나 임베딩하지 않고**, 명확히 정의된 **도움말 파일 형식 규격(AHF v1 — `.avhc`)** 에 따라 별도의 외부 파일로 구성합니다. 실행 파일은 지정된 경로의 `.avhc` 볼륨들을 동적으로 탐색·마운트하여 **하나의 통합 목차(TOC), 심볼 색인(Index), 전체 검색(`?`)** 화면으로 병합해 제공합니다.

---

## 2. 기능 요구사항 명세

### 2.1. 필수 기능 요구사항 매트릭스

| 구분 | 요구사항 | 상세 동작 정의 |
| :--- | :--- | :--- |
| **TUI 엔진** | `avocet-terminal` 기반 구현 | `avocet_terminal.tui.app.Session` 런타임, 더블 버퍼 차분 렌더링(`tui.buffer`), 제약 기반 레이아웃(`tui.layout`), 위젯(`tui.widget`), 이벤트·클립보드 제어 활용 |
| **외부 컨텐츠 분리** | 별도 도움말 파일 로드 | 컨텐츠 하드코딩/임베딩 금지. 외부 `.avhc` 도움말 파일(및 개발 중 소스 번들 디렉터리)을 런타임에 로드·병합하고 `F5` 핫 리로드 지원 |
| **초기 화면** | 전체 통합 목차(TOC) 표시 | 앱 실행 시 마운트된 모든 도움말 볼륨(언어·표준 라이브러리·도구·사용자 패키지)의 트리형 목차 표시. **스크롤** 및 노드 **접기/펼치기** 지원 |
| **항목 선택** | 마우스 및 키보드 선택 | 마우스 좌클릭 또는 방향키(`↑`/`↓`/`←`/`→`)로 항목 이동 후 `Space` / `Enter` 키로 폴더 접기·펼치기 또는 토픽 열기 |
| **화면 복귀** | 이전 화면 및 홈 복귀 | `Esc` / `Backspace`: 탐색 히스토리 스택 기반 **직전 화면(이전 문서·스크롤 위치)** 복귀 (검색/모달 열림 시 닫기 우선)<br>`Home`: 즉시 **전체 목차(홈) 화면**으로 복귀 |
| **검색 기능** | `/` 본문 검색<br>`?` 전체 컨텐츠 검색 | `/`: 현재 열람 화면 내 실시간 검색, 하이라이트, 이전(`N`)·다음(`n`/`Enter`) 점프<br>`?`: 마운트된 **모든 외부 도움말 파일** 대상 통합 검색, 볼륨명·스니펫 미리보기 및 선택 즉시 해당 토픽·위치로 이동 |
| **상단 메뉴 바** | 모든 화면 상단 고정 표시 | 모든 화면 최상단에 항상 표시되어 목차, 이전, 개요 토글, 본문/전체 검색, 심볼 색인, 볼륨 관리/새로고침, 북마크, 테마, 도움말, 종료에 즉시 접근 |
| **좌측 개요 패널** | 컨텐츠 화면 토글 사이드바 | 컨텐츠 표시 화면 좌측에 **전체 개요 패널(현재 토픽 섹션 헤딩 + 전체 볼륨 목차 트리)**을 토글(`o`/`Ctrl+B`/메뉴 클릭) 표시하여 원하는 위치로 즉시 점프 |
| **컨텐츠 스크롤** | 마우스 + 행/페이지 키 스크롤 | 마우스 휠(`ScrollUp`/`ScrollDown`), 행 단위 키(`↑`/`↓`, `j`/`k`), 페이지 단위 키(`PageUp`/`PageDown`, `Ctrl+U`/`Ctrl+D`), 처음/끝(`Ctrl+Home`/`Ctrl+End`, `g`/`G`) 지원 |
| **CHM 급 편의 기능** | 레퍼런스 특화 보조 기능 | 심볼·키워드 색인(`i`), API 시그니처 & 계약(`requires`/`ensures`/`invariant`) 카드, 볼륨 간 `avhelp://` 하이퍼링크, 구문 강조 & 코드 클립보드 복사(OSC 52 폴백), 금지 패턴 비교 카드, 북마크 & 학습 완료 체크, 패키지 도움말 빌더(`build-help`) |

---

## 3. 도움말 파일 형식 규격 (Avocet Help Format — AHF v1)

Windows HTML Help가 **저작용 프로젝트 소스(`.hhp` + `.hhc` + `.hhk` + `.html`)** 와 **컴파일된 단일 배포 파일(`.chm`)** 의 2계층으로 구성되었던 것처럼, `avocet-tutor` 역시 저작·유지보수의 편의성과 런타임 로딩 속도를 모두 확보하기 위해 **저작용 소스 번들 규격**과 **컴파일된 단일 도움말 파일(`.avhc`) 규격**을 함께 정의합니다.

```text
 [사용자 패키지(.avo / Avocet.toml)] ──(avocet doc)──▶ [llms.txt + docs/*.md] ┐
                                                                               ├──(avocet-tutor build-help)──▶ [ <book>.avhc ]
 [공식 매뉴얼 저작 소스 (book.json + topics/*.md)] ────────────────────────────┘                                      │
                                                                                                    런타임 동적 마운트 ▼
                                                                                                          [ avocet-tutor 뷰어 ]
```

### 3.1. 설계 제약 및 Avocet 네이티브 호환성 원칙

1. **`std.json` 네이티브 디코더 완전 호환 (Flat Acyclic Record Schema)**
   - Avocet 표준 `std.json.decode<T>`(명세 `v0.4.14` §2 JSON)는 컴파일 타임 타입 레이아웃을 사용하며 **구체적이고 비순환적인 레코드(최대 중첩 8단계)** 와 스칼라(`bool`, `i64`, `f64`, `str`) 및 그 리스트를 고속 디코딩합니다. 반면 재귀 구조체, `enum` 필드, 선택적(`T?`) 레코드 필드의 JSON 직접 디코딩은 지원하지 않습니다.
   - 따라서 `.avhc` 컨테이너는 외부 C 파서 의존성 없이 `std.fs.read_text` + `std.json.decode<HelpBookFile>`만으로 즉시 로드될 수 있도록 **ID 참조 기반의 평탄화된 비순환 레코드 테이블(Flat Acyclic Tables)** 로 설계합니다(누락 값은 빈 문자열 `""` 또는 `-1` 센티넬로 정규화).
2. **단일 파일 휴대성 (Single-File Portability)**
   - 컴파일된 `.avhc` 파일 하나만 복사하거나 배포하면 이미지 외부 링크 깨짐이나 부속 파일 누락 없이 목차·본문·코드·심볼 색인이 완결적으로 동작합니다.
3. **버전 호환성 및 무결성 검증**
   - 최상위 `format` 식별자(`"avocet-help-v1"`)와 `format_version: 1`을 명시하며, 로더가 마운트 시 모든 `parent_id`, `topic_id` 참조 무결성을 검증합니다.

### 3.2. 런타임 배포 파일 규격: `.avhc` (Avocet Compiled Help)

- **확장자**: `.avhc`
- **인코딩**: UTF-8 (BOM 없음)
- **최상위 MIME / 포맷**: 정형 JSON 컨테이너 (`application/vnd.avocet.help+json`)

#### 3.2.1. Avocet 레코드 스키마 정의 (`src/format/schema.avo`)

```avocet
// 1. 목차(TOC) 트리 노드 레코드 (비순환 부모 ID 참조 방식)
pub struct TocNodeRecord {
    pub id: str                 // 볼륨 내 고유 노드 ID (예: "part-mvs", "sec-std-fs")
    pub parent_id: str          // 상위 노드 ID (최상위 루트 항목은 "")
    pub order: i64              // 동일 부모 내 정렬 순서 (0부터 시작)
    pub title: str              // 목차 표시 제목
    pub topic_id: str           // 연결된 토픽 ID (순수 폴더 그룹 노드면 "")
    pub default_expanded: bool  // 초기 펼침 여부
    invariant order >= 0
}

// 2. 토픽(개별 문서 페이지) 메타데이터 레코드
pub struct TopicRecord {
    pub id: str                 // 볼륨 내 고유 토픽 ID (예: "lang.mvs.cow", "std.fs")
    pub number: str             // 단원 번호 또는 모듈 약칭 (예: "4.1", "std.fs")
    pub title: str              // 문서 제목
    pub summary: str            // 목차 프리뷰 및 검색 결과용 1~2문장 요약
    pub tags: [str]             // 검색 가중치용 태그 목록 (예: ["mvs", "cow", "perceus"])
    pub prev_topic_id: str      // 이전 단원 ID (없으면 "")
    pub next_topic_id: str      // 다음 단원 ID (없으면 "")
}

// 3. 리치 컨텐츠 블록 레코드 (순서대로 토픽 본문을 구성)
pub struct BlockRecord {
    pub topic_id: str           // 소속 토픽 ID
    pub order: i64              // 토픽 내 블록 순서 (0부터 시작)
    pub kind: str               // 블록 종류 식별자 (아래 표 참고)
    pub level: i64              // heading 레벨(1..3) 또는 callout 심각도(0..3)
    pub anchor: str             // 섹션/심볼 점프 앵커 ID (예: "read_text", 없으면 "")
    pub lang: str               // code/signature 언어 ("avocet" | "toml" | "shell" | "text")
    pub title: str              // 블록 캡션, 시그니처 심볼명, 콜아웃 제목
    pub body: str               // 주 텍스트 또는 원본 코드 스니펫
    pub rows: [str]             // 다중 항목 데이터 (목록 항목, 표의 탭/파이프 직렬화 행, 계약 절 등)
    invariant order >= 0
    invariant level >= 0
}

// 4. CHM 스타일 심볼 & 키워드 색인(Index) 레코드
pub struct SymbolRecord {
    pub name: str               // 짧은 심볼명 (예: "read_text", "Pool", "--emit-spirv")
    pub qualified_name: str     // 정규화 전체 이름 (예: "std.fs.read_text", "avocet build --emit-spirv")
    pub kind: str               // "fn" | "struct" | "enum" | "trait" | "const" | "module" | "cli" | "error"
    pub signature: str          // 한 줄 요약 시그니처 (예: "pub fn read_text(path: str) -> Result<str, str>")
    pub topic_id: str           // 점프할 대상 토픽 ID
    pub anchor: str             // 토픽 내 정확한 심볼 위치 앵커 ID
}

// 5. 최상위 .avhc 파일 루트 레코드
pub struct HelpBookFile {
    pub format: str             // 반드시 "avocet-help-v1"
    pub format_version: i64     // 현재 규격 버전: 1
    pub book_id: str            // 전역 고유 볼륨 ID (예: "avocet-lang", "avocet-stdlib", "avocet-terminal")
    pub title: str              // 볼륨 표시 이름 (예: "Avocet 표준 라이브러리 레퍼런스")
    pub version: str            // 패키지 또는 언어 명세 버전 (예: "0.4.14", "0.1.0")
    pub category: str           // "language" | "stdlib" | "tooling" | "package"
    pub mount_order: i64        // 전체 목차 병합 시 볼륨 정렬 우선순위 (낮을수록 상단)
    pub description: str        // 볼륨 개요 설명
    pub license: str            // 예: "Apache-2.0"
    pub toc_nodes: [TocNodeRecord]
    pub topics: [TopicRecord]
    pub blocks: [BlockRecord]
    pub symbols: [SymbolRecord]
    invariant format_version >= 1
}
```

#### 3.2.2. `BlockRecord.kind` 시맨틱 블록 명세

| `kind` 값 | 용도 및 TUI 렌더링 방식 | 필드 사용 규칙 |
| :--- | :--- | :--- |
| `"heading"` | 문서 내 섹션 제목 (`H1`~`H3`) 및 좌측 개요 패널 점프 지점 생성 | `level`: `1`~`3`, `anchor`: 섹션 슬러그, `title`: 제목 텍스트 |
| `"paragraph"` | 일반 설명 본문 (인라인 `` `코드` `` 및 `**강조**` 스타일링 지원) | `body`: 문단 텍스트 |
| `"list"` | 글머리 기호(`•`) 또는 번호(`1.`) 목록 | `lang`: `"bullet"` 또는 `"numbered"`, `rows`: 각 항목 문자열 |
| `"code"` | 구문 강조 및 `[c: 복사]` 버튼이 제공되는 코드/명령어 블록 | `lang`: `"avocet"`\|`"toml"`\|`"shell"`\|`"text"`, `title`: 캡션, `body`: 원본 코드 |
| `"signature"` | 표준 라이브러리·패키지 API 선언 전용 하이라이트 카드 (계약 절 포함) | `anchor`: 심볼명, `title`: 정규 심볼명, `body`: 선언 시그니처 코드, `rows`: `requires ...` / `ensures ...` / `invariant ...` 계약 문자열 목록 |
| `"table"` | CLI 옵션표, 타입 치트시트 등 열 정렬 테두리 표 | `title`: 표 캡션(선택), `rows[0]`: `\t` 구분 헤더 열, `rows[1..]`: `\t` 구분 데이터 행 |
| `"callout"` | 주의/팁/중요/경고 강조 박스 | `lang`: `"note"`\|`"tip"`\|`"important"`\|`"warning"`, `title`: 헤더, `body`: 본문 |
| `"antipattern"` | 타 언어 금지 패턴(`✗`) vs 올바른 Avocet(`✓`) 비교 카드 | `rows`: 각 행을 `"금지 코드\t올바른 코드\t이유/에러코드"` 형식으로 저장 |
| `"crosslink"` | 관련 문서·다른 볼륨으로 이동하는 인터랙티브 링크 모음 | `rows`: 각 행을 `"표시 레이블\tavhelp://<book_id>/<topic_id>#<anchor>"`로 저장 |

### 3.3. 저작용 소스 번들 규격 (`help-src/<book-id>/`)

사람이 직접 문서를 집필하거나 Git으로 협업할 때는 JSON을 직접 편집하지 않고 아래의 디렉터리 번들로 작성한 뒤 `build-help`로 `.avhc`를 컴파일합니다.

1. **볼륨 매니페스트 (`book.json`)**:
   - `book_id`, `title`, `version`, `category`, `mount_order`, `description`, `license`와 계층형 목차 목록(`toc`: 각 노드의 `id`, `title`, `file` 경로, `children`)을 정의합니다.
2. **토픽 마크다운 파일 (`topics/*.md`)**:
   - 파일 최상단 메타 블록(`---` 프론트매터)에 `id`, `number`, `title`, `summary`, `tags`를 기술합니다.
   - 표준 마크다운 문법(`#`~`###` 헤딩, 문단, `-` 목록, ```` ```avocet ```` 코드 펜스, `|` 파이프 테이블)을 그대로 지원합니다.
   - 레퍼런스 전용 시맨틱 블록은 펜스 디렉티브로 직관적으로 기술합니다:

```markdown
---
id: std.fs
number: std.fs
title: 파일 시스템 (std.fs)
summary: 네이티브 및 WASI 환경의 동기·비동기 파일/디렉터리 입출력 API
tags: [fs, file, directory, io, async, wasi]
---

## 텍스트 파일 읽기 및 쓰기 {#text-io}

:::signature read_text
symbol: std.fs.read_text
kind: fn
```avocet
pub fn read_text(path: str) -> Result<str, str>
```

:::

지정한 `path`의 전체 내용을 UTF-8 문자열로 읽어 반환합니다. 실패 시 `NotFound:`, `PermissionDenied:` 등 안정적인 에러 종류 접두사가 붙은 `Err(str)`를 반환합니다.

:::callout tip 파일 덮어쓰기 방지
기존 파일을 보존하면서 새 파일만 생성하려면 `write_text` 대신 `std.fs.write_new`를 사용하세요 (`AlreadyExists:` 반환).
:::

:::see-also

- 경로 조작 유틸리티 (std.path) | avhelp://avocet-stdlib/std.path
- 에러 전파 연산자 (?) | avhelp://avocet-lang/types.error-handling#try-operator

:::

```

### 3.4. 볼륨 간 하이퍼링크 URI 규격 (`avhelp://`)

서로 다른 `.avhc` 파일 간에도 끊김 없는 상호 참조가 가능하도록 전용 내부 URI 스킴을 정의합니다.

- **절대 경로**: `avhelp://<book_id>/<topic_id>` 또는 `avhelp://<book_id>/<topic_id>#<anchor>`
  - 예: `avhelp://avocet-stdlib/std.arena#Pool`
  - 예: `avhelp://avocet-terminal/tui.app#Session`
- **현재 볼륨 내 상대 경로**: `avhelp://./<topic_id>#<anchor>`
- **미마운트 볼륨 링크 처리**: 대상 `<book_id>`가 현재 로드되어 있지 않으면 크래시하지 않고 하단 상태 바에 `"도움말 볼륨 '<book_id>.avhc'가 로드되지 않았습니다"` 안내 토스트를 표시합니다.

### 3.5. 표준 라이브러리 및 사용자 패키지 도움말 자동 생성 (`build-help`)

사용자가 작성한 패키지와 Avocet 표준 라이브러리를 별도 수작업 없이(또는 추가 가이드 문서와 결합하여) `.avhc`로 변환하는 내장 빌더 파이프라인을 제공합니다.

1. **입력 소스 수집**:
   - 패키지의 `Avocet.toml`에서 `[package].name`, `version`, `[package].exports` 메타데이터를 읽습니다.
   - `avocet doc <pkg-dir>`(표준 라이브러리는 `avocet doc --stdlib`)이 생성하는 구조화된 `llms.txt`를 파싱하여 모든 공개 모듈(`##`), 공개 심볼(`###`), 타입/함수 선언 블록, 구조체 필드/메서드 목록, 계약 조건(`Invariant:`, `Requires:`, `Ensures:`), 인라인 예제(`Example:`)를 자동으로 `TopicRecord`, `BlockRecord(kind="signature"|"code")`, `SymbolRecord`로 변환합니다.
   - 패키지 내에 `README.md`나 `docs/*.md`(예: `avocet-terminal`의 `docs/api-guide.md`)가 존재하면「패키지 가이드」섹션으로 목차 상단에 함께 병합합니다.
2. **출력 및 검증**:
   - 참조 무결성 검사를 거친 뒤 단일 `<package-name>.avhc` 파일을 출력합니다.

### 3.6. 외부 도움말 탐색 경로 (Discovery & Mount Order)

`avocet-tutor` 실행 시 아래 경로를 순서대로 스캔하여 발견된 `.avhc` 볼륨들을 마운트합니다(동일 `book_id`가 여러 경로에 있으면 앞선 우선순위 경로의 파일이 우선 적용되어 로컬 개발 중인 최신 문서 확인이 용이합니다).

1. CLI 명시 파일: `--open <path/to/book.avhc>` (반복 지정 가능)
2. CLI 명시 디렉터리: `--help-dir <DIR>`
3. 환경 변수: `AVOCET_HELP_PATH` (OS 경로 구분자로 연결된 디렉터리 목록)
4. 현재 워크스페이스 도움말: `./.avocet/help/*.avhc` 및 `./help/*.avhc`
5. 사용자 전역 도움말 디렉터리: `~/.avocet/help/*.avhc` (Windows: `%USERPROFILE%\.avocet\help\*.avhc`)
6. 실행 파일 배포본 인접 디렉터리: `<exe_dir>/help/*.avhc`

마운트된 볼륨들은 전체 목차 최상위에서 `mount_order` 및 `category` 순서(**1. 언어 문법 → 2. 표준 라이브러리 → 3. 공식 도구 → 4. 사용자 패키지 알파벳순**)로 정렬됩니다.

---

## 4. 기술 스택 및 `avocet-terminal` 활용 설계

### 4.1. `avocet-terminal` 모듈 매핑

| `avocet-terminal` 모듈 | `avocet-tutor` 내 활용 역할 |
| :--- | :--- |
| `avocet_terminal.tui.app` | `app.begin(AppConfig)` / `defer app.end(sess)`로 대체 화면·마우스·Bracketed Paste 활성화 및 안전한 복원, `next_event` 폴링, 프레임 차분 출력 |
| `avocet_terminal.tui.layout` | 상단 메뉴 바(`Fixed(1)`), 브레드크럼(`Fixed(1)`), 본문 뷰포트(`Fill(1)`), 검색/상태 바(`Fixed(1)~Fixed(2)`), 좌측 개요 패널(`Fixed(34)` 또는 `Percentage(28)`) 분할 |
| `avocet_terminal.tui.buffer` | 한글·영문·박스 문자 표시 폭 계산(`display_width`, `wrap_text`, `truncate_to_width`), 구문 강조·시그니처 카드·검색어 부분 하이라이트 렌더링 |
| `avocet_terminal.tui.widget` | 검색·색인 입력창(`TextInputState`), 볼륨별 학습 진도율(`Gauge`), 모달(`Block`/`Modal`), 포커스 순서(`FocusOrder`) 및 클릭 히트 영역 관리 |
| `avocet_terminal.event` | 방향키·`Space`·`Enter`·`Esc`·`Backspace`·`Home`·`PageUp`/`PageDown`·`/`·`?`·`i`·`F5`, 마우스 클릭·휠 스크롤, `Resize`, `Paste` 처리 |
| `avocet_terminal.style` | 테마 팔레트(TrueColor / 256색 / 16색), 볼륨 카테고리 배지 색상, `Modifiers` 기반 키워드·검색 매치 강조 |
| `avocet_terminal.clipboard` | 코드 예제 및 API 시그니처의 로컬 클립보드 / 원격 OSC 52 복사 |

### 4.2. 하이브리드 렌더링 및 Avocet 코딩 원칙

- **하이브리드 셀 버퍼 파이프라인**: `layout`으로 영역과 마우스 클릭 히트 맵(`HitZone`)을 계산한 뒤, 한 줄 내 다중 색상 스팬이 필요한 구문 강조·시그니처 박스·검색어 부분 하이라이트는 `app.new_frame(sess)` 버퍼 위에 직접 스타일링하여 `app.render_frame(sess, frame)`으로 최소 변경 셀만 동기화 플러시합니다.
- **Avocet 네이티브 안전 규칙 준수**:
  - `app.begin(...)` 직후 `defer app.end(sess)` 필수 등록.
  - 네이티브 `E4017` 제약을 피하기 위해 `extern` 고차 러너 대신 `while running` + `app.Session` 루프 사용, 열거형은 소진형 `match`로 분기, 구조체 필드를 `mut` 인자로 넘길 때는 로컬 바인딩 추출 후 재할당 패턴 사용.
  - 모든 오프셋·인덱스 구조체에 `invariant` 및 함수 `requires` 계약 적용.

---

## 5. UI/UX 화면 설계 및 인터랙션 명세

### 5.1. 공통 상단 메뉴 바 (Top Menu Bar)

모든 화면 최상단(`row = 0`)에 고정 표시되며 마우스 클릭과 단축키를 모두 지원합니다.

```text
 [≡ 목차(Home)] [← 이전(Esc)] [◧ 개요(o)] [🔍 본문(/)] [🌐 통합검색(?)] [🔤 색인(i)] [📂 볼륨(F5)] [★ 북마크(B)] [🎨 테마] [? 도움말(F1)] [✕ 종료(q)]
```

- **`📂 볼륨 (F5)` 메뉴**: 현재 마운트된 `.avhc` 도움말 파일 목록(볼륨명, 버전, 파일 경로, 토픽·심볼 개수) 확인, 특정 볼륨 표시/숨김 필터 토글, 외부 파일 변경 사항 즉시 다시 읽기(`F5` 핫 리로드) 기능을 제공합니다.
- **`🔤 색인 (i)` 메뉴**: CHM의 `Index` 탭에 대응하는 전체 심볼·키워드 빠른 조회 모달을 엽니다.

### 5.2. 화면 1 — 전체 통합 목차 화면 (초기 실행 화면)

앱 실행 시 마운트된 모든 `.avhc` 볼륨의 목차 트리를 통합 표시합니다.

```text
 [≡ 목차(Home)] [← 이전(Esc)] [◧ 개요(o)] [🔍 본문(/)] [🌐 통합검색(?)] [🔤 색인(i)] [📂 볼륨(F5)] [★ 북마크(B)] [🎨 테마] [? 도움말(F1)] [✕ 종료(q)]
┌─ 전체 도움말 목차 (4개 볼륨 마운트됨) ──────── [모두 펼치기: e | 접기: E] ─┬─ 볼륨 / 단원 미리보기 ────────────────────────┐
│ ▼ 📘 Avocet 언어 문법 가이드 (v0.4.14)                        [avocet-lang] │ [패키지] avocet-terminal (v0.1.0)             │
│   ▶ Part I. 시작하기 & 6대 골든 룰                                         │ 파일: ~/.avocet/help/avocet-terminal.avhc     │
│   ▶ Part II. 기초 문법과 타입 시스템                                       │ ───────────────────────────────────────────── │
│   ▼ Part IV. 메모리 모델 (MVS + Perceus)                                   │ Windows와 Linux를 지원하는 크로스 플랫폼      │
│       · 4.1 가변 값 의미론(MVS)과 Copy-on-Write                          ▲ │ 터미널 I/O 및 고수준 MVU TUI 프레임워크       │
│       · 4.2 2급 참조와 mut 파라미터 (E2041)                              █ │ 패키지 레퍼런스 매뉴얼입니다.                 │
│ ▶ 📗 Avocet 표준 라이브러리 레퍼런스 (18개 모듈)            [avocet-stdlib]│                                               │
│ ▶ 🛠 Avocet 공식 도구 매뉴얼 (CLI · LSP · MCP · MLIR)        [avocet-tools] │ [수록 현황]                                   │
│ ▼ 📦 패키지: avocet-terminal (v0.1.0)                     [avocet-terminal]│  • 토픽 수 : 14개  │ 공개 심볼 : 128개        │
│     · 가이드: 빠른 시작 및 세션 런타임                                   ░ │  • 라이선스: Apache-2.0                       │
│   > · 모듈: avocet_terminal.tui.app                                      ░ │                                               │
│     · 모듈: avocet_terminal.tui.widget                                   ▼ │ [단축키] Space/Enter: 열기·접기 │ i: 심볼 색인│
└────────────────────────────────────────────────────────────────────────────┴───────────────────────────────────────────────┘
 ↑/↓: 이동 │ ←/→·Space/Enter: 접기·펼치기/열기 │ /: 목차 내 검색 │ ?: 전체 볼륨 검색 │ F5: 도움말 새로고침
```

- **빈 상태(Empty State) 방어 처리**: 만약 탐색 경로에 `.avhc` 파일이 하나도 없을 경우 빈 화면이나 에러로 종료하지 않고, 탐색한 경로 목록과 함께 `avocet-tutor build-all-help` 또는 `--help-dir <DIR>` 사용법을 안내하는 복구 가이드를 TUI 화면에 표시합니다.

### 5.3. 화면 2 — 컨텐츠 표시 화면 & 토글형 좌측 전체 개요 패널

```text
 [≡ 목차(Home)] [← 이전(Esc)] [◧ 개요(o)] [🔍 본문(/)] [🌐 통합검색(?)] [🔤 색인(i)] [📂 볼륨(F5)] [★ 북마크(B)] [🎨 테마] [? 도움말(F1)] [✕ 종료(q)]
 [📗 avocet-stdlib] > 파일 및 I/O > std.fs — 파일 시스템 API                                       [★ 북마크] [✓ 열람완료]
┌─ 전체 개요 (o: 토글 / Tab) ─────┬─ std.fs — 파일 시스템 API ─────────────────────────────────────────────── [35% · 42/120행] ─┐
│ [현재 토픽 개요]                │                                                                                          ▲ │
│  • 모듈 개요 & 에러 규칙        │ ┌─ fn std.fs.read_text ──────────────────────────────────────────────────── [c: 복사 #1] ┐│ │
│  > read_text / write_text       │ │ pub fn read_text(path: str) -> Result<str, str>                                       │█ │
│  • write_new / rename_new       │ └───────────────────────────────────────────────────────────────────────────────────────┘░ │
│  • 디렉터리 탐색 (list_dir)     │ 지정한 `path`의 전체 텍스트를 UTF-8로 읽어 반환합니다.                                   ░ │
│  • 비동기 파일 I/O              │ 실패 시 `NotFound:`, `PermissionDenied:`, `InvalidData:` 접두사가 붙은 에러를 반환합니다.░ │
│ ─────────────────────────────── │                                                                                          ░ │
│ [전체 도움말 목차]              │ ┌─ 예제 (Avocet) ────────────────────────────────────────────────────────── [c: 복사 #2] ┐░ │
│ ▶ 📘 Avocet 언어 문법           │ │ use std.fs                                                                            │░ │
│ ▼ 📗 Avocet 표준 라이브러리     │ │                                                                                       │░ │
│   · std.core / std.collections  │ │ pub fn load_config(p: str) -> Result<str, str> {                                      │░ │
│   · std.arena (Pool, Id)        │ │     if not fs.exists(p) { return Ok("{}") }                                           │░ │
│   ● std.fs                      │ │     return fs.read_text(p)                                                            │░ │
│   · std.path                    │ │ }                                                                                     │░ │
│ ▶ 🛠 Avocet 공식 도구           │ └───────────────────────────────────────────────────────────────────────────────────────┘░ │
│ ▶ 📦 avocet-terminal            │ 관련 항목: [→ std.path 경로 유틸리티]  [→ 언어 가이드: ? 에러 전파 연산자]               ▼ │
└─────────────────────────────────┴────────────────────────────────────────────────────────────────────────────────────────────┘
 [/ 본문 검색]: PermissionDenied                                                            [1 / 2 일치]  [▲ 이전(N)] [▼ 다음(n)]
 ↑/↓·휠: 행 스크롤 │ PgUp/PgDn: 페이지 스크롤 │ [: 이전 │ ]: 다음 │ Esc/Bksp: 이전 화면 │ Home: 전체 목차
```

### 5.4. 화면 3 — 검색 및 색인 인터페이스 (`/`, `?`, `i`)

1. **본문 검색 (`/`)**: 하단 인라인 검색 바 활성화. 현재 열람 중인 토픽(또는 목차 화면)의 렌더된 줄에서 일치 구간을 실시간 하이라이트하고 `n`/`N`(또는 `Enter`/`Shift+Enter`)으로 순환 이동합니다.
2. **다중 볼륨 통합 검색 (`?`)**: 마운트된 **모든 `.avhc` 볼륨**을 대상으로 키워드 검색을 수행합니다. 각 결과 행에 `[언어]`, `[표준라이브러리]`, `[도구]`, `[패키지명]` 볼륨 배지를 표시하고 우측에 매칭 스니펫을 미리 보여주며, 선택 시 해당 볼륨의 토픽·앵커 위치로 즉시 점프합니다.
3. **심볼·키워드 색인 (`i`)**: 모든 볼륨의 `SymbolRecord`(`fn`, `struct`, `enum`, `trait`, `cli`, `error`)를 통합한 초고속 접두사/부분 문자열 필터 뷰어로, 함수나 타입 이름만 입력해 정확한 시그니처 선언 위치로 1초 안에 점프할 수 있습니다.

### 5.5. 입력 이벤트 우선순위 상태 머신

- **전역 종료**: `Ctrl+C`, `Ctrl+Q` → `defer app.end(sess)`를 거쳐 즉시 안전 종료
- **1순위 (입력창 포커스 활성 — `/`, `?`, `i` 검색어 입력 중)**:
  - 문자, `Space`, `Backspace`, `Delete`, `←`/`→`, `Paste`는 모두 텍스트 편집(`ui.text_input_*`)으로 소비되어 화면 뒤로 가기나 선택과 절대 충돌하지 않음.
  - `Esc` 입력 시 검색/색인 입력창 닫기.
- **2순위 (드롭다운 메뉴 / 도움말·볼륨·북마크 모달 활성)**:
  - `Esc`, `Backspace`, 모달 바깥 마우스 클릭 시 모달 닫기.
- **3순위 (일반 탐색 상태)**:
  - `Home` → 전체 목차 화면으로 이동 (히스토리 기록)
  - `Esc` / `Backspace` → 탐색 히스토리 `pop()`으로 직전 화면(다른 볼륨으로 점프해 왔더라도 직전 볼륨·토픽·스크롤 행) 정확히 복원
  - `Space` / `Enter` / 좌클릭 → 목차·개요 노드 접기/펼치기, 토픽 진입, 본문 내 `avhelp://` 교차 링크 이동
  - `↑`/`↓`(`k`/`j`)·마우스 휠 → 행 스크롤 / `PageUp`·`PageDown` → 페이지 스크롤

---

## 6. 소프트웨어 아키텍처 및 모듈 구성

```text
avocet-tutor/
├── Avocet.toml
├── Avocet.lock
├── README.md
├── docs/
│   └── development-plan.md
├── help-src/                       # 공식 도움말 원본 저작 소스 (컴파일 입력)
│   ├── avocet-lang/                # book.json + topics/*.md (언어 기초~고급)
│   ├── avocet-stdlib/              # book.json + topics/*.md (표준 라이브러리 18개 모듈)
│   └── avocet-tools/               # book.json + topics/*.md (CLI / LSP / MCP / MLIR)
├── help/                           # 컴파일된 외부 도움말 볼륨 (*.avhc) 출력 디렉터리
└── src/
    ├── main.avo                    # CLI 인자 해석: 기본 TUI 뷰어 실행 vs `build-help` 빌더 실행
    ├── format/
    │   ├── schema.avo              # HelpBookFile, TocNodeRecord, TopicRecord, BlockRecord, SymbolRecord
    │   ├── loader.avo              # .avhc JSON 디코딩, 포맷 버전 및 ID 참조 무결성 검증기
    │   ├── md_compiler.avo         # book.json + 확장 마크다운(.md) -> HelpBookFile 컴파일러
    │   └── doc_importer.avo        # 사용자 패키지(Avocet.toml + avocet doc llms.txt) -> HelpBookFile 변환기
    ├── catalog/
    │   ├── discovery.avo           # 탐색 경로 스캔, 중복 book_id 우선순위 해소, F5 핫 리로드
    │   ├── collection.avo          # 다중 볼륨 마운트 레지스트리, 통합 TOC 트리 평탄화, avhelp:// URI 리졸버
    │   └── history.avo             # (book_id, topic_id, scroll_row) 기반 탐색 히스토리 스택
    ├── search/
    │   ├── local_search.avo        # 본문 검색(/) 라인 매칭 및 하이라이트 스팬 계산
    │   └── global_index.avo        # 다중 볼륨 통합 역색인(?) 및 심볼 색인(i) 가중치 랭킹 엔진
    ├── highlight/
    │   ├── avocet_lexer.avo        # Avocet 코드 및 시그니처 구문 강조기
    │   └── cli_toml_lexer.avo      # Avocet.toml 및 CLI 셸 명령어 구문 강조기
    ├── storage/
    │   └── user_state.avo          # 북마크, 열람 완료 토픽, 활성 테마, 비활성 볼륨 필터 로컬 JSON 저장
    └── ui/
        ├── theme.avo               # TrueColor / Ansi256 / Ansi16 스타일 팔레트
        ├── menubar.avo             # 상단 고정 메뉴 바 및 서브메뉴 드롭다운
        ├── toc_view.avo            # 다중 볼륨 통합 목차 트리 및 우측 볼륨/토픽 프리뷰
        ├── outline_panel.avo       # 컨텐츠 화면 좌측 토글형 전체 개요 패널
        ├── reader_view.avo         # 리치 블록(시그니처 카드, 표, 코드, 콜아웃, 금지패턴, 링크) 뷰어
        └── modals.avo              # 통합 검색(?), 심볼 색인(i), 볼륨 관리자(F5), 북마크(B), 도움말(F1)
```

---

## 7. 공식 외부 도움말 볼륨 컨텐츠 상세 설계

실행 파일과 분리되어 제공되는 3대 공식 도움말 볼륨(`help/*.avhc`)과 사용자 패키지 볼륨의 수록 범위입니다.

### 7.1. 볼륨 1 — `avocet-lang.avhc` (Avocet 언어 문법 가이드)

| 파트 | 세부 토픽 구성 | 필수 수록 핵심 내용 |
| :--- | :--- | :--- |
| **Part I. 시작하기 & 골든 룰** | 언어 철학, 6대 골든 룰, 첫 프로그램과 `#!` 셔뱅 | `{}` 무세미콜론, 단일 `.` 구분자(`::` 금지), `and`/`or`/`not`, 함수 경계 타입 명시 & 로컬 추론, 명시적 숫자 형변환(`f64(n)`), `pub fn main() -> i32` |
| **Part II. 기초 문법과 타입** | 바인딩·상수·구조 분해, 기본형(`E3020`/`E3021`), 문자열·다중행(`"""`)·보간 포맷(`E4016`), 리스트·맵·튜플, 제어식(`if`/`match`/`for`/`while`), 함수·기본값·람다·일급 함수값 | 불변 기본 원칙, 1-튜플 `(T,)`, 빈 맵 `{:}`, 식으로서의 `if`/`match`, 함수값 저장 및 캡처 규칙 |
| **Part III. 데이터·모듈·에러** | `struct`, `enum` & 소진형 매칭(`E4012`), 제네릭 양방향 추론(`E4001`), `trait`/`impl`/`Display`, `T?`(`none`) & `Result`/`?`/`??`, 모듈(`use`/`pub`) & `[package].exports`, `extern fn` | 예외 없는 에러 모델, 발산 `return` 표현식(`?? return none`), 로컬 vs 의존 패키지 모듈 해석 규칙 |
| **Part IV. 메모리 모델 (MVS + Perceus)** | MVS & Copy-on-Write, 2급 참조와 `mut` 파라미터(`E2041`/`E2042`), Perceus RC & FBIP 제자리 재사용, 클로저 스냅샷과 비순환성, `Pool<T>` & `Id<T>` | `&T`/`'a` 없이 안전성과 성능을 달성하는 원리, 동일 변수 이중 `mut` 전달 금지, 세대 핸들 기반 그래프 모델링 |
| **Part V. 계약 & 인라인 테스트** | `requires` 사전 조건, `ensures` 사후 조건(`old`, `result`), `invariant` 불변식(`E3014`), 계약 약화 경고(`W9001`), `test` & `assert` | 계약 기반 경계 검사 제거(`avocet.assume`), 생성 및 필드 대입 시 불변식 검증, 실패 테스트 격리 |
| **Part VI. 동시성 · 병렬성 · FFI** | `defer` LIFO 정리, `async`/`await` & `task.scope`(`E2044`), `std.par` SIMD/GPU 안전 규칙(`E5010`), Zero-Cost C FFI(`use c`, `ffi`, `ffi.pin`, `E6010`/`E6022`/`W6030`), Python FFI(`use py`, `.pyi` 스텁, PEP 3118 버퍼 & DLPack) | 스코프 구조적 동시성, 원자적 RC 승격, C 헤더 자동 투영 및 핀닝 규칙(RFC-0004), NumPy/PyTorch 제로카피 연동 |
| **Part VII. 진단 코드 & 금지 패턴** | 컴파일러 에러/경고 사전(`E1xxx`~`E6xxx`, `W4019`, `W6030`, `W9001`), 타 언어 사용자용 금지 패턴 비교표, 백엔드 제약(`E4017`) 우회 패턴 | 실무 디버깅 및 AI/개발자 안티 할루시네이션 레퍼런스 |

### 7.2. 볼륨 2 — `avocet-stdlib.avhc` (Avocet 표준 라이브러리 완벽 레퍼런스)

`avocet doc --stdlib`의 18개 공식 모듈 전체 시그니처·계약·불변식에 더해 상세 동작 설명, 에러 종류 접두사, WASI 호환성, 실전 코드 예제를 수록합니다.

| 카테고리 | 수록 표준 모듈 (18개 전체) | 핵심 수록 API 및 설명 범위 |
| :--- | :--- | :--- |
| **코어 & 컬렉션** | `std.core`, `std.collections`, `std.arena` | 내장 `str` 메서드(23종), 숫자 메서드(`clamp`, `to_fixed` 등), `[T]` 리스트 어댑터(`map`, `filter`, `fold`, `sort_by` 등 및 `E4015` 클로저 규칙), `Pool<T>`·`ArenaSlot<T>`·128비트 `Id<T>` 세대 검증 규칙 |
| **파일 · 경로 · 환경 · 프로세스** | `std.fs`, `std.path`, `std.io`, `std.env`, `std.process`, `std.time` | 동기/비동기 파일 읽기·쓰기(`read_text`, `read_bytes`, `write_new`, `rename_new`, `read_text_async`), 에러 접두사(`NotFound:`, `AlreadyExists:` 등), OS 독립 `/` 경로 조작, 표준 입출력(`read_line`), CLI 인자·환경 변수, 비동기 서브프로세스(`process.run` 타임아웃·스트림 한도), `Instant` & `Duration` |
| **데이터 · DB · 웹 · 네트워크** | `std.json`, `std.db`, `std.url`, `std.mime`, `std.net`, `std.http` | 컴파일 타임 `Serialize`/`Deserialize` 지원 타입 매트릭스 및 `JsonError`, 데이터베이스 인터페이스(`std.db`), URL 파싱·포트 정규화, MIME 매핑, TCP/TLS 스트림 및 HTTP/1.1·HTTP/2 클라이언트·서버(`request_bytes`, `respond_bytes`) |
| **동시성 · 병렬 · 텐서 연산** | `std.task`, `std.par`, `std.tensor` | `task.scope`, `task.timeout`, `task.sleep_ms`, `task.is_cancelled`, 데이터 병렬 커널(`std.par.map`, `zip_map`, `reduce`), 다차원 `Tensor<T>` 연산·브로드캐스팅·행렬곱·CUDA 배치 |

### 7.3. 볼륨 3 — `avocet-tools.avhc` (Avocet 공식 도구 완벽 매뉴얼)

별도의 매뉴얼이 전혀 필요 없도록 모든 공식 CLI 도구와 개발 서버의 옵션·설정·레시피를 망라합니다.

| 파트 | 세부 토픽 구성 | 핵심 수록 내용 |
| :--- | :--- | :--- |
| **패키지 & 매니페스트** | `Avocet.toml` & `Avocet.lock` 표준 명세, `avocet pkg` (`init`, `add`, `lock`, `tree`, `publish`) | `[package]`, `[dependencies]`(로컬/Git/레지스트리), `[native]`(`libs`, `include-dirs`, `lib-dirs`, `runtime-files` 전이적 링크), 멀티 패키지 워크스페이스 |
| **검증 · 테스트 · 빌드 · 실행** | `avocet check`, `avocet test`, `avocet build`, `avocet run`, `avocet fmt`, `avocet doc`, `avocet spec` | `--dump-mir`, `--error-format ai-json`, `--filter`, Cranelift 디버그 vs LLVM `-O3` `--release`, `--target`, `--emit-obj`, `--fat`, `--strict-gpu`, `-I`/`-l`/`-L`, `fmt --check`, `doc --stdlib` 및 `llms.txt` 활용 |
| **IDE · AI · 이종 컴파일러** | `avocet lsp`, `avocet mcp`, `avocet emit-mlir`, WASI 컴포넌트(`--emit-wit`), `avocet-tutor build-help` | 에디터별 LSP 3.17 설정, MCP(`stdio`/`http`) 5단계 자가 치유 프로토콜, MLIR 로워링(`--lower-scf`, `--lower-linalg`, `--simd`, `--gpu`, `--emit-ptx`/`--emit-nvvm`/`--emit-spirv`/`--emit-msl`), 사용자 패키지 `.avhc` 도움말 제작 가이드 |

### 7.4. 볼륨 4+ — 사용자 작성 패키지 매뉴얼 (`<user-pkg>.avhc`)

- 첫 번째 실전 레퍼런스 사례로 현재 프로젝트의 의존 패키지인 **`avocet-terminal.avhc`** (`Avocet.toml` + `avocet doc` 심볼 + `docs/api-guide.md` 병합)를 빌드하여 기본 검증 볼륨으로 함께 활용합니다.
- 사용자는 언제든 자신의 패키지에 대해 `avocet-tutor build-help <내-패키지-경로> -o ~/.avocet/help/<내-패키지>.avhc` 한 줄로 도움말 볼륨을 생성해 추가할 수 있습니다.

---

## 8. 단계별 개발 로드맵 (Phased Milestones)

### Phase 1 — 외부 도움말 파일 규격(`.avhc`) 로더 및 빌더 기반 구축

- **목표**: AHF v1 스키마(`src/format/schema.avo`), `.avhc` 로더/무결성 검증기, 마크다운 & `avocet doc`(`llms.txt`) → `.avhc` 컴파일러(`build-help`) 구현
- **완료 기준(DoD)**: 샘플 패키지 및 마크다운 소스를 `.avhc`로 컴파일하고 `std.json.decode`로 로드·검증하는 인라인 테스트(`avocet test`) 100% 통과

### Phase 2 — 다중 볼륨 카탈로그 및 TUI 코어 내비게이션 구현

- **목표**: 볼륨 자동 탐색(Discovery), 다중 `.avhc` 마운트 레지스트리, `app.Session` 이벤트 루프, 상단 고정 메뉴 바, 전체 통합 목차(접기/펼치기·스크롤), 히스토리(`Esc`/`Backspace`) 및 `Home` 복귀 구현
- **완료 기준(DoD)**: 2개 이상의 `.avhc` 볼륨을 마운트한 상태에서 통합 목차 탐색, 화면 전환, `F5` 핫 리로드, 빈 상태 안내 화면 정상 동작

### Phase 3 — 리치 컨텐츠 리더, 좌측 전체 개요 패널 및 볼륨 간 링크

- **목표**: 모든 `BlockRecord.kind`(시그니처 카드, 표, 구문 강조 코드, 콜아웃, 금지 패턴 카드, `avhelp://` 교차 링크) 줄바꿈 렌더러, 마우스/행/페이지 스크롤, 토글형 좌측 전체 개요 패널 구현
- **완료 기준(DoD)**: 다양한 터미널 폭(80~160열)에서 리사이즈 깨짐 없이 스크롤, 개요 섹션 점프, 볼륨 간 `avhelp://` 하이퍼링크 이동 및 `Esc` 복귀 동작

### Phase 4 — 검색·색인 엔진 (`/`, `?`, `i`) 및 TUI 편의 기능 완성

- **목표**: `/` 본문 실시간 검색·하이라이트, `?` 전 볼륨 통합 역색인 검색 및 스니펫 프리뷰, `i` 심볼 색인 모달, 클립보드 코드 복사(시스템 + OSC 52), 북마크·열람 진도 저장(`user_state.avo`), 테마·도움말 모달 완성
- **완료 기준(DoD)**: 검색어 입력 중 키 충돌 0건, 다중 볼륨 검색 및 심볼 점프 정확도 단위 테스트 통과

### Phase 5 — 공식 외부 도움말 3대 볼륨 & 패키지 레퍼런스 구축

- **목표**: `help-src/` 하위에 언어(`avocet-lang`), 표준 라이브러리 18개 모듈(`avocet-stdlib`), 공식 도구(`avocet-tools`) 원본 소스를 집필·검증하고 `help/*.avhc`로 빌드, 더불어 사용자 패키지 예시인 `avocet-terminal.avhc` 빌드 검증
- **완료 기준(DoD)**: 모든 예제 코드 문법 유효성 확인, 볼륨 내/볼륨 간 `avhelp://` 깨진 링크 0건(자동 링크 검증 테스트 통과)

### Phase 6 — 크로스 플랫폼 통합 검증 및 릴리즈 패키징

- **목표**: Windows 및 Linux 실환경 터미널 호환성 검증, 대용량 볼륨(수백 토픽·수천 블록) 로딩 및 검색 응답 속도 최적화, `avocet build --release` 배포 구성 완성
- **완료 기준(DoD)**: `avocet fmt src --check`, `avocet check`, `avocet test`, 릴리즈 바이너리 실행 및 Apache 2.0 라이선스 검증 완료

---

## 9. 테스트 및 품질 보증 전략

1. **포맷 및 링크 무결성 테스트 (`avocet test`)**:
   - `.avhc` 직렬화 ↔ 역직렬화 왕복(Round-trip) 무결성, 잘못된 포맷 버전/누락 토픽 ID에 대한 안전한 에러 반환(`Result`) 검증
   - `help/*.avhc` 내 모든 `avhelp://` 교차 링크와 `SymbolRecord.anchor`가 실제 존재하는 토픽·앵커를 가리키는지 전수 검사
2. **UI 상태 및 입력 라우팅 테스트**:
   - 다중 볼륨 목차 접기/펼치기, 볼륨 간 이동 후 `Esc`/`Backspace` 히스토리 복원, `/`/`?`/`i` 입력 포커스 상태별 키 소비 규칙 검증
3. **계약 기반 방어 (`requires` / `ensures` / `invariant`)**:
   - 레코드 순서(`order >= 0`), 뷰포트 스크롤 범위, 레이아웃 영역에 계약을 명시하여 런타임 경계 오류 원천 차단

---

## 10. 라이선스 정책

본 프로젝트의 뷰어/빌더 소스 코드, 공식 도움말 소스(`help-src/`), 컴파일된 공식 도움말 볼륨(`help/*.avhc`) 및 문서는 모두 **Apache License, Version 2.0** 하에 배포됩니다(사용자가 직접 빌드해 로컬에 마운트하는 개별 패키지 `.avhc` 파일은 각 패키지의 고유 라이선스를 그대로 유지할 수 있도록 `HelpBookFile.license` 메타데이터 필드를 통해 명시합니다).
