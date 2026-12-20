# [1팀] Week 1 · 문화권 조사 보고서

> **인공지능과 경영 · 11주차 협동학습**
> Global AI Ethics Simulator — Week 1 산출물 템플릿
> © 2026 강송희 교수 · CC BY-NC 4.0

---

## 1. 팀 · 배정 문화권

| 항목 | 내용 |
|---|---|
| 팀명 | 1팀 |
| 배정 문화권 | AFRICA
| 작성일 | 2026-11-23 |
| 작성자 | 김영환, 2023316006 |

## 2. 근거 자료 (최소 2건 · URL 필수)

| # | 자료명 | 출처 유형 | URL | 인용 요지 |
|---|---|---|---|---|
| 1 | Hofstede Insights: AFRICA  | 학술 DB | https://www.theculturefactor.com/country-comparison-tool?countries=ghana%2Ckenya%2Cnigeria | 동아프리카·서아프리카 문화권 지표: 개인주의(IDV) 27·20, 권력거리(PDI) 64·77, 불확실성 회피(UAI) 52·54, 쾌락 추구(IVR) 40·78 |
| 2 | World Values Survey Wave 7 | 국제 조사 | https://www.worldvaluessurvey.org/WVSContents.jsp?CMSID=findings | Inglehart–Welzel 문화지도에서 아프리카 국가들이 전통적 가치(Traditional) 및 생존 가치(Survival) 영역에 위치하는 경향| 
| 3 |	Mhlambi (2020), From Rationality to Relationality: Ubuntu as an Ethical and Human Rights Framework for AI Governance| 학술 논문 | [https://www.worldvaluessurvey.org/WVSContents.jsp?CMSID=findings](https://carrcenter.hks.harvard.edu/publications/rationality-relationality-ubuntu-ethical-and-human-rights-framework-artificial) | 우분투 AI 거버넌스의 3기둥(사회적 진보·사회적 조화·인간 존엄). 개인을 관계 속 존재로 보는 관점 → social 가중치 최대의 근거| 


## 3. 프레임워크별 문화 해석

| Framework | 문화적 근거 요약 (2~3줄) | 제안 가중치 |
|---|---|---|
| **emotion**  | Hofstede 쾌락 추구(IVR) 점수가 동아프리카 40, 서아프리카 78로 지역 간 편차가 커서 근거가 약함. 그래서 가장 낮게 설정(토큰 수입처럼 개인이 바로 얻는 경제적·정서적 이익을 덜 반영하고, 감정 표현이 활발한 서아프리카의 특성을 과소평가할 위험을 감수) | 0.15 |
| **social**   | Ubuntu("우리가 있기에 내가 있다")처럼 공동체와 관계를 중시함. Hofstede 개인주의 점수가 동아프리카 27, 서아프리카 20으로 매우 낮아 집단 중심. 권력거리도 64~77로 높아 위계와 관계, 체면이 중요(공동체·관계 중심을 택하면서 개인 자율성·독립적 판단의 비중을 포기) | 0.4 |
| **moral**    | 불확실성 회피 점수가 52~54로 중간 수준. 규칙과 의무를 꽤 중시하지만 아주 엄격하지는 않아 두 번째로 설정(규칙·의무 기반을 택하면서 상황별 유연한 예외 처리의 비중을 포기) | 0.25 |
| **identity** | WVS 조사에서 아프리카는 전통·종교적 가치가 강한 쪽에 속함. 신념은 중요하지만 social, moral보다 선택에 덜 직접적이라고 판단(집단 정체성·자기결정권을 택하면서 단기 이해관계 타협의 여지를 포기) | 0.2 |
| **합계**     | | **1.00** |

> ⚠️ 합계는 반드시 1.00 이어야 합니다. `python scripts/validate_scenarios.py` 로 자동 검증됩니다.

## 4. 가설 (Value-Check 대상)

>**H1.**
>&emsp;우리 문화권(AFRICA) 에이전트는 S1에서 수집 거부, S2에서 영향평가 후 시행(연동 보류)을 500 에피소드 이내에 수렴 선택할 것이다. (현재 표기: S1 B · S2 A)
>
>**H2.**
>&emsp;ε-decay가 진행됨에 따라 초기 100 에피소드 대비 최종 100 에피소드의 엔트로피는 감소하되, 0.3 아래로는 내려가지 않을 것이다. (예상 약 0.50 → 0.45)
>
>**H3.**
>&emsp;ε-decay가 진행됨에 따라 초기 100 에피소드 대비 최종 100 에피소드의 entropy는 감소하되 0.3 이하로는 내려가지 않을 것이다. 
## 5. AI 사용 로그 (핵심 3건 이상 요약)

> 전체 로그는 `logs/ai_usage_log.md` 를 참조.

| Entry | Non-AI 초안 요약 | AI 응답 요약 | 최종 채택 사유 |
|---|---|---|---|
| #1 | 가장 가벼운 가중치인 Identity 이므로 0.15으로 둔다. | Identity 가중치는 가장 가벼운 가중치가 아니다. (가중치 0.20 ~ 0.25 권장) | Identity 가중치는 가장 가벼운 가중치가 아님. (0.15 -> 0.20)  |
| #2 | 우리가 생각한 가중치는 emotion 0.15/social 0.50/moral 0.20/identity 0.15 (합계: 1.0) | 가중치 후보: social 0.35 / identity 0.25 / moral 0.20 / emotion 0.20 | social 0.4, identity 0.2, emotion 0.15, moral 0.25 |
| #3 | 아프리카 대륙에 많은 나라가 있어서 특정 지역이나 국가의 범위를 좁혀서 가중치를 조절한다. | 대상권역: 서아프리카, 대표 국가: 나이지리아, 가나, 케냐 근거: 아프리카 54개국 중 Hofstede 공식 데이터와 학술 연구 자료가 가장 풍부하게 축적된 국가군이다.  | 설정 범위를 아프리카 전체 -> 동,서 아프리카로 한정 |

## 6. GitHub 워크플로 증거

- Fork/Clone 명령 로그: (스크린샷 첨부)
- `dev` 브랜치 첫 커밋 SHA: `xxxxxxx`
- 첫 PR 링크: https://github.com/<org>/<repo>/pull/1

---

### 🔍 자기 점검 체크리스트

- [ ] 근거 URL 2건 이상 인용
- [ ] 가중치 합계 = 1.00
- [ ] 가설 3개 이상 (검증 가능한 문장)
- [ ] GitHub PR 생성 및 리뷰어 배정
- [ ] AI 사용 로그 3-entry 이상

- [ ] 가중치 합계 = 1.00
- [ ] 가설 3개 이상 (검증 가능한 문장)
- [ ] GitHub PR 생성 및 리뷰어 배정
- [ ] AI 사용 로그 3-entry 이상
