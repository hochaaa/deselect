# DE:SELECT

> **WE SELECT, YOU EXPERIENCE.**
> 오직 제품에만 집중하는 패션 큐레이션 플랫폼

**Live** → https://deselect.vercel.app/

![DE:SELECT Home](docs/screenshots/01-home.png)

## 프로젝트 소개

수많은 브랜드와 넘쳐나는 정보 속에서, 복잡한 쇼핑 정보보다 **제품 자체와 취향 탐색 경험**에 집중한 큐레이션 웹 서비스입니다. 사용자는 브랜드와 카테고리별로 제품을 둘러보고, 마음에 드는 제품과 브랜드를 저장하며, 스타일링 Q&A로 질문을 남길 수 있습니다.

## 디자인 방향

- **Editorial / Monochrome** — 흑백 중심의 절제된 팔레트와 큰 타이포그래피로 제품이 주인공이 되도록 구성
- **Sidebar 내비게이션** — 좌측 고정 사이드바로 Brands, Product, About Us, Styling Q&A 간 이동
- **Custom cursor & micro-interaction** — 데스크톱 전용 커스텀 커서와 hover 모션
- **Responsive** — 모바일 헤더 전용 레이아웃 제공

## 스크린샷

| Brands | Product |
| --- | --- |
| ![Brands](docs/screenshots/02-brands.png) | ![Product](docs/screenshots/03-product.png) |

| About | Styling Q&A |
| --- | --- |
| ![About](docs/screenshots/04-about.png) | ![Q&A](docs/screenshots/05-qna.png) |

## 주요 기능

- 브랜드별 제품 목록과 브랜드 상세 페이지
- 카테고리 및 서브카테고리 기반 제품 탐색
- 제품명 / 브랜드명 검색
- 가격순 및 최신순 정렬
- 제품 좋아요, 관심 브랜드 저장
- Supabase Auth 기반 로그인 / 회원가입
- 스타일링 Q&A 작성, 조회, 관리자 답변
- `profiles.role` 기반 관리자 권한 분기

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS |
| UI | Lucide React |
| Backend | Supabase (Auth, Database) |
| Deployment | Vercel |

## 직접 구현한 부분

- 기획부터 UI 디자인, 프론트엔드 구현, 배포까지 혼자 진행한 개인 프로젝트
- Supabase Auth와 DB를 연동한 로그인, 좋아요, 관심 브랜드, Q&A 데이터 흐름 설계
- 일반 사용자 / 관리자 권한 분기 및 Q&A 답변 기능
- 검색, 정렬, 카테고리 필터 등 탐색 로직을 `utils/`로 분리해 재사용
- 컴포넌트(`Layout`, `Product`, `Qna`, `Modal`, `Auth`) 단위 구조화

## 프로젝트 구조

```text
src/
  components/   Auth · Layout · Modal · Product · Qna
  pages/        Home · About · Brands · BrandDetail · Category · Search
                MyPage · Liked · Customer · QnaWrite · QnaDetail
  utils/        admin · constants · product · search · sort · validation
  App.jsx
  main.jsx
  supabase.js
```

## 실행 방법

```bash
npm install
cp .env.example .env   # Supabase URL / anon key 입력
npm run dev
```

```bash
npm run build          # 프로덕션 빌드 확인
```

## 참고

제품 이미지와 브랜드명은 서비스 시연을 위한 예시 데이터이며, 각 브랜드의 권리는 해당 브랜드에 있습니다.
