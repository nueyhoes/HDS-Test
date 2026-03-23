# Tab (탭)

> 키워드: tab, 탭, line tab, chip tab, 필터, 카테고리, 2depth, fixed, flexible, 고정 탭, 스크롤 탭

---

## 개요

탭은 동일 화면 내 콘텐츠를 카테고리별로 구분하여 탐색할 수 있게 해주는 컴포넌트입니다.

---

## Variant (종류)

### 1. Line Type (라인 탭)

최상위 정보 계층을 구분하는 기본 탭 유형으로, 필요 시 Chip Type과 조합하여 2depth 구조로 확장할 수 있습니다.

#### Fixed Type (고정 탭)

모든 탭이 균등한 너비로 화면을 꽉 채우는 방식.

| 속성 | 값 |
|------|-----|
| 높이 | 48px |
| 너비 | 전체 너비 ÷ 탭 개수 (균등 분할) |
| 최대 탭 수 | 4개 |
| 선택 인디케이터 | 하단 2px 라인, Core Blue 500 |
| 배경 | White |
| 선택 텍스트 | Core Blue 500 / C3 (17px/Medium) |
| 미선택 텍스트 | Neutral 400 / C3 (17px/Regular) |

#### Flexible Type (유연 탭 / 스크롤 탭)

탭 내용에 따라 너비가 달라지며 좌우 스크롤이 가능한 방식.

| 속성 | 값 |
|------|-----|
| 높이 | 48px |
| 너비 | 콘텐츠(텍스트) + 좌우 패딩 16px |
| 스크롤 | 가로 스크롤 |
| 선택 인디케이터 | 하단 2px 라인, Core Blue 500 |
| 좌우 여백 | 시작: 16px, 아이템 간격: 0px |

---

### 2. Chip Type (칩 탭)

Line Type 하위에서 세부 콘텐츠 그룹을 구분하는 보조 탭 유형으로, 2depth 탐색 구조에서 사용합니다.

#### Fixed Type (고정 칩)

| 속성 | 값 |
|------|-----|
| 높이 | 36px |
| Radius | 8px |
| 선택 배경 | Core Blue 500 |
| 선택 텍스트 | White |
| 미선택 배경 | Neutral 100 |
| 미선택 텍스트 | Neutral 600 |

#### Flexible Type (유연 칩)

| 속성 | 값 |
|------|-----|
| 높이 | 36px |
| 너비 | 콘텐츠 + 좌우 패딩 12px |
| Radius | 8px |
| 가로 스크롤 | 가능 |

#### Filter Type (필터 칩)

| 속성 | 값 |
|------|-----|
| 높이 | 36px |
| 너비 | 콘텐츠 + 좌우 패딩 12px |
| Radius | 8px |
| 우측 아이콘 | 드롭다운 화살표 (`f-icon-chevron-down`) |

**Filter Type 하위 유형**:
- **Period (기간형)**: 날짜/기간 필터 (`1개월`, `3개월`, `6개월`, `1년`, `직접 입력`)
- **Amount (금액형)**: 금액 범위 필터

---

## States (상태)

| 상태 | 설명 |
|------|------|
| Selected | 선택된 탭 - 인디케이터/배경 활성화 |
| Default | 미선택 탭 |
| Hover | 마우스 오버 - 배경 Neutral 50 |
| Disabled | 비활성 - Neutral 200 텍스트 |

---

## 2depth 조합 구조

```
[Line Type - Flexible]  ← 1depth: 주요 카테고리
  전체  |  진행중  |  완료  |  취소

  [Chip Type - Flexible]  ← 2depth: 세부 필터
    전체  기간  금액  상태
```

---

## Specification (스펙)

### Line Type

| 속성 | 값 |
|------|-----|
| 높이 | 48px |
| 하단 인디케이터 두께 | 2px |
| 인디케이터 색상 | Core Blue 500 |
| 하단 구분선 | 1px Neutral 100 |
| 텍스트 폰트 | C3 (17px / Medium 선택 / Regular 미선택) |

### Chip Type

| 속성 | 값 |
|------|-----|
| 높이 | 36px |
| Radius | 8px |
| 내부 패딩 | 좌우 12px |
| 텍스트 폰트 | B1 (15px / Medium 선택 / Regular 미선택) |

---

## 사용 원칙

1. **Line Type 우선**: 최상위 탐색에는 Line Type을 사용한다.
2. **Chip Type은 2depth**: Chip Type은 Line Type 하위에서만 사용한다.
3. **Fixed vs Flexible**: 탭이 4개 이하이면 Fixed, 5개 이상이면 Flexible을 사용한다.
4. **탭 레이블 간결화**: 탭 레이블은 2~5자 이내로 간결하게 유지한다.
5. **스크롤 힌트**: Flexible Type에서 더 많은 탭이 있음을 시각적으로 암시한다.
