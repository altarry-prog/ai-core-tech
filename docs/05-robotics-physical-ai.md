# 로봇·피지컬 AI

> 피지컬 AI: 화면 속이 아니라 현실 세계에서 몸(로봇)을 움직여 일하는 AI

## 1. Gemini Robotics 2 (Google DeepMind, 2026.7.30)

휴머노이드 로봇의 **발끝부터 손끝까지 몸 전체**를 조율하는 첫 모델 묶음으로 소개됐습니다. 이전 1.5판은 상체만 움직여 탁자 위 작업을 했습니다.

| 모델 | 역할 |
|---|---|
| Gemini Robotics 2 | VLA(시각-언어-행동) 모델. 보고 들은 것을 모터 명령으로 바꿈. 걷기, 쪼그려 앉기, 뻗기 |
| Gemini Robotics ER 2 | '몸으로 추론하는' 두뇌. 지시를 단계로 나누고 진행을 추적하며 여러 로봇의 협업을 조율 |
| Gemini Robotics On-Device 2 | 인터넷 없이 로봇 안에서 도는 경량 모델. 새 로봇 형태에 몇 시간 분량 데이터로 적응 |

- 손가락 다섯 개, 22자유도 로봇 손으로 매듭 묶기 같은 섬세한 작업을 시연했습니다(Apptronik Apollo 2).
- 한 모델은 Google AI Studio에서 무료로 시험해 볼 수 있습니다.
- 2026년 6월 한 달에만 체화(embodied) AI 기반 모델이 13개 이상 나왔습니다.

## 2. 업계 지형

| 구분 | 주요 기업 | 특징 |
|---|---|---|
| 휴머노이드 제조 | Figure(기업가치 390억 달러), 1X(100억), Apptronik(50억) | Figure는 자체 VLA 'Helix'로 Figure 03 구동 |
| 로봇 범용 두뇌 | Physical Intelligence(56억), Skild AI(45억) | 어떤 로봇에도 쓰는 범용 모델 지향 |
| 수직 통합 | Tesla | 칩·제어망을 직접 개발 |
| 공개 | Unitree | 연구용 모델 오픈소스 공개 |
| 개발 도구 | NVIDIA | 로봇 학습용 소프트웨어 제공 |

- 같은 날(2026.7.30) 미국 연방통신위원회(FCC)가 중국산 휴머노이드 로봇 수입을 금지했다는 보도가 있습니다(Forkast).
- Figure는 2026년 12월 22일 휴머노이드 400대가 집안일을 되풀이하며 배우는 실제 환경 강화학습 시설 'The Loop'를 공개했습니다(Unite.AI 보도).
- 케이엔알시스템은 두 팔로 600kg을 드는 2톤급 산업용 '슈퍼 휴머노이드' 시제품을 공개했습니다(2026.12.23, 회사 발표).
- Humanoid는 공장 작업 3종을 22만 2,000회 넘게 수행했다고 밝혔습니다(2026.12.23 보도, 성공률은 미공개).
- 레인보우로보틱스 RB-Y1이 미국 전쟁부의 조건부 승인을 받아 FCC 안보 위협 장비 목록에서 빠졌습니다(2026.12.23 현지 시간). FCC 최종 인증은 남아 있습니다.
- 중국 X-Humanoid는 바퀴형 휴머노이드 '톈이 3.0'을 공개하고 5년간 30억 위안 규모의 생태계 지원 계획을 밝혔습니다(2026.12.24, 회사 발표).
- Unitree는 휴머노이드 G1-D를 중국 자동차 시트 부품 업체의 생산라인에서 예비 시험했다고 밝혔습니다(2026.12.25 보도, 로봇 대수와 생산성 수치는 미공개).
- 베이징 로봇산업협회가 휴머노이드 지형 이동 시험과 로봇 배터리·충전기에 관한 단체표준 22건을 쓰기 시작했습니다(2026.12.23 발표, 초안 단계).
- 유비테크는 스스로 학습을 되풀이하는 틀 'Thinker-RSI'로 휴머노이드 Walker C1의 집어 옮기기 성공률이 6%에서 44%로 올랐다고 밝혔습니다(2026.12.20, 회사 발표, 소규모 시험).
- Light Origins는 처음 보는 로봇 팔 3종에서 추가 학습 없이 43.8% 성공했다는 조작 모델 'LightManip-0'를 공개했습니다(2026.12.24, 디지털 트윈 평가).
- SOOP은 방송을 촬영·송출하는 휴머노이드 '수퍼스'를 공개했습니다(2026.12.26). 당분간 공식 방송과 행사에만 씁니다.
- 폭스콘 계열사와 가와사키중공업이 대만에 AI 로봇 합작사를 세우는 양해각서를 맺었습니다(2026.12.22). 공장·병원용 반휴머노이드가 첫 목표입니다.
- 삼성·LG·현대차그룹이 CES 2027(2027년 1월 초)에서 휴머노이드를 공개할 예정입니다(2026.12.27 보도, 예고 단계).
- **전망**: 중국 CCID는 2026년 중국 휴머노이드 생산량이 10만 대를 넘을 것으로 추산했습니다(2026.12.27, CGTN 보도, 계산 방법 미공개).
- NVIDIA '슈퍼소닉'(2026.12.24 보도): 이동과 손작업을 합치고 범용 AI 에이전트가 지휘합니다. 실제 로봇 성공률은 탁자 위 물건 집기 94%, 문·서랍 열기 78%입니다(회사 발표, 재시도 두 번까지 허용).
- 나우로보틱스(2026.12.28): 국산 NPU로 VLA 모델을 돌리는 산업용 휴머노이드를 2027년 상용화하는 것이 목표입니다.
- 두산로보틱스(2026.12.28): 작업 조건을 스스로 정하는 연마 로봇 '에이전틱 샌딩'을 CES 2027에서 공개할 예정입니다.
- 액시보(2026.12.28 보도): 같은 기반을 쓰는 휴머노이드 5종 시제품을 공개했고, 연구용 '주니어'를 2027년 1월부터 팔 계획입니다.
- 중국 청두에서 60개 기업의 로봇 250여 대가 병원·주택가·공장 등 실제 현장에서 겨루는 첫 '지능형 로봇 응용 스킬 대전'이 열렸습니다(2026.12.29, 점수와 실패율은 미공개).
- 이모티브와 도넛 로보틱스는 뇌파로 움직이는 휴머노이드 '시나몬2'를 CES 2027에서 시연할 예정입니다(2026.12.28 발표).
- Dexmal DM1-Flash(2026.12.29 보도): 50억 매개변수 공개 로봇 모델(Apache 2.0). 추가 학습 없는 실제 로봇 시험 성공률은 62.92%, RoboChallenge Zero에서는 35.00%입니다(회사 발표).
- AGIBOT은 공연·매장용 휴머노이드 'NORA' 콘셉트를 공개했습니다(2026.12.29). 상용판은 2027년에 나올 것으로 예상합니다.
- 앤트그룹의 Robbyant가 로봇용 기반 모델을 개발하려고 60억 위안을 투자받았습니다(2026.12.29 발표). 투자자와 기업가치는 공개하지 않았습니다.
- 샤오미 Xiaomi-Robotics-2(2026.12.30): 공장에서 로봇 2대가 20시간 연속 상자 3,294개를 접었습니다. 형식을 정하지 않은 과제 48개의 평균 성공률은 54.2%입니다(회사 발표, 가중치 미공개).
- 로보티즈(2026.12.31): 휴머노이드 'AI 사피엔스'의 뒤공중돌기 영상을 공개했고, 연구용 'AIS-K1'을 2027년 2월부터 팔 계획입니다.
- 뉴로메카(2026.12.29): 흩어진 부품을 스스로 알아보고 집는 두 팔 휴머노이드 '에이르'를 CES 2027에서 공개할 예정입니다.
- 갤봇 Galbot-RUA(2027.1.1): 모의 환경 평가 RoboDojo의 에이전트 부문에서 성공률 95.65%로 1위라고 밝혔습니다. 빠른 방식에서는 평균 성공률이 90.8%로 낮아집니다(회사 발표).
- 테슬라 옵티머스 3세대(2026.12.31): 원격조종 없이 축구와 소파 운반을 한다는 영상을 공개했습니다. 제원·성공률·가격은 밝히지 않았고, 외부 기업 공급은 2027년 말쯤으로 예상합니다(회사 주장).
- 샤오펑(2027.1.2 보도): 휴머노이드 '아이언'을 2027년 1월부터 양산해 기업 고객에 먼저 공급합니다. 가격은 대당 30만 위안을 넘을 것으로 예상됩니다.
- CES 2027(2027.1.6 개막): 로봇 기업 793곳이 참가할 예정입니다(12월 24일 기준, 중국 237·미국 212·한국 145). LG전자 두 발 '클로이드', 어질리티 '디짓 5' 등이 처음 공개될 예정입니다.

## 3. 현실적인 평가

- 시연은 화려하지만 가정에 들어오기에는 아직 멀었다는 평가가 많습니다(The Next Web).
- 안전성과 실제 배치가 가장 큰 숙제입니다(AI Business).
- Robometrics(2026.12.31, 동료 심사 전 논문): 모의 환경의 휴머노이드에게 50가지 능력을 150개 과제로 시험했더니 최상위 모델도 54.0%에 그쳤습니다.

## 4. 월드 모델과의 연결

로봇은 현실에서 시행착오를 겪기 어렵기 때문에, AI가 만든 가상 세계(월드 모델)에서 먼저 연습합니다. Genie 4 발표 때 로봇이 가상 공간에서 계획을 검증한 뒤 현실에서 실행하는 시연이 함께 나왔습니다. → [03-game-culture/02-world-models.md](https://github.com/altarry-prog/ai-game-culture/blob/main/docs/02-world-models.md)

## 출처

- Google DeepMind, Gemini Robotics 2: https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/
- The Next Web: https://thenextweb.com/news/gemini-robotics-2-whole-body-humanoid-control
- The New Stack: https://thenewstack.io/gemini-robotics-2/
- eWeek (2026.8.3): https://www.eweek.com/news/google-gemini-ai-controls-humanoid-robots/
- TUN: https://www.tun.com/home/?p=39268
- Forkast: https://forkast.news/google-ships-the-first-ai-model-suite-that-controls-a-full-humanoid-from-feet-to-fingertips/
- ABI Research, 로봇 기반 모델 생태계: https://www.abiresearch.com/market-research/insight/7787527-robotics-foundation-models-early-ecosystem
- AI Business: https://aibusiness.com/robotics/google-deepmind-gemini-2-humanoid-model
- Unite.AI, Figure, 휴머노이드 400대로 실제 환경 강화학습 시설 'The Loop' 가동 (2026.12.22): https://www.unite.ai/figure-opens-400-robot-lab-for-real-world-reinforcement-learning/
- Interesting Engineering, 케이엔알시스템, 두 팔로 600kg을 드는 2톤급 '슈퍼 휴머노이드' 시제품 공개 (2026.12.23): https://interestingengineering.com/ai-robotics/knr-systems-super-humanoid-industrial-robot
- Interesting Engineering, Humanoid, 공장 작업 3종 22만 2,000회 수행 기록 공개 — 새 바퀴형 로봇은 2027년 1분기 예정 (2026.12.23): https://interestingengineering.com/ai-robotics/humanoid-robot-alpha-wheeled-2027
- 서울경제 영문판, 레인보우로보틱스 'RB-Y1', 미국 안보 심사 조건부 통과 (2026.12.24): https://en.sedaily.com/business/2026/12/24/samsung-opens-us-humanoid-path-as-rainbow-robotics-clears
- Yahoo Finance (회사 보도자료), 중국 X-Humanoid, 바퀴형 휴머노이드 '톈이 3.0' 공개 — 생태계에 5년간 30억 위안 투자 계획 (2026.12.24): https://finance.yahoo.com/technology/ai/articles/2026-x-humanoid-global-ecosystem-081200517.html
- AI Brief, Unitree, 휴머노이드 G1-D를 중국 자동차 시트 부품 생산라인에서 시험 (2026.12.25): https://dailyaibrief.com/news/unitree-g1-d-humanoids-car-parts-production-line-QXyjGK20
- AI Brief, 베이징 로봇산업협회, 휴머노이드 지형 이동 시험·로봇 배터리 단체표준 22건 작성 시작 (2026.12.23): https://dailyaibrief.com/news/beijing-robotics-22-standards-humanoid-terrain-batteries-YyoAFMNX
- QbitAI, 유비테크 Thinker-RSI (2026.12.20): https://www.qbitai.com/2026/12/518015.html
- RobotToday 주간 정리, LightManip-0 (2026.12.24): https://robottoday.com/article/robottoday-weekly-december-21-25-2026
- 바이라인네트워크, SOOP, 방송을 찍고 후원에 춤으로 답하는 휴머노이드 '수퍼스' 공개 (2026.12.26): https://byline.network/2026/12/26-671/
- 포커스타이완, 폭스콘·가와사키 AI 로봇 합작사 (2026.12.22): https://focustaiwan.tw/sci-tech/202612220021
- 코리아헤럴드, CES 2027 휴머노이드 예고 (2026.12.27): https://www.koreaherald.com/article/10980937
- CGTN, 중국 휴머노이드 생산 추산 (2026.12.27): https://news.cgtn.com/news/2026-12-27/China-s-humanoid-robot-output-set-to-exceed-100-000-units-in-2026-1Td9TOiYorm/p.html
- AI타임스, NVIDIA 슈퍼소닉 (2026.12.24): https://www.aitimes.com/news/articleView.html?idxno=218832
- 아시아경제, 나우로보틱스 (2026.12.28): https://view.asiae.co.kr/article/2026122809222510843
- 디지털데일리, 두산로보틱스 에이전틱 샌딩 (2026.12.28): https://www.ddaily.co.kr/page/view/2026122808582428807
- 로봇신문, 액시보 휴머노이드 5종 (2026.12.28): https://www.irobotnews.com/news/articleView.html?idxno=50285
- 로봇신문, 중국 로봇 스킬 대전 (2026.12.29): https://www.irobotnews.com/news/articleView.html?idxno=50338
- 로봇신문, 뇌파 조종 휴머노이드 (2026.12.28): https://www.irobotnews.com/news/articleView.html?idxno=50327
- MLQ.ai, DM1-Flash (2026.12.29): https://mlq.ai/news/dexmal-open-sources-5b-robot-model-dm1-flash-under-apache-20-license/
- Ubergizmo, AGIBOT NORA (2026.12.29): https://www.ubergizmo.com/2026/12/agibot-nora/
- Ultrathink, Robbyant 투자 유치 (2026.12.29): https://ultrathink.ai/news/robbyant-6-billion-yuan-series-a-robot-ai
- Pandaily, Xiaomi-Robotics-2 (2026.12.30): https://pandaily.com/xiaomi-robotics-2-embodied-model-20-hour-factory-run
- 뉴스핌, 로보티즈 AI 사피엔스 (2026.12.31): https://www.newspim.com/news/view/20261231000096
- 지디넷코리아, 뉴로메카 에이르 (2026.12.29): https://zdnet.co.kr/view/?no=20261229151640
- Pandaily, Galbot-RUA (2027.1.1): https://pandaily.com/galbot-rua-robodojo-agent-track-top-success-rate
- TeslAnt, 테슬라 옵티머스 3세대 (2026.12.31): https://teslant.com/en/news/tesla-optimus-gen-3-unveiled-video-football-sofa-autonomous-no-price-no-sale-date-2026-12
- arXiv, Robometrics (2026.12.31): https://arxiv.org/abs/2612.50307
- 지디넷코리아, 샤오펑 아이언 양산 (2027.1.2): https://zdnet.co.kr/view/?no=20261231154546
- 서울경제 영문판, CES 2027 로봇 기업 (2027.1.2): https://en.sedaily.com/business/2027/01/02/korea-us-china-robot-makers-clash-at-ces-2027-next-week

## 업데이트 기록

- 2026-12-18: 최초 작성
- 2026-12-23: Figure 'The Loop' 추가
- 2026-12-24: 슈퍼 휴머노이드 시제품, Humanoid 작업 기록 추가
- 2026-12-25: 레인보우로보틱스 미국 심사 통과, X-Humanoid 톈이 3.0 추가
- 2026-12-26: Unitree G1-D 공장 시험, 베이징 로봇 단체표준 추가
- 2026-12-27: 유비테크 Thinker-RSI, LightManip-0 추가 / 오후: SOOP 수퍼스 추가
- 2026-12-28: 폭스콘·가와사키 합작사, CES 2027 예고, 중국 휴머노이드 생산 추산 추가
- 2026-12-29: NVIDIA 슈퍼소닉, 나우로보틱스, 두산로보틱스, 액시보 추가
- 2026-12-30: 중국 로봇 스킬 대전, 뇌파 조종 휴머노이드 시연 예고 추가 / 오후: DM1-Flash, AGIBOT NORA 추가
- 2026-12-31: Robbyant 투자 유치 추가 / 오후: Xiaomi-Robotics-2, 로보티즈 AI 사피엔스 추가
- 2027-01-01: 뉴로메카 '에이르' 추가 / 오후: Galbot-RUA 추가 / 저녁: 테슬라 옵티머스 3세대 추가
- 2027-01-02: Robometrics 추가 / 오후: 샤오펑 '아이언' 양산 추가 / 밤: CES 2027 로봇 기업 현황 추가
