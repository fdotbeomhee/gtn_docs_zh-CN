# Griptape Nodes 공식 문서 중국어 간체(zh-CN) 로컬라이제이션 인수인계 지침서

이 문서는 Griptape Nodes 공식 기술 문서의 중국어 간체(`zh-CN`) 번역 및 MkDocs Material 사이트 구축 작업을 인계받는 클로드 에이전트를 위한 핵심 지침서입니다.

---

## 1. 프로젝트 개요 및 구조

- **작업 목적**: Griptape Nodes 기술 문서를 영문 원본 기준으로 중국어 간체로 완벽히 번역하고, 로컬 및 배포 가능한 MkDocs 사이트를 구축하여 운영.
- **주요 폴더 및 역할**:
  - `F:\ai\GTN_Multilingual\griptape-nodes-engine\docs\`: **[절대 기준] 영문 원본 문서 (Read-Only)**
  - `F:\ai\GTN_Multilingual\gtn_docs_kr\`: **[참고용] 기작업된 한국어 문서 (구조/목차/설정 참조용)**
  - `F:\ai\GTN_Multilingual\gtn_docs_zh-CN\`: **[작업 대상] 중국어 간체 문서 및 독립 가상환경**

---

## 2. 최우선 준수 원칙 (Core Rules - 절대 위반 금지)

1. **영문 원본 단일 진실 공급원 (Sole Source of Truth)**
   - 모든 번역의 원천 텍스트는 오직 영문 원본(`griptape-nodes-engine/docs`)이어야 합니다.
   - 영문 원본 폴더는 **절대 수정하거나 변경하지 마십시오 (Strictly Read-Only)**.
2. **한국어 문서의 역할 제한**
   - 한국어 문서(`gtn_docs_kr`)는 파일 트리 구조, 목차(`nav`), `mkdocs.yml` 설정 구조를 파악하기 위한 **구조적 참고용**으로만 사용해야 합니다.
   - 한국어 문장을 중국어로 중역(重譯)하지 말고, 반드시 영문 문서를 기반으로 직역/의역하십시오.
3. **용어 및 코드 보존 원칙**
   - 시스템 환경 변수(`GTN_CONFIG_*`), Dotted Key(`worker.heartbeat_timeout_s`), CLI 명령어(`gtn ...`), 코드 스니펫 및 파일명은 원본 그대로 유지합니다.
   - UI 메뉴명은 `중국어 번역명 (영문 원문)` 병기 형식을 표준으로 삼습니다 (예: `配置编辑器 (Configuration Editor)`).

---

## 3. 로컬 환경 및 포트 정책

- **독립 가상환경**: `F:\ai\GTN_Multilingual\gtn_docs_zh-CN\venv`
  - Python 패키지: `mkdocs`, `mkdocs-material`, `pymdown-extensions` 등 완비
- **포트 충돌 방지 (동시 실행 정책)**:
  - **한국어 문서**: 포트 **8000** (`http://127.0.0.1:8000`)
  - **중국어 간체 문서**: 포트 **8001** (`http://127.0.0.1:8001/zh-CN/`)
  - 두 사이트를 동시에 띄워두고 실시간으로 비교 검증할 수 있도록 8001번 포트를 고정 사용합니다.

---

## 4. 진행 및 달성 내역 (진행도: 100%)

1. **전체 문서 번역 완료**:
   - 총 **260개**의 Markdown 기술 문서 전수를 영문 원본 기준으로 중국어 간체 번역 완료.
2. **내부 앵커 링크(Internal Anchor Links) 전수 보정**:
   - **문제점**: 제목을 중국어로 번역하면서 영문 원본 기준의 앵커 슬러그(예: `#sessions`, `#the-system-defaults`)가 중국어 유니코드/병음으로 바뀌어 `mkdocs build` 시 광범위한 링크 깨짐 경고 발생.
   - **해결 조치**: `gtn_docs_zh-CN/mkdocs.yml`에 `attr_list` 마크다운 확장을 활성화하고, 타 문서 및 페이지 내에서 참조하는 모든 헤딩에 명시적 앵커 ID(`{: #slug }`)를 부여함.
3. **빌드 검증**:
   - `python -m mkdocs build --clean` 수행 결과 **경고 0개 (0 warnings)** 로 클린 빌드 달성.
   - 8001번 포트로 로컬 서버 구동 및 HTTP `200 OK` 응답 확인.

---

## 5. 핵심 기술 패턴 (Technical Patterns for Next Agent)

### A. MkDocs 확장 설정 (`mkdocs.yml`)
`gtn_docs_zh-CN/mkdocs.yml`에 `attr_list`가 등록되어 있어야 명시적 앵커 태그가 동작합니다:
```yaml
theme:
  name: material
  language: zh
markdown_extensions:
  - pymdownx.highlight
  - admonition
  - pymdownx.superfences
  - tables
  - md_in_html
  - attr_list     # <-- 명시적 헤딩 앵커 필수 확장
  - toc:
      toc_depth: 3
```

### B. 헤딩 앵커 매핑 표준 문법
영문 원문 슬러그를 그대로 재현하여 링크 호환성을 유지합니다:
```markdown
<!-- 단일 앵커 매핑 -->
## 桌面端应用设置 (App Settings) {: #app-data-locations }

<!-- 다중 앵커 참조가 필요한 헤딩 (HTML 앵커 병행) -->
<a id="initial-setup"></a>
## 初始引导跳过后，后续如何补充安装 Advanced Media 算子库？ {: #how-do-i-install-the-advanced-media-library-after-initial-setup }
```

### C. 파일 읽기/수정 시 주의사항
- 대량의 파일을 연속으로 전체 읽기(`Read`)하지 말고, `Grep`으로 필요한 헤딩 위치를 검색한 뒤 타겟 범위만 읽거나 직접 `Edit`을 수행하십시오.
- PowerShell 경로 처리 시 현재 작업 디렉터리가 이미 `F:\ai\GTN_Multilingual\gtn_docs_zh-CN`인지 확인하고 상대 경로를 지정하십시오.

---

## 6. 검증 및 운영 명령어 (Cheatsheet)

모든 명령은 `F:\ai\GTN_Multilingual\gtn_docs_zh-CN` 루트에서 실행합니다:

```powershell
# 1. 사이트 클린 빌드 및 경고 유무 점검 (경고가 없어야 정상)
.\venv\Scripts\python.exe -m mkdocs build --clean

# 2. 포트 8001 사용 여부 확인
Get-NetTCPConnection -LocalPort 8001 -ErrorAction SilentlyContinue

# 3. 로컬 개발 서버 백그라운드 구동 (포트 8001)
.\venv\Scripts\python.exe -m mkdocs serve -a 127.0.0.1:8001

# 4. HTTP 응답 테스트
Invoke-WebRequest -Uri "http://127.0.0.1:8001/zh-CN/" -UseBasicParsing | Select-Object -Property StatusCode
```

---

## 7. 향후 추가 작업 및 유지보수 가이드

1. **상위 영문 레포지토리 변경분 추적 동기화**:
   - `griptape-nodes-engine`의 신규 릴리스로 영문 문서가 변경될 경우, `git diff`를 통해 변경된 영문 파일만 선별하여 중국어 문서에 반영.
2. **검색 및 한자 용어 일관성 검토**:
   - 노드/연산자(`算子` vs `节点`), 워크플로(`工作流`), 작업공간(`工作区`) 등 핵심 용어가 전 문서에 걸쳐 일관되게 정착되었는지 필요 시 교정.
3. **신규 문서 추가 시 앵커 룰 준수**:
   - 새로 문서를 추가하거나 수정할 때 다른 문서에서 링크(`[...](path.md#some-anchor)`)를 걸고 있다면 반드시 타겟 헤딩에 `{: #some-anchor }` 속성을 부여할 것.
