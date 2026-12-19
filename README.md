# Tutor

과거 Windows의 **Compiled HTML Help (`hh.exe` / `.chm`)** 도구처럼 독립된 도움말 파일(`.avhc`)을 로드하여, **Avocet 언어 문법**, **표준 라이브러리(`std.*`)**, **공식 개발 툴체인**, 그리고 **사용자가 작성한 패키지의 API 레퍼런스 매뉴얼**까지 하나의 터미널 화면에서 탐색·검색할 수 있는 **확장형 TUI 도움말 뷰어 & 레퍼런스 시스템**입니다.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

---

## 1. 프로젝트 개요

`tutor`는 컨텐츠를 실행 바이너리에 하드코딩하거나 임베딩하지 않고, **표준화된 외부 도움말 파일(`.avhc` — Avocet Compiled Help)** 단위로 분리하여 로드·병합하는 아키텍처를 채택합니다.

크로스 플랫폼 터미널 프레임워크인 [`terminal`](https://github.com/avocet-lang/terminal)을 기반으로 구현되어 Windows와 Linux 터미널 환경에서 마우스와 키보드를 모두 활용한 빠르고 쾌적한 문서 탐색 경험을 제공합니다.

### 핵심 지향점

- **CHM 스타일 모듈형 외부 도움말 아키텍처**: 실행 파일은 순수 TUI 뷰어 및 도움말 빌더 엔진으로 동작하며, 여러 개의 도움말 볼륨(`.avhc`)을 동시에 마운트하여 단일 통합 목차(TOC), 심볼 색인(Index), 전체 검색(`?`)으로 묶어 보여줍니다.
- **언어 · 표준 라이브러리 · 공식 도구의 완벽한 수록**:
  - **언어 문법 볼륨 (`avocet-lang.avhc`)**: 기초 문법부터 MVS + Perceus 메모리 모델, 계약 프로그래밍, 구조적 동시성, `std.par` SIMD/GPU, Zero-Cost C & Python FFI까지 폭넓고 깊이 있게 다룹니다.
  - **표준 라이브러리 볼륨 (`avocet-stdlib.avhc`)**: `std.core`, `std.collections`, `std.arena`, `std.db`, `std.env`, `std.fs`, `std.http`, `std.io`, `std.json`, `std.mime`, `std.net`, `std.par`, `std.path`, `std.process`, `std.task`, `std.tensor`, `std.time`, `std.url` 등 18개 표준 모듈 전체의 타입·함수 시그니처, 계약 조건, 예제를 수록합니다.
  - **공식 도구 볼륨 (`avocet-tools.avhc`)**: `avocet` CLI 전 서브커맨드(`pkg`, `check`, `test`, `build`, `run`, `fmt`, `doc`, `spec`, `lsp`, `mcp`, `emit-mlir`), `Avocet.toml` 규격, 크로스 빌드·GPU·WASI 파이프라인을 별도 매뉴얼이 필요 없는 수준으로 설명합니다.
- **사용자 작성 패키지 매뉴얼 손쉬운 추가**: 사용자가 개발한 Avocet 패키지(또는 `.avocet/deps/*` 의존 패키지)에서 `avocet doc` 산출물(`llms.txt`)과 마크다운 문서를 컴파일해 `.avhc` 도움말 파일을 생성·추가하면 공식 매뉴얼과 동일한 UI와 검색 환경에서 즉시 열람할 수 있습니다.

---

## 2. 주요 기능

### 2.1. 화면 및 내비게이션

- **상단 고정 메뉴 바 (Top Menu Bar)**
  - 모든 화면 최상단에 항상 표시되며, 목차(홈), 이전 화면, 좌측 개요 패널 토글, 본문 검색(`/`), 전체 검색(`?`), 심볼 색인(`i`), 도움말 볼륨 관리/새로고침, 북마크, 테마, 도움말(`F1`) 등 전체 기능에 마우스 클릭 또는 단축키로 즉시 접근할 수 있습니다.
- **전체 목차 화면 (Table of Contents — 시작 화면)**
  - 앱 실행 시 현재 마운트된 모든 도움말 파일(언어 문법, 표준 라이브러리, 공식 도구, 사용자 패키지)의 계층형 통합 목차를 표시합니다.
  - 볼륨·파트·챕터·토픽 단위의 **접기/펼치기(Collapse / Expand)** 및 마우스·키보드 스크롤을 지원합니다.
  - 마우스 클릭 또는 방향키(`↑`/`↓`/`←`/`→`) 이동 후 `Space` / `Enter` 키로 노드를 펼치거나 해당 컨텐츠 화면으로 진입합니다.
- **컨텐츠 열람 화면 & 좌측 전체 개요 패널 (Toggleable Outline Sidebar)**
  - 컨텐츠 화면 좌측에 **전체 개요 패널**(현재 토픽 내 섹션 헤딩 + 전체 병합 목차 트리)을 언제든 토글(표시/숨김)하여 원하는 문서나 섹션 위치로 즉시 점프할 수 있습니다.
  - 볼륨 간 하이퍼링크(`avhelp://<book_id>/<topic_id>#<anchor>`)를 통해 언어 설명에서 표준 라이브러리나 사용자 패키지 API 페이지로 곧바로 이동할 수 있습니다.
- **히스토리 및 즉시 복귀**
  - `Esc` 또는 `Backspace` 키로 탐색 히스토리 스택의 **직전 화면**(이전 문서 및 이전 스크롤 위치)으로 되돌아갑니다.
  - `Home` 키로 어느 화면에서든 즉시 **전체 목차 화면**으로 복귀합니다.

### 2.2. 이중 검색 및 심볼 색인 시스템

- **본문 내 검색 (`/`)**
  - 현재 열람 중인 토픽(또는 목차 뷰) 내에서 키워드를 실시간 검색하여 하이라이트하고, 다음/이전 일치 위치(`n` / `N` 또는 `Enter`)로 스크롤 이동합니다.
- **전체 컨텐츠 통합 검색 (`?`)**
  - 로드된 **모든 외부 도움말 파일(공식 볼륨 + 사용자 패키지 볼륨)**을 가로질러 제목·심볼명·태그·본문·코드 예제를 통합 검색합니다.
  - 볼륨 배지와 문맥 스니펫(미리보기)을 함께 표시하며, 항목 선택 시 해당 도움말 볼륨의 토픽·섹션으로 즉시 이동합니다.
- **CHM 스타일 심볼·키워드 색인 (`i`)**
  - 표준 라이브러리와 사용자 패키지의 공개 함수·구조체·트레이트·CLI 플래그(예: `std.fs.read_text`, `Pool.insert`, `ui.Node`, `--emit-spirv`)를 이름순으로 빠르게 필터링하여 조회할 수 있습니다.

### 2.3. 스크롤 및 TUI 편의 기능

- **다중 입력 스크롤**: 마우스 휠 스크롤뿐만 아니라 키보드를 이용한 **행 단위 스크롤**(`↑`/`↓`, `j`/`k`)과 **페이지 단위 스크롤**(`PageUp`/`PageDown`, `Ctrl+U`/`Ctrl+D`), 문서 처음/끝 이동(`Ctrl+Home`/`Ctrl+End`, `g`/`G`)을 지원합니다.
- **API 시그니처 & 계약 카드 렌더링**: 함수/타입 시그니처와 `requires` / `ensures` / `invariant` 계약 절을 시각적으로 구분된 레퍼런스 박스로 표시합니다.
- **구문 강조 & 코드 스니펫 복사**: `.avo`, `Avocet.toml`, CLI 명령어 블록을 구문 강조하여 출력하며, 시스템 클립보드(Win32 / Wayland / X11) 및 원격 SSH용 **OSC 52** 폴백으로 즉시 복사(`c`)할 수 있습니다.
- **도움말 핫 리로드(`F5`) & 볼륨 관리자**: 사용자가 패키지 문서를 수정·재빌드한 뒤 앱을 재시작하지 않고 `F5`로 외부 도움말 파일을 즉시 다시 읽어올 수 있습니다.
- **북마크 · 학습 진도 · 금지 패턴 비교 뷰 · 반응형 테마**: 토픽별 북마크(`b`), 학습 완료 체크, 타 언어 금지 패턴(Anti-Hallucination) 비교 카드, 터미널 색상 능력(`TrueColor` / `256색` / `16색`)에 맞춘 테마 전환을 제공합니다.

---

## 3. 조작 및 단축키 안내

| 입력 / 단축키 | 동작 설명 |
| :--- | :--- |
| **마우스 좌클릭** | 상단 메뉴 실행, 목차/개요 항목 선택 및 접기·펼치기, 교차 링크·코드 복사·버튼 클릭 |
| **마우스 휠 상 / 하** | 목차 트리, 좌측 개요 패널, 본문 컨텐츠 및 검색 결과 목록 스크롤 |
| `↑` / `↓` (또는 `k` / `j`) | 목차·개요 항목 커서 이동 / 본문 컨텐츠 **행 단위 스크롤** |
| `←` / `→` | 목차·개요 트리 노드 접기 / 펼치기 |
| `PageUp` / `PageDown` | 목차 및 본문 컨텐츠 **페이지 단위 스크롤** |
| `Space` / `Enter` | 선택한 항목 실행(폴더 접기/펼치기 또는 토픽 열기 / 교차 링크 점프) |
| `Esc` / `Backspace` | **이전 화면으로 이동** (검색창/모달이 열려 있을 때는 닫기 우선) |
| `Home` | **전체 목차(초기 홈) 화면**으로 즉시 복귀 |
| `/` | **본문 검색** 바 열기 (`Enter`/`n`: 다음 결과, `Shift+Enter`/`N`: 이전 결과) |
| `?` | 로드된 모든 도움말 볼륨 대상 **전체 컨텐츠 통합 검색** 열기 |
| `i` | **심볼·키워드 색인(Index)** 빠른 조회 모달 열기 |
| `Tab` / `Shift+Tab` | 활성 영역(좌측 개요 패널 ↔ 본문 영역) 간 포커스 전환 |
| `o` (또는 `Ctrl+B`) | 컨텐츠 화면에서 **좌측 전체 개요 패널** 표시 / 숨김 토글 |
| `[` / `]` | 현재 볼륨 내 이전 토픽 / 다음 토픽으로 순차 이동 |
| `c` | 현재 토픽의 코드 예제 클립보드 복사 |
| `b` / `B` | 현재 토픽 북마크 토글 / 북마크 목록 열기 |
| `F5` | 마운트된 외부 도움말 파일(`.avhc` / 소스 디렉터리) 새로고침(Hot Reload) |
| `m` (또는 `F10`) | 상단 메뉴 바 포커스 활성화 |
| `F1` | 단축키 및 도움말 파일 추가 가이드 모달 표시 |
| `q` / `Ctrl+Q` | 애플리케이션 종료 |

---

## 4. 외부 도움말 볼륨 및 파일 규격 개요

컨텐츠는 실행 바이너리 외부의 `help/` 디렉터리(및 사용자/워크스페이스 도움말 경로)에 **`.avhc` (Avocet Compiled Help)** 파일로 구성됩니다.

### 4.1. 기본 제공 공식 도움말 볼륨

1. **`avocet-lang.avhc` — Avocet 언어 문법 가이드**
   - 골든 룰, 기초 문법·타입·컬렉션, 구조체·열거형·제네릭·트레이트, `T?`/`Result` 에러 처리, 패키지 모듈, MVS + Perceus 메모리 모델, 계약 프로그래밍(`requires`/`ensures`/`invariant`) & 인라인 `test`, 동시성(`task.scope`), `std.par` SIMD/GPU, Zero-Cost C & Python FFI, 에러 코드 사전 및 금지 패턴 치트시트
2. **`avocet-stdlib.avhc` — Avocet 표준 라이브러리 레퍼런스**
   - 내장 코어 메서드(`std.core`, `std.collections`) 및 `std.arena`, `std.db`, `std.env`, `std.fs`, `std.http`, `std.io`, `std.json`, `std.mime`, `std.net`, `std.par`, `std.path`, `std.process`, `std.task`, `std.tensor`, `std.time`, `std.url` 전 모듈의 공개 심볼 레퍼런스 및 실전 활용 예제
3. **`avocet-tools.avhc` — Avocet 공식 도구 완벽 매뉴얼**
   - `Avocet.toml` & `Avocet.lock` 매니페스트 규격, `avocet pkg` (`init`/`add`/`lock`/`tree`/`publish`), `check`, `test`, `build`, `run`, `fmt`, `doc`, `spec`, `lsp` 에디터 연동, `mcp` AI 자가 치유 프로토콜, `emit-mlir` SIMD/GPU(PTX·SPIR-V·MSL)/WASI 파이프라인

### 4.2. 사용자 패키지 도움말 생성 및 마운트

사용자가 직접 작성한 패키지나 서드파티 라이브러리(예: `terminal`)의 레퍼런스 매뉴얼을 `.avhc` 파일로 빌드하여 추가할 수 있습니다.

```bash
# 1. API 인덱스 생성 (target/doc/llms.txt)
avocet doc ./my-package -o ./my-package/target/doc

# 2. Avocet.toml + API 인덱스 + README.md/docs/*.md로부터 .avhc 빌드
avocet run -- build-help ./my-package -o ~/.avocet/help/my-package.avhc

# 저작용 help-src/* 볼륨 일괄 빌드
avocet run -- build-all-help

# 특정 도움말 파일 또는 추가 도움말 디렉터리를 지정하여 뷰어 실행
avocet run -- --help-dir ./help --open ~/.avocet/help/my-package.avhc
```

탐색 경로(`./help`, `AVOCET_HELP_PATH`, 워크스페이스 `.avocet/help`, `~/.avocet/help`)에 놓인 모든 `.avhc` 파일은 실행 시 자동으로 감지되어 전체 목차와 통합 검색 인덱스에 병합됩니다. `.avhc` 컨테이너 스키마와 저작용 마크다운 소스 규격(`book.json` + `.md`)의 전체 명세는 [개발 계획서 (`docs/development-plan.md`)](docs/development-plan.md)에 정의되어 있습니다.

---

## 5. 빌드 및 실행 방법

### 5.1. 사전 요구사항

- **Avocet 툴체인** (`avocet` CLI, Edition `2026`)
- **C 컴파일러** (`terminal` 네이티브 심 라이브러리 빌드용: Windows MSVC/MinGW, Linux GCC/Clang)

### 5.2. 빌드 및 실행

```bash
# 1. 의존성 잠금 확인 및 동기화
avocet pkg lock

# 2. (최초 1회, 네이티브 심 라이브러리가 없는 경우) terminal 네이티브 라이브러리 빌드
# Windows:
.avocet\deps\terminal\native\build.bat
# Linux:
./.avocet/deps/terminal/native/build.sh

# 3. 공식 도움말 소스(help-src/*)를 배포용 도움말 파일(help/*.avhc)로 컴파일
avocet run -- build-all-help

# 4. 정적 검증 및 단위 테스트
avocet check
avocet test

# 5. TUI 도움말 뷰어 실행
avocet run

# 6. 릴리즈 바이너리 빌드
avocet build --release
```

---

## 6. 프로젝트 구조

```text
tutor/
├── Avocet.toml                 # 패키지 매니페스트 및 terminal 의존성 선언
├── Avocet.lock                 # 결정론적 의존성 잠금 파일
├── README.md                   # 프로젝트 소개 및 사용자 가이드
├── docs/
│   └── development-plan.md     # 아키텍처, 도움말 파일 형식 규격, UI/UX 및 단계별 개발 계획서
├── help-src/                   # 외부 도움말 원본 소스 (컴파일 전 저작용 번들)
│   ├── avocet-lang/            # 언어 문법 가이드 소스 (book.json + topics/*.md)
│   ├── avocet-stdlib/          # 표준 라이브러리 18개 모듈 소스 (avocet doc --stdlib 연동 + 예제)
│   └── avocet-tools/           # 공식 CLI·LSP·MCP·MLIR 도구 매뉴얼 소스
├── help/                       # 런타임에 로드되는 컴파일된 도움말 파일 (*.avhc, 실행 파일과 분리)
│   ├── avocet-lang.avhc
│   ├── avocet-stdlib.avhc
│   └── avocet-tools.avhc
└── src/
    ├── main.avo                # CLI 진입점 (뷰어 모드 실행 및 build-help 빌더 서브모드 분기)
    ├── app/                    # 상태(AppState), 메시지(Msg), 내비게이션·히스토리 라우팅
    ├── format/                 # .avhc 파일 스키마, 로더/검증기, 마크다운·avocet doc 컴파일러
    ├── catalog/                # 다중 도움말 볼륨 탐색(Discovery), 마운트 및 병합 목차/심볼 레지스트리
    ├── search/                 # 본문 검색(/) 및 다중 볼륨 통합 검색(?)·심볼 색인(i) 엔진
    ├── highlight/              # Avocet 코드 / TOML / CLI 구문 강조 토크나이저
    ├── storage/                # 북마크·학습 완료·테마·최근 볼륨 설정 로컬 저장소
    └── ui/                     # 상단 메뉴 바, 병합 목차 뷰, 좌측 개요 패널, 리더 뷰, 검색·색인 모달
```

---

## 7. 라이선스 (License)

이 프로젝트는 **Apache License, Version 2.0** 라이선스에 따라 배포됩니다.

```text
Copyright 2026 Avocet Tutor Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
