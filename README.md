# paper-notes

논문을 빠르게 읽고 필요한 것만 메모하는 저장소입니다.

- **논문 추가:** 아래 표에 한 줄을 추가합니다.
- **진행:** ⬜ 대기 / △ 읽는 중 / ▲ 완료
- **★:** 먼저 읽을 논문. 숫자는 서비스를 만드는 순서이고, ☆는 여유가 있을 때 읽습니다.
- **길게 쓰고 싶은 논문:** [notes/_template.md](notes/_template.md)를 복사해 `notes/연도-제목.md`로 저장하고, 표의 논문 칸 뒤에 노트 링크를 붙입니다(기존 줄 참고).
- PDF는 올리지 않습니다(`.gitignore`). 링크만 둡니다.

## 추천 시스템

"무드픽"(가칭, 기분·상황 기반으로 영화·드라마·책을 한 세트로 추천하는 서비스) 기획에 필요한 논문입니다.

| ★ | 진행 | 주제 | 논문 | 연도 | 한 줄 메모 | 서비스에 쓸 곳 |
|---|---|---|---|---|---|---|
| ★1 | ⬜ | LLM 추천 | [Large Language Models as Zero-Shot Conversational Recommenders](https://arxiv.org/abs/2308.10053) (He 외) · [노트](notes/2023-he-zero-shot-conversational-recommenders.md) | 2023 | | 골든셋 데이터 형식, 인기 편향·평가 방식 |
| ★2 | ⬜ | 시스템 구조 | [Deep Neural Networks for YouTube Recommendations](https://research.google/pubs/pub45530) (Covington 외) · [노트](notes/2016-youtube-recommendations.md) | 2016 | | 후보 생성 → 랭킹 2단계, 시스템 구조도 |
| ★3 | ⬜ | 임베딩 | [Sentence-BERT](https://arxiv.org/abs/1908.10084) (Reimers·Gurevych) · [노트](notes/2019-sentence-bert.md) | 2019 | | 줄거리 임베딩 검색의 원리. 후보 생성 구현 전에 읽기 |
| ★4 | ⬜ | 평가 | [Diversity, Serendipity, Novelty, and Coverage](https://doi.org/10.1145/2926720) (Kaminskas·Bridge) · [노트](notes/2017-diversity-serendipity-novelty-coverage.md) | 2017 | | 평가 지표 정의, 재정렬 전략. 지표 정의와 재정렬 부분만 읽기 |
| ★5 | ⬜ | 추천 개수 | [Understanding Choice Overload in Recommender Systems](https://doi.org/10.1145/1864708.1864724) (Bollen 외) · [노트](notes/2010-bollen-choice-overload-recsys.md) | 2010 | | 추천 개수 근거, 파일럿 실험 설계. 결과 요약은 원문 미확인이라 읽고 확인 |
| ☆ | ⬜ | 시스템 구조 | [Deep Learning for Recommender Systems: A Netflix Case Study](https://ojs.aaai.org/index.php/aimagazine/article/view/18140) (Steck 외) · [노트](notes/2021-netflix-deep-learning-case-study.md) | 2021 | | 단순한 baseline부터 시작하는 실무 감각 |
| | ⬜ | LLM 추천 | [A Survey on Large Language Models for Recommendation](https://arxiv.org/abs/2305.19860) (Wu 외) | 2023 | | LLM 추천의 세 가지 패러다임. 초록만 |
| | ⬜ | LLM 추천 | [Is ChatGPT a Good Recommender? A Preliminary Study](https://arxiv.org/abs/2304.10149) (Liu 외) | 2023 | | 후보 생성과 설명의 역할을 나누는 근거. 초록만 |
| | ⬜ | 대화형 추천 | [A Survey on Conversational Recommender Systems](https://arxiv.org/abs/2004.00646) (Jannach 외) | 2021 | | 대화형 추천의 정의와 평가 방법. 초록만 |
| | ⬜ | 대화형 추천 | [Advances and Challenges in Conversational Recommender Systems: A Survey](https://arxiv.org/abs/2101.09459) (Gao 외) | 2021 | | 질문 기반 선호 파악, 평가. "더 가볍게 / 더 묵직하게" 조정 버튼의 배경. 초록만 |
| | ⬜ | 교차 도메인 | [A Survey on Cross-domain Recommendation](https://arxiv.org/abs/2108.03357) (Zang 외) | - | | 기존 연구는 사용자 행동이 겹치는 도메인 전제. 무드픽과의 차이를 서비스 README에 명시. 초록만 |
| | ⬜ | 교차 도메인 | [A Comprehensive Survey on Cross-Domain Recommendation](https://arxiv.org/abs/2503.14110) (Zhang 외) | 2025 | | 위와 같음. 초록만 |
| | ⬜ | 임베딩 | [BGE M3-Embedding](https://arxiv.org/abs/2402.03216) (Chen 외) | 2024 | | 다국어 임베딩. 논문 대신 모델 카드로 |
| | ⬜ | 임베딩 | [The Faiss Library](https://arxiv.org/abs/2401.08281) (Douze 외) | 2024 | | 벡터 검색. 논문 대신 공식 문서로 |
| | ⬜ | 임베딩 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) (Lewis 외) | 2020 | | "검색한 근거만으로 생성"하는 구조의 원전. 초록만 |
| | ⬜ | 시스템 구조 | [The Netflix Recommender System: Algorithms, Business Value, and Innovation](https://dl.acm.org/doi/10.1145/2843948) (Gomez-Uribe·Hunt) | 2015 | | 추천은 용도별 알고리즘의 묶음, A/B 테스트 운영 |
| | ⬜ | 시스템 구조 | [Explore, Exploit, and Explain: Personalizing Explainable Recommendations with Bandits](https://doi.org/10.1145/3240323.3240354) (McInerney 외, Spotify) | 2018 | | 추천 이유 문구도 A/B 실험 대상. 인용만 |
| | ⬜ | 시스템 구조 | [Recommending What Video to Watch Next: A Multitask Ranking System](https://research.google/pubs/recommending-what-video-to-watch-next-a-multitask-ranking-system/) (Zhao 외, YouTube) | 2019 | | 피드백을 좋아요 하나로 받지 않기, 노출 순서 효과 보정. 인용만 |
| | ⬜ | 시스템 구조 | [Graph Convolutional Neural Networks for Web-Scale Recommender Systems](https://arxiv.org/abs/1806.01973) (Ying 외, PinSage) | 2018 | | 사용자 행동이 쌓인 뒤 그래프 기반으로 넘어가는 확장 경로. 인용만 |
| | ⬜ | 평가 | [Algorithmic Effects on the Diversity of Consumption on Spotify](https://doi.org/10.1145/3366423.3380281) (Anderson 외) | 2020 | | 다양성을 서비스 지표로 두는 근거. 인용만 |
| | ⬜ | 평가 | [Exploring the Filter Bubble: The Effect of Using Recommender Systems on Content Diversity](https://doi.org/10.1145/2566486.2568012) (Nguyen 외) | 2014 | | "추천을 따르면 편협해진다"는 가정을 그대로 쓰지 않고 측정. 인용만 |
| | ▲ | 추천 개수 | [Understanding the Role of Latent Feature Diversification on Choice Difficulty and Satisfaction](https://doi.org/10.1007/s11257-016-9178-6) (Willemsen 외) | 2016 | | 'Choice Overload' is likelier when items are equally attractive and similar; diverse small sets are as satisfying as Top-N and easier to choose from (for the movie domain, 2 online studies). |
| | ⬜ | 추천 개수 | [When Choice Is Demotivating](https://faculty.washington.edu/jdb/345/345%20Articles/Iyengar%20&%20Lepper%20%282000%29.pdf) (Iyengar·Lepper) | 2000 | | 후보를 줄이는 설계의 근거. 아래 메타분석과 함께 인용. 인용만 |
| | ⬜ | 추천 개수 | [Can There Ever Be Too Many Options? A Meta-Analytic Review of Choice Overload](https://doi.org/10.1086/651235) (Scheibehenne 외) | 2010 | | 평균 효과가 사실상 0. "적을수록 좋다"는 일반 법칙이 아님. 인용만 |
| | ⬜ | 추천 개수 | [Choice Overload: A Conceptual Review and Meta-Analysis](https://doi.org/10.1016/j.jcps.2014.08.002) (Chernev 외) | 2015 | | 과부하를 좌우하는 요인 4가지. 무드픽 사용 장면은 과부하가 커지는 조건. 인용만 |
| | ⬜ | 국내 연구 | [OTT 서비스의 개인화 경험이 지속사용의도에 미치는 영향: 콘텐츠 다양성 지각의 조절효과](https://dcollection.sogang.ac.kr/dcollection/srch/srchDetail/000000082642) (서강대 석사학위논문) | 2026 | | 조정 버튼이 통제감을 줄 수 있다는 참고 |
| | ⬜ | 국내 연구 | [앱 외부 개인 데이터를 활용한 OTT 맞춤 추천 연구](https://koreascience.kr/article/JAKO202318643267572.pdf) (KoreaScience, 제목 미확인) | 2023 | | 소규모 설문이라 일반화 주의 |

> 3개 vs 5개 중 어느 쪽이 나은지 정해 주는 연구는 찾지 못했습니다. 개수는 파일럿에서 3개와 5개를 나눠 "실제로 봤다" 비율로 비교해 정합니다.

새 분야를 시작하면 `## 분야 이름` 제목과 같은 형식의 표를 아래에 추가합니다.
