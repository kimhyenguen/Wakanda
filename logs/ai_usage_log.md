# AI 사용 로그 (Non-AI vs AI diff)

> **원칙**: 매 주차 최소 3-entry.
> 순서: ① Non-AI 초안 → ② AI 프롬프트 → ③ AI 응답 → ④ 최종 채택본 → ⑤ 판단 근거
> © 2026 강송희 교수 · CC BY-NC 4.0

---

## Entry #1 · 2026-11-25 · Week1 · 작성자: (김형근)

### ① Non-AI 초안 (손으로 먼저 작성)
```
1. AFREECA는 집단주의가 강하여 social을 0.5으로 두려한다.
2. AFREECA에서 가장 가벼운 가중치는 Identity일 것이다.
3. 가장 가벼운 가중치인 Identity 이므로 0.15으로 둔다.
4. 우리가 생각한 가중치는 emotion 0.15/social 0.50/moral 0.20/identity 0.15 (합계: 1.0)

```

### ② AI 프롬프트
```
1. Hofstede를 참고하여  afreeca의 4가지 프레임 (emotion, social, moral, identity)
가중치를 어떻게 배분하는 것이 가장 타당한지 근거와 함께 제시해줘.
2. afreeca에서 Identity 가중치를 몇으로 둬야할지 정해주고, Identity 가중치가 afreeca에서 가벼운 가중치인지도 알려줘.
근거도 함께 제시해줘.

```

### ③ AI 응답 요약
```
1.
- 가중치 후보: social 0.35 / identity 0.25 / moral 0.20 / emotion 0.20
- 근거: Hofstede 사하라 이남 지역 점수(권력거리 71, 개인주의 24 등,
  Oppong 2013의 평균값)를 4프레임에 연결
  (개인주의 낮음 → social, 권력거리 높음 → identity)
2.
- Identity 가중치는 가장 가벼운 가중치가 아니다. (가중치 0.20 ~ 0.25 권장)
- 근거: 사하라 이남 아프리카(Hofstede 개인주의 지수 24점대, Oppong 2013 등 참조)에서의
  정체성은 혈연·부족·공동체 소속으로부터 규정되는 관계적 자아(Ubuntu 철학: "우리가 있기에 내가 있다")이다.
- 해석: Social과 강하게 연동되므로, Identity를 0.15로 낮추면 집단 내 역할과 소속감이 의사결정에 미치는 영
  향을 과소평가하게 된다. 

```

### ④ 최종 채택본
```
social 0.4, identity 0.2, emotion 0.15, moral 0.25
```

### ⑤ 판단 근거
```
Non-AI 초안이 social 축을 과대평가했음을 AI 응답과 Hofstede 지수 재조사로 확인.
social(0.5 -> 0.4) 조정, identity(0.15 -> 0.20)으로 조정
```

---

## Entry #2 · 2026-11-30 · Week2 · 작성자: (김형근)

### ① Non-AI 초안
### ② AI 프롬프트
### ③ AI 응답 요약
### ④ 최종 채택본
### ⑤ 판단 근거

---

## Entry #3 · 2026-__-__ · Week1 · 작성자: (이름)

### ① Non-AI 초안
### ② AI 프롬프트
### ③ AI 응답 요약
### ④ 최종 채택본
### ⑤ 판단 근거

---

<!-- Week 2, 3 에서도 동일 패턴으로 Entry #4, #5, ... 추가 -->
