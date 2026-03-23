# Iconography (아이코노그래피)

> 키워드: icon, iconography, 아이콘, 아이코노그래피, 아이콘 사이즈, 네이밍, naming, grid, keyline, svg, 벡터

아이콘은 기능, 형태, 사물의 성질을 기후로 만든 시각 언어로 한정된 공간에서 효율적으로 정보를 전달합니다.

---

## Grid & Keyline (그리드 & 키라인)

### Grid

- **기본 사이즈**: 24px × 24px
- **그리드**: 24px 정사각형 기준

### Keyline

키라인은 아이콘의 시각적 균형을 맞추기 위한 안전 영역입니다.

| Keyline Shape | 크기 |
|--------------|------|
| Square (정사각형) | 18px × 18px |
| Circle (원형) | 20px diameter |
| Rectangle H (가로 직사각형) | 20px × 16px |
| Rectangle V (세로 직사각형) | 16px × 20px |

---

## Size (아이콘 사이즈)

| 사이즈 | 용도 |
|--------|------|
| 40px | 대형 강조 아이콘, 빈 상태(Empty State) |
| 32px | 중형 아이콘, 주요 기능 아이콘 |
| 24px | 기본 아이콘 (가장 많이 사용) |
| 16px | 소형 아이콘, 인라인 아이콘 |
| 12px | 최소형 아이콘, 뱃지 내 아이콘 |

### Touch Area (터치 영역)

- **최소 터치 영역**: 48px × 48px
- 아이콘이 24px이어도 터치 영역은 48px 확보

---

## Naming Convention (네이밍 규칙)

아이콘 네이밍은 아래 규칙을 따릅니다:

```
f-icon-{name}-{direction}-{state}
```

| 파트 | 설명 | 예시 |
|------|------|------|
| `f` | 고정 prefix | f |
| `icon` | 고정 | icon |
| `{name}` | 아이콘 이름 | arrow, chevron, close |
| `{direction}` | 방향 (선택) | up, down, left, right |
| `{state}` | 상태 (선택) | on, off, fill |

**예시**:
- `f-icon-arrow-down-on`
- `f-icon-chevron-right`
- `f-icon-close`
- `f-icon-check-fill`

---

## Drawing Icon (아이콘 드로잉 가이드)

### Variants (종류)

| 타입 | 설명 |
|------|------|
| **Line** | 외곽선(stroke)으로 표현된 아이콘 |
| **Fill** | 채움(fill)으로 표현된 아이콘 |

### Stroke (선 굵기)

| 종류 | 속성 | 값 |
|------|------|-----|
| Default | Radius: Center, Weight | 1.5px |
| Accent A | Radius: Center, Weight | 2px |
| Accent B | Radius: Center, Weight | 3px |

### Radius & Endcaps (모서리 및 끝처리)

| 속성 | 값 |
|------|-----|
| Stroke Join | Round |
| Stroke Cap (Start) | Round |
| Stroke Cap (End) | Round |
| Join | Round |

아이콘의 모든 선 끝과 꺾임은 Round 처리합니다.

---

## 사용 원칙

1. **24px 기본 원칙**: 특별한 이유 없이는 24px 아이콘을 기본으로 사용한다.
2. **터치 영역 확보**: 인터랙티브 아이콘은 반드시 48px 터치 영역을 확보한다.
3. **Line/Fill 일관성**: 한 화면 내에서 Line과 Fill 스타일을 혼용하지 않는다.
4. **네이밍 준수**: 반드시 `f-icon-` prefix로 시작하는 네이밍 규칙을 따른다.
5. **컬러 상속**: 아이콘 색상은 부모 요소의 색상을 상속받아 사용한다 (`currentColor`).
