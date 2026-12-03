# shye-portfolio

커머스 · 프론트엔드/풀스택 개발자 서승혜의 포트폴리오 사이트입니다. 회사 소개형 랜딩의 공식(요약 지표 히어로 → 마퀴 → 단계 카드)을 쓰지 않고, **작업 문서를 펼쳐 보는 순서**로 한 페이지를 구성했습니다.

- **라이브** <https://shye-seo.github.io/shye-portfolio/>
- **스택** Vite 5 · React 18 · TypeScript(strict) · 직접 작성한 CSS 토큰 (UI 프레임워크·런타임 의존성 없음)
- **폰트** Paperlogy (눈누 무료 배포, 상업적 사용 허용)

## 한눈에

| 항목 | 내용 |
| --- | --- |
| 구성 | 표지 → 01 케이스 파일 → 02 경력 → 03 벤토 → 04 연락 |
| 상호작용 | 케이스는 한 번에 하나만 펼쳐지고, 패널 안에서 `개요 / 구조 / 문제 해결` 탭 전환 |
| 접근성 | `role="tablist"` + 방향키 이동, `hidden`으로 닫힘 상태 전달, 대비 4.5:1 이상 |
| 검증 | Playwright 28개 항목 통과 (데스크톱 1440×900 · 모바일 390×844) |

## 섹션

| 순서 | 섹션 | 하는 일 |
| --- | --- | --- |
| 표지 | `.opening` | 마스트헤드 + 한 문장 + 프로젝트 색인 (지표 카드 없이 글과 색인만) |
| 01 | `#work` 케이스 파일 | 프로젝트 4개를 한 줄씩 쌓고, 고른 항목이 그 자리에서 펼쳐짐 |
| 02 | `#career` 경력 | 채티스에서 만든 실무 기능 4건(카페24 첫구매 100원 · 기프틴 · 인스타그램 위젯 · 럭키딜)과 그 외 담당 |
| 03 | `#approach` 벤토 | 작업 방식 · 테스트 원장 · 지표 · 도구 · 사이드 프로젝트 · 검증하지 못한 경계 |
| 04 | `#contact` | 메일 주소와 `주소 복사`, 바로 맡을 수 있는 일, GitHub·블로그 링크 |

## 내용 고치기

문구·수치·링크는 **`src/content.ts` 한 파일**에 모여 있습니다.

| 상수 | 반영되는 곳 |
| --- | --- |
| `FOLIO` · `OPENING` | 마스트헤드, 표지 킥커·제목·소개문 |
| `INDEX` · `WORK` | 표지 프로젝트 색인, 케이스 섹션 머리 |
| `PROJECTS` | 프로젝트 4종 — 요약·근거·구조 단계·문제 해결·검증 범위·스택·테스트·링크·도판 |
| `CAREER` | 경력 섹션과 실무 프로젝트 4건 |
| `APPROACH` | 벤토의 순환 도식·테스트 원장·지표·도구·경계 |
| `CONTACT` · `CONTACT_EMAIL` | 연락 문구·바로가기·메일 주소 |

프로젝트 도판은 `src/assets/shots/`에 있고, 테스트 수치는 각 저장소 README의 최종 검증 기록과 같은 문자열로 맞춰 두었습니다.

## 구조

```
src/
  content.ts            모든 문구·수치·링크
  App.tsx               섹션 조립과 열린 케이스 상태
  styles/site.css       디자인 토큰 + 전체 스타일
  components/           Nav · Opening · CaseWorkspace · Career · Bento · Contact · Footer …
  lib/                  IntersectionObserver 리빌 · 카운터 훅
  assets/               폰트(Paperlogy) · 라이브 데모 캡처
design/DESIGN.md        디자인 시스템 노트
design/screenshots/     최종 렌더 화면 기록
docs/                   배포 산출물 (main / docs)
```

## 디자인

버터 아이보리(`#faf7f0`)와 샌드 서피스(`#f3ede0`) 위에 딥 차콜 본문, 포인트는 딥 앰버 하나(`#a94d07`). 간격은 4px 격자, 구획은 1px 헤어라인, 카드 모서리 2px — 그림자·그라데이션 없이 여백과 큰 제목으로 읽는 순서를 만듭니다. 팔레트 대비는 `npm run contrast`로 확인합니다.

## 실행과 검증

```bash
npm install
npm run dev        # http://localhost:5173/shye-portfolio/
npm run build      # 타입 검사 + 빌드
npm run verify     # Playwright 28개 항목 + browser/ 스크린샷
npm run contrast   # 팔레트 WCAG 대비표
```

검증 항목: 320~1920px 사이 23개 폭에서 가로 스크롤 없음, 본문 대비 4.5:1 이상(최저 5.23:1), 수치 표기와 메일 주소 유지, 케이스 아코디언 단일 열림, 탭 방향키 이동, `mailto:` 링크와 `주소 복사`, 콘솔 오류 0, `prefers-reduced-motion`에서 리빌 즉시 표시.

## 라이선스

© 2026 서승혜. All rights reserved. 사이트의 글·수치·화면 구성의 무단 복제를 허용하지 않습니다. 폰트 Paperlogy는 원 배포처(눈누)의 라이선스를 따릅니다.
