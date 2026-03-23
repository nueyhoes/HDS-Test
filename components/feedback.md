# Feedback (피드백)

> 키워드: feedback, 피드백, bottom sheet, 바텀시트, popup, 팝업, alert, 얼럿, infobox, 인포박스, tooltip, 툴팁, toast, 토스트, snackbar, 스낵바, 알림, 다이얼로그, modal, 모달

---

## 개요

Feedback 컴포넌트는 사용자에게 정보를 전달하거나 확인을 요청하는 다양한 오버레이/알림 컴포넌트 모음입니다.

---

## 1. Bottom Sheet (바텀시트)

화면 하단에서 올라오는 시트형 컴포넌트.

### Variant

| 타입 | 설명 |
|------|------|
| 기본형 | 제목 + 내용 + 버튼 |
| 리스트형 | 선택 가능한 목록 |
| 커스텀형 | 자유로운 내부 구성 |

### Specification

| 속성 | 값 |
|------|-----|
| 최소 높이 | 콘텐츠 높이 + Safe Area |
| 최대 높이 | 화면 높이의 90% |
| 상단 Radius | 24px |
| 핸들 바 | 너비 40px, 높이 4px, Neutral 200, Radius 2px |
| 배경 딤 | Black 60% Opacity |
| 좌우 패딩 | 16px |
| 상단 패딩 | 12px (핸들 포함) |
| 하단 패딩 | Safe Area + 16px |

### Composition Rules

- 핸들 바는 상단 중앙에 배치
- 닫기(X) 버튼: 우측 상단 (선택)
- 버튼 영역: 하단 고정, 1~2개 버튼

---

## 2. Popup (팝업)

화면 중앙에 표시되는 작은 다이얼로그.

### Variant

| 타입 | 설명 |
|------|------|
| 기본형 | 제목 + 내용 + 버튼 1~2개 |
| 이미지형 | 이미지 + 내용 + 버튼 |
| 입력형 | 제목 + 입력 필드 + 버튼 |

### Specification

| 속성 | 값 |
|------|-----|
| 너비 | 화면 너비 - 40px (좌우 20px) |
| 최대 너비 | 320px |
| Radius | 24px |
| 배경 딤 | Black 60% Opacity |
| 내부 패딩 | 24px |
| 버튼 간격 | 8px |

### Composition Rules

- 타이틀: C1 (22px/Bold), 중앙 정렬
- 내용: B1 (15px/Regular), 중앙 정렬
- 버튼: Large 크기, 1개(전체너비) 또는 2개(균등 분할)

---

## 3. Alert (얼럿)

중요한 정보나 확인이 필요한 상황에 사용하는 시스템 다이얼로그.

### Variant

| 타입 | 설명 |
|------|------|
| 정보형 | 정보 전달 (확인 버튼만) |
| 확인형 | 확인/취소 선택 요청 |
| 위험형 | 삭제/위험 액션 확인 |

### Specification

| 속성 | 값 |
|------|-----|
| 너비 | 280px ~ 320px |
| Radius | 24px |
| 배경 딤 | Black 60% Opacity |
| 내부 패딩 | 24px |
| 아이콘 크기 | 32px (선택) |

### Composition Rules

- 타이틀: C2 (18px/Bold), 중앙 정렬
- 내용: B2 (14px/Regular), 중앙 정렬
- 위험형은 Negative(빨간) 버튼 사용

---

## 4. Infobox (인포박스)

인라인으로 표시되는 정보/안내 박스.

### Variant

| 타입 | 배경 | 아이콘 색상 | 용도 |
|------|------|-----------|------|
| Info | Core Blue 50 | Core Blue 500 | 일반 정보 |
| Success | Core Green 50 | Core Green 400 | 성공/완료 안내 |
| Warning | Core Yellow 50 | Core Yellow 400 | 주의 사항 |
| Error | Core Red 50 | Core Red 500 | 오류/위험 안내 |

### Specification

| 속성 | 값 |
|------|-----|
| 좌측 아이콘 | 24px |
| Radius | 12px |
| 내부 패딩 | 16px |
| 테두리 | 1px (Variant 색상 기준) |
| 텍스트 폰트 | B2 (14px/Regular) |

---

## 5. Tooltip (툴팁)

특정 UI 요소에 대한 부가 설명을 제공하는 말풍선.

### Variant

| 방향 | 설명 |
|------|------|
| Top | 요소 상단에 표시 |
| Bottom | 요소 하단에 표시 |
| Left | 요소 좌측에 표시 |
| Right | 요소 우측에 표시 |

### Specification

| 속성 | 값 |
|------|-----|
| 배경 | Neutral 900 |
| 텍스트 | White, B2 (14px/Regular) |
| Radius | 8px |
| 내부 패딩 | 8px 12px |
| 최대 너비 | 240px |
| 화살표 크기 | 8px × 6px |

### Interaction Rules

- **트리거**: 터치/클릭 또는 호버
- **자동 닫힘**: 다른 영역 터치 시 닫힘
- **지속 시간**: 자동 표시 시 3초 후 사라짐

---

## 6. Toast (토스트)

화면 상단 또는 하단에 잠깐 표시되는 피드백 메시지.

### Variant

| 타입 | 아이콘 | 배경 |
|------|--------|------|
| Default | 없음 | Neutral 900 |
| Success | 체크 아이콘 | Core Green |
| Error | X 아이콘 | Core Red |
| Info | i 아이콘 | Core Blue |

### Specification

| 속성 | 값 |
|------|-----|
| 높이 | 48px |
| 너비 | 화면 너비 - 32px |
| Radius | 12px |
| 내부 패딩 | 좌우 16px |
| 텍스트 폰트 | B1 (15px/Regular), White |
| 위치 | 하단 기준 Safe Area + 16px |
| Elevation | Strong Shadow |

### Interaction Rules

- **기본 노출 시간**: 2~4초
- **슬라이드 인/아웃**: 하단에서 슬라이드 업 애니메이션
- **중첩 방지**: 최대 1개만 동시 표시

---

## 7. Snackbar (스낵바)

토스트보다 긴 메시지 또는 액션 버튼이 포함된 피드백 바.

### Variant

| 타입 | 설명 |
|------|------|
| 기본형 | 텍스트만 |
| 액션형 | 텍스트 + 텍스트 버튼 |

### Specification

| 속성 | 값 |
|------|-----|
| 높이 | 56px |
| 너비 | 화면 너비 - 32px |
| 배경 | Neutral 900 |
| Radius | 12px |
| 텍스트 폰트 | B1 (15px/Regular), White |
| 액션 버튼 | Text Button, Core Blue 200 |
| 위치 | 하단 네비게이션 위 |

---

## 사용 원칙

1. **용도에 맞는 선택**:
   - 중요 확인 필요 → Alert/Popup
   - 선택지 제공 → Bottom Sheet
   - 인라인 안내 → Infobox
   - 간단한 피드백 → Toast/Snackbar
   - 부가 설명 → Tooltip

2. **딤 처리**: Bottom Sheet, Popup, Alert는 반드시 배경 딤(60%)을 적용한다.
3. **Toast 중첩 금지**: 동시에 여러 Toast가 표시되지 않도록 한다.
4. **자동 닫힘 제공**: Toast는 자동 닫힘, 나머지는 명시적 닫기 액션 제공.
5. **접근성**: 알림 메시지는 스크린 리더가 읽을 수 있도록 ARIA 속성을 적용한다.
