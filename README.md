# 03_포트폴리오_대시보드

결과물을 모아 늘려 가는 대시보드

## 현재 상태
- 공개 중: https://portfolio-dashboard-haneol.web.app
- 소개된 작품 7개: 대표(철도 길드, 무림수련록, FILMTONE), 그 밖(웹툰, 탄막 슈터, 필사책, 가죽 다이어리)
- "지금 진행 중" 목록 7개
- 자세히 보기 창, 숫자 요약, AI 협업 방식, 써 본 기술, 어두운 화면 버튼

## 폴더 안내
- `public/index.html`: 화면 본체
- `public/shots/`: 작품 카드 그림 (`detail/`은 자세히 보기 창 그림)
- 새 작품을 넣을 때: `index.html`의 카드와 아래쪽 작품 정보 `P`를 함께 적기. 첫 화면의 숫자 7도 고치기 (기술 수는 자동)
- `public/og.png`: 카카오톡 공유 미리보기 그림
- `public/webtoon/reaper-1/`: 웹툰 1화 읽기 페이지
- `firebase.json`: 배포 설정

## 여는 법
1. 위 공개 주소를 연다.
2. 내 컴퓨터에서 미리 볼 때는 `public/index.html`을 더블클릭한다. (웹툰 링크는 공개 주소에서만 열림)

## 배포
1. 이 폴더에서 `firebase deploy`
2. `git push`
