# 출처

앱이 쓰는 데이터·이미지·코드의 출처를 모은 문서.
카드 이미지와 텍스트는 Konami 저작물이다.
이 앱은 Konami와 관계없는 비공식·비상업 팬 프로젝트다(unofficial, non-commercial fan project).
이미지는 번들에 넣지 않고 런타임에 받아 캐시한다.
앱 코드는 MIT(`LICENSE`)이고, 이 문서의 Konami 저작물과 그 2차 창작물(카드 데이터·카드 뒷면·파트너 스프라이트·이미지)은 MIT 대상이 아니다.

## 카드 데이터 (`Resources/cards_KO.json`·`cards_JP.json`·`cards_EN.json`, `tools/build-cards.py`)

| 무엇 | 출처 |
|---|---|
| 팩 목록·수록 카드·한국어 이름·텍스트·레어도 | Konami 공식 카드 DB 한국어판 https://www.db.yugioh-card.com/yugiohdb/ `request_locale=ko` (1초 간격). 【정규 부스터 팩】 101개와 【기타 부스터 팩】의 듀얼리스트 팩 30개 포함 |
| 일본어·영어 이름·텍스트·원판 팩 이름 (`cards_JP.json`·`cards_EN.json`) | 같은 DB의 카드 상세 페이지 `card_search.action?ope=2&cid=<cid>&request_locale=ja` · `request_locale=en` (1초 간격). 영어가 없는 카드는 일본어, 일본어도 없으면 한국어. 재록 모음집이 뽑힌 팩명과 TCG에 없는 듀얼리스트 팩의 영어 이름은 Yugipedia 세트 문서(일본 팩 합본 여부·`ja_name`·영문 제목)로 확인해 덮어씀 |
| 이미지 ID(passcode)·정규 부스터의 영문 세트 코드 | YGOPRODeck API https://db.ygoprodeck.com/api/v7/cardinfo.php?misc=yes · https://db.ygoprodeck.com/api/v7/cardsets.php |
| 듀얼리스트 팩의 OCG·TCG 세트 코드 | Yugipedia 세트 문서 `prefix`·`kr_prefix`·`jp_prefix` (2026-10-27) |
| 팩 표지 몬스터(`cover_card`)·언어별 봉투 이미지(`<setCode>-Booster{KR,JP,EN,NA}.*`, `-1E`·`-UE` 접미 포함, 원본 파일) | Yugipedia API https://yugipedia.com/api.php. 듀얼리스트 팩은 언어별 순서로 찾는다: ko KR→JP, ja JP→KR, en TCG 코드 EN·NA→OCG 코드 JP→KR |

## 런타임 이미지 (`ImageCache.swift`)

| 무엇 | 출처 |
|---|---|
| 카드 이미지(`cards_small`·`cards`) | YGOPRODeck https://images.ygoprodeck.com/images/ |
| 팩 봉투 | Yugipedia(고른 언어판. 정규 부스터의 일본어는 없으면 영문판, 듀얼리스트 팩은 위 순서로 다른 언어판), 없으면 YGOPRODeck `images/sets/<setCode>.jpg`(듀얼리스트 팩은 TCG 코드가 있을 때만) |
| 오버프레임 30장 | 아래 표 |
| 필드 배경 | 카드 이미지(`cards`)의 일러스트 칸을 잘라 씀(`ImageCache.fieldArt`) |

### 오버프레임 (`ImageSource.overframe`)

오버프레임(Over-Frame, TCG 이름 Extended art)은 일러스트가 카드 테두리 밖으로 뻗어 나오는 공식 카드 처리다.
앱은 같은 카드를 3장 모아 해금한 뒤에만 이 그림을 쓴다(`Balance.overframeCopies`, 팔아도 유지).
OCG에서는 LIMIT OVER COLLECTION(2026)에 처음 나왔다.
대상 카드는 Yugipedia [Extended art](https://yugipedia.com/wiki/Extended_art) 목록(128종)을 passcode로 `cards_KO.json`과 맞춰 뽑았고, 131팩(정규 부스터 101 + 듀얼리스트 팩 30) 안에 든, 이미지가 나온 30종 전부를 넣었다(2026-12-28 기준).
마루챠미 푸루리아(Rarity Collection: Climax Scene Edition, 일본 2027-02-27 예정)는 이미지가 나오면 넣는다.
듀얼리스트 팩 카드는 툰 블랙 매지션 걸(배틀 시티 편)과 마린세스 아쿠아 아르고노트(심연의 듀얼리스트 편) 둘이다.

이미지는 SAMPLE 워터마크가 없는 것만 쓴다.
Yugipedia 이미지를 먼저 쓰고(영문 RA05·BETB UR, 일본판 LOSP·BETB PScR·RV01·RV02 ScR·MVB1 UR, CF02 공식 이미지), Yugipedia에 워터마크 판이나 이름 없는 마스터 듀얼 렌더만 있거나 이미지가 없는 9장은 일본 카드숍 상품 스캔을 쓴다(사용자 제공).

| 카드 | passcode | 수록 | 출처 | 이미지 |
|---|---|---|---|---|
| 슈팅 퀘이사 드래곤 | 35952884 | RA05 | Yugipedia | https://ms.yugipedia.com//e/e7/ShootingQuasarDragon-RA05-EN-UR-1E-EA.png |
| 패왕천룡 오드아이즈 아크레이 드래곤 | 6218704 | RA05 | Yugipedia | https://ms.yugipedia.com//a/ae/OddEyesArcrayDragon-RA05-EN-UR-1E-EA.png |
| 파이어월 드래곤 싱귤래리티 | 21637210 | RA05 | Yugipedia | https://ms.yugipedia.com//7/7c/FirewallDragonSingularity-RA05-EN-UR-1E-EA.png |
| 쿠리카라천동 | 35405755 | RA05 | Yugipedia | https://ms.yugipedia.com//c/c1/KurikaraDivincarnate-RA05-EN-UR-1E-EA.png |
| 초융합 | 48130397 | RA05 | Yugipedia | https://ms.yugipedia.com//f/f6/SuperPolymerization-RA05-EN-UR-1E-EA.png |
| 도미나스 퍼지 | 97045737 | RA05 | Yugipedia | https://ms.yugipedia.com//7/7e/DominusPurge-RA05-EN-UR-1E-EA.png |
| No.62 갤럭시아이즈 프라임 포톤 드래곤 | 31801517 | LOSP | Yugipedia | https://ms.yugipedia.com//7/77/Number62GalaxyEyesPrimePhotonDragon-LOSP-JP-PScR.png |
| 패왕룡 즈아크 | 13331639 | LOSP | Yugipedia | https://ms.yugipedia.com//f/f7/SupremeKingZARC-LOSP-JP-PScR.png |
| 카오스 앙헬－혼돈의 쌍익－ | 22850702 | LOSP | Yugipedia | https://ms.yugipedia.com//f/f2/ChaosAngel-LOSP-JP-PScR.png |
| 사로스＝에레스 쿠르누기아스 | 98127546 | LOSP | Yugipedia | https://ms.yugipedia.com//c/c1/UnderworldGoddessoftheClosedWorld-LOSP-JP-PScR.png |
| 하얀 숲의 아스테랴 | 25592142 | CF02 | Yugipedia | https://ms.yugipedia.com//5/56/AstellaroftheWhiteForest-CF02-JP-OP.png |
| 하얀 숲의 리제트 | 61980241 | CF02 | Yugipedia | https://ms.yugipedia.com//8/81/ElzetteoftheWhiteForest-CF02-JP-OP.png |
| 천하독보의 대의적 | 24203749 | BETB | Yugipedia | https://ms.yugipedia.com//a/ac/TheGreatGallantBandit-BETB-JP-PScR.png |
| 엘리멘틀 사가 드리야드 | 50208444 | BETB | Yugipedia | https://ms.yugipedia.com//8/80/ElementalSagaDoriado-BETB-JP-PScR.png |
| 붉은 눈의 초월흑룡 | 17242022 | BETB | Yugipedia | https://ms.yugipedia.com//8/82/RedEyesBlackDragonExceed-BETB-EN-UR-1E-EA.png |
| CX 기망황룡 카오스 바리언 드래곤 | 79791695 | BETB | Yugipedia | https://ms.yugipedia.com//b/b7/CXyzHopeChaosBarianDragon-BETB-EN-UR-1E-EA.png |
| 툰 블랙 매지션 걸 | 90960358 | RV01-JP013 | Yugipedia | https://ms.yugipedia.com//e/e9/ToonDarkMagicianGirl-RV01-JP-ScR.png |
| 마린세스 그레이트 버블 리프 | 47910940 | RV02 | Yugipedia | https://ms.yugipedia.com//d/da/MarincessGreatBubbleReef-RV02-JP-ScR.png |
| 마린세스 아쿠아 아르고노트 | 20934852 | RV02 | Yugipedia | https://ms.yugipedia.com//7/7b/MarincessAquaArgonaut-RV02-JP-ScR.png |
| 고스트릭 페스티벌 | 35871958 | RV02 | Yugipedia | https://ms.yugipedia.com//b/bd/GhostrickFestival-RV02-JP-ScR.png |
| 진 궁극의 푸른 눈의 백룡 | 56532353 | MVB1 | Yugipedia | https://ms.yugipedia.com//d/d2/NeoBlueEyesUltimateDragon-MVB1-JP-UR-EA.png |
| 시작의 신 파라 | 82344137 | CORI-JP022 | 카드러시 | https://www.cardrush.jp/data/cardrush/product/CORI_OF_260424_1.jpg |
| 검은 혼돈의 마술사 블랙 카오스 | 44001993 | CORI-JP027 | 카드러시 | https://www.cardrush.jp/data/cardrush/product/CORI_OF_260424_2.jpg |
| 빛과 어둠의 전사 카오스 솔저 | 70405001 | CORI-JP028 | 카드러시 | https://www.cardrush.jp/data/cardrush/product/CORI_OF_260424_3.jpg |
| 혼돈의 삼환마 | 7894706 | CORI-JP029 | 카드러시 | https://www.cardrush.jp/data/cardrush/product/CORI_OF_260424_4.jpg |
| 도미나스 임펄스 | 40366667 | LOSP-JP020 | 카드러시 | https://www.cardrush.jp/data/cardrush/product/LOSP2_10.jpg |
| 데몬 소환 | 70781052 | VP26-JP001 | 카드러시 | https://www.cardrush.jp/data/cardrush/product/S__10100739.jpg |
| 푸른 눈의 툰 드래곤 | 53183600 | RV01-JP008 | 블루래빗 | https://www.rabbit-blue.com/data/nereid/product/RV01/008s.jpg |
| 언체인드쌍왕신 라이고우 | 29479265 | RV01-JP063 | 블루래빗 | https://www.rabbit-blue.com/data/nereid/product/RV01/063s.jpg |
| 언체인드소울킹 야마 | 24269961 | RV01-JP064 | 블루래빗 | https://www.rabbit-blue.com/data/nereid/product/RV01/064s.jpg |

새 오버프레임이 나오면 Yugipedia `Card Gallery:<영문 이름>`에서 `-EA` 파일(또는 그 상품의 스캔)을 확인해 `ImageSource.overframe`과 이 표에 한 줄씩 추가한다.

조사에 참고한 글:
- Yugipedia, Extended art: https://yugipedia.com/wiki/Extended_art
- Samurai Sword, LIMIT OVER COLLECTION 가이드: https://samuraiswordtokyo.com/ko/blogs/news/limit-over-collection-guide
- yugiohmeta, Chaos Origin 발표(오버프레임 비율): https://www.yugiohmeta.com/articles/news/2025/dec/chaos-origin-announced

## 그 밖

| 무엇 | 출처 |
|---|---|
| `Sources/YugiTokenBar/Usage/` 토큰 사용량 코드 | PokeTokenBar(MIT) https://github.com/chattymin/PokeTokenBar, 커밋 `de617e3`, 2026-11-03부터 독자 유지(변경점은 `Usage/NOTICE.md`) |
| `Resources/partner.png` 날개 크리보 스프라이트 | 사용자가 ChatGPT로 만든 팬 이미지(Konami 캐릭터라 MIT 대상 아님) |
| `Resources/AppIcon.icon` 앱 아이콘 | 사용자가 그린 "Yu-Gi" 손글씨(ChatGPT 이미지)를 Icon Composer로 만듦 |
| `Resources/card-back.jpg` 카드 뒷면 | Yugipedia [File:Back-KR.png](https://yugipedia.com/wiki/File:Back-KR.png)(한국판 실물 스캔 923×1351)에서 KONAMI·유희왕 로고를 지움(`tools/clean-card-back.py`) |
