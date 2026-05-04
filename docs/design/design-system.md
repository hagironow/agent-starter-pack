# Design System

> design 에이전트가 프라이머리 컬러 선택 후 이 문서를 업데이트합니다.

## 컬러 시스템

### 프라이머리 컬러
- **Primary**: `var(--primary)` — 미설정 (design 에이전트 호출 필요)
- **Accent**: `var(--accent)` — CTA, 강조 요소
- **Destructive**: `var(--destructive)` — 에러, 삭제, 위험 액션

### 시맨틱 토큰

| 용도 | 변수 | 라이트 | 다크 |
|---|---|---|---|
| 페이지 배경 | `--background` | #FFFFFF | #0F0F0F |
| 기본 텍스트 | `--foreground` | #1A1A1A | #E0E0E0 |
| 카드/서피스 | `--card` | #F5F5F5 | #181818 |
| 보조 텍스트 | `--muted-foreground` | #737373 | #666666 |
| 보조 배경 | `--muted` | #F0F0F0 | #181818 |
| 테두리 | `--border` | #E5E5E5 | #1F1F1F |
| 입력 필드 배경 | `--input` | #E5E5E5 | #2A2A2A |
| 포커스 링 | `--ring` | primary 계열 | primary 계열 |

### 색상 사용 규칙
- **하드코딩 금지**: `color: #ff0000` 대신 `color: var(--destructive)`
- **시맨틱 우선**: 용도에 맞는 변수 사용. `--primary`는 브랜드, `--destructive`는 에러
- **다크 모드 자동 대응**: CSS 변수를 쓰면 `.dark` 클래스만으로 전환

## 타이포그래피

```css
--fs-xs:  12px    /* 캡션, 보조 텍스트 */
--fs-sm:  14px    /* 라벨, 태그 */
--fs-base: 16px   /* 본문 기본 */
--fs-lg:  18px    /* 서브 헤딩 */
--fs-xl:  20px    /* 섹션 타이틀 */
--fs-2xl: 24px    /* 페이지 타이틀 */
--fs-3xl: 30px    /* 히어로 */
```

- 기본 폰트: `var(--font-sans)` — 시스템 폰트 스택
- 코드 폰트: `var(--font-mono)` — 모노스페이스

## 스페이싱

4px 단위 시스템:
```
--space-1:  4px     --space-6:  24px
--space-2:  8px     --space-8:  32px
--space-3:  12px    --space-10: 40px
--space-4:  16px    --space-12: 48px
--space-5:  20px    --space-16: 64px
```

## 라운딩

```
--radius-sm:   4px     /* 작은 버튼, 태그 */
--radius-md:   6px     /* 기본 버튼, 입력 */
--radius-lg:   8px     /* 카드 */
--radius-xl:   12px    /* 모달, 큰 카드 */
--radius-2xl:  16px    /* 히어로 카드 */
--radius-full: 9999px  /* 원형 아바타, 뱃지 */
```

## 그림자

```
--shadow-sm:  미세한 구분 (카드 테두리 대용)
--shadow-md:  떠있는 느낌 (드롭다운, 팝오버)
--shadow-lg:  강한 부유감 (모달)
```

## 태그 시스템

상태/카테고리 라벨용 프리셋:
```html
<span class="tag tag-blue">진행 중</span>
<span class="tag tag-green">완료</span>
<span class="tag tag-amber">대기</span>
<span class="tag tag-red">긴급</span>
<span class="tag tag-violet">기능</span>
<span class="tag tag-gray">보류</span>
```

## 컴포넌트 관례

### 상태 표현
- 빈 상태: 아이콘 + 한 줄 안내 + 액션 버튼
- 로딩: skeleton 또는 spinner (프로젝트에 맞게)
- 에러: `var(--destructive)` 텍스트 + 재시도 버튼

### 반응형
- Mobile first
- 브레이크포인트는 프로젝트/프레임워크 기본값 따르기

### 접근성
- 포커스 상태: `outline: 2px solid var(--ring)`
- 색상 대비: WCAG AA 이상
- 인터랙티브 요소: 최소 44x44px 터치 영역
