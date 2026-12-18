# 수집 규칙 (AGENTS.md)

이 파일은 이 저장소를 매일 갱신하는 AI 수집기가 읽는 작업 규칙입니다. 사람이 고쳐도 됩니다.

## 저장소 주제

**AI 핵심 기술 아카이브** — 최신 AI 모델, 에이전트, 멀티모달·영상, 로봇, 작동 원리를 매일 모아 정리합니다.

수집 범위: 프런티어 모델 출시, 오픈 웨이트 모델, 에이전트·컴퓨터 사용, MCP 등 표준, 멀티모달·영상·음성, 로봇·피지컬 AI, 주요 벤치마크와 지표

## 매일 할 일 (한국 시간 기준 날짜)

1. **수집**: 아래 '확인할 출처'와 웹 검색으로 지난 24~48시간의 새 소식을 찾는다. 오늘 날짜를 넣어 검색한다.
2. **중복 거르기**: `data/items.jsonl`의 url과 제목을 보고 이미 있는 소식은 뺀다. 같은 사건의 다른 기사는 출처를 합친다.
3. **목록 추가**: 새 소식마다 `data/items.jsonl`에 한 줄씩 추가한다.
   - 형식: `{"date":"YYYY-MM-DD","title":"한국어 제목","category":"분류","url":"원문 링크","source":"출처 이름","summary":"한국어 1~2문장","added":"수집한 날"}`
   - date는 원문 발표일, added는 수집한 날
   - 분류는 다음 중 하나: 모델, 오픈모델, 에이전트, 표준, 멀티모달, 로봇, 지표
4. **오늘의 소식 작성**: `news/YYYY/MM/YYYY-MM-DD.md`를 만든다. 형식은 `news/TEMPLATE.md`를 따른다. 새 소식이 없으면 "새 소식 없음"이라고 짧게 쓴다.
5. **정리 문서 갱신**: 중요한 소식(새 모델·정책·사례 등)은 `docs/` 안 맞는 문서의 표나 목록에 반영하고, 그 문서 맨 아래 '업데이트 기록'에 날짜를 적는다.
6. **README 갱신**: README의 '최근 소식' 구역(`<!-- LATEST:START -->`와 `<!-- LATEST:END -->` 사이)을 최근 7일 소식 최대 10개로 바꾼다. '마지막 갱신' 날짜도 바꾼다.
7. **월요일이면 주간 보고서**: `reports/weekly/YYYY-Www.md`(ISO 주차)를 `reports/TEMPLATE.md` 형식으로 만들고, README의 '주간 보고서' 목록에 링크를 추가한다.
8. **커밋**: 직접 하지 않는다. GitHub Actions 워크플로(`.github/workflows/daily-collect.yml`)가 `daily: YYYY-MM-DD 소식 N건` 메시지로 커밋·푸시한다.

## 품질 원칙

- 공식 발표(기업·기관 보도자료, 학술지)를 우선한다. 언론 보도는 출처를 밝힌다.
- 소문·유출·추측은 넣지 않는다. 전망은 "전망"이라고 표시한다.
- 원문 문장을 길게 베끼지 않는다. 요약은 자기 말로 1~2문장. 직접 인용은 15단어 미만, 출처당 한 번까지.
- 모든 항목에 날짜와 원문 링크를 붙인다.
- 숫자(점수·가격)는 원문 그대로, 기준 날짜와 함께 쓴다.
- 개인정보, 사람 사진은 넣지 않는다.

## 확인할 출처

- [Anthropic 뉴스](https://www.anthropic.com/news)
- [OpenAI 모델 릴리스 노트](https://help.openai.com/en/articles/9624314-model-release-notes)
- [Google 블로그 (Gemini)](https://blog.google/innovation-and-ai/models-and-research/)
- [Google DeepMind 블로그](https://deepmind.google/blog/)
- [Meta AI 블로그](https://ai.meta.com/blog/)
- [Hugging Face 인기 모델](https://huggingface.co/models?sort=trending)
- [MCP 블로그](https://blog.modelcontextprotocol.io/)
- [Agentic AI Foundation](https://aaif.io/)
- [Stanford HAI](https://hai.stanford.edu/news)
- [Artificial Analysis](https://artificialanalysis.ai/)
- [TechCrunch AI](https://techcrunch.com/category/artificial-intelligence/)
- [MIT Technology Review AI](https://www.technologyreview.com/topic/artificial-intelligence/)
- [지디넷코리아 AI](https://zdnet.co.kr/)

## 폴더 구조

```
README.md              첫 화면 (최근 소식, 문서 목록, 주간 보고서 목록)
AGENTS.md              이 수집 규칙
docs/                  주제별 정리 문서 (계속 다듬음)
news/YYYY/MM/          매일 소식
reports/weekly/        주간 보고서 (월요일)
data/items.jsonl       전체 소식 목록 (한 줄에 한 건)
_config.yml            웹페이지(GitHub Pages) 설정
```
