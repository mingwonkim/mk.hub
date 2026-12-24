# MK.HUB Todo

## 2026-12-25 오픈 그래프
- [x] OG 이미지 1차안 2~3개 시안 시트 + 메타태그(작업 공간에만, 확정 전 커밋·배포 금지) — 완료 조건: 시안 화면에 띄움, 주인님 결정
  - [x] 시안 3개(A 도시/B 서재/C 글자, Fable 검토 반영) 시트 띄움, 메타태그·assets/og-image.png(C안) 작업 공간에만 — 커밋·배포 안 함
  - [x] 주인님 결정 A안(도시+글 띠) → assets/og-image.png 교체, 메타태그 그대로, main 푸시(4b07892), 민권.com/assets/og-image.png 200·메타태그 노출 확인, 시안 닫음
  - [ ] 카카오 공유 디버거 캐시 초기화 — 카카오 로그인(비밀번호) 필요해 막힘. 주인님 로그인 후 진행

## 2026-10-15
[o] 23:59 옛 MK.HUB 화면 폐기 — 인증 취소·홈 버튼은 도시/서재로, 모든 칸은 새 UI 방(rooms.js)으로 이사
[o] 23:59 저장고 인증·서재 암호 UI 새로 — 전체 화면 해치 + 다이얼 링, 서재 암호는 기기당 한 번
[o] 23:59 예술·IT 저장고 분리 — 새 컬렉션 room_art/room_it, 비어 있는 상태로 시작
[o] 23:59 손가락 커서 — 옛 전용 커서 삭제
[o] 23:59 빠진 기능 이사 — 메모 그림판·첨부·폴더, 파일 지우기, 곡·플레이리스트 편집, 설정 전부 새 방으로
[o] 23:59 절대음감·코드 사전 새 디자인 — 공용 스킨 재작성, 음악 방 안에 embed로
[o] 23:59 YouTube 탭·API 키 — 음악 방에서 검색하고 그 화면에서 바로 재생, 설정에서 키 저장
[o] 23:59 Face ID 로그인 — 패스키 서버(functions/passkey.js) 배포, 설정에서 등록, 저장고·서재에서 Face ID로 열기
[o] 23:59 복구 코드·다른 기기 추가 — 서버(codes.js) 배포, 설정에서 만들고 저장고 창에서 코드로 열기
[o] 23:59 음악 방 — YouTube 탭 빼고 좋아하는 곡·곡 분석에서 눌러 재생, 넣기 화면에서 YouTube 찾기
[o] 23:59 서재 책상 — 잡생각(ADHD 설계)·달력 할 일 방(desk.js), 설정 버튼, 서재 음악 바로 재생
- [ ] 아이폰에서 Face ID 등록·로그인·기기 추가 코드 실제 확인 (사용자)

---

## 진행 중 — 이름변경 + 버그 3종 + 메모/볼트 통합 (2026-07-14)

- [x] 저장소 이름 pitch-trainer → mk.hub (GitHub + 로컬 폴더 + remote 모두 반영, 커스텀 도메인 유지)
- [x] 음악재생버튼(#bgmBtn BGM 토글) 첫 클릭 무반응 수정 — onReady에서 명시적 playVideo() 호출 (자동재생 차단 대응) · 데스크탑/모바일 공통 · **기기 검증 필요**
- [~] 모바일 hero 타이틀 글자 애니메이션 — 사용자가 잘못 본 것으로 확인, 변경 되돌림 (수정 불필요)
- [x] 모바일 대형 시계 색상 채움 — 마우스 대신 손가락 스크롤 진행도로 --ckP 채움(!FINE) · **기기 검증 필요**
- [ ] 메모/볼트 통합 UI — 1차 안(Obsidian/Notion 사이드바) 만들었으나 사용자 요청으로 전부 되돌림. **나중에 재작업 예정** (방향: 비파괴 미리보기 뷰 + 통합 버튼 → OK 시 단일 컬렉션 병합)
- [x] BGM 자동재생 — 음소거로 자동재생 후 첫 사용자 제스처(pointerdown)에 소리 켜기(unMute). 명시적으로 끈 적('mk_bgm'==='0') 없으면 매 방문 자동재생. (브라우저 정책상 소리 있는 즉시 자동재생은 불가 — 이게 최선)
- [x] 배포 — BGM 재생·자동재생 + 모바일 시계 색상 커밋 후 origin/main push → GitHub Pages 반영

---

## 진행 중 — 갤러리 사진 버그 + Notepad 개선 (2026-06-10)

작업 전 상태: git tag `pre-fix-20260610` (커밋 06d3d87)

- [x] 필름 효과 버그 원인 확인 — 2picture 보드 사진(photo-1~5)에 grayscale/saturate 필터가 적용돼 있었음 (1picture 자체는 정상)
- [x] 필름 효과 버그 수정 — 2picture·4picture 사용자 사진 슬롯의 탈색 필터 제거 (필름 스트립 효과는 유지)
- [x] 2~5picture: 사진 저장 통일 — 공용 pic-store.js (IndexedDB + 1600px JPEG 압축), 1~5 전부 적용, 구버전 localStorage 자동 마이그레이션
- [x] index.html: 모바일 캐러셀 IndexedDB 연동 + 모바일 피드 iframe sandbox에 allow-same-origin 추가 (사진 안 보이던 원인)
- [x] 갤러리 수정 브라우저 검증 (5개 파일 모두 사진 삽입 → 새로고침 → 유지 확인, 허브 캐러셀 확인)
- [x] Notepad: 에디터 가시성·글꼴 현대화 (Notion/Bear 스타일 참고)
  - Pretendard Variable 폰트 도입 (CSP에 cdn.jsdelivr.net 허용 추가)
  - 제목 28px 볼드 + 구분선, 본문 17px/행간 1.85, 박스 없는 문서형 에디터 (760px 중앙)
  - 본문 textarea 자동 높이 확장 (memoBodyAutoGrow)
  - 배경사진(bgGrid) 위 가독성 위해 글래스 카드 배경 적용 (라이트/다크 대응)
  - 메모 리스트 제목 15px·미리보기 13px로 가독성 상향
- [x] Notepad 수정 브라우저 검증 (다크/라이트 모드 스크린샷 확인)
- [x] git commit + push

### 2차 요청 (2026-06-10)
- [x] 사진 원본 화질 그대로 저장 — pic-store.js에서 1600px JPEG 압축 제거, 원본 dataURL 그대로 IndexedDB 저장 (바이트 무손실 검증)
- [x] 모바일 갤러리 피드 UI 개선 (인스타그램 참조)
  - 포스트를 라운드 카드(18px)로 분리 + 그림자
  - 아바타에 IG 스토리식 그라데이션 링
  - 액션 바 추가: 좋아요(localStorage `mk_feed_likes` 저장·하트 애니메이션) / 공유(Web Share API) / 전체보기
  - "View Collection" → 필(pill) 버튼, 캡션 Pretendard 13px
  - 썸네일 iframe 배율 fitFeedThumbs()로 카드 폭 반응형 (기존 390px 고정값 보정)
  - 라이트 모드 대응 (흰 카드·주황 CTA)
  - 참고: 캐러셀 하단 dot은 과거에 의도적으로 제거한 이력이 있어 다시 넣지 않음
- [x] 검증 + commit/push

### 3차 요청 (2026-06-10) — Todo 페이지 리디자인 (TickTick/Things 패턴)
- [x] 데스크탑: 2단 레이아웃 — 왼쪽 선택 날짜 패널(날짜 헤더·진행률 바·둥근 체크 리스트·항상 보이는 빠른 입력), 오른쪽 월 달력(항목 칩 최대 3개 + "+n")
- [x] 셀 클릭 = 날짜 선택(인라인 입력 제거), 데스크탑은 선택 시 입력칸 자동 포커스
- [x] 모바일: 달력을 숫자+점(dot)으로 압축(기존 10px 글씨 문제 해소), 아래에 날짜 패널 스택
- [x] 달력·패널 모두 글래스 카드 배경(배경사진 위 가독성), 오늘 = 빨간 원형 날짜
- [x] 라이트 모드 대응 + 데스크탑/모바일/라이트 검증 + commit/push
- 제거됨: addTodoInline / todoCalCellClick / .todo-inline-input (인라인 입력 경로)

### 4차 요청 (2026-06-10)
- [x] 홈 위클리 투두 위젯 UI를 Todo 페이지 스타일로 통일
  - 계획 텍스트를 .todo-mini → .todo-chip(빨간 왼쪽 보더 칩, Pretendard)으로 교체
  - 오늘 날짜 빨간 원형 pill, 셀 라운드/보더 페이지 달력과 통일
  - 모바일: 칩 숨기고 숫자+점(dot) 표시 (더보기 버튼도 숨김)
- [x] 모바일 picture1~5 확대 화면 버그 수정 — 원인 2가지
  - 캐러셀 터치 IIFE·iOS 스크롤락 IIFE가 모달 마크업보다 먼저 실행돼 getElementById가 null → 핸들러 미부착 → DOMContentLoaded 후 초기화로 수정
  - 모달 inline touch-action:none + lockBody의 body touch-action:none이 5picture iframe 스크롤 차단 → 제거
- [x] 검증(스와이프 시뮬레이션 01→02→03 확인, 데스크탑/모바일/라이트) + commit/push

### 5차 요청 (2026-06-10) — Notepad/Vault 폴더 UI 개선
- [x] 폴더 카드 리디자인: 글래스 카드 + 46px 그라데이션 아이콘 타일 + Pretendard 이름/메타
- [x] 🔒 이모지 → Material lock 아이콘 원형 배지 (폴더 내부 잠금 버튼 4곳도 lock/lock_open으로)
- [x] ✕ 삭제 → Material close 원형 버튼 (호버 시 노출, 터치 기기는 반투명 상시)
- [x] 잠긴 폴더 스타일: 살몬 틴트 카드 + 배지, fc-meta 개수 표기 버그 수정((counts||0)+' notes' 우선순위)
- [x] Music 플레이리스트 카드(같은 .folder-card)도 ✕ → Material close 통일
- [x] 라이트 모드 보정 + 다크/라이트/모바일/호버 검증 + commit/push

### 6차 요청 (2026-06-10) — 명언 칸 + 메인화면 UI 개선
복원 지점: git tag `pre-hub-redesign-20260610` (커밋 28994f0, push됨)
- [x] 명언/메모 버블: 글래스 카드 + 상단 레드 그라데이션 라인 + "TODAY'S QUOTE/MEMO" 태그 + format_quote 워터마크(명언 페이지만) + 살몬 pill 활성 dot
- [x] 명언·메모 타이포 Pretendard 전환, 작성자 살몬 강조
- [x] 히어로: 펄스 레드 도트 + 오늘 날짜 라벨 + MK.HUB 타이틀 그라데이션 페이드
- [x] 라이트/모바일 대응, 페이지 전환 태그 갱신 JS
- [x] 다크/라이트/모바일 검증 + commit/push

### 7차 요청 (2026-06-10) — 라이트 모드 색 보정
- [x] 명언 좌우 메모칸이 검정으로 뜨는 버그 — 라이트 오버라이드가 background-color만 덮어 다크 그라데이션(background-image)이 남던 문제 → background 쇼트핸드로 수정
- [x] 핑크 구분 문제 — 2단 위계 도입: 컨테이너(허브 카드·위클리 위젯·Todo 패널/달력·폴더 카드·버블)는 연핑크 #ffe9e3 + 진한 보더 #f3c0ae + 웜 그림자, 내부 셀(todo-day·todo-cal-cell)은 흰색 #fffdfc
- [x] 폴더 아이콘 타일 흰 배경, 잠긴 폴더 #ffd9cc, 칩 #ffeae3, todo-quick 보더 가시화
- [x] 모바일 라이트 동일 적용(공통 오버라이드) + 검증 + commit/push

### 8차 요청 (2026-06-10) — 라이트 모드 재보정 (원칙: 라이트=다크와 구조 동일, 색만 반전)
- [x] MK.HUB 타이틀 페이드 그라데이션 라이트에서 제거 (단색)
- [x] 연핑크 카드 폐기 → 화이트 글래스 카드(허브 카드·위클리·Todo 패널/달력·폴더·음악 모듈·명언칸), 핑크/레드는 악센트로만
- [x] 내부 셀은 옅은 웜그레이 rgba(0,0,0,.03) — 다크의 rgba(255,255,255,.025) 반전
- [x] 명언칸: 다크와 동일한 글래스 그라데이션·토플라인·태그·워터마크 유지, 색만 반전
- [x] 허브/Notepad/Todo/모바일 라이트 검증 + commit/push

### 9차 요청 (2026-06-11) — 갤러리 DNG 업로드 지원
- [x] pic-store.js: fileToDataURL에서 DNG 감지 → TIFF IFD 파싱으로 내장 JPEG 프리뷰(최대 크기) 추출 → JPEG dataURL로 저장
  - raw IFD(CFA 32803 / LinearRaw 34892)는 lossless JPEG이라 <img> 렌더 불가 → 후보에서 제외
  - 프리뷰 없는 DNG는 alert 후 실패 처리 (변환 불가)
  - 테스트: `C:\CodingProjects\tmp\test_dng_extract.js` (합성 DNG로 추출 검증, node 실행)
- [x] 1~5picture.html: 파일 선택기 accept를 `image/*,.dng`로 확장
- [x] commit + push (d4b4a07)
- 남은 확인: 실제 카메라/폰 DNG 파일로 브라우저 업로드 1회 테스트 (사용자)

---

## 완료된 작업 (2026-04-28)

- [x] 모바일 캐러셀 스크롤바 제거
- [x] 모바일 사진 스와이프 수정 (`touch-action:none`을 img에도 적용)
- [x] 캐러셀 하단 dot(01~05) 제거, Intro/Verse/Prechorus/Sabi/Hook 라벨로 교체
- [x] 모바일 게시물 태그 라벨 통일 (데스크탑 버전 기준)
- [x] Hub 기본 화면을 명언(quote) 섹션으로 변경 — 모바일/데스크탑 동일
- [x] 잠긴 폴더 이름·아이콘·개수 숨김 (Notepad + Vault 모두)
- [x] 통합 메모 에디터 구현 — 텍스트+드로잉 하나의 노트로 (Obsidian-like)
- [x] GitHub API 기반 Obsidian 동기화 구현
  - Settings에 Obsidian Sync 섹션 추가
  - 노트 저장 시 GitHub .md 자동 push (신규/수정 모두)
  - Push All / Pull from GitHub 수동 버튼
  - 드로잉 포함 노트도 동기화 (이미지 링크 포함)
- [x] 바탕화면에 Obsidian 연동 설정 가이드 파일 생성

---

## 남은 작업

### 1. Music 페이지 — Interesting Songs / Music Analysis 제거 (2026-05-23)
- [x] Interesting Songs 카드 + 뷰 + JS + Firestore 참조 전체 삭제
- [x] Music Analysis(준비 중) 카드 삭제, 모듈 번호 재정렬(01~05)
- 참고: Firestore `interesting_songs` 컬렉션 데이터는 DB에 남아있음 (참조만 제거)

### 2. 밝은 모드(Light Mode)
- [x] CSS 변수 기반 light mode 정의
- [x] Settings 페이지에 라이트/다크 토글 버튼
- [x] `localStorage`에 모드 저장 및 복원
- [x] 라이트모드 가독성 보정 (2026-05-23)
  - 연한 글씨 진하기 상향 (`--mk-outline`/`--mk-outline-var` 다크닝 + `text-outline/40~70` 오버라이드)
  - Weekly To-Do 박스 시그니처 연핑크 적용
  - My Fragments/갤러리 라이트모드 색상 적용 + `#blackFadeOverlay` 라이트모드 비활성화
- [x] 흰 칸 → 시그니처 연핑크 (2026-05-23): Hub 카드·음악 모듈 카드·폴더 카드·`#ffe9e3`
- [x] 옅은 글씨 추가 보정 (2026-05-23): `text-[#ffb4a2]`→`#FF3B00`, `text-on-surface/*`·`writing-text` 다크닝, 하단바 비선택 칸, My Fragments 번호
- [x] Todo 페이지(`#page-todo`) 라이트모드 보정 (2026-05-23) — 캘린더 칸 연핑크, 날짜·할 일 글씨 다크닝, 월 이동 버튼·토요일 색 보정
- [x] 상단 표시줄을 하단 바처럼 어두운 톤(`rgba(19,19,19,.6)`)으로 통일, 글씨는 라이트핑크 (2026-05-23)

### 3. Obsidian 동기화 — 추가 개선 (선택)
- [x] Pull 시 기존 메모 업데이트 (2026-05-23) — `mk_id` 일치 시 `updateDoc`, 본문 끝 이미지 마크다운 제거
- [x] `ghPullAll` dot-폴더(.obsidian 등) 제외 (2026-05-23)
- [x] 드로잉 전용(`draw` 타입) 메모도 텍스트 없이 이미지만 .md로 동기화 (2026-06-11)
  - draw 타입은 `b`가 이미지 URL — frontmatter 본문 비우고 `![](b)` 마크다운으로 출력
  - ghPushAll의 draw 스킵 제거 (이미지 없는 draw만 제외)
- [x] GitHub push 결과를 UI에 표시 (성공/실패 토스트) (2026-06-11)
  - _ghPush가 PUT 실패 시 throw → 노트 저장 시 "GitHub 동기화 완료/실패" 토스트
  - Push All은 실패 건수 집계해 "N개 업로드, M개 실패" 표시

### 4. 옵시디언 볼트 세팅 (2026-05-23 완료)
- Obsidian 앱 설치 + 볼트 `C:\CodingProjects\obsidian-vault` 생성
- 플러그인 6종 사전 설치: Excalidraw/Calendar/Dataview/Obsidian Git/Book Search/Copilot
- 비공개 repo `mingwonkim/obsidian-vault` 생성 + push
- 사용자 남은 단계: 볼트 열기·코어플러그인 2개·Copilot 키·mk.hub Settings 연결 (바탕화면 가이드 참고)

### 5. (보류) 아이폰 메모앱 동기화 — 사용자가 안 하기로 함

---

## 10차 — 인터랙티브 애니메이션 랜딩 개편 (2026-07-08)

절제된 에디토리얼 톤, 기존 색감(#131313/#ffb4a2/#FF3B00) 유지. 전부 바닐라 CSS/JS(`mk-` 네임스페이스), 기존 마크업·기능 무수정 레이어 추가 방식.

- [x] 인트로 시퀀스 — 첫 진입 시 MK.HUB 워드마크+살몬 룰+서브라벨 1.9s 오프닝 → hub 릴레이. 세션당 1회(sessionStorage `mk_intro`), reduced-motion 시 즉시 스킵, 3.5s 하드 가드
- [x] 스크롤 리빌 — 카드 그리드(80ms 스태거)·Weekly To-Do·갤러리 구분선·모바일 피드가 IntersectionObserver로 순차 등장, 완료 후 클래스 클린업(카드 hover 원복 보장). iframe은 제외
- [x] Hero 패럴랙스 — 타이틀 -0.10x / aurora +0.05x 속도차 (데스크탑 전용, hub 벗어나면 자동 리셋)
- [x] 카드 3D 틸트(±2.5deg) + 마우스 글로우(lerp 추적, idle 시 rAF 0) — 데스크탑 전용, Vault 카드 -32px 오프셋 보존, 페이지 전환 시 글로우 즉시 숨김
- [x] Aurora 살아있는 배경 — 살몬/오렌지 그라디언트 블롭 2개 드리프트(26s/38s) + feTurbulence 노이즈, blur 필터 없이 컴포지터 전용
- [x] 페이지 전환 — `.page.active`에 mkPageIn(fade+10px) keyframe, setPage scrollTo smooth→auto
- [x] 성능/접근성 — will-change 추가 0개, prefers-reduced-motion 통합 가드, 모바일은 aurora·리빌만 활성
- [x] 검증 — 다크/라이트, 데스크탑/모바일(375px), 인트로 재생/세션 스킵, 틸트·글로우·패럴랙스·리빌 상태값 실측, 콘솔 신규 에러 0
- [x] git commit + push

### v2 확장 — 인터랙티브 대량 추가 (2026-07-08, "최대한 많이, 나중에 뺄 것")
기능별로 CSS 주석 구획(`/* ── v2: ... ── */`)과 JS 블록이 분리돼 있어 개별 제거 쉬움.
- [x] 커스텀 커서 — 링(lerp 추적)+도트, 클릭 가능 요소 위 확대, 클릭 시 수축 (데스크탑)
- [x] 클릭 리플 — 클릭/탭 지점 살몬 파동 확산
- [x] hero 타이틀 글자 분해 — 스태거 등장(인트로 릴레이) + 글자별 호버 리프트 + 마우스오버 스크램블 디코딩
- [x] 실시간 시계 — hero 날짜 옆 HH:MM:SS
- [x] 스크롤 프로그레스 바 — 최상단 2px 살몬 그라디언트
- [x] nav 자동 숨김 — 스크롤 다운 시 숨김 / 업 시 복귀
- [x] 백투탑 버튼 — 1.4화면 이상 스크롤 시 우하단 등장
- [x] 카드 스포트라이트 — 커서 위치 따라 카드 내부 radial 하이라이트
- [x] Music 이퀄라이저 격발 — 카드 hover 시 viz-bar 0.8s→0.32s
- [x] Weekly To-Do 셀 hover 팝
- [x] 갤러리 구분선 스크롤 채움 — .gal-sep-rule이 스크롤 진행에 따라 살몬으로 채워짐
- [x] 마퀴 스크롤 가속 — 스크롤 속도에 비례해 playbackRate 최대 3.4x 후 감쇠
- [x] 더스트 파티클 캔버스 — 떠오르는 입자 34개(모바일 16), 마우스 반발, hub 비활성/탭 숨김/딥스크롤 시 rAF 자동 정지
- [x] hero 마우스 패럴랙스 — 타이틀이 커서 반대 방향 미세 이동
- [x] 검증(데스크탑/모바일/스크램블/nav숨김/리플/스포트라이트 실측) + commit/push

### v3 — 시그니처 테마 + 내부 페이지 인터랙션 (2026-07-08 사용자 피드백 반영)
- [x] 과한 효과 완화 — 이퀄라이저 hover 0.32s→0.55s, 클릭 리플 52px/알파 .55로 축소, 타이틀 글자 호버 리프트만(-0.035em, 회전 제거)
- [x] **시그니처 '기억의 이끼' 캔버스** — 커서가 지나간 자리에 유기적 덩굴이 자라며 오렌지 블룸이 피고 서서히 페이드(잉크 잔상 3~4s). 유휴 시 화면 하단에서 자생. hub 이탈 시 성장 중단+빠른 페이드, 탭 숨김/딥스크롤 시 rAF 정지. 가지 상한 70개
- [x] 대형 반투명 시계 — hero 배경에 15vw HH:MM:SS 워터마크(다크 4.5%/라이트 5.5% 알파), 기존 소형 시계 제거
- [x] hero 스크롤 페이드 — 타이틀이 스크롤에 따라 패럴랙스+투명해짐
- [x] 내부 페이지(notepad/vault/music/settings/todo) 인터랙션
  - setPage 진입 시 콘텐츠 블록 스태거 등장 (mkPageEnter 훅, 최대 8개)
  - .app-page-title 밑 살몬 룰 드로우 애니메이션 (페이지 활성화마다 재생)
  - .folder-card ::before를 커서 추적 스포트라이트로 업그레이드 (위임 리스너)
  - Music 모듈 카드([data-module]) 커서 스포트라이트 신규
- [x] 검증(이끼 잉크 픽셀 실측, hub 이탈 페이드 5188→483, 내부 페이지 룰/스포트라이트/스태거) + commit/push
- 참고: gstack browse 데몬(v1.58)이 세션 중 간헐 재시작 — 페이지 무관(빈 페이지+소크 테스트로 분리 검증)

### v4 — 사용자 피드백 3건 (2026-07-08, 맥 이어작업)
- [x] MK.HUB 호버 스크램블 제거 — 글자 랜덤 치환 효과 삭제, 글자 리프트·스태거 등장은 유지 (호버 후 텍스트 불변 실측)
- [x] 대형 시계 재배치 — right:-6px 잘림 → 화면 중앙(top:50vh, translate 센터링), 알파 4.5%→12% + 살몬 글로우 (centerX 640/1280, 모바일 375px 잘림 없음 실측)
- [x] 내부 페이지(notepad/vault/music) 인터랙션 확장
  - 리스트·폴더 그리드 스태거 등장 (렌더마다, nth-child 딜레이)
  - memo 노트 hover 살몬 액센트 바 / Vault 파일 카드 hover 리프트
  - 폴더·Music 모듈 카드 커서 3D 틸트 (기존 위임 pointermove에 --rx/--ry 추가)
  - Music: 화살표 슬라이드 + 아이콘 팝 + 넘버 하이라이트
  - 드롭존 아이콘 부유 + 드래그오버 펄스, 페이지 라벨 트래킹 인, 버튼·검색창 마이크로 인터랙션
  - reduced-motion 가드에 신규 애니메이션 3종 추가
- [x] 검증 — 틸트 변수(1.5deg)/라벨 애니/스태거 애니 실측, 신규 콘솔 에러 0, 모바일 확인 + commit/push
- [x] 시계 스크롤 추적 — 스크롤 시 화면 중앙 위치 유지(--ckY 1:1 추적), 갤러리 마퀴가 화면 하단에 닿는 순간 정지 후 페이지와 함께 스크롤 아웃. 기존 v2 rAF 스크롤 핸들러에 통합, hub 활성+비 reduced-motion 시에만 동작 (추적/정지/복귀 실측)
- [x] 시계 방향 점등 → **점진 와이프로 개선** — background-clip:text 그라디언트 + `--ckP`(0~100) 변수로 마우스 X를 따라 주황이 좌→우 채워지고 우→좌 지워짐. 96↑/4↓ 스냅. 방향 semantics: dx>0이면 max(채움), dx<0이면 min(지움) — 흰 상태에서 오른쪽 진입 시 오점등 없음 (30/60/100/50/0/40 진행값 + 55% 렌더 실측)
- [x] 와이프 모션 매끄럽게 — CSS transition(.18s, 이벤트 단위로 끊김) 제거 → 타깃(ckT)/렌더값(ckP) 분리 후 rAF lerp(.12) 매 프레임 감속 추적. 디스플레이 주사율 네이티브(120Hz=120fps), 경계 페더 ±5%→±9%로 완화 (프레임별 수렴 곡선 0→28→45→55→61→65→68 실측)
- 참고: 맥 git identity는 자동 생성값 유지 — 사용자가 윈도우와 달라도 무방하다고 결정

---

## 11차 — 고급화 5종 (2026-07-08 밤, 야간 러너 자동 작업)

공통 규칙: 바닐라 CSS/JS, `mk-` 네임스페이스, 기존 기능 무수정 레이어 방식. 항목당 1커밋+push.
검증은 gstack browse로 실측(다크/라이트, 데스크탑/모바일 375px, 콘솔 신규 에러 0, reduced-motion 가드).
index.html.backup은 절대 수정 금지. 완료 즉시 이 목록에 [x]+한 줄 결과 기록.

- [x] 1. **모션 언어 통일** — v1~v4에 흩어진 이징·duration을 CSS 변수 토큰으로 통일.
  `:root`에 `--mk-ease`(기본 cubic-bezier(.22,.61,.36,1)), `--mk-ease-pop`(cubic-bezier(.34,1.56,.64,1)),
  `--mk-dur-1: .3s / --mk-dur-2: .6s / --mk-dur-3: 1.2s` 정의 후 mk- 계열 애니메이션/트랜지션 전부 치환.
  duration은 가장 가까운 토큰으로 스냅. 기능 변화 0 — 치환 전후 렌더 동일성 확인.
  → 완료: 토큰 5종 정의 + mk 레이어 치환(mk 외 앱 CSS 무수정), browse 실측 다크/라이트 통과, 콘솔 신규 에러 0.
- [x] 2. **글로우 보더 (시네마틱 라이팅)** — hubCardGrid 카드·folder-card·music 모듈 카드의 보더가
  커서 근처만 밝아지게. 기존 --mx/--my 재활용, ::after에 radial-gradient 보더(padding 1px + mask:
  linear-gradient XOR 방식 또는 border-image 불가 시 inset box). 기존 스포트라이트(배경)와 공존.
  라이트 모드 색 별도. will-change 추가 금지.
  → 완료: 대상 3종 ::after mask-composite:exclude 보더 글로우(다크 살몬 .5/라이트 주황 .35), 스포트라이트 ::before 공존·reduced-motion 가드 등록, browse 실측 통과, 콘솔 신규 에러 0.
- [x] 3. **페이지 전환 연출** — setPage를 2단 전환으로: 나가는 페이지 fade+살짝 축소(0.97)+어두워짐
  → 들어오는 페이지 떠오름. 기존 mkPageIn keyframe 대체. 전환 중 클릭 가드. 총 소요 0.5s 이내,
  reduced-motion 시 즉시 전환. navHistory/뒤로가기 동작 불변 확인.
  → 완료: mkPageOut(.22s opacity+scale .985+brightness .8) → mkPageIn(.28s translateY 12px+scale 1.005) 2단 전환, 연속 호출 가드(진행 중 타이머 취소·마지막 호출 우선), reduced-motion 즉시 전환+가드 등록, browse 실측(순회/연속호출/다크·라이트) 통과, 콘솔 신규 에러 0.
- [x] 4. **갤러리 컬러 브리지** — hub 스크롤이 갤러리 마퀴에 접근하면 배경 #131313이 파치먼트 톤
  (#ede6d6 방향)으로 서서히 물드는 전환. 기존 v2 스크롤 핸들러에 진행률 계산 추가, body 또는
  #page-hub 배경색 lerp. 시계 정지 지점과 동일한 앵커(galleryMarqueeWrap) 사용. 라이트 모드는
  이미 밝으므로 미묘하게만. 갤러리를 벗어나 위로 스크롤하면 원복.
  → 완료: onScroll2에 진행률(마퀴 top 기준 1뷰포트 램프)→`--mk-bg` 변수 lerp(다크 45%/라이트 80% 캡,
  두 색이 가까워 자동으로 미묘), body.bg-background가 tailwind 리터럴이라 변수 따르도록 1줄 보강.
  브라우저 실측: 진행값 0→62,60,57→117,114,107, 스크롤 업/hub 이탈 시 원복, 라이트·모바일 375px 통과, 콘솔 신규 에러 0.
- [x] 5. **⌘K 커맨드 팔레트 + 시간대 색온도** — (a) ⌘K/Ctrl+K로 오버레이 팔레트: 페이지 이동
  (hub/notepad/vault/music/settings/todo), 음악 모듈 열기(openMusicApp), 테마 토글, 메모 검색
  (cachedMemos 제목 필터→editMemo). 방향키+Enter 네비, Esc 닫기, 퍼지 매칭은 단순 includes로 충분.
  PIN 잠금 상태에서는 잠긴 기능 비노출. (b) 시간대 색온도: 6-11시 aurora 살짝 따뜻하게/18-24시 깊게
  — aurora 블롭 hue/알파 미세 조정 수준, 과하지 않게.
  → 완료: (a) #mkPalette 오버레이(다크/라이트 별도 스타일), 명령 9종+한/영 키워드 includes 필터,
  Settings는 openApp 경유로 기존 PIN 게이트 유지, 메모 검색은 isUnlocked일 때만+잠긴 폴더 제외,
  캐시 없으면 열 때 백그라운드 loadMemos. (b) mk-tone-warm/deep 클래스를 시간대별 부여(10분 재체크),
  다크 전용 aurora 오버라이드. 실측: ⌘K/Ctrl+K 토글·방향키·Enter(Todo 이동)·Esc·빈 결과·pitch 실행·
  테마 토글·warm/deep CSS 매칭·라이트 모드 스크린샷 통과, 콘솔 신규 에러 0.
- [x] 최종: 5종 통합 소크 테스트(전 페이지 순회+스크롤+팔레트 왕복, 콘솔 에러 0) 후 todo.md 갱신
  → 통과: 6페이지 순회(2단 전환 정상 복귀), 스크롤 왕복(브리지 물듦→top 원복), 팔레트 5회 왕복+
  팔레트 경유 Vault 이동, 콘솔 신규 에러 0. **11차 고급화 5종 전체 완료 (2026-07-09).**

---

## 12차 — 내부 페이지 에디토리얼화 + 전환/컬러 연속성 (2026-07-09)

참조: lusion.co(전환 연속성·베일 스윕), daylightcomputer.com(페이지 전체 웜 컬러 저니).
공통 규칙 동일(mk- 레이어, 항목당 1커밋, browse 실측, backup 무수정). 디자인 1차 안 → 사용자 검토 게이트.

- [x] 1. **내부 페이지 에디토리얼 헤더+컴포넌트 폴리시** — notepad/vault/music(+todo/settings 일관성)
  헤더에 대형 고스트 인덱스 워터마크(attr 기반)+하단 헤어라인, 타이틀 스케일 업(최대 64px),
  액션 버튼 그라데이션·검색창 필 글래스·브레드크럼 Space Grotesk·메모 리스트 인덱스 카운터·드롭존 정제
- [x] 2. **페이지별 컬러 아이덴티티 (daylight)** — 페이지 톤 맵(다크: 웜 엄버/스톤/더스크…, 라이트: 크림 변주)
  setPage 진입 시 --mk-bg lerp 전환, hub 복귀 시 갤러리 브리지에 소유권 반환 (스크롤 핸들러와 소유권 충돌 정리)
- [x] 3. **루전식 베일 전환** — setPage에 목적지 톤 색 베일이 아래→위로 덮고 커밋 후 위로 릴리즈(.55s, 곡률 라운드),
  전환 중 클릭 가드, reduced-motion 즉시 전환 유지
- [x] 4. **갤러리 컬러 저니 (1~5picture 연속성)** — 단일 파치먼트 브리지를 다단계 스탑(마퀴→01 딥레드→02 파치먼트
  →03 니어블랙→04 페이퍼→05 base)의 구간별 lerp로 확장 + iframe 사이 gal-bridge 그라데이션 스트립으로 경계 봉합
- [x] 검증+커밋: 단계별 browse 실측(다크/라이트/모바일 375px/콘솔 0) 후 사용자 검토 요청
  → 12차 1차 안 완료(2026-07-09, 커밋 ee989a5·abac6f3·1eb6364): 에디토리얼 헤더(고스트 넘버 01/02/03/04/SYS),
  톤 맵 6페이지(다크 웜 변주+라이트 크림 변주), 베일 .56s 스윕(커버 시점 실측), 컬러 저니 6스탑
  (117,114,107→66,15,15→124,122,115→18,12,12→135,134,131→base) + blackFadeOverlay 동조.
  통합 소크: 6페이지 순회·저니 왕복 원복·3연타 가드(마지막 호출 승리)·콘솔 0. **사용자 검토 대기.**

---

## 13차 — 폴더 UI 통일 + 인터랙티브 + BGM (2026-07-09)

- [x] 모바일 My Fragments 왼쪽 쏠림 수정 — 전역 `*{max-width:100%}`가 풀블리드 margin과 충돌,
  `.gallery-section`에 max-width:none 예외 (bb8659e). 393px 실측 좌0/우32→좌0/우0
- [x] Notepad·Vault 폴더 그리드를 Music 모듈 카드(app-module-card) 인터페이스로 통일 (eda20fa)
  — amc-num/icon/title/desc/arrow 구조, 그리드 1/2열, 잠금·삭제·add-card·스포트라이트 유지
- [x] 폴더 그리드 정리 (40de32c) — 잠금 틴트 제거(일반 폴더와 동일 색), 잠긴 폴더 하단 정렬(stable sort),
  상단 New Folder 버튼·검색창 삭제 (그리드 내 add-card로 대체)
- [x] 허브 카드·폴더 인터랙티브 강화 + locked dead CSS 5줄 제거 (9e15bc8)
  — 허브 3카드: 커서 3D 틸트·아이콘 팝·넘버 트래킹·리스트 도미노 슬라이드·프레스 피드백
  — 폴더 카드: hover 시 folder→folder_open 스왑, 스프링 입장(mkListIn pop), 프레스 피드백
  — fc-icon/fc-name/fc-meta CSS는 Playlist 그리드가 아직 사용 → 유지
- [x] BGM — 사카모토 류이치 (0c15b60→83f46cb) — 상단 nav 볼륨 토글(재생 중 레드 펄스),
  YouTube IFrame API 지연 로드+숨김 플레이어, 'Presenting Ryuichi Sakamoto' 공식 플레이리스트
  셔플·루프, 임베드 불가 곡 onError 스킵, localStorage on/off 기억(재방문 첫 제스처 시 재개)
- [x] BGM 볼륨 슬라이더 (325ed17) — 재생 중에만 펼쳐지는 72px 네이티브 range(accent 레드),
  볼륨 0 시 volume_mute 아이콘, mk_bgm_vol 저장·복원
- 남은 확인: 배포 후 실기기에서 BGM 재생·슬라이더, 폴더 카드(Firestore 데이터), 모바일 갤러리 정렬 확인 (사용자)

---

## 14차 — 큰 업데이트 1단계: Notepad ↔ Vault 통합 (첨부 모델) (2026-07-20)

복원점: git tag `pre-big-update-20260720`. 플랜: `~/.claude/plans/shimmying-shimmying-gem.md`

- [x] 1. 에디터 첨부 UI — Attach 버튼+`#memoAttList` 칩목록, `_editAtt`/`addMemoAtt`/`removeMemoAtt`/`renderMemoAtt`
- [x] 2. 첨부 저장/삭제 배선 — `saveMemo`에 `att:_editAtt`+제거첨부 diff 정리, `editMemo` 로드, `delMemo` att Storage 삭제
- [x] 3. 폴더 내 Upload — New Note 옆 Upload 버튼 → `uploadToMemoFolder` 파일 노트 생성
- [x] 4. `renderMemos` — 첨부 배지(· 📎N) + `type:'file'` 프리뷰(파일 아이콘+파일명)
- [x] 5. Vault 흡수+개명 — `doOpenApp` files→memo 리다이렉트, 나브 Notepad 항목 제거·Vault만, 헤더/브레드크럼/설정문구 개명
- [x] 6. 마이그레이션 버튼 — 설정 'Vault 통합' 섹션 `runVaultMerge`(file_folders→folders setDoc, files→파일노트, files 삭제, Storage 보존, mk_merge_done 가드)
- [x] 정적 검증: 인라인 스크립트 8개 `node --check` 통과, 핸들러↔DOM id 연결 확인
- [x] 검증: 사용자 배포본에서 확인, **마이그레이션 실행 완료** (9896dcc 배포)
- [x] 7. 마이그레이션 완료 후 설정 'Vault 통합' 섹션 + `runVaultMerge` 함수 제거 (일회성)

**→ 1단계 완료.**

---

## 15차 — 2단계: 브리핑 칸 (morning-brief → Firestore → 허브) (2026-07-20)

소스 확정: 별도 레포 `mingwonkim/morning-brief`(GitHub Actions, 매일 06:00 KST)가
뉴스/시장/앱리뷰 수집 → 기존엔 Gmail 발송. 이걸 Firestore 쓰기로 교체.
Firebase 프로젝트 `mingwon-hub`, 경로 `mk_app/data/briefs/{YYYY-MM-DD}`.

### 2a — 수신 파이프라인 (morning-brief 레포)
- [x] Gmail 발송 → Firestore 쓰기 교체 (`write_brief_to_firestore`, firebase-admin)
  - 이메일 렌더링/SMTP 전부 제거, requirements에 firebase-admin, 워크플로 env 교체
  - 문서: {date,dateDisplay,weekday,read:false,createdAt,news[],market[],reviews[]}
  - py_compile 통과
- [x] 실제 레포에 반영: `~/CodingProjects/morning-brief` git clone→적용→push (3c974f8), ZIP 사본 삭제
- [x] 사용자: 서비스 계정 키 → GH Secret `FIREBASE_SERVICE_ACCOUNT` 추가 완료
- [x] workflow_dispatch 수동 실행 성공 → `mk_app/data/briefs/2026-07-21` 생성 (AI뉴스 5·시장 7)

**→ 2a 완료.** 데이터 실재. 다음: 2b 허브 UI.

### 2b — 허브 브리핑 UI (mk.hub) — 2a 데이터 생긴 뒤 [승인됨]
- [x] 허브 옛 Notepad 카드 → 브리핑 카드(우편함 아이콘 mail+안읽음 뱃지, 최근 브리핑 티저)
- [x] 브리핑 페이지(`page-briefing`) — 월 달력 아카이브(todo 달력 CSS 재사용, 저장소는 별개 `briefs`), 날짜 클릭→리더
- [x] 리더 오버레이(`#briefReader`, fixed) — AI/시장(▲▼●)/리뷰 렌더, 안읽음이면 '읽음' 버튼→read:true
- [x] 데이터: `briefsCol`(mk_app/data/briefs), `cachedBriefs`, `loadBriefs`/`markBriefRead`; doOpenApp 'briefing' 라우팅
- [x] 정적검증: 스크립트 8개 node --check 통과, 핸들러↔DOM id 연결 확인
- [x] **사용자 브라우저 검증** 후 커밋 — 복원점 태그 `pre-briefing-2b`(9896dcc) 저장 후 커밋 `e67af82` + push 완료

### 2c — morning-brief 후속
- [x] `_search_candidates`에 검색일 기준 14일 초과 기사 제외 (pub 불명은 유지), py_compile 통과
- [x] push — 커밋 `fa765eb` + push 완료 (다음 06:00 실행부터 적용)

### 2d — 브리핑 양식 원복 (원본 이메일 HTML 그대로) (2026-07-21)
사용자 요청: 새로 타이핑 말고 기존 메일 양식 유지(이뻐야·하이퍼링크 작동), Firestore에 HTML 1덩어리로 저장.
- [x] morning-brief: 제거됐던 `_esc`/`DIRECTION_STYLE`/`_raw_fallback_html`/`build_email_html` git에서 원복
- [x] `write_brief_to_firestore` → 구조화 필드 대신 `html`(원본 이메일 렌더) 1덩어리 + `count`(티저용) 저장. 이메일 head에 `<base target="_blank">` 추가(iframe 내 링크 새탭)
- [x] py_compile 통과
- [x] mk.hub `openBriefReader`: `b.html` 있으면 iframe(srcdoc, 자동높이)로 원본 양식 렌더 / 없으면 옛 구조화 폴백 유지. 카드 티저 `n`은 `b.count` 우선
- [x] 정적검증: openBriefReader node --check 통과
- [ ] **사용자 브라우저 검증** — 다음 morning-brief 실행(html 필드 생성) 후 리더에서 원본 양식·하이퍼링크 확인
- [ ] 커밋/푸시 (양쪽 레포) — 사용자 승인 대기

### 2e — 기사 유효기간 1주 + 브리핑 서랍장 아카이브 (2026-07-21)
- [x] morning-brief: 기사 cutoff 14일→7일 (`_search_candidates`), py_compile 통과
- [x] mk.hub: 브리핑 페이지 달력 제거 → 서랍장 드릴다운(연도→월→주차→요일). 큰 가로 서랍칸(132px), 브레드크럼 네비, 미읽음 뱃지/요일 색상. `renderBriefCal`→`renderBriefDrawer`(+`_wom`/`briefDrill`/`briefDrillUp`)
- [x] 정적검증: 서랍장 JS node --check 통과, `_wom`/그룹핑 assert 통과, stale ref 없음
- [ ] **사용자 브라우저 검증** (연도→월→주차→요일 드릴다운, 요일칸→리더)
- [ ] 커밋/푸시 — 사용자 승인 대기

### 2f — 브리핑 요약 실패 근본수정 + 주2회 전환 + 아카이브 UI 평면화 (2026-08-04)
사용자 보고: `[1인치 영어] U.S. Stock Indexes~ ●요약 생성에 실패해 기사 제목만 표시합니다.`
+ 토큰 절감, 자동 읽음, MK.HUB 호버 글자 튐, 월·목만 수신, 최신순 배치, 서랍장 클릭 과다.

**근본원인 (추측 아님 — Actions 로그 30857476773)**: `stop_reason=tool_use` 인데 "응답 비어있음".
즉 도구 호출은 성공했고 모델이 `{"items": []}`(= 고를 만한 후보 없음)를 냈는데,
`_extract_tool_items`가 실패와 구분을 못 해 같은 프롬프트를 재시도(토큰 낭비) → `_fallback_items`가
모델이 방금 거른 쓰레기 후보를 '요약 생성에 실패…'로 덮어씀. 쓰레기의 출처는 한국어로 미국 증시를
검색한 것(국내 매체 영어학습 칼럼이 후보를 채움).

morning-brief (커밋 완료, push됨):
- [x] `_extract_tool_items` → 실패는 `None`, 빈 선별은 `[]`. 호출부 전부 `if items is None`으로 교체
- [x] 무의미한 재시도 루프 제거 (같은 프롬프트 = 같은 결과)
- [x] 미국 증시 검색 영어 전환 (Reuters/CNBC/Bloomberg/AP 지정), 헤드라인·요약은 한국어 유지
- [x] cron `0 21 * * 0,3` (KST 월·목 06:00). `_lookback_days()`로 조회 구간 자동 확장(월 4일/목 3일)
- [x] 상한 자르기 전 최신순 정렬 추가 (구간이 3~4일이라 필수)
- [x] 토큰: AI 검색 max_uses 3→2, MAX_CANDIDATES 20→12, 재시도 제거 + 주2회 → 월 비용 약 1/5
- [x] `test_morning_brief.py` 자체 점검 5개 통과 / requirements에 tzdata (윈도우 zoneinfo)

mk.hub:
- [x] `.mk-ch:hover{translateY}` 삭제 — h1이 마우스 패럴랙스(hStep)로 계속 움직여서 커서 밑 글자가
      매 프레임 바뀌고 리프트가 히트박스까지 옮겨 M 뒷 글자가 끝없이 튀었음
- [x] `openBriefReader`가 열릴 때 자동 `markBriefRead` — '읽음 처리' 버튼 제거, 토스트 제거
- [x] 서랍장 드릴다운(연도→월→주차→요일, 4클릭) 삭제 → 최신순 평면 목록 1클릭.
      상단 '안 읽음 N건 · 최신부터 읽기' CTA, 월 구분선, NEW 뱃지, 20개 넘으면 '더 보기'
- [x] 허브 카드 티저 행도 클릭 → 리더 직행
- [x] `_briefNav`/`_wom`/`_briefCell`/`briefDrill`/`briefDrillUp` 제거 (내 변경으로 고아가 된 것만)
- [x] 검증: inline script 6블록 node --check 통과 / 실제 Firestore 데이터로 브라우저 렌더 확인
      (안읽음 7건, 15행, 최신 8/4 최상단) / JS 콘솔 에러 0 / 호버 시 글자 transform 전부 none
- [ ] 사용자 확인: 안 읽은 브리핑을 소비하지 않으려고 자동 읽음은 **이미 읽은** 7/30으로만 테스트함.
      실제 안읽음 1건 열어보고 뱃지·NEW가 사라지는지 확인 필요

## 2026-08-10
- [o] 23:10 갤러리 컬러 저니(1~5picture 스크롤 시 배경 그라데이션 변화) 제거 — 12차에서 넣은
      brEls/brMix/onScroll2 컬러 브리지 블록 + mkBridgeReset 삭제, 배경은 --mk-bg 고정

## 2026-09-10 — 검정·주황 인터랙티브 개편 1차

- [x] 레퍼런스·저장 슬롯 매핑 확인 — 109개 사진 슬롯·59개 문구, 기존 사진 키·1/2번 텍스트 키 유지
- [x] 1~5picture 공통 디자인·편집·사진 추가/삭제·저장 연결 — 원본 키·사진·문구 유지, 공통 편집/삭제·원본 화질·문구 저장 구현
- [x] Weekly Todo 상호작용·Brief 비둘기 배달·허브 통합 — 요일 펼침/추가/체크, 메인 진입 전 스크롤 진행형 배달, 반응형 iframe·전체화면 확대
- [x] 데스크탑/모바일·저장 복원·잠금·애니메이션 검증 — Chromium 109칸 CRUD·59문구·잠금·확대·요일 저장, 390/768/1440 폭 통과
- [x] 변경 검토 — 기존 저장 경로 유지·테스트 자료 분리·검토 문서 작성
- [x] 사용자 운영 전환 승인 후 main 반영 — 4dbde05, 최신 운영 변경 보존

### 사용자 검토 수정 — 검정·주황 / 전면 비둘기 / 우드 콜라주

- [x] 새 핑크 제거·기존 검정/주황 팔레트 복구 — 원래 #FF3B00·#ffb4a2 복구, 신규 표면은 웜 블랙
- [x] 비둘기 배달을 최상위 검정 화면 시퀀스로 변경 — 진입 전 스크롤 진행형, 휠/터치/키보드로 비행·우편 투입·영화식 MK.HUB 타이틀·우체통 중심 메인 공개 직접 제어
- [x] 우드 벽면·테이프·폴라로이드·수액/혈관 효과로 갤러리 재구성 — 생성 월넛 벽면·종이 프레임·찢긴 테이프·비대칭 배치·앰버 수액·포인터 가지 성장
- [x] 메인 스크롤·타이포·카드·포인터 연출 확대 — 글자 분산·배경 시차·카드 팬 펼침·요일 웨이브·자석 버튼·갤러리 수액/모아보기
- [x] 변경 시안 저장·모션·모바일·브라우저 검증 — Chromium/WebKit 인트로 정지·역재생·타이틀·진입 통과, WebKit 터치·모션 감소·요일 390/800 통과
- [x] 검토용 문서 작성 — docs/design-review-2026-09-10.md 및 화면 5장
- [x] 커밋·origin 브랜치 푸시 — 8d4b14f, design/woodland-interactive 업로드 완료

- [x] 메인 반투명 초록 잎 그림자 — 진입 8초 후 첫 등장, 이후 35초 주기·12초 표시, 클릭 통과·탭 비활성/다른 페이지/모션 감소에서 중단
- [x] 잎 그림자 표시·클릭 통과·페이지 전환 검증 — 주기 시작·최대 불투명도·다른 페이지 중단·모션 감소 통과

## 2026-09-10 — 내부 화면 통일·측면 비둘기 후속 시안
- [x] 메모·서브 앱·저장 연결 확인 — hub_memo/hub_memo2, pitchquest2, cd_us, 코드 편집기 기존 저장 키 유지
- [x] 명언 좌우 메모 2칸 동일 카드로 배치·저장 연결 유지 — 기존 DOM ID·hub_memo/hub_memo2 유지, 각 저장 상태 표시
- [x] 할 일·저장소·메모·음악 내부 화면과 4개 HTML 공통 디자인 적용 — 웜 블랙/종이/주황, 큰 제목·브론즈 경계·동일 카드 표면
- [x] 비둘기 측면 접근·신문 투입·퇴장·카메라 연출 개선 — 작은 실루엣·깃털 음영·부리에 문 신문·투입구 가림·고정 우체통·스크롤 카메라 줌
- [x] 반응형·메모/학습 저장 호환·인트로·탭/미리보기 검증 — 390/800/1440·원본 메모 2문서 독립 저장·4개 서브 앱 탭/편집기 저장·Chromium/WebKit 인트로 통과
- [x] 후속 검토 문서 작성 — 내부 화면 8장·보안 구현/운영 전환 조건 기록
- [x] 후속 시안·보안 구현 커밋·origin 브랜치 푸시 — 9c097bc, design/woodland-interactive 업로드 완료; main 미반영

- [x] 원형 커서 → 클릭 반응 화살표 — 위치 지연 제거·주황 hover·누름 축소·텍스트 I-beam, 갤러리/4개 서브 앱 공통 적용
- [x] 커서 클릭·입력·dialog·터치/모션 감소 검증 — 누름/복원·I-beam·그림 crosshair·dialog 이동·모션 감소 통과, 터치는 native media 분기

### 저장 안정성·개인 저장고 보안
- [x] 오류 재현 테스트 7개 작성 — 수정 전 7개 실패 확인
- [x] 그림판 접기/로드/저장 수정 — 접기 보존, CORS 로드 대기, 단일 인코딩, 새 경로 업로드 후 문서 저장, 성공 후 원본 정리
- [x] 암호 입력 수정 — 단일 실제 값/표시 토글, IME Enter 무시, 검증 중 중복 제출 방지, SHA 사용 불가 시 우회 제거
- [x] 운영 Firebase 규칙 확인 — 익명 인증 포함 auth != null 전체 허용 확인; 아직 운영 규칙 변경 전
- [x] 이메일 OTP·서버 암호·소유자 전용 규칙·세션 만료 구현 — OTP 5분/5회·scrypt 1~3단계·12시간 세션·버전 폐기, 서버/규칙 테스트 통과; 운영 배포 전
- [x] 복구 이메일 고정·GitHub 설정 UI 제거·서버 동기화 분리 — 고정 수신자·서버 Secret Manager·브라우저 잔여 토큰 제거, 실제 SMTP/GitHub 비밀값 등록 전
- [x] 비공개 파일 다운로드·HTML 격리·기존 다운로드 토큰 처리 구현 — getBlob 인증 다운로드·opaque iframe·신규 토큰 제거 트리거·기존 토큰 dry-run 도구; 운영 토큰 폐기는 전환 후
- [x] 보안 회귀·Firebase 규칙 에뮬레이터·통합 테스트 — 메모/파일/기존 암호 11·서버 헬퍼 5·트랜잭션/백업 6·규칙 5·브라우저 인증/커서/CSP 8 통과 (실메일은 미검증)
- [x] SMTP 등록 요구 폐기 — 사용자 선택으로 Firebase 이메일 링크 전환

- [x] 인증 연결 CSP·코드 편집기 템플릿·서버 의존성 검증 — Functions 출처 허용, script 파싱 오류 수정, uuid 패치 후 npm audit 0건

## 2026-09-10 — 사용자 승인: 실제 운영 전환
- [x] 배포 승인·전제조건 확인 — 사용자 운영 전환 지시, Brief 작성기는 Admin SDK 서비스 계정 사용
- [x] OTP 비밀값 등록 — Secret Manager VAULT_OTP_PEPPER 버전 1 생성
- [x] 필수 비밀값 등록 단계 폐기 — SMTP 제거, GitHub 추가 백업 비활성화
- [ ] 서버 배포·실제 인증 메일·소유자 로그인 검증
- [x] 운영 데이터 백업 — Firestore 141문서·파일 36개/793245896바이트, 로컬 비공개 폴더 저장·용량/SHA256 기록
- [x] Storage CORS 설정 — 지정한 사이트와 로컬 검증 출처 GET/HEAD 허용
- [ ] 소유자 규칙·파일 토큰 폐기
- [ ] main 반영·운영 저장/다운로드/로그아웃·Brief 검증

- [x] 서버 실행 API 준비 — Functions/Build/Artifact Registry/Run/Eventarc/PubSub/IAM Credentials 활성화 요청 완료
- [x] 숨김 입력 등록 도구 — 바탕화면 .command, 네이버 SMTP 로그인·GitHub 비공개 레포 검증 후 Secret Manager에만 저장
- [x] 전용 서버 실행 계정·권한 등록 — mkhub-vault, DB/Auth 역할, 해당 버킷 objectAdmin, 자기 계정 서명 권한; Functions 옵션 연결

## 이메일 인증 링크로 전환
- [x] 사용자 선택 반영 — 네이버 SMTP/앱 비밀번호 요구 폐기, GitHub 백업은 선택 기능
- [x] Firebase 이메일 링크 로그인 활성화 — 실제 민권.com 도메인 추가
- [x] 서버 발송/검증 교체 — 고정 수신자, Firebase 일회용 링크 소비, 서버 암호 유지
- [x] 클라이언트 변경 — 인증번호 입력 제거, 링크 확인/재발송/URL 비밀값 제거
- [x] 검증 — 서버 10개, 브라우저 8개, 규칙 5개, Auth emulator 이메일 확인 상태 검증 통과
- [x] 인증 서버 배포·main 반영·실제 메일 발송 — Pages built, 운영 링크 진입 UI 확인, 고정 수신자 발송 API 200 sent:true (수신/본인 확인 대기)
- [ ] 사용자 링크 확인·서버 암호 등록 후 운영 규칙·다운로드 토큰 전환

- [x] 인증 서버 운영 배포 — 비인증 401, 전용 실행 계정·이미지 7일 정리·HTTPS 강제 적용
- [x] 최신 main 병합·회귀 검증 — 브리핑 자동 읽음/격리·지난 할 일 경고 보존, 36개 테스트 + DNG 추출 통과
- [x] main 커밋·푸시 — 4dbde05, GitHub Pages 빌드 시작

## 소유자 등록 후 운영 보안 마무리
- [x] 사용자 등록 완료 확인 — 서버 access.version=1
- [x] Firestore·Storage 소유자 전용 규칙 운영 적용 — 두 규칙 release 성공
- [x] 신규 업로드 공유 토큰 자동 폐기 서버 배포·실동작 검증 — 별도 임시 파일 업로드 후 자동 제거·내용 유지·테스트 파일 정리 확인
- [x] 기존 파일 33개 토큰 폐기·내용 무변경 검증 — generation/MD5/size 유지, 옛 URL 33개 모두 차단
- [x] 운영 비인증·익명 계정 차단 — DB/파일 4가지 요청 모두 403, 임시 Auth 계정 삭제
- [ ] 소유자 브라우저에서 기존 그림/파일 열기 확인 — 사용자에게 확인 요청

## Brief 보안 최종 반영
- [x] 운영 상태 재확인 — 소유자 등록·owner() 규칙 배포 완료, 기존 대기 기록은 과거 상태
- [x] Brief 전용 규칙 main 반영·기존 규칙 테스트 — 신규 4건·기존 Firestore/Storage 5건 통과
- [x] 운영 Firestore 규칙 배포·배포 원문 확인 — 배포 API 원문과 테스트 규칙 일치
- [x] SMTP 안내 정정 — Firebase 이메일 링크 기준으로 전환 문서 재작성
- [x] 최종 변경 커밋·푸시 — 2703b4f, origin/main 반영

## 패턴 잠금 전환 (이메일은 비밀번호 찾기 전용)
- [x] 서버 — pin-state/verify-pin 비인증 허용, 3x3 패턴 형식 검증, 실패 잠금 15분→2배씩(최대 24h), 기존 텍스트 암호는 미설정 취급
- [x] 클라이언트 — 9개 정사각형 점 패턴 UI, 중간 점 자동 연결, 설정 시 2회 확인, "비밀번호를 잊으셨나요?"만 이메일
- [x] 검증 — 서버 7, 클라이언트 9, 보안 4, 메모 회귀 13 통과
- [x] 서버 배포·main 병합 — 운영 pin-state 비인증 응답 {configured:false} 확인
- [x] 점 판정 반경 축소 38→22 — 1→8 이동 시 5에 달라붙던 문제, 재현 테스트 추가
- [ ] 최초 1회: 비밀번호 찾기 → 메일 링크 → 새 패턴 등록

## 2026-10-15
[o] 02:50 첫 화면 이사: looin labs 다크 인트로 → 로고가 비행선 현수막에 박힘 → 도시(드론·프로펠러·모닝 브리프 드론) → 비행선(잠금) → 서재, 물건 = 각 칸 — scene/, 로컬 확인, 브랜치 scene
[o] 03:30 캐노피 로고·새 드론·하늘 교통·서재 암호 5940 키패드·HUD 인증 창·모바일 스와이프 — astra MERGE: YES, main 병합·민권.com 반영 확인
- [x] (2026-10-15 완료, 복구 코드·두 번째 패스키는 아직) 잠금을 폰 인증으로: 패스키(Face ID) + PC는 브라우저 기본 QR 교차 기기. WebAuthn → Cloud Functions 검증 → custom token, 등록은 기존 인증 통과 후만, 복구 코드·두 번째 패스키 (astra 설계안: looinlabs scratchpad astra_plan2_out)

## 2026-10-16
[o] 21:30 새 서재 이미지(유리 지붕·콘크리트·책장) 적용, 벽 달력(할 일 빨간 동그라미)·날짜별 명언 액자·턴테이블 음악 — astra 좌표 + 원판 인쇄 방식으로 합성티 제거, 민권.com 반영

## 2026-12-24
- [x] 첫 화면 인트로 애니메이션·열기구(비행선 캐노피) 로고를 looin labs → olv.is 로 교체 (회사 이름 변경), 링크도 olv.is — 물결이 가라앉으며 맺히는 olv.is 인트로 + 캐노피 천 안쪽 인쇄, PC·폰 캡처 확인
