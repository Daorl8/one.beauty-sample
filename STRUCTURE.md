# STRUCTURE · one.beauty-sample (v0.1 · 원페이지 · Mocha Arch)

```
one.beauty-sample/
├─ index.html                 단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml              name = one-beauty-sample → one-beauty-sample.lgt3232.workers.dev (폴더 점 → 하이픈 · R-15)
├─ .assetsignore              img/ · _old/ · 문서 · _deploy 배포 제외
├─ ob-cormorant-v01.woff2     영문 세리프(Cormorant Garamond 400–600 · 라틴만)
├─ ob-pretendard-v01.woff2    본문 · 한글(Pretendard 300–600 · 페이지 글자만)
├─ ob-hero.webp               히어로 아치(img #7 · 위 자막 잘라냄)
├─ ob-macro.webp              LASH Extension(img #5 위)
├─ ob-studio-1.webp           LASH Lash Lift(img #22 아래)
├─ ob-w1~w6.webp              WORKS 시술 후(img #3 · 6 · 9 · 11 · 13 · 15 한 컷씩)
├─ ob-studio-2 / gift / card .webp   STUDIO(img #34 · #19 · #20)
├─ og-onebeauty.jpg · favicon.png
├─ img/                       원본 36장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더 → 히어로 → `#point`(띠) → `#lash` → `#works`(띠) → `#studio` → `#booking`(띠) → `#visit` → 푸터(짙은 모카) + 모바일 `.quick`.

## 규칙
- 색: 크림 바탕 · 모카 #6B5547 = 글자 강조 · 버튼, 토프 #9A8272 = 선 · 테두리 · 숫자 장식만(글자 대비 부족).
- 모서리 2px, 아치(`.arch`)만 예외(다올 승인 · 전단 모양).
- 세리프(OB Serif)는 영문 제목만, 제목 굵기 500 명시(R-58).
- 나타나기 상태 클래스 `is-in`(R-57).
- 같은 문구 3곳 이상 금지(R-51): 「100% 예약제 · 당일 예약 가능」은 히어로 태그 + BOOKING 두 곳.

## 링크
- 카카오채널 `pf.kakao.com/_jpimX` · 전화 010-9488-1139 · 인스타 @one.__.beauty · 카카오맵 검색 「창원코아상가」
