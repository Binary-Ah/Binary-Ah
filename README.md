# AI Research Engineer · 멀티모달 모델 파인튜닝 · 평가

**이진아 (Jina Lee)** · 숭실대학교 AI소프트웨어학부 4학년

가설을 세우고, 실험으로 검증하고, 평가 지표로 판정합니다.

| VLM 정답률 개선 | 논문 | 수상 |
|:---:|:---:|:---:|
| **+5.0%p** | **2편** | **4건** |
| MMMU 61.1% → 66.1% | KSC2025 제1저자 · ICCE 2027 공저 | 최우수 1 · 우수 2 · 장려 1 |

## 대표 프로젝트 — 가설 → 실험 → 검증으로 VLM 정답률을 5.0%p 올린 실험 설계

**MMMU 성능 개선 (Qwen3-VL-4B)** · 2026.09 ~ 2026.11 · 4인 팀, 실험 설계와 결과 판정 담당
→ [Binary-Ah/mmmu-eval-qwen3vl](https://github.com/Binary-Ah/mmmu-eval-qwen3vl) · 팀 레포 [Chaeeun4/MMDL](https://github.com/Chaeeun4/MMDL)

| 지표 | Before | After | 변화 |
|---|:---:|:---:|:---:|
| MMMU val (900문항) | 61.1% | **66.1%** | +5.0%p · p=0.0015 |
| MMMU-Pro standard (1,730문항) | 49.7% | **53.8%** | +4.1%p · p=0.0002 |
| 주관식 문항 (프롬프트 예비 실험) | 17.0% | **39.6%** | +22.6%p |

- **문제 정의** — 총점 61.1%만으로는 데이터·프롬프트·학습 중 어디에 GPU 시간을 쓸지 정할 수 없었고, 추론 난수만 바꿔도 59문항의 정오가 뒤바뀌었습니다.
- **전략** — 학습 전에 예비 실험으로 방향을 정하고, McNemar 검정(p<0.05)을 통과한 차이만 개선으로 인정했습니다.
- **실행** — 총점을 유형별로 분해해 약점(주관식 17.0%, 오답의 70%가 풀이 없는 즉답)을 찾고, 모델이 만든 풀이 중 정답인 3,901개만 골라 LoRA로 학습했습니다.
- **성과** — 가장 적은 데이터(3,901개)로 최고 점수를 냈습니다. 데이터를 6,462~10,220개로 늘린 실험 3건은 21~29문항 떨어졌습니다. 재실험에서 유의성이 사라진 경우(p=0.18)는 한계로 발표했습니다.

## 기술적 이슈와 해결 과정

프로젝트마다 가장 오래 붙잡았던 문제입니다. 제목을 누르면 해당 저장소의 기록으로 이동합니다.

- [답변이 토큰 한도에서 잘려 오답 처리되는 문제 — 124문항 → 40문항](https://github.com/Binary-Ah/mmmu-eval-qwen3vl#기술적-이슈와-해결-과정)
- [1%p 차이가 개선인지 우연인지 가르기 — seed만 바꿔도 59문항이 뒤집힌다](https://github.com/Binary-Ah/mmmu-eval-qwen3vl#기술적-이슈와-해결-과정)
- [LoRA 학습 뒤 점수가 급락한 원인 — 학습 형식과 평가 형식의 불일치](https://github.com/Binary-Ah/mmmu-eval-qwen3vl#기술적-이슈와-해결-과정)
- [AUROC 0.9995는 성과가 아니라 누수였다 — 섹션을 지워도 남는 암시적 누수](https://github.com/Binary-Ah/mimic-iv-note-leakage#기술적-이슈와-해결-과정)
- [한국어 리뷰가 10분의 1만 잡히던 문제 — 원문과 번역문이 한 필드에](https://github.com/Binary-Ah/translEAT-data#기술적-이슈와-해결-과정)
- [부풀려진 R² 0.614 — 예측 시점에 알 수 없는 컬럼 찾기](https://github.com/Binary-Ah/mimic-iv-hf-readmission#기술적-이슈와-해결-과정)
- [오탐 없는 스캐너를 증명하기 — 한 줄만 다른 코드 짝](https://github.com/Binary-Ah/promptguardlite-eval#기술적-이슈와-해결-과정)

## Projects

| 역량 | 프로젝트 | 핵심 수치 | 저장소 |
|---|---|---|---|
| **문제 정의 · 데이터 품질** | **MIMIC-IV Note Leakage** — 퇴원요약지 329,940건에서 예측 결과를 누설하는 문장을 3단계로 제거하며 비교. 섹션을 지워도 남는 암시적 누수를 중요 피처 분석으로 확인 | KSC2025 장려상 · 제1저자 논문 1편 | [mimic-iv-note-leakage](https://github.com/Binary-Ah/mimic-iv-note-leakage) |
| **평가 데이터 구축** | **PromptGuardLite — Eval** — LLM 앱 보안 스캐너를 검증할 평가셋 설계. 한 줄만 다른 취약·안전 코드 짝 16개 + 미탐 유도 1개, 규칙 튜닝용과 hold-out 분리 | 오탐 0건 · F1 0.941 · 우수상 | [promptguardlite-eval](https://github.com/Binary-Ah/promptguardlite-eval) |
| **대용량 데이터 분석** | **TranslEAT — Data** — LA 음식점 17,090곳·리뷰 약 350만 건에서 한국어·영어 리뷰의 평점 차이를 같은 가게 안에서 검정 | 한국어 리뷰 1,797 → 17,622건 (파싱 버그 수정) · p=0.001 | [translEAT-data](https://github.com/Binary-Ah/translEAT-data) |
| **데이터 파이프라인 · 누수 점검** | **MIMIC-IV HF Readmission** — 심부전 입원 57,800건 코호트 구성, 40 GB chartevents 청크 처리, 재실기간 모델의 누수 컬럼 제거 | 부풀려진 R² 0.614 → 0.383 정정 | [mimic-iv-hf-readmission](https://github.com/Binary-Ah/mimic-iv-hf-readmission) |

## Awards & Publications

- **ICCE 2027 채택** — CADNet: Contour and Depth Learning for Bimaxillary Tooth Arrangement (공저, 서울대 Medical AI · IMSI Lab)
- **KSC2025 (한국정보과학회) 학부생 논문 경진대회 장려상** — MIMIC-IV 임상 텍스트 전처리 전략 비교 연구, 제1저자 (2025.12)
- **2026 AI소프트웨어공모전 우수상** — PromptGuardLite, 샘플셋·평가 담당
- **2025 ICT프로젝트 챌린지 (숭실대 × 렛유인에듀) 최우수상** — RAG 기반 귀농 정책 챗봇 '물어보농' (2025.08)
- **2024 AI반도체 아이디어/설계 경진대회 우수상** — LSTM 기반 칩렛 열맵 예측, 팀장 (2025.01)

## Research

- 서울대학교 Medical AI (IMSI Lab) 학부 연구 인턴 · 2026 여름 ~
- 숭실대학교 ADSL 학부연구생 (지도: 윤진혁 교수)
- USC Viterbi IMSC 하계 프로그램 수료 (AI · Data Science) · 2026.07

## Stack

`Python` `PyTorch` `Hugging Face Transformers` `LoRA` `vLLM` `LangChain` `scikit-learn` `XGBoost` `Pandas` `Linux GPU 서버`
