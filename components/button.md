# Button (버튼)

> 키워드: button, 버튼, CTA, call to action, 클릭, 액션, primary, secondary, tertiary, FAB, floating action button, 비활성, disabled, loading

---

## 개요

버튼은 사용자의 액션을 유도하는 가장 기본적인 인터랙션 컴포넌트입니다.

---

## Variant (종류)

### 1. Primary Button

브랜드의 주요 액션에 사용합니다.

| 타입 | 배경색 | 텍스트 색상 | 용도 |
|------|--------|-----------|------|
| CTA | Core Blue 500 | White | 일반 주요 액션 |
| Positive | Core Green 400 | White | 완료, 확인, 긍정 액션 |
| Negative | Core Red 500 | White | 삭제, 취소, 위험 액션 |

### 2. Secondary Button

Primary 버튼과 함께 보조 액션에 사용합니다.

| 타입 | 배경색 | 테두리 | 텍스트 색상 |
|------|--------|--------|-----------|
| CTA | White | Core Blue 500 (1px) | Core Blue 500 |
| Positive | White | Core Green 400 (1px) | Core Green 400 |
| Negative | White | Core Red 500 (1px) | Core Red 500 |

### 3. Tertiary Button

최소한의 스타일로 보조 액션에 사용합니다.

| 타입 | 배경색 | 테두리 | 텍스트 색상 |
|------|--------|--------|-----------|
| Default | Neutral 50 | 없음 | Neutral 900 |
| CTA | Core Blue 50 | 없음 | Core Blue 500 |

### 4. Text Button

아이콘 또는 텍스트만으로 구성된 최소형 버튼.

| 타입 | 배경색 | 텍스트 색상 |
|------|--------|-----------|
| Default | 없음 | Neutral 700 |
| CTA | 없음 | Core Blue 500 |

### 5. FAB (Floating Action Button)

화면 위에 플로팅되는 액션 버튼.

| 타입 | 배경색 | 아이콘 색상 | Elevation |
|------|--------|-----------|-----------|
| Primary FAB | Core Blue 500 | White | Strong |
| Secondary FAB | White | Core Blue 500 | Strong |

---

## Size (사이즈)

| 사이즈 | 높이 | 패딩(좌우) | 폰트 | 용도 |
|--------|------|----------|------|------|
| XLarge | 56px | 24px | C2 (18px/Bold) | 주요 CTA, 전체 너비 버튼 |
| Large | 48px | 20px | C2 (18px/Bold) | 기본 버튼 |
| Medium | 40px | 16px | C3 (17px/Medium) | 일반 버튼 |
| Small | 32px | 12px | B1 (15px/Regular) | 컴팩트 버튼 |

---

## States (상태)

| 상태 | 설명 | 시각적 변화 |
|------|------|-----------|
| Default | 기본 상태 | 기본 스타일 |
| Hover | 마우스 오버 | 배경 16% 어두워짐 |
| Pressed | 클릭/탭 중 | 배경 24% 어두워짐 |
| Focused | 키보드 포커스 | 2px Accent 테두리 표시 |
| Disabled | 비활성 | Neutral 200 배경, Neutral 400 텍스트, 불투명도 40% |
| Loading | 로딩 중 | 텍스트 숨김, 스피너 표시 |

---

## 아이콘 사용 규칙

- **아이콘 위치**: 텍스트 좌측 또는 우측
- **아이콘 사이즈**: 버튼 사이즈에 맞게 (Large: 24px / Small: 16px)
- **아이콘 전용 버튼**: 정사각형 비율 유지

---

## 사용 원칙

1. **Primary는 1개**: 하나의 화면/섹션에 Primary 버튼은 1개만 사용한다.
2. **계층 구조 유지**: Primary → Secondary → Tertiary → Text 순서로 위계를 지킨다.
3. **버튼 텍스트 명확성**: "확인", "저장", "삭제" 등 액션이 명확한 텍스트 사용.
4. **Disabled 남용 금지**: 가능하면 이유를 설명하는 UI를 함께 제공한다.
5. **FAB 최소화**: FAB는 화면당 1개만 사용한다.
