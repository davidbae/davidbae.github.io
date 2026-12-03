# homepage 세션 핸드오프

> 마지막 세션: 2026-12-03 / 브랜치: main / 마지막 커밋: bf50c81 (이 핸드오프 커밋 직전)
> 주의: 이 저장소는 공개이고 이 파일도 davidlabs.co.kr에서 열린다. 회사·사람 이름 같은 내부 정보를 적지 않는다.

## 다음 세션 첫 시작점
- 첫 명령: `python3 scripts/check_site.py` (ALL PASS 확인)
- 첫 편집 대상: `checklist.md`의 "다음 세션 후보"에서 사용자와 하나 고르기
- 참조: `context-notes.md` 2026-11-25 절 (노트 글 결정 사항)

## 이번 세션에서 한 것
- 첫 화면 `index.html`에 "노트" 섹션(`#notes`) 추가, 카드 1개로 글에 링크
- 새 글 `notes/field-report-automation.html` 게시: "현장은 하던 대로, 정리는 AI가 — 건설 소기업이 자체 AI를 만드는 방법을 찾고 있습니다"
  - 전체 흐름 그림은 인라인 SVG (페이지 서체 그대로 쓰려고 img 대신 인라인)
  - 배포 확인: https://davidlabs.co.kr/notes/field-report-automation.html
- 원고 출처 메모 폴더 `docs/handoff/`는 `.gitignore`로 제외 (내부 자료)
- Google Workspace 관리 콘솔용 로고 320×132 PNG 2종: `assets/google-workspace/` (가로형·세로형, 세로형 추천)

## 결정과 근거
- 글은 "지금 내 일"이 아니라 "IT 회사가 아닌 건설 소기업이 Microsoft 365 위에서 자체 AI를 만드는 방법"으로 씀 (사용자 결정): 회사를 특정할 단서를 줄이기 위해 나라·재직 사실·시작 시기·구체 숫자·수집 방법 암시 문장을 뺌.
- 노트는 별도 페이지 + 첫 화면 카드 (사용자 결정): 제품 소개 흐름을 깨지 않으려고.
- 로고 PNG 변환은 macOS 기본 `sips` 사용 (rsvg·inkscape 없음): `sips -s format png --resampleHeight 100 logo/davidlabs-stacked.svg --out s.png && sips -p 132 320 s.png --out out.png`
- `notes/`는 이제 공개 글 폴더. 예전에 검토한 화면 메모 도구를 만들 때는 저장 경로를 `notes/` 밖으로 할 것.

## 막힌 지점 / 미해결
- 회사에 글 게시를 미리 알렸는지: 사용자 확인 필요 (권고만 했음)
- 글 그림은 모바일 폭에서 글자가 작음 (8px 안팎). 필요하면 모바일용 그림 따로
- `checklist.md` "다음 세션 후보" 그대로 남음: 집중력 앱 이름 "옆자리 (Seatmate)" 반영, meta·og 설명 문구 갱신(제품 3개·노트), 리뷰 Minor 정리, 화면 메모 도구
