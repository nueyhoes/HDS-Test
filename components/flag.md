# Flag (플래그)

> 키워드: flag, 플래그, badge, 뱃지, tag, 태그, label, 레이블, status, 상태, category, 카테고리, chip, 칩

---

## 개요

플래그는 콘텐츠의 상태, 카테고리, 속성을 시각적으로 표시하는 소형 레이블 컴포넌트입니다.

---

## Variant (종류)

### 1. Status Type (상태 플래그)

콘텐츠의 현재 상태를 나타냅니다.

| 상태 | 색상 | 배경 | 용도 |
|------|------|------|------|
| 진행중 | Core Blue 500 | Core Blue 50 | 진행 중인 항목 |
| 완료 | Core Green 400 | Core Green 50 | 완료된 항목 |
| 대기 | Core Yellow 300 | Core Yellow 50 | 대기/보류 항목 |
| 취소 | Neutral 500 | Neutral 100 | 취소된 항목 |
| 오류 | Core Red 500 | Core Red 50 | 오류/실패 항목 |

### 2. Category Type (카테고리 플래그)

콘텐츠의 분류/카테고리를 나타냅니다.

| 속성 | 값 |
|------|-----|
| 배경 | 카테고리별 지정 색상 |
| 텍스트 | 흰색 또는 어두운 색상 (명도에 따라) |
| Radius | 4px 또는 8px |

---

## Tone (색상 톤)

8가지 컬러 톤으로 다양한 카테고리/상태를 표현합니다.

| 톤 | 컬러 | 텍스트 |
|----|------|--------|
| Blue | Core Blue 500 | White |
| Red | Core Red 500 | White |
| Green | Core Green 400 | White |
| Yellow | Core Yellow 300 | Neutral 900 |
| Orange | Core Orange 400 | White |
| Purple | Purple 500 | White |
| Neutral | Neutral 500 | White |
| Cool Neutral | Cool Neutral 500 | White |

---

## Size (사이즈)

| 사이즈 | 높이 | 패딩(좌우) | 폰트 | 용도 |
|--------|------|----------|------|------|
| Large | 24px | 8px | B2 (14px/Medium) | 일반 플래그 |
| Medium | 20px | 6px | L1 (12px/Medium) | 컴팩트 플래그 |
| Small | 16px | 4px | L1 (9px/Medium) | 최소형 플래그 |

---

## Specification (스펙)

| 속성 | 값 |
|------|-----|
| 높이 (기본) | 24px |
| Radius | 4px |
| 패딩 | 좌우 8px, 상하 4px |
| 폰트 | B2 (14px / Medium) |
| 아이콘 크기 (선택) | 16px |
| 아이콘-텍스트 간격 | 4px |

---

## 아이콘 사용

플래그 내 아이콘은 선택 사항이며, 텍스트 좌측에 위치합니다.

```
[아이콘 16px] [텍스트]
```

---

## 사용 원칙

1. **상태 일관성**: 동일한 상태는 항상 동일한 색상 톤을 사용한다.
2. **텍스트 간결성**: 플래그 텍스트는 4자 이내로 유지한다.
3. **과도한 사용 금지**: 하나의 콘텐츠 아이템에 플래그는 최대 2개까지만 사용한다.
4. **명도 대비**: 배경색과 텍스트 색상의 명도 대비는 4.5:1 이상을 유지한다.
