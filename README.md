# 어상경 포트폴리오 사이트

마케팅 콘텐츠 디자이너 직무에 지원하려고 만든 개인 포트폴리오 사이트입니다. 1차·2차 프로젝트를 케이스 2개로 정리했습니다.

- 배포 주소: https://eosangkyung-jpg.github.io/portfolio/
- 케이스 1: [DIVE](https://eosangkyung-jpg.github.io/portfolio/cases/dive.html) (개인, A/B 테스트로 고친 미술 해설 웹)
- 케이스 2: [LAST ONE](https://eosangkyung-jpg.github.io/portfolio/cases/last-one.html) (팀, 생성형 AI로 만든 그림과 디자인 규칙)

## 만든 방법
- HTML과 CSS만 썼습니다. 빌드 과정이 없고, GitHub Pages로 배포합니다.
- 글은 [brand.md](brand.md), 디자인은 [DESIGN.md](DESIGN.md)를 먼저 쓰고 그 규칙대로 만들었습니다.
- 공고 3개와 내 자료를 비교한 [역량매트릭스_어상경.md](역량매트릭스_어상경.md)에서 첫 화면의 대표 역량 3개를 골랐습니다.
- 화면을 바꿀 때마다 1440px과 390px 스크린샷을 찍어 확인했습니다. 스크린샷은 [docs/screenshots/](docs/screenshots/)에 있습니다 (v1 처음, v2·v3 고친 뒤).

## 내 컴퓨터에서 보기
```bash
git clone https://github.com/eosangkyung-jpg/portfolio.git
cd portfolio
python -m http.server 8000
```
브라우저에서 `http://localhost:8000` 을 엽니다.

## 폴더
```
index.html            첫 화면, 프로젝트 카드 3칸, 소개, 연락
cases/dive.html       케이스 1
cases/last-one.html   케이스 2
css/style.css         스타일 (색 3개, 글꼴 2개)
assets/               케이스에 쓴 화면 캡처와 그림
brand.md              글 규칙
DESIGN.md             디자인 규칙
CLAUDE.md             AI 작업 규칙
prompts/              AI에게 쓴 프롬프트 원문
docs/위임로그/어상경.md  AI에게 맡긴 일과 결과 기록
docs/screenshots/     화면 점검 스크린샷
```
원본 자료(공고, 1차·2차 발표 자료, 캡처)가 든 `materials/` 폴더는 올리지 않았습니다.

## AI 사용 지도

| 부분 | 만든 도구 | 쓴 프롬프트·스킬 | 사람이 결정한 것 |
|---|---|---|---|
| 자료 모으기 | Claude Code | [prompts/00_준비.md](prompts/00_준비.md) | 2차 발표 자료와 영상을 직접 내려받아 넣음 |
| 역량 매트릭스 | Claude Code, 웹 검색 | [prompts/01_나를_정의.md](prompts/01_나를_정의.md) | 타겟 직무를 마케팅 콘텐츠 디자이너로 정함 |
| 첫 화면 | Claude Code | [prompts/02_사이트.md](prompts/02_사이트.md) | 한 줄 소개와 디자인 방향을 AI 추천안으로 진행하도록 맡김 |
| 디자인 규칙 | Claude Code | [prompts/01_나를_정의.md](prompts/01_나를_정의.md) | 위와 같음 |
| 케이스 글 | Claude Code | [prompts/02_사이트.md](prompts/02_사이트.md) | 1차·2차 때 내가 내린 결정과 기록이 글의 재료 |
| 실무 경력과 소개 | Claude Code | [prompts/05_경력.md](prompts/05_경력.md) | 질문 30개에 직접 답함. 직함 표기와 경력을 소구하는 방향을 정함 |
| 화면 점검 | Claude Code, Playwright | [prompts/02_사이트.md](prompts/02_사이트.md) | |

자세한 기록은 [docs/위임로그/어상경.md](docs/위임로그/어상경.md)에 있습니다.

## 지킨 것
- 숫자는 1차·2차 프로젝트 기록에 있는 것만 썼습니다. 실무 경력(인하우스 2년)은 제가 직접 말한 사실만 글로 적었고, 가지고 있지 않은 성과 숫자와 작업물 이미지는 넣지 않았습니다.
- 팀 프로젝트(LAST ONE)는 내가 한 일과 팀이 한 일을 나눠 적었습니다.
- 키, 토큰, 개인정보를 넣지 않았습니다.
