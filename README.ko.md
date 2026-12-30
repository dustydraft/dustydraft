[![DustyDraft — 소프트웨어 개발 스튜디오와 연구실. Research. Develop. Apply.](./atlas.png)](https://dustydraft.com/)

**[English](./README.md)** · [공식 사이트](https://dustydraft.com/) · [연구실](https://dustydraft.com/lab) · [YouTube](https://www.youtube.com/@dustydraft) · [문의](mailto:contact@dustydraft.com)

**더스티드래프트는 서울에 기반을 둔 독립 소프트웨어 개발 스튜디오입니다.** 공공 기록의 변화를 추적하고, 데이터를 영상으로 만들고, 고객이 제품을 탐색할 수 있도록 돕는 도구를 개발합니다. 자체 브랜드에서 이 도구들을 직접 사용하고 고객의 업무에 맞게 조정합니다.

## AssetPicker

[에셋피커](https://www.youtube.com/@assetpicker)는 국내 부동산 시장을 다루는 채널입니다. 뉴스, 고시, 금융 지표의 특성에 맞춰 코너별로 수집과 제작 방식을 달리했습니다.

| 코너 | 자료가 영상이 되기까지 |
| --- | --- |
| [AP Daily](https://github.com/dustydraft/assetpicker/tree/main/app/daily) | RSS로 기사를 수집하고 OpenAI Responses API로 대본 초안을 작성한 뒤 음성 합성으로 뉴스 브리핑을 만듭니다. |
| [Development Update](https://github.com/dustydraft/assetpicker/tree/main/app/development) | 토지이음, 서울시 정비사업 정보몽땅, 국토교통부의 공고 형식을 통일합니다. 중복을 확인한 뒤 날짜와 관련도에 따라 정렬합니다. |
| [Market Reader](https://github.com/dustydraft/market-reader-mvp) | 한국수출입은행의 환율과 대출금리를 Playwright로 화면에 표시하고 FFmpeg로 영상을 만듭니다. |

**영상 게시 후에도 번역을 추가할 수 있습니다.** [YouTube 자막 업로더](https://github.com/dustydraft/assetpicker/blob/main/app/youtube/captions.py)는 19개 언어의 SRT 파일을 인식합니다. 기존 자막을 먼저 확인하기 때문에 같은 자막을 중복으로 올리지 않고 새 번역만 추가할 수 있습니다.

## 제품과 서비스

- **[Dustie Alpha](https://dustydraft.com/brands/dustie)**에서 부동산 정보를 찾고, 문서에 관해 질문하고, 조건에 따른 자금 흐름을 비교할 수 있습니다.
- **[Exotic Lounge](https://exoticordinary.com/lounge)**는 공간, 날씨, 무드, 시간대, 장르를 조합해 [음악을 추천합니다](https://github.com/dustydraft/exotic/blob/main/public/lounge-finder/index.html). [2026년 12월 카탈로그](https://github.com/dustydraft/exotic/blob/a2b9ed61d2ad29428e9af17af26fe354dd19c78f/public/lounge-finder/catalog.js)는 재생 버전 151개를 음악 항목 108개로 묶어 보여줍니다.
- **[Exotic Ordinary Studio](https://exoticordinary.com/studio)**는 고객이 선택한 주얼리 사양을 주문서로 정리합니다. [Next.js로 만든 양식](https://github.com/dustydraft/exotic/blob/main/app/studio/page.tsx)은 반지를 고르면 호수를, 목걸이를 고르면 체인 길이를 묻습니다.
- **[Gem Match와 Gem Atelier](https://dustydraft.com/games)**는 주얼리 제작에서 영감을 받은 모바일 게임입니다. 원석을 맞추는 퍼즐과 주얼리 공방 운영을 각각 즐길 수 있습니다.

## DustyDraft Lab

**[Atlas](https://dustydraft.com/atlas) · 인터랙티브 개념 연구**  
상단 배너는 [Atlas의 수식](https://github.com/dustydraft/dustydraft-site/blob/main/components/atlas/model.ts)으로 그렸습니다. 로그나선의 반지름을 세 가지 푸리에 성분으로 조절해 서로 다른 길이의 주기가 겹치면 곡선이 어떻게 달라지는지 보여줍니다. 원리를 설명하기 위한 그림으로, 실제 시장 데이터는 사용하지 않았습니다.

**[Asset Provenance API](https://github.com/dustydraft/asset-provenance-api) · 실험 단계**  
특정 필지의 기록을 원출처까지 거슬러 올라가려면 어떤 근거가 필요할까요? [FastAPI로 구현한 조회 기능](https://github.com/dustydraft/asset-provenance-api/blob/main/app/routers/public.py)은 기록과 사건, 근거 자료를 연결해 한 번에 보여줍니다. 버전 0.11은 시연용 가상 데이터를 사용합니다.

## 협업 문의

[제조업 홍보 콘텐츠](https://dustydraft.com/pr) · [데이터 모니터링](https://dustydraft.com/services/data-collection) · [다국어 콘텐츠 제작](https://dustydraft.com/services/multilingual-content)

어떤 자료를 얼마나 자주 수집하고, 어떤 결과물이 필요한지 알려주세요.

[사업 문의](mailto:contact@dustydraft.com) · [공동 연구 문의](mailto:lab@dustydraft.com) · [개발자 · 장소영](https://github.com/theplaceyoung)
