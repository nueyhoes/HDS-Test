# Grid & Spacing & Resolution

> 키워드: grid, spacing, resolution, 그리드, 스페이싱, 간격, 해상도, layout, 레이아웃, column, margin, gutter, breakpoint

그리드 시스템은 Column, Gutter, Margin 세 가지 요소로 구성되어 사각형의 나눗셈으로 정렬감을 잡아 정보들을 올바르게 구현합니다.

---

## Grid (그리드)

### Grid Unit

| 요소 | 설명 |
|------|------|
| **Column** | 콘텐츠가 배치되는 세로 영역 |
| **Gutter** | Column 사이의 간격 |
| **Margin** | 화면 양쪽 여백 |

### Grid System

#### Tablet

| 속성 | 값 |
|------|-----|
| Columns | 8 |
| Gutter | 16px |
| Margin | 24px |

#### Web Desktop

| 속성 | 값 |
|------|-----|
| Columns | 12 |
| Gutter | 24px |
| Margin | 40px |

#### Web Desktop (Wide)

| 속성 | 값 |
|------|-----|
| Columns | 24 |
| Gutter | 16px |
| Margin | 40px |

---

## Spacing (스페이싱)

> 스페이싱은 간결한 간격 수치를 사용하여 UI 요소간 너비를 제어하며 긴밀하게 연관된 전환적 변환을 도와줍니다.

### Spacing Unit

4px 기반 8pt 그리드 시스템 사용.

| 토큰 | 값 | 용도 |
|------|-----|------|
| Spacing-0 | 0px | 간격 없음 |
| Spacing-1 | 2px | 최소 간격 |
| Spacing-2 | 4px | 아주 작은 간격 |
| Spacing-3 | 8px | 작은 간격 (기본 내부 패딩) |
| Spacing-4 | 12px | 중소 간격 |
| Spacing-5 | 16px | 중간 간격 (기본 컴포넌트 간격) |
| Spacing-6 | 20px | 중대 간격 |
| Spacing-7 | 24px | 큰 간격 |
| Spacing-8 | 32px | 더 큰 간격 |
| Spacing-9 | 40px | 섹션 간격 |
| Spacing-10 | 48px | 대형 섹션 간격 |
| Spacing-11 | 56px | 최대 간격 |
| Spacing-12 | 64px | 페이지 레벨 간격 |

### Spacing Structure (스페이싱 구조)

- **Padding**: 컴포넌트 내부 여백
- **Margin**: 컴포넌트 외부 여백
- **Gap**: Flex/Grid 아이템 간 간격

---

## Resolution (해상도)

> 올바른 활용 방법으로 해상도별 환경에 따라 레이아웃 패턴을 따르는 것이 좋으며, 각 척도의 가이드는 최대한 따르도록 합니다.

### Web Mobile

| 플랫폼 | 기준 해상도 | 특이사항 |
|--------|-----------|---------|
| Web Mobile | 360px | 기본 모바일 웹 |
| iOS | 375px / 390px | iPhone 기준 |
| Android | 360px / 412px | Android 기준 |

### Web Desktop

| 브레이크포인트 | 범위 | Container |
|------------|------|-----------|
| Full | 1920px 이상 | Max Container |
| Desktop | 1280px ~ 1919px | 1200px |
| Tablet | 768px ~ 1279px | 100% - 48px |
| Fold | 512px ~ 767px | 100% - 32px |

### Break Point (브레이크포인트)

| 이름 | 기준 너비 | Container 너비 | Margin |
|------|---------|--------------|--------|
| Full | ≥ 1920px | 1880px | 20px |
| Web Desktop | ≥ 1280px | 1200px | 40px |
| Tablet | ≥ 768px | fluid | 24px |

---

## 사용 원칙

1. **4px 배수 원칙**: 모든 간격은 4px의 배수로 설정한다.
2. **그리드 벗어남 금지**: 콘텐츠는 반드시 Column 안에 배치한다.
3. **해상도별 대응**: 각 브레이크포인트에 맞는 레이아웃 패턴을 따른다.
4. **Margin 일관성**: 동일 화면 내 좌우 Margin은 항상 동일하게 적용한다.
