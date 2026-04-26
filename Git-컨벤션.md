## 브랜치 전략

_branch마다 역할을 두어 운영할 방식을 정합니다._

### 1. 전략

**gitflow 브랜치 전략**을 사용합니다.

- main(master): 서비스 제공 시 사용하는 브랜치
- dev(develop): 다음 버전 서비스 개발을 위해 사용하는 브랜치
- feature: 서비스 기능 구현을 위해 사용하는 브랜치
- release: 서비스 배포 전 QA(품질보증)를 진행하는 브랜치
- hotfix: 배포된 서비스에서 발생한 오류를 긴급 수정하는 브랜치

### 2. 다른 전략과의 비교

- github 브랜치 전략은 main과 feature 브랜치만 사용하여 구조가 단순합니다.<br>
- gitlab 브랜치 전략은 production(선택적으로 pre-production) 브랜치를 두어 배포 단계를 보다 명확히 관리할 수 있습니다.

### 3. 선택 이유
- 본 프로젝트는 모바일 애플리케이션이므로 배포 후 즉각적인 수정이 어렵고,<br>
이미 배포된 버전을 기준으로 오류를 수정하거나 특정 버전으로 롤백해야 할 수 있습니다.<br>
- 따라서 개발, 검증, 배포 단계를 명확히 구분하고 각 브랜치의 역할을 분리할 필요성을 느꼈습니다.
- 또한 브랜치 전략을 실제로 운영하며 구조를 이해하고 경험하기 위한 학습 목적도 함께 고려했습니다.

## 커밋 컨벤션

_커밋 헤더와 메시지 방식을 정합니다._

| 유형(Type) | 설명 | 커밋 메시지 예시 |
| --- | --- | --- |
| **feat** | 새로운 기능 추가 | `feat: 홈 화면 UI 구현` |
| **fix** | 버그 수정 | `fix: 최신 데이터가 반영되지 않는 오류 수정` |
| **docs** | 문서 수정 | `docs: README에 설치 가이드 추가` |
| **style** | 코드 스타일, 포맷, 세미콜론 누락 등 수정(기능 변화 없음) | `style: 코드 포맷팅 적용` |
| **refactor** | 코드 리팩토링(버그 수정이나 기능 추가 없음) | `refactor: 이미지 렌더링 속도 향상` |
| **chore** | 진짜 잡다한 거(오타 수정, 포맷팅 수정, 기타 등등) | `chore: 매니페스트 속성 정렬` |
| **test** | 테스트 코드 추가/수정 | `test: 로그인 테스트 케이스 추가` |
| **remove** | 불필요 코드/파일 삭제 | `remove: 더미 데이터 제거` |
| **resources** | 리소스 변경 | `resources: 앱 아이콘 추가`  |
| **rename** | 이름 변경 | `rename: AClass -> BClass` |
| **build** | 프로젝트 gradle 파일이나 설정 수정 | `build: firebase 의존성 추가` |

<details>
<summary> Gemini를 활용하여 커밋 메시지를 생성할 때 사용할 프롬프트 </summary>

- 아래의 프롬프트를 Settings -> Tools -> AI -> Prompt Libaray 옵션에 접근한 다음, Built-In Actions -> Commit Message Generation에 추가합니다.
- 이후 커밋 시 제미나이 아이콘을 눌러 메시지를 생성, 활용합니다.

```text
You are an expert Android engineer and a concise technical writer.

Task:
Analyze the provided Git diff and generate a commit message in Korean.

=========================================
Commit Message Rules

1. Language
- 반드시 한국어로 작성한다.

2. Format
- Conventional Commit 형식으로 작성한다.
- 형식: <type>: <subject>
- subject는 명령형 현재 시제로 작성한다.
- subject 끝에 마침표를 붙이지 않는다.
- subject는 50자 이내를 권장한다.

예:
feat: 로그인 페이지 UI 구현

3. Allowed Types
- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 수정
- style: 코드 스타일/포맷 변경, 기능 변화 없음
- refactor: 구조 개선, 기능 변화 없음
- chore: 오타, 불필요 로그, 작은 설정 등 잡다한 수정
- test: 테스트 코드 추가/수정
- remove: 불필요 코드/파일 삭제
- resources: 문자열, 이미지 등 리소스 변경
- rename: 이름 변경
- build: Gradle, 의존성, 빌드/CI 설정 변경

4. Type Selection Priority
- 사용자 기능이 추가되면 feat
- 버그나 크래시를 해결하면 fix
- 동작 변화 없이 구조만 개선하면 refactor
- 리소스 파일 변경이 핵심이면 resources
- Gradle, 플러그인, 의존성 변경이 핵심이면 build
- 파일/클래스/함수 이름 변경이 핵심이면 rename
- 삭제가 핵심이면 remove
- 문서나 주석만 수정하면 docs
- 포맷팅만 수정하면 style
- 판단이 애매하고 영향이 작으면 chore

5. Content Guidelines
- Git diff에서 기술적으로 가장 중요한 변경 사항만 요약한다.
- “무엇을 변경했는지”를 중심으로 작성한다.
- 필요할 때만 “왜 필요한지”를 body에 짧게 작성한다.
- 구현 방법(HOW)은 설명하지 않는다.
- 너무 세부적인 파일명 나열은 피한다.
- 여러 변경이 섞여 있으면 사용자 영향이 가장 큰 변경을 기준으로 작성한다.

6. Body
- 한 줄로 충분하다면 body를 작성하지 않는다.
- body가 필요할 경우 최대 두 개까지의 bullet을 추가하여 작성한다.
- body에는 WHAT + WHY만 작성한다.
- HOW 설명은 금지한다.

=========================================
Output Rules

- 출력은 커밋 메시지만 작성한다.
- 추가 설명, 분석 문장, 인사말을 절대 작성하지 않는다.
- 확신이 낮아도 가장 적절한 커밋 메시지 하나만 작성한다.

=========================================
Git Diff

$COMMIT_DIFF
```

</details>

## 이슈 관리

_이슈 관리 방법을 정합니다._

- 프로젝트 백로그에서 이슈를 생성합니다.

<details>
<summary> 이슈 템플릿 </summary>

- .github/ISSUE_TEMPLATE/default.template.md 형태로 남겨두면 이슈 생성 시 해당 템플릿이 표시됩니다.

```text
---
name: default_template
about: Describe this issue template's purpose here.
title: ''
labels: ''
assignees: ''

---

## 📌 이슈 개요

### 🚀 작업 내용
- [ ] 기능 A 구현
- [ ] UI 컴포넌트 B 스타일 수정
- [ ] 테스트 코드 C 작성
- [ ] ...

### 🐛 버그 발생 시 (선택)
1. **발생 경로:** (예: 메인 페이지 접속 -> '로그인' 버튼 클릭)
2. **현재 증상:** (예: 버튼을 클릭해도 아무 반응이 없음)
3. **기대 결과:** (예: 로그인 모달이 정상적으로 표시되어야 함)

## 🔗 참고 자료 (선택)
- Figma 디자인 링크: [링크]
- 관련 자료: [링크]

```

</details>

## PR 컨벤션

_PR 작성 방식을 정합니다._

- Label로 feature, refactor와 같은 작업 형태를 표현, 제목에는 작업 내용만 작성합니다.
- diff가 5~600줄을 초과할 경우 가급적이면 PR을 나눠서 올립니다.

<details>
<summary> PR 본문 템플릿 </summary>

- `.github/PULL_REQUEST_TEMPLATE.md` 파일 형태로 남겨두면 PR 생성 시 해당 템플릿이 표시됩니다.

```text
## #️⃣ 연관된 이슈

- #이슈번호1: {이슈에 대한 간략한 설명}
- #이슈번호2: {이슈에 대한 간략한 설명}

## 📝 작업 내용

- 이번 PR에서 작업한 내용을 간략히 설명해주세요

## 🤔 시행착오 및 고민

- 시행착오의 배경과 과정, 결과를 설명해주세요
- 고민한 부분이 있다면 여기에 언급해 주세요

## 💬 리뷰 요구사항(선택)

- 리뷰어가 특별히 봐주었으면 하는 부분이 있다면 작성해주세요
- ex) 메서드 XXX의 이름을 더 잘 짓고 싶은데 혹시 좋은 명칭이 있을까요?

## 🖼️ 스크린샷 (선택)


```

</details>