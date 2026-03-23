# Navigation (네비게이션)

> 키워드: navigation, 네비게이션, bottom navigation, 탭바, tab bar, 하단바, GNB, 메뉴, iOS, Android, AOS

---

## 개요

네비게이션은 앱의 주요 섹션 간 이동을 위한 하단 탐색 컴포넌트입니다.

---

## Variant (종류)

### Bottom Navigation (하단 네비게이션)

화면 하단에 고정되는 주요 탐색 메뉴.

---

## Platform (플랫폼별 스펙)

### iOS

| 속성 | 값 |
|------|-----|
| 높이 | 49px + Safe Area |
| 배경 | White / 반투명 |
| 아이템 수 | 3 ~ 5개 |
| 아이콘 크기 | 24px |
| 레이블 폰트 | L1 (9px / Regular) |
| 선택 색상 | Core Blue 500 |
| 미선택 색상 | Neutral 400 |
| Home Indicator 영역 | 34px 확보 필요 |

### AOS (Android)

| 속성 | 값 |
|------|-----|
| 높이 | 56px + Navigation Bar |
| 배경 | White |
| 아이템 수 | 3 ~ 5개 |
| 아이콘 크기 | 24px |
| 레이블 폰트 | L1 (9px / Regular) |
| 선택 색상 | Core Blue 500 |
| 미선택 색상 | Neutral 400 |

---

## Item Count (아이템 개수별)

### 3 Items (3개)

| 속성 | 값 |
|------|-----|
| 각 아이템 너비 | 전체 너비 ÷ 3 |
| 아이콘-레이블 간격 | 4px |

### 4 Items (4개)

| 속성 | 값 |
|------|-----|
| 각 아이템 너비 | 전체 너비 ÷ 4 |
| 아이콘-레이블 간격 | 4px |

### 5 Items (5개)

| 속성 | 값 |
|------|-----|
| 각 아이템 너비 | 전체 너비 ÷ 5 |
| 아이콘-레이블 간격 | 4px |

---

## States (상태)

| 상태 | 아이콘 | 레이블 색상 |
|------|--------|-----------|
| Selected (선택됨) | Fill 아이콘 / Core Blue 500 | Core Blue 500 |
| Unselected (미선택) | Line 아이콘 / Neutral 400 | Neutral 400 |
| Disabled | Neutral 200 | Neutral 200 |

---

## Badge (배지)

알림 수 또는 새 항목을 표시할 때 사용.

| 타입 | 설명 | 위치 |
|------|------|------|
| Dot Badge | 빨간 점 (숫자 없음) | 아이콘 우측 상단 |
| Number Badge | 숫자 표시 (최대 99+) | 아이콘 우측 상단 |

---

## Specification (스펙)

| 속성 | 값 |
|------|-----|
| 컴포넌트 높이 (iOS) | 49px |
| 컴포넌트 높이 (AOS) | 56px |
| 아이콘 크기 | 24px |
| 아이콘-레이블 간격 | 4px |
| 레이블 폰트 | L1 (9px / Regular) |
| 좌우 패딩 | 0px (균등 분할) |
| 상단 구분선 | 1px Neutral 100 |

---

## 사용 원칙

1. **아이템 수 3~5개**: Bottom Navigation 아이템은 최소 3개, 최대 5개를 유지한다.
2. **레이블 필수**: 모든 아이템에 아이콘과 레이블을 함께 표시한다.
3. **선택 상태 명확화**: 현재 선택된 탭을 색상과 아이콘 스타일 변경으로 명확히 표시한다.
4. **Safe Area 준수**: iOS Home Indicator(34px), Android Navigation Bar 영역을 확보한다.
5. **고정 위치**: 스크롤과 무관하게 하단에 항상 고정한다.
