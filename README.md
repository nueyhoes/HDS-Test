# 디자인 시스템 문서 (Design System Documentation)

브랜드를 상징하고, 스타일을 표현하며 기능을 시각화하는 구성요소 모음입니다.

## 문서 구조

```
design-system/
├── foundation/         # 파운데이션 (기본 디자인 원칙)
│   ├── color.md
│   ├── typography.md
│   ├── grid-spacing.md
│   ├── elevation.md
│   ├── decorate.md
│   └── iconography.md
└── components/         # 컴포넌트 (UI 구성요소)
    ├── button.md
    ├── text-field.md
    ├── selections.md
    ├── header.md
    ├── navigation.md
    ├── tab.md
    ├── flag.md
    ├── feedback.md
    └── picker.md
```

---

## Foundation (파운데이션)

| 항목 | 설명 |
|------|------|
| [Color](./foundation/color.md) | 14가지 색상 팔레트 × 10단계 스케일 |
| [Typography](./foundation/typography.md) | Pretendard 폰트, H1~B4 스케일, 컬러 규칙 |
| [Grid & Spacing](./foundation/grid-spacing.md) | Grid 시스템, Spacing 단위, 해상도별 Resolution |
| [Elevation](./foundation/elevation.md) | 그림자 3단계 (Normal / Strong / Heavy) |
| [Decorate](./foundation/decorate.md) | Radius, Border, Opacity, Blur |
| [Iconography](./foundation/iconography.md) | 아이콘 그리드, 사이즈, 네이밍 규칙, 드로잉 가이드 |

---

## Components (컴포넌트)

| 컴포넌트 | 설명 |
|---------|------|
| [Button](./components/button.md) | Primary, Secondary, Tertiary, Text Button, FAB |
| [Text Field](./components/text-field.md) | Default, TextArea, Unit, Range, With Button, Sensitive, Search |
| [Selections](./components/selections.md) | Radio Button (Default Type, Box Type) |
| [Header](./components/header.md) | Main Type, Sub Type |
| [Navigation](./components/navigation.md) | Bottom Navigation (iOS / AOS) |
| [Tab](./components/tab.md) | Line Type, Chip Type |
| [Flag](./components/flag.md) | Status, Category, Tone 8색상 |
| [Feedback](./components/feedback.md) | Bottom Sheet, Popup, Alert, Infobox, Tooltip, Toast, Snackbar |
| [Picker](./components/picker.md) | Single Column, Dual Column, Calendar |

---

> ⏳ 추가 예정: Card & Banner, Error & Empty
