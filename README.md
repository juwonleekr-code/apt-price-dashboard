# 서울 아파트가격 대시보드

한국부동산원 매매가격지수(KOSIS 경유)와 한국은행 ECOS·국토교통 통계누리 선행지표 14종으로 만든 정적 대시보드.
데이터/화면 완전 분리 구조 — `data.json`만 갱신하면 `index.html`은 그대로 둔 채 내용이 바뀐다.

## GitHub Pages로 올리기 (5분)

1. github.com에서 새 저장소 생성 (예: `apt-price-dashboard`), Public
2. 이 폴더의 `index.html`과 `data.json`을 저장소 루트에 업로드 (드래그 앤 드롭 또는 git push)
   ```
   git init
   git add index.html data.json README.md
   git commit -m "add dashboard"
   git branch -M main
   git remote add origin https://github.com/<계정>/apt-price-dashboard.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages** → Source를 `main` 브랜치 `/ (root)`로 설정
4. 1~2분 후 `https://<계정>.github.io/apt-price-dashboard/` 에서 접속 — 아이폰 홈 화면에 추가하면 앱처럼 사용 가능

## 데이터 갱신하는 법

`data.json`은 세 블록으로 구성:
- `v1`: ECOS·국토부 선행지표 14종 원자료 + 지표간 상관행렬 (2006~2026)
- `v2`: 서울/수도권/전국 아파트가격지수(2021.06~2026.06) + 지표별 시차상관 + 현재 신호
- `v3`: 3·6·12개월 릿지회귀 예측 결과

Claude에게 "이 data.json 최신 데이터로 갱신해줘"라고 요청하면 새 `data.json`만 다시 만들어주므로,
그 파일만 교체해서 push하면 된다. `index.html`은 손댈 필요 없음.

`index.html`은 `fetch('data.json?v='+Date.now(), {cache:'no-store'})`로 캐시 무시하고 매번 새로
불러오므로, 아이폰 사파리에서도 갱신된 내용이 바로 보인다.

## 디자인

Apple HIG 스타일 — 시스템 폰트(SF Pro), 단일 액센트 블루(#0066cc/다크모드 #0A84FF), 카드 radius 18px,
헤어라인 보더, 그룹 리스트(Health 앱 스타일) KPI, 다크모드 자동 대응(`prefers-color-scheme`). 상승=빨강,
하락=파랑(국내 HTS 관행).
