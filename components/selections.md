# Selections (셀렉션)

> 키워드: selections, radio button, 라디오 버튼, checkbox, 체크박스, 선택, 선택지, toggle, 토글, 옵션

---

## 개요

Selections는 사용자가 여러 옵션 중 하나 또는 여러 개를 선택하는 컴포넌트입니다.

---

## Variant (종류)

### 1. Radio Button - Default Type

원형 라디오 버튼. 여러 옵션 중 하나만 선택할 때 사용.

| 요소 | 내용 |
|------|------|
| 크기 | 20px × 20px |
| 선택 색상 | Core Blue 500 |
| 미선택 테두리 | 1px Neutral 300 |
| 레이블 위치 | 우측 |
| 레이블 폰트 | B1 (15px / Regular) |

**구성**:
- `○` 미선택 상태
- `●` 선택 상태 (내부 원 + Core Blue 테두리)

### 2. Radio Button - Box Type

박스 형태 라디오 버튼. 선택 항목이 카드 형태로 표시될 때 사용.

| 요소 | 내용 |
|------|------|
| 배경 | White |
| 테두리 | 1px Neutral 200 |
| 선택 시 테두리 | 2px Core Blue 500 |
| 선택 시 배경 | Core Blue 50 |
| Radius | 12px |
| 패딩 | 16px |

---

## States (상태)

| 상태 | 시각적 표현 |
|------|-----------|
| Default (미선택) | 회색 원/박스 테두리 |
| Selected (선택됨) | Core Blue 내부 채움 또는 테두리 강조 |
| Hover | 배경 Core Blue 50 |
| Focused | 2px Core Blue 500 외곽 |
| Disabled (미선택) | Neutral 100 테두리, Neutral 300 텍스트 |
| Disabled (선택됨) | Neutral 200 채움, Neutral 400 텍스트 |

---

## Specification (스펙)

### Default Type 정렬

- **수직 정렬 (Vertical)**: 항목들이 위에서 아래로 나열
- **수평 정렬 (Horizontal)**: 항목들이 좌에서 우로 나열
- 항목 간 간격: 12px (수직), 16px (수평)

### Box Type 정렬

- **2열 그리드**: 카드형 선택지 2개씩 배치
- **전체 너비**: 선택지가 1~2개일 때 전체 너비 사용
- 카드 간 간격: 8px

---

## 사용 원칙

1. **라디오 버튼 최소 2개**: 라디오 버튼은 반드시 2개 이상의 선택지와 함께 사용한다.
2. **기본값 설정**: 가능하면 하나의 기본 선택값을 미리 지정한다.
3. **Box Type 활용**: 선택지에 추가 설명이 필요하면 Box Type을 사용한다.
4. **레이블 명확성**: 각 선택지의 레이블은 간결하고 명확하게 작성한다.
