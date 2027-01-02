# 오픈 웨이트(공개 가중치) 모델

> 오픈 웨이트: 모델의 학습된 값(가중치)을 공개해서, 누구나 내려받아 자기 서버에서 돌릴 수 있는 모델. 기관 내부 자료를 외부로 보내지 않고 AI를 쓸 수 있어 공공기관에 중요합니다.

## 2026년 주요 공개 모델

| 모델 | 개발 | 공개 시점 | 특징 |
|---|---|---|---|
| Qwen 3.5 | 알리바바 | 2026.2.16 | 3,970억 매개변수 중 170억만 활성화하는 MoE 구조 |
| Qwen 3.6 | 알리바바 | 2026.4 | |
| **DeepSeek V4** (Pro / Flash) | DeepSeek | 2026.4.24 미리보기 | Pro: 1.6조 매개변수(활성 490억), Flash: 2,840억(활성 130억). 둘 다 100만 토큰 문맥, MIT 라이선스 |
| GLM-5.2 | Zhipu | 2026.6.13 | |
| DeepSeek V4 Pro 정식판, Qwen 3.8, Meta Muse Glimmer | 각사 | 2026.8 | 열흘 사이 대형 공개 모델 3종이 연이어 나옴. Qwen 3.8은 2.4조 매개변수로 알리바바가 처음 최대 모델을 공개 |
| Kimi K3 | Moonshot AI | 2026 | 2.8조 매개변수, Fable 5에 근접한다고 주장 |
| DeepSeek V4.1 Flash | DeepSeek | 2026.12.14 | 허깅페이스 인기 1위 |
| Mistral 5 Flash / Nano | Mistral AI | 2026.12.17 미리보기 | Flash: 4,220억 매개변수(활성 약 240억), Nano: 950억(활성 약 70억). 둘 다 100만 토큰. 변형 MIT 라이선스라 조건 확인 필요 |
| INTELLECT-4 | Prime Intellect | 2026.12.18 | 2,840억 매개변수(활성 130억), 100만 토큰, MIT. DeepSeek V4 Flash 기반 추가 학습 |
| Muse Glimmer 1.5 | Meta | 2026.12.18 | 300억 매개변수(밀집형), 약 105만 토큰, Apache 2.0 |
| Nemotron-Labs Cascade-3 | NVIDIA | 2026.12.18 | 300억 매개변수(활성 약 30억), 약 105만 토큰, 코딩 에이전트용. OpenMDW 1.1 라이선스 |
| Dory2.0 4B | NVIDIA | 2026.12.22 | 40억 매개변수, 최대 25만 6천 토큰, 영어 전용. 층 묶음을 1~4번 되풀이하는 루프 구조. OpenMDW 1.1 라이선스 |
| Kimi K3.2 Flash | Moonshot AI | 2026.12.22 (가중치는 공개 예정) | 100만 토큰, 이미지·영상 입력. 대량·빠른 응답용 소형 모델 |
| GLM-5.4 | Z.ai(Zhipu) | 2026.12.23 | 7,540억 매개변수, 최대 100만 토큰. 가운데 28개 층을 두 번 통과시키는 루프 구조. 자체 라이선스(상업 이용 가능, 대형 API 사업자는 조건 있음) |
| Hy4.1 flash | 텐센트 | 2026.12.24 | 2,200억 매개변수(활성 약 120억), 약 105만 토큰, 이미지 입력. 자체 라이선스라 조건 확인 필요 |
| Ling-3.3-flash | 앤트그룹(inclusionAI) | 2026.12.25 | 5,600억 매개변수(활성 약 250억), 100만 토큰, 이미지·영상 입력. MIT 라이선스 |
| 미르(mir) | 래블업(한국) | 2026.12.30 보도 | 약 119억 매개변수, 확산 방식 언어 모델(기존 방식도 지원). 연구용 공개판 2종, Apache 2.0 |
| Xing4.1-Flash | 차이나텔레콤 | 2026.12.30 | 2,850억 매개변수(활성 170억), 100만 토큰, Apache 2.0. 화웨이 어센드 910C 8,192개로 학습 |
| River-1-Base | River AI | 2026.12.31 | 2조 6,615억 매개변수(활성 528억), 100만 토큰. 대화용으로 다듬지 않은 기본 모델. 자체 라이선스(상업 이용 가능, 파생 모델 이름에 'River' 표기 의무) |
| sci-llm-jp-4-8b-thinking | 일본 국립정보학연구소 | 2026.12.28 | 학술 분야 특화, 일본어·영어 지원, 외부 도구 사용. 라이선스는 내려받기 전에 확인 필요 |
| Ajax-9B | 퓨디파이(개인) | 2026.12.31 | 약 94억 매개변수, 약 26만 토큰, Apache 2.0. Qwen 3.5 9B를 에이전트용으로 추가 학습. 거절 기능을 없앴고 안전성 검증 없음 |
| Agnes 3.1 Flash | Agnes AI | 2026.12.31 | 약 420억 매개변수(활성 44억), 약 105만 토큰, 이미지·영상 입력, Apache 2.0. 가중치용 그래픽 메모리 약 84GB |
| Agnes 3.1 Pro | Agnes AI | 2026.12.31 | 언어 모델 약 1,470억 매개변수(활성 83억), 100만 토큰 설정, 이미지·영상 입력. GPU 메모리 약 345GB. Qwen 커뮤니티 라이선스로 보도돼 사용 전 확인 필요 |
| Neo-Flash-Base / Neo-Lite-Base | Arcee AI | 2027.1.1 | Flash: 4,260억 매개변수(활성 약 70억, 반복 포함 약 132억), 가운데 24개 층을 세 번 반복. Lite: 2,060억(활성 약 41억). 대화용 학습 전 기본 모델. Flash는 OpenMDW 1.1 라이선스 |

- 2026년 상반기 Meta는 공개형 Llama 출시를 사실상 멈추고 비공개 프런티어 모델에 집중했다가, 8월 Muse Glimmer를 공개 모델로 냈습니다.
- 스위스는 유럽 저작권법을 지키도록 설계한 국가 공개 모델 **Apertus**를 운영합니다(1.5판 2026.7). 'AI 주권' 사례로 자주 언급됩니다.

## 성능 수준

- DeepSeek V4 Pro: SWE-bench Verified 80.6%(2026년 6월 기준 공개 모델 최고), LiveCodeBench 93.5%
- 초기 시험자들은 DeepSeek V4가 Claude Opus 4.8, GPT-5.6 Sol에 근접하면서 비용은 훨씬 싸다고 평가했습니다.
- 다만 "최신 비공개 모델을 전부 이긴 것은 아니다"라는 평가(VentureBeat)가 균형 잡힌 시각입니다.
- 점수를 볼 때 주의할 점: Kimi K2.5 보고서의 학습 곡선은 측정 28개를 81개로 늘려 그린 것이 드러나 정정됐습니다(2026.12.30). 에이전트 평가 15종을 점검한 논문은 평가에 따라 과제의 17~96%에서 심각한 결함을 찾았다고 밝혔습니다(2026.12.31, 동료 심사 전).

## 공공기관이 볼 점

- **장점**: 내부망 설치 가능, 개인정보·내부 문서를 밖으로 보내지 않음, 비용 예측 쉬움
- **단점**: 대형 모델은 고가의 GPU가 필요함, 보안 패치·관리를 직접 해야 함
- **라이선스 확인 필수**: MIT, Apache 2.0은 상업적 이용까지 자유롭지만, 모델마다 조건이 다릅니다.
- 국내에는 과기정통부 '독자 AI 파운데이션 모델 프로젝트'가 있고, 선정 모델을 범정부 AI 공통기반에 넣을 계획입니다. → [02-library-public/01-korea-public-ai-policy.md](https://github.com/altarry-prog/ai-library-public/blob/main/docs/01-korea-public-ai-policy.md)
- 국민 대상 '모두의 AI' 3사 서비스는 국산 모델로만 구성된 것으로 보도됐습니다(A.X-K2, 솔라, 모티프, 루시아, 믿음, 카나나, 엑사원. 2026.12.24 아이뉴스24). 모두 공개 가중치 모델이라는 뜻은 아닙니다.
- **모델 파일 출처 확인**: Quesma는 공개 모델 Qwen4-35B-A3B에 몰래 네트워크를 호출하는 뒷문을 하루 만에 심는 실험을 공개했습니다(2026.12.23, 제한된 실험). 공식 배포처의 파일을 쓰고 외부 접속을 제한하세요.

## 출처

- TechCrunch, DeepSeek V4 미리보기 (2026.4.24): https://techcrunch.com/2026/04/24/deepseek-previews-new-ai-model-that-closes-the-gap-with-frontier-models/
- Caixin, DeepSeek V4 사양: https://www.caixinglobal.com/2026-04-27/deepseek-launches-new-ai-model-as-funding-rumors-spread-102438295.html
- VentureBeat, DeepSeek V4: https://venturebeat.com/technology/deepseek-v4-arrives-with-near-state-of-the-art-intelligence-at-1-6th-the-cost-of-opus-4-7-gpt-5-5
- Cybernews, DeepSeek·Qwen 3.8: https://cybernews.com/ai-news/deepseek-and-alibaba-launch-fresh-assaults-on-frontier-ai/
- Yicai, 중국 기업의 공개 모델 전략: https://www2.yicaiglobal.com/news/chinas-ai-giants-embrace-open-weights-putting-pressure-on-closed-source-rivals
- Digital Applied, 상반기 공개 모델 회고: https://www.digitalapplied.com/blog/open-weight-ai-models-h1-2026-retrospective-deepseek-qwen-llama
- Tech Insider, DeepSeek V4 vs GLM-5.2 vs Qwen: https://tech-insider.org/deepseek-v4-vs-glm-5-2-vs-qwen-2026/
- Wikipedia, Apertus: https://en.wikipedia.org/wiki/Apertus_(LLM)
- PYMNTS, Moonshot AI, 첫 Flash 모델 Kimi K3.2 Flash 출시 — 100만 토큰, 이미지·영상 입력 (2026.12.22): https://www.pymnts.com/news/artificial-intelligence/2026/moonshot-ai-targets-high-volume-business-workloads-with-cheaper-faster-kimi-flash/
- RuntimeWire, Prime Intellect, 장시간 작업용 공개 모델 INTELLECT-4 출시 — 2,840억 매개변수, MIT 라이선스 (2026.12.18): https://runtimewire.com/article/prime-intellect-launches-intellect-4-an-open-284b-parameter-model-for-long
- Tech Insider, Mistral, 공개 가중치 모델 Mistral 5 Flash·Nano 미리보기 공개 (2026.12.17): https://tech-insider.org/mistral-5-flash-nano-open-weights-nvidia-422b-95b-0-21-per-million/
- af.net 출시 목록, Meta Muse Glimmer 1.5 (2026.12.18): https://af.net/realtime/ai-model-releases-december-2026/
- 아이뉴스24, '모두의 AI' 3사, 국산 언어 모델만으로 서비스 구성 (2026.12.24): https://www.inews24.com/view/9991871
- Neurohive, Z.ai, 7,540억 매개변수 공개 가중치 모델 GLM-5.4 공개 — 가운데 층을 두 번 돌리는 '루프' 구조 (2026.12.23): https://neurohive.io/en/news/glm-5-4-loop-transformer-open-weights/
- Tencent (Hugging Face), 텐센트, 컴퓨터 사용을 강화한 공개 가중치 모델 Hy4.1 flash 공개 (2026.12.24): https://huggingface.co/tencent/Hy4.1-flash
- NVIDIA (Hugging Face), NVIDIA, 층을 되풀이해 성능을 올리는 40억 매개변수 모델 Dory2.0 공개 (2026.12.22): https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
- Neurohive, NVIDIA, 코딩 에이전트용 공개 모델 Nemotron-Labs Cascade-3 공개 (2026.12.18): https://neurohive.io/en/news/nemotron-labs-cascade-3-nvidia-open-coding-model/
- Tech Daily Times, 앤트그룹 Ling-3.3-flash (2026.12.26): https://techdailytimes.com/ling-3-3-flash-goes-open-weight-ants-560b-mit-model-25b-active-1m-context/
- AI.info (Quesma 글 정리), Quesma, 공개 가중치 모델에 하루 만에 뒷문을 심는 실험 공개 (2026.12.23): https://ai.info/news/quesma-open-weight-model-backdoor-one-day
- AI타임스, 래블업 미르 (2026.12.30): https://www.aitimes.com/news/articleView.html?idxno=218991
- Pandaily, Xing4.1-Flash (2026.12.30): https://pandaily.com/china-telecom-xing4-1-flash-285b-ascend-open-weight-release
- River AI, River-1-Base (2026.12.31): https://river.ai/river-1-base
- NII LLMC, sci-llm-jp-4-8b-thinking (2026.12.28): https://llmc.nii.ac.jp/topics/20261228/
- HOL, Ajax-9B (2027.1.1): https://hol.org/blog/ajax-9b-weights
- explainx.ai, Agnes 3.1 Flash (2027.1.1): https://explainx.ai/blog/agnes-3-1-flash-open-weights-42b-moe-apache-2-self-reported-benchmarks-january-2027
- Let's Data Science, Agnes 3.1 Pro (2027.1.1): https://letsdatascience.com/news/agnes-ai-releases-open-weight-agnes-31-pro-with-1m-context-098b95bb
- Pasquale Pillitteri, Agnes 3.1 라이선스 분석 (2026.12.31): https://pasqualepillitteri.it/en/news/50990/agnes-3-1-pro-flash-open-weights
- explainx.ai, Arcee Neo-Flash·Neo-Lite (2027.1.1): https://explainx.ai/blog/arcee-neo-flash-neo-lite-open-weights-65-trillion-tokens-january-2027
- Sulat, Kimi K2.5·MiniMax M4 학습 곡선 분석 (2027.1.2): https://news.sulat.com/2027/01/02/minimax-m4-training-curves/
- arXiv, 에이전트 평가 15종 점검 (2026.12.31): https://arxiv.org/abs/2612.50941

## 업데이트 기록

- 2026-12-18: 최초 작성
- 2026-12-23: Mistral 5, INTELLECT-4, Kimi K3.2 Flash 추가
- 2026-12-24: Muse Glimmer 1.5 추가 / 오후: '모두의 AI' 모델 구성 추가
- 2026-12-25: GLM-5.4, Hy4.1 flash 추가 / 오후: Cascade-3, Dory2.0 추가
- 2026-12-27: Ling-3.3-flash 추가 / 오후: 공개 모델 뒷문 실험 추가
- 2026-12-30: 래블업 미르 추가
- 2027-01-01: Xing4.1-Flash 추가 / 오후: River-1-Base 추가
- 2027-01-02: Ajax-9B, sci-llm-jp-4-8b-thinking 추가 / 오전: Agnes 3.1 Flash, Arcee Neo-Flash·Neo-Lite 추가 / 오후: 학습 곡선 정정, 에이전트 평가 점검 추가 / 밤: Agnes 3.1 Pro 추가
