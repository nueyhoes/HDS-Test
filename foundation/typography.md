# Typography (타이포그래피)

> 키워드: typography, 타이포그래피, 폰트, font, 텍스트, text, 글꼴, 글자 크기, font size, font weight, line height, letter spacing

타이포그래피는 프로덕트와 사용자가 커뮤니케이션하는 주요 요소입니다. 목적과 기능에 따라 유의하여 사용합니다.

---

## Font Face

- **폰트**: Pretendard
- **지원 언어**: 한국어, 영문, 숫자, 특수문자

---

## Font Scale (폰트 스케일)

| 이름 | 토큰 | Weight | Size | Line Height | Letter Spacing | 용도 |
|------|------|--------|------|-------------|----------------|------|
| 헤드라인 1 | H1 | Medium (500) | 40px | 56px | -0.8% | 최상위 제목 |
| 헤드라인 2 | H2 | Medium (500) | 36px | 44px | -0.4% | 주요 섹션 제목 |
| 헤드라인 3 | H3 | Medium (500) | 32px | 40px | -0.4% | 서브 섹션 제목 |
| 헤드라인 4 | H4 | Medium (500) | 28px | 36px | -0.4% | 소섹션 제목 |
| 포인트 텍스트 | P1 | Bold (700) | 26px | 34px | -0.4% | 강조 포인트 텍스트 |
| 컨텐츠 타이틀 1 | C1 | Bold (700) | 22px | 30px | -0.4% | 카드/컨텐츠 제목 |
| 컨텐츠 타이틀 2 | C2 | Bold (700) | 18px | 26px | -0.4% | 서브 컨텐츠 제목 |
| 컨텐츠 타이틀 3 | C3 | Medium (500) | 17px | 23px | 0% | 소제목 |
| 바디 1 | B1 | Regular (400) | 15px | 23px | 0% | 본문 텍스트 (기본) |
| 바디 2 | B2 | Regular (400) | 14px | 22px | 0% | 본문 텍스트 (보조) |
| 라벨 | L1 | Regular (400) | 9px | 13px | 0% | 레이블, 뱃지 |

---

## Font Variation (폰트 변형)

### Headline
- **Case A**: 기본 (흰 배경)
- **Case B**: 다크 배경
- **Case C**: 컬러 배경

### Point Text (포인트 텍스트)
- **Case A**: 기본
- **Case B**: Bold 강조
- **Case C**: 컬러 강조

### Company Title (회사명/브랜드명)
- **Case A**: 기본
- **Case B**: 강조형

### Body (바디)
- **Case A**: 일반 본문
- **Case B**: 긴 본문
- **Case C**: 리스트형 본문
- **Case D**: 다중 컬럼 본문

### Caption / Tooltip / Disclaimer
- **Case A**: 기본 캡션
- **Case B**: 툴팁형
- **Case C**: 면책 조항형 (작은 텍스트)

---

## Font Color (폰트 컬러)

### Light 배경 기준

| 용도 | 토큰 | Hex |
|------|------|-----|
| Main Text | Neutral 900 | `#1A1A1A` |
| Sub Text 1st | Neutral 700 | `#474747` |
| Sub Text 2nd | Neutral 600 | `#5C5C5C` |
| Sub Text 3rd | Neutral 500 | `#7A7A7A` |
| Body Text | Neutral 800 | `#2E2E2E` |
| Title Text | Neutral 900 | `#1A1A1A` |
| Disabled Text | Neutral 400 | `#9B9B9B` |

### Dark 배경 기준

| 용도 | Hex |
|------|-----|
| Main Text | `#FFFFFF` |
| Sub Text | `#EBEBEB` |
| Disabled Text | `#7A7A7A` |

---

## 타이포그래피 사용 원칙

1. **계층 구조 유지**: H1 → H2 → H3 → H4 → C1 → B1 순서로 위계를 지킨다.
2. **본문 기본**: B1(15px) 또는 B2(14px) 사용.
3. **최소 폰트 사이즈**: L1(9px) 이하는 사용하지 않는다.
4. **Line Height**: 정해진 line-height를 반드시 준수한다 (임의 수정 금지).
5. **Letter Spacing**: 헤드라인 계열은 음수(-) 자간 적용.
