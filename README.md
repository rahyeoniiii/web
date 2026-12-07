# 디딤x배하 동계 캠프 종합 가이드

로얄힐스 골프 리조트 & 스파(태국 나콘나욕)에서 열리는 동계 캠프용 안내 페이지예요.
메뉴: 먹거리 & 카페 · 관광지 · 마사지 · 로얄힐스 골프&리조트 · 필수 회화

## 폴더 구성
- `index.html` : 페이지 전체
- `fonts/GangwonEduAll-Bold.woff`, `fonts/GangwonEduAll-Light.woff` : 강원교육모두체 (제목 Bold, 본문 Light · 자주 쓰는 한글 2,350자)
- `img/` : 리조트·객실·식사·부대시설 사진, 1~18번 홀 배치도(h1~h18)

## GitHub Pages에 올리는 방법
1. GitHub에서 새 저장소를 **Public**으로 만들어요.
2. **Code** 탭 → **Add file** → **Upload files**를 눌러요.
3. 압축을 푼 폴더 안의 `index.html`, `README.md`, `fonts` 폴더, `img` 폴더를 **통째로** 끌어다 놓고 **Commit changes**를 눌러요.
4. **Settings** → 왼쪽 **Pages** → Branch를 `main`, 폴더를 `/ (root)`로 고르고 **Save**를 눌러요.
5. 1~2분 뒤 `https://아이디.github.io/저장소이름/` 으로 접속하면 돼요.

폴더 구조(fonts, img)가 그대로 올라가야 글씨체와 사진이 나와요.

## 내용 고치기
- 장소 목록: `index.html`에서 `const P=[` 부분 (이름 `ko`, 설명 `d`, 영업시간 `h`, 가격 `pr`)
- 홀 정보: `const HOLES=[` 부분 ([파, 핸디캡, 챔피언십, 블랙, 블루, 화이트, 레드] 순서)
- 태국어 회화: `const TK=[` 부분 ([한국어, 태국어, 한글 발음] 순서)

## 참고
- 평점·영업시간은 2026년 12월 4일 구글 지도 기준, 가격·입장료는 리뷰 기준이라 바뀔 수 있어요.
- 홀 정보는 로얄힐스 공식 스코어카드 기준이에요.
