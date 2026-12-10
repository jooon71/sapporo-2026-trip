# ❄️ 2026 삿포로 4박 5일 공동 일정표 (AI 자동 수정 & 배포)

친구들이 GitHub Issue로 수정 요청을 남기면 **GitHub Actions + Gemini API**가 자동으로 `index.html`을 수정하고 **GitHub Pages**에 바로 배포해 주는 프로젝트입니다.

---

## ✨ 동작 방식

1. 친구가 웹사이트 상단의 **`🤖 AI 수정 요청`** 버튼을 클릭 (또는 저장소 `Issues → New issue` 선택)
2. 원하는 수정 내용을 말로 작성 후 제출 (자동으로 `ai-edit` 라벨 부착)
3. GitHub Actions가 자동으로:
   - 초대된 멤버(Collaborator)인지 권한 확인
   - Gemini API로 `index.html`의 해당 부분만 안전하게 패치
   - HTML 구조 및 JavaScript 문법 자동 검증
   - `main` 브랜치에 커밋 후 **GitHub Pages 자동 배포**
   - 이슈에 **변경 내역(Diff) + 배포 완료 링크** 댓글 작성 후 종료
4. 추가 수정이 필요하면 이슈 댓글에 `/ai 여기 시간 19:30으로 바꿔줘`처럼 입력하면 다시 자동 반영됩니다.

> 💡 **구글 시트 연동과 함께 쓰면 최고예요!**
> - **구글 시트 연동 (`☁️ 시트 연동`)**: 여행 중 실시간으로 개인 일정 추가, 맛집 찜/방문 체크, 체크리스트 체크
> - **AI 자동 수정 (`🤖 AI 수정 요청`)**: 맛집 후보 추가, 확정 일정/숙소/항공편 변경, UI·기능 개선 등 HTML 본체 수정

---

## 🚀 5분 초기 세팅 가이드

### 1. GitHub 저장소 만들고 코드 올리기
1. GitHub에서 새 저장소 생성 (예: `sapporo-2026-trip`, **Public** 권장 — 무료 GitHub Pages 사용)
2. 이 폴더에서 터미널을 열어 푸시:
   ```bash
   git remote add origin https://github.com/<내_아이디>/sapporo-2026-trip.git
   git push -u origin main
   ```

### 2. GitHub Pages 활성화
- 저장소 `Settings → Pages`
- **Build and deployment → Source**를 **`GitHub Actions`**로 선택

### 3. Gemini API 키 발급 및 등록 (무료 티어 사용 가능)
1. [Google AI Studio](https://aistudio.google.com/apikey)에서 API 키 발급
2. 저장소 `Settings → Secrets and variables → Actions → Secrets` 탭
3. **New repository secret** 클릭:
   - Name: `GEMINI_API_KEY`
   - Secret: 발급받은 API 키 붙여넣기

### 4. GitHub Actions 권한 확인
- 저장소 `Settings → Actions → General`
- **Workflow permissions**에서 **`Read and write permissions`** 선택 후 Save

### 5. 친구들 초대 (보안 필수!)
- 저장소 `Settings → Collaborators`에서 친구들의 GitHub 계정 초대
- *(외부인이 이슈를 올려 API 키를 소모하는 것을 막기 위해, 기본값은 **Owner / Collaborator**만 AI 수정을 실행할 수 있습니다.)*

---

## ⚙️ 선택 설정 (Repository Variables)

`Settings → Secrets and variables → Actions → Variables`에서 원할 때만 추가하세요.

| 변수 이름 | 설명 | 기본값 |
|---|---|---|
| `PR_ONLY` | `true`로 설정하면 바로 배포하지 않고 **Pull Request**를 생성해 검토·승인 후 배포 | `false` (바로 자동 배포) |
| `GEMINI_MODEL` | 사용할 Gemini 모델 지정 (예: `gemini-3-flash-preview`, `gemini-2.5-flash`) | 자동 선택 (폴백 지원) |
| `ALLOWED_USERS` | Collaborator 외에 AI 수정을 허용할 GitHub 아이디 목록 (쉼표 구분) | 없음 |
