# 멀티모달·영상 생성

> 멀티모달: 글뿐 아니라 이미지, 소리, 영상을 함께 이해하거나 만들어 내는 능력

## 1. "눈과 귀가 달린" 언어 모델

- **GPT-6.3 Astra (2026.12.11)**: 별도 도구(받아쓰기, 정지 화면 추출) 없이 소리와 영상을 직접 이해합니다. 목소리 톤 변화나 배경음까지 잡아내고, 1시간짜리 영상에서 다시 볼 부분을 스스로 고른다고 소개됐습니다.
- **Gemini 4 Neon**: 복잡한 전문 차트 읽기 시험(Chartography) 73.5%
- **Gemini 3 Deep Think**: 손으로 그린 스케치를 3D 프린터용 모델 파일로 바꿉니다.
- **실시간 양방향(full-duplex) 모델 (2026.12.16~18)**: Google Gemini Live Duplex 1, Thinking Machines Inkling Interaction, OpenAI GPT-Live-1.2가 잇따라 나왔습니다. 듣는 동시에 말하고, GPT-Live-1.2는 영상과 휴대전화 화면도 함께 봅니다.
- **Mistral Voxtral 3.1 (2026.12.21, 미리보기)**: 받아쓰기 3종과 음성 합성 1종. 녹음 받아쓰기는 54개 언어를 지원하고 말하는 사람을 구분합니다. 가중치는 비공개입니다.
- **Zyphra ZONOS3-Small (2026.12.22)**: 음성 합성·받아쓰기·소리 이해를 한 모델로 묶은 공개 가중치 모델입니다(Apache 2.0). 서버용 크기입니다.
- **ChatGPT·Codex 소리 생성 (2026.12.23)**: 글 설명으로 효과음, 배경음, 연주곡, 말소리를 스테레오로 만듭니다. 유료 요금제에 차례로 적용되며 API는 아직 없습니다.
- **LLaVA-OneVision-2.5 (2026.12.23)**: 녹화 영상과 실시간 영상(초당 30장면까지)을 함께 이해하는 40억·90억 매개변수 공개 모델입니다. 저자 발표 기준으로 90억 모델이 영상 시험 23개 중 22개에서 Qwen3.5-9B를 앞섰습니다(동료 심사 전).
- **MiniCPM-o 5.5 (2026.12.29)**: 말하면서 영상·소리를 받아들이고 도구도 부르는 실시간 양방향 공개 모델입니다(전체 약 350억·활성 약 30억 매개변수, Apache 2.0). M4 아이패드에서 실시간으로 돌아간다고 합니다(회사 발표).
- **LLaDA3.0-Live (2026.12.29 보도)**: 앤트그룹의 중국어·영어 실시간 양방향 음성 모델입니다(전체 79억·활성 13억 매개변수). 끼어들면 약 0.6초 만에 멈추지만 도구 사용 과제 완료율은 18.6%로 낮습니다(개발사 측정). 음성 합성 부분 가중치의 라이선스는 밝히지 않았습니다.
- **TinyASR (2026.12.28 보도)**: 텔레그램이 공개한 기기 안 받아쓰기 모델입니다. 75개 언어, 언어당 30~38MiB이며 FLEURS 단어 오류율은 7.77%입니다.
- **Qwen-Audio-4 (2026.12.31)**: 알리바바의 음성 모델 3종입니다. 실시간 양방향 대화(Live), 153개 언어 받아쓰기(ASR), 138개 언어 음성 합성(TTS)으로 나뉩니다.
- **Qwen-Image-3.5 (2026.12.30)**: 이미지를 100번 넘게 이어서 고쳐도 세부를 지킨다고 알리바바가 밝힌 이미지 생성·편집 모델입니다. 참고 이미지는 10장까지, 가중치는 비공개입니다.

## 2. 영상 생성 모델 지형 (2026)

| 모델 | 개발 | 시점 | 특징 |
|---|---|---|---|
| Veo 3.1 / 3.1 Fast | Google | 2025.10 | 원음(대사·효과음) 동시 생성 |
| Kling 3.0 | 콰이쇼우 | 2026.2.5 | 4K, 다국어 음성 |
| Seedance 2.0 | 바이트댄스 | 2026.2.12 | 출시 직후 음성 포함 영상 순위 1위 |
| LTX-2.3 | Lightricks | 2026.3.5 | 4K·음성·공개 가중치를 함께 갖춘 첫 오픈소스 계열 |
| Veo 3.1 Lite | Google | 2026.3.31 | 저가형, 720p 초당 0.05달러 |
| Seedance 2.5 | 바이트댄스 | 2026.7.31 | 긴 이야기, 참조 기반 생성, 정밀 편집 |
| HunyuanVideo 1.5 | 텐센트 | 2026 | 무료 공개, 그래픽 메모리 13.6GB로 720p 생성 |

### 주요 사건: OpenAI의 영상 생성 철수

- 2026.3.24~25: OpenAI가 Sora 앱과 API 종료 발표
- 2026.4.26: Sora 앱 종료
- 2026.9.24: Sora 2 API 종료, 1대1 대체 모델 없음
- 같은 시기 Google은 Gemini API의 Veo 3.1 미리보기 모델을 10월 22일 종료했습니다.

**교훈**: 서비스가 갑자기 끝날 수 있습니다. 도서관 프로그램에서 특정 AI 도구에 의존할 때는 대체 도구를 함께 정해 두세요.

## 3. 작동 원리 한 줄 요약

최근 영상 모델 대부분(Sora 2, Veo 3, Kling, Seedance, Hunyuan, LTX 등)은 **확산 트랜스포머(DiT)** 구조입니다. 잡음에서 시작해 조금씩 그림을 다듬는 '확산' 방식에, 시간과 공간을 작은 조각으로 나눠 처리하는 트랜스포머를 결합했습니다. → [06-how-it-works.md](06-how-it-works.md)

## 4. 활용 아이디어 (도서관)

- 책 속 장면을 짧은 영상으로 만드는 창작 수업 (저작권이 끝난 고전 작품 활용)
- 지역 옛 사진을 움직이는 영상으로 되살리는 아카이브 프로그램 (원본과 AI 결과물을 분명히 구분 표시)
- 영상 생성 결과물로 "AI가 만든 영상 구별하기" 리터러시 교육

## 출처

- smhn.info, GPT-6.3 Astra 음성·영상 이해: https://smhn.info/202612-openai-gpt-6-3-astra-launch-persistent-mode
- WaveSpeed, 2026 영상 생성 뉴스: https://www.wavespeed.ai/blog/posts/ai-video-generation-news-2026/
- WaveSpeed, 영상 생성 모델 가이드: https://wavespeed.ai/blog/posts/ai-video-generation-models-2026/
- Pinggy, 2026 영상 생성 모델 (2026.10 갱신): https://pinggy.io/blog/best_video_generation_ai_models/
- Magic Hour, 영상 모델 출시 추적: https://magichour.ai/blog/ai-video-model-release-tracker-2026
- YourStory, Veo 3.1 Lite와 Sora 종료: https://yourstory.com/ai-story/google-brings-cheaper-ai-video-gen-model-amidst-sora-changes
- DEV Community, 오픈소스 영상 모델 비교: https://dev.to/lightningdev123/top-text-to-video-models-in-2026-quality-control-and-realism-n9n
- LavX News, GPT-Live-1.2와 실시간 양방향 모델 (2026.12.18): https://news.lavx.hu/article/gpt-live-1-2-tops-voice-benchmarks-as-three-labs-ship-duplex-ai-in-three-days
- newaimodels.org 출시 목록, Mistral, 음성 모델 묶음 Voxtral 3.1 공개 — 받아쓰기 3종과 음성 합성 1종 (2026.12.21): https://newaimodels.org/releases/2026-12
- HOL, Zyphra, 음성 합성·받아쓰기·소리 이해를 합친 공개 모델 ZONOS3-Small 공개 (2026.12.22): https://hol.org/blog/zyphra-zonos3-small
- Releasebot, OpenAI 릴리스 노트 모음 (2026.12.23): https://releasebot.io/updates/openai
- arXiv, LLaVA-OneVision-2.5 (2026.12.23): https://arxiv.org/html/2612.38897
- MLQ.ai, MiniCPM-o 5.5 (2026.12.29): https://mlq.ai/news/openbmb-open-sources-minicpm-o-55-a-full-duplex-model-that-runs-on-ipad/
- Neurohive, LLaDA3.0-Live (2026.12.29): https://neurohive.io/en/news/llada3-0-live-ant-group-open-full-duplex-voice-model/
- Analytics India Magazine, TinyASR (2026.12.28): https://analyticsindiamag.com/ai-news/telegram-just-open-sourced-a-family-of-tiny-speech-models
- AlphaSignal, Qwen-Audio-4 (2026.12.31): https://alphasignal.ai/news/alibaba-s-qwen-audio-4-tops-voice-arena-and-beats-gpt-live-in-real-time-talk
- The Decoder, Qwen-Image-3.5 (2026.12.30): https://the-decoder.com/alibaba-says-qwen-image-3-5-can-preserve-image-details-through-hundreds-of-edits/

## 업데이트 기록

- 2026-12-18: 최초 작성
- 2026-12-24: GPT-Live-1.2 등 실시간 양방향 모델 추가
- 2026-12-25: Mistral Voxtral 3.1 추가 / 오후: Zyphra ZONOS3-Small 추가
- 2026-12-26: ChatGPT 소리 생성 추가
- 2026-12-29: LLaVA-OneVision-2.5 추가
- 2026-12-30: MiniCPM-o 5.5 추가 / 오후: LLaDA3.0-Live 추가
- 2026-12-31: TinyASR, Qwen-Audio-4, Qwen-Image-3.5 추가
