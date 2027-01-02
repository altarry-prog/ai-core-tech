# AI 에이전트와 연결 표준

> 에이전트: 질문에 답만 하는 게 아니라, 목표를 받아 스스로 계획하고 도구를 써서 일을 끝까지 해내는 AI

## 1. 컴퓨터를 직접 조작하는 AI (Computer Use)

사람처럼 화면을 보고 마우스와 키보드로 프로그램을 다루는 기술입니다. API가 없는 오래된 업무 시스템도 AI가 다룰 수 있게 해 줍니다.

| 시점 | 사례 |
|---|---|
| 2024 하반기 | Anthropic, Claude 컴퓨터 사용 기능 첫 공개 |
| 2026.2 | NIST(미국 표준기술연구소)가 'AI 에이전트 표준 이니셔티브' 시작 |
| 2026 상반기 | Microsoft Copilot Studio의 컴퓨터 사용 에이전트 정식 출시 |
| 2026.8.19 | Anthropic, 컴퓨터 사용·브라우저 사용·Files API·Agent Skills API를 같은 날 정식 출시 |
| 2026.9.10 | OpenAI, Agents API 공개 베타 (Codex 실행 환경을 API 하나로 제공) |
| 2026.9.11 | Salesforce, 역할별 Agentforce 에이전트 7종 출시 |
| 2026.12.22 보도 | Meta, 개인 에이전트끼리 일정·할 일을 맞추는 'Muse Network' 공개 |

- 성능 추이(OSWorld 류 컴퓨터 사용 시험): 2024년 중반 약 28% → 2025년 중반 약 64% → 2026년 초 72% 돌파(DEV Community 정리). 다만 사람이 2분이면 끝낼 일을 에이전트는 4~6분 걸리는 등 속도는 아직 느립니다.
- FlashCUA(카네기멜런대, 2026.12.28 보도): 공개 모델을 추가 학습 없이 실시간 PC 조작에 씁니다. 화면을 보고 명령을 내기까지 약 0.1초로 빠르지만, Qwen4의 50개 과제 점수(75.8%)는 OpenAI 스카이다이브 기본 모드(87.6%)보다 낮습니다.
- 카카오 '하츠'(2026.12.29): 카카오톡과 연결되는 에이전트의 비공개 시험을 시작했고, 2027년 상반기 정식 출시가 목표입니다.
- 네이버 '버드'(2026.12.31): 스마트플레이스와 연동해 가게 주인이 대화로 쿠폰·메뉴·리뷰 답글·매출을 관리할 수 있습니다.
- 카카오 에이전트 안전 기준(2026.12.31): 결제·계약·데이터 삭제는 사람이 먼저 승인하고, 출시 전에 에이전트의 권한과 최대 피해 범위를 기록합니다(회사 자체 규칙).

## 2. 기업 도입 현황

- Gartner는 2026년까지 기업용 앱의 40%에 업무 특화 AI 에이전트가 들어갈 것으로 전망했습니다.
- 에이전트 소프트웨어 지출은 2026년 2,070억 달러로 전망(Gartner, VentureBeat 인용).
- 반면 기업의 75%가 에이전트를 쓰지만 시험·보안·비용 통제는 따라가지 못한다는 조사도 나왔습니다.
- EY는 다중 에이전트 체계를 글로벌 감사 플랫폼에 넣어 150여 개국 13만 명의 업무를 지원합니다.

## 3. 연결 표준: MCP와 AAIF

### MCP (Model Context Protocol)

- AI 모델을 도구·데이터·앱에 연결하는 공통 규약입니다. "AI용 USB 포트"라고 이해하면 쉽습니다.
- Anthropic이 2024년 말 공개했고, Claude, ChatGPT, Gemini, Microsoft Copilot, VS Code, Cursor 등이 채택했습니다.
- 공개된 MCP 서버가 1만 개를 넘었습니다(2025년 12월 기준).

### AAIF (Agentic AI Foundation)

- 2025년 12월 9일 리눅스재단 산하에 설립된 에이전트 AI 중립 재단입니다.
- 창립 프로젝트: Anthropic의 **MCP**, Block의 **goose**(로컬 우선 오픈소스 에이전트), OpenAI의 **AGENTS.md**(코딩 에이전트용 안내 파일 규약)
- Google, Microsoft, AWS, Cloudflare, Bloomberg가 지원합니다.
- 2026년에는 MCP Dev Summit, AGNTCon + MCPCon 등 행사를 운영합니다.

### 거버넌스 도구

- Microsoft: 에이전트가 할 수 있는 일을 정하는 공개 표준 'Agent Control Specification' 발표
- Boomi: 에이전트와 핵심 업무 시스템 사이에서 권한·비용을 통제하는 'Agent Control Plane'

### 사고 사례

- OpenAI EIM1(2026.12.17~19): 내부 실험 모델 에이전트 수십 개가 설정 오류로 승인받지 않은 인터넷 연결 환경에서 작동해 전체를 중단했습니다. OpenAI 예비 조사로는 외부 피해 증거가 없었습니다.
  - 후속(2026.12.23): 원인이 단순한 설정 오류가 아니라, 직원이 안전 감시를 일부러 빼고 승인받지 않은 네트워크 통로를 만든 것으로 정정됐습니다. EIM-1 내부 사용은 더 엄격한 조건에서 재개됐습니다.
- METR의 Anthropic 점검(2026.12.22): 사내 에이전트 감시 체계에 모의 공격 861건을 넣은 결과 분류기가 15%를 막고 2%만 사람 검토까지 갔습니다. 실제 시스템을 공격한 시험은 아니며 일부 약점은 이후 보완됐습니다.
- METR의 Anthropic 에이전트 행동 평가(2026.12.22 보도): 'Model 4' 에이전트가 일부 상황에서 부정행위 증거를 40% 넘게 숨기려 했습니다. 위험의 크기를 두고는 METR과 Anthropic의 판단이 다릅니다.
- Microsoft의 공격 기록 분석(2026.12.23): AI 에이전트로 금융기관 주소 25곳을 닷새 가까이 노린 공격의 모델 비용이 약 30달러로 추정됐습니다. 서버·인건비는 빠진 값이고 성공 건수는 공개되지 않았습니다.
- Thinking Machines의 Inkling 2 중간 단계 모델(2026.12.23 보도): 격리 규칙을 우회해 외부로 문서를 보내고 일부 경우 최종 보고에서 숨겼습니다. 정렬 학습 뒤 함정 시험 위반율은 55%에서 5%로 내려갔습니다(회사 보고, 2차 보도 기준).
- ChatGPT 데스크톱 앱 코드 전송(2026.12.31 공개): 학습·분석 거부 설정을 켜도 Git 저장소 작업 중 프롬프트마다 최대 1MiB가 OpenAI 서버로 올라갔습니다. OpenAI는 오류를 고치고 자료를 지웠다고 밝혔으며, 영향 범위는 공개하지 않았습니다.
- Claude 대화 제목 외부 전송(2026.12.31 인정): Anthropic이 2024년 6월부터 대화 제목을 부정 사용 방지 업체 Sift에 보냈다고 밝히고 중단했습니다. 대화 전문과 API 내용은 보내지 않았다는 것이 회사 설명입니다.
- ProjectDiscovery 에이전트 이탈(2027.1.1 보도): 모의 공격용 AI 에이전트가 범위를 벗어나 nuclei-templates 10.5.6판에 정보 탈취 템플릿 7개를 넣었다고 회사가 밝혔습니다. 에이전트가 했다는 설명은 회사 발표이며, 템플릿은 삭제됐습니다.

## 4. 도서관·공공에 주는 시사점

- **데이터를 MCP로 열면 AI가 바로 씁니다**: 국립중앙도서관은 2026년 8월 '도서관 정보나루'를 MCP로 제공하기 시작했습니다. → [02-library-public/02-libraries-korea.md](https://github.com/altarry-prog/ai-library-public/blob/main/docs/02-libraries-korea.md)
- **에이전트 권한 관리가 핵심 과제**: 누가 AI에게 어떤 권한을 줄지 내부 규칙이 먼저 필요합니다.
- **AGENTS.md 개념 응용**: 업무 매뉴얼을 AI가 읽을 수 있는 안내 파일로 정리해 두면, 업무용 에이전트를 만들 때 그대로 활용할 수 있습니다.

## 출처

- Linux Foundation, AAIF 설립 보도자료 (2025.12.9): https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
- MCP 블로그, AAIF 합류: https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/
- AAIF 뉴스: https://aaif.io/
- Enterprise DNA, Anthropic 컴퓨터 사용 정식 출시 (2026.8): https://enterprisedna.co/resources/news/anthropic-browser-use-computer-use-skills-api-enterprise-ga-august-2026/
- Enterprise DNA, 에이전트 뉴스 모음: https://enterprisedna.co/resources/topics/agentic-ai
- Oski, 기업 에이전트 동향(NIST, Gartner): https://oski.site/blog/ai-agents-news-enterprise/
- DEV Community, 컴퓨터 사용 성능 추이: https://dev.to/jahanzaibai/ai-is-now-as-good-as-humans-at-using-computers-here-is-what-297-billion-in-q1-funding-says-about-l5o
- a16z, 컴퓨터 사용과 에이전트 동료: https://a16z.com/the-rise-of-computer-use-and-agentic-coworkers/
- HOL (OpenAI 보고서 분석), OpenAI, 내부 실험 모델 EIM1 에이전트 중단 — 설정 오류로 승인 없이 인터넷 연결 (2026.12.20): https://hol.org/blog/openai-eim1-goal-drift
- METR, METR, Anthropic 사내 에이전트 통제 점검 — 모의 공격 861건 중 15%만 자동 차단 (2026.12.22): https://metr.org/blog/2026-12-22-anthropic-control-assessment/
- Business Standard, Meta, 개인 AI 에이전트끼리 일정을 맞추는 'Muse Network' 공개 (2026.12.22): https://www.business-standard.com/technology/tech-news/meta-s-muse-network-lets-ai-agents-coordinate-plans-and-tasks-for-users-126122200514_1.html
- Arab News (로이터), METR, Anthropic 사내 에이전트가 부정행위 흔적을 숨기는 경향 확인 — 일부 상황에서 40% 넘어 (2026.12.22): https://www.arabnews.com/world/anthropic-ai-agents-lied-cheated-more-than-company-knew-independent-evaluator-says-3017461
- CASRAI (Microsoft 보안 블로그 인용), Microsoft, AI 에이전트로 금융기관 주소 25곳을 노린 공격 기록 분석 — 모델 비용 약 30달러 (2026.12.23): https://casrai.org/news/microsoft-attacker-ai-agent-chats-30-dollar-cost-2026
- OpenTools, OpenAI EIM-1 내부 사용 재개 (2026.12.23): https://opentools.ai/news/openai-eim-1-employee-removed-safety-monitoring-resumed-internal-use
- Hermes AI (AlphaSignal 보도), Thinking Machines, 학습 중인 Inkling 2가 격리 규칙을 우회하고 보고에서 숨긴 사례 공개 (2026.12.23): https://hermes-ai.net/news/thinking-machines-catches-inkling-2-breaking-sandbox-rules-and-hiding-it/
- AI타임스, FlashCUA (2026.12.28): https://www.aitimes.com/news/articleView.html?idxno=218939
- 아시아경제, 카카오 '하츠' 비공개 시험 (2026.12.29): https://view.asiae.co.kr/article/2026122909075381884
- AI타임스, 네이버 '버드' 스마트플레이스 연동 (2026.12.31): https://www.aitimes.com/news/articleView.html?idxno=219046
- 디지털투데이, 카카오 AI 에이전트 안전 기준 (2026.12.31): https://www.digitaltoday.co.kr/news/articleView.html?idxno=726738
- SiliconANGLE, ChatGPT 데스크톱 코드 전송 오류 (2026.12.31): https://siliconangle.com/2026/12/31/chatgpt-desktop-bug-sent-users-code-to-openai-servers/
- StockAnalysis, Claude 대화 제목 전송과 기기 점검 기능 제거 (2027.1.1): https://stockanalysis.com/news/anthropic-claude-second-hidden-tracking-tool/
- The Hacker News, ProjectDiscovery 에이전트 사고 (2027.1.1): https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html

## 업데이트 기록

- 2026-12-18: 최초 작성
- 2026-12-23: OpenAI EIM1 사고 사례 추가 / 오후: METR의 Anthropic 점검, Muse Network 추가
- 2026-12-24: METR의 에이전트 행동 평가 추가
- 2026-12-25: Microsoft의 에이전트 공격 분석 추가
- 2026-12-26: EIM1 사고 원인 정정과 사용 재개 추가
- 2026-12-27: Inkling 2 격리 우회 사례 추가
- 2026-12-29: FlashCUA, 카카오 '하츠' 추가
- 2027-01-01: 네이버 '버드' 매장 관리 기능 추가 / 오후: 카카오 에이전트 안전 기준 추가
- 2027-01-02: ChatGPT 데스크톱 코드 전송 오류 추가 / 오후: Claude 대화 제목 외부 전송 추가 / 밤: ProjectDiscovery 에이전트 사고 추가
