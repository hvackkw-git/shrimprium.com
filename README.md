# shrimprium.com

Shrimprium 공식 웹사이트. Astro 정적 사이트.

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # dist/
```

| 경로 | 내용 |
|---|---|
| `src/pages/index.astro` | 게임 소개 — 스크롤하면 별들이 이어지는 이야기 |
| `src/scripts/cosmos.js` | 배경 별자리 캔버스 (장면 전환, 연결선, 성운) |
| `src/content/devlog/` | 데브로그 글 (`.md` 하나 = 글 하나) |
| `src/pages/cave.astro` | ShrimpCave(집중·휴식 타이머) 소개 — 스크롤하면 지층을 따라 내려감. 한눈에 보기·FAQ·구조화 데이터 포함 |
| `src/assets/cave/` | ShrimpCave 그림 (shrimpdrill 레포의 아이콘·수조 미리보기·지층 원화·새우) |
| `public/og-cave.jpg` | ShrimpCave 링크 미리보기 이미지 (1200×630) |
| `public/llms.txt` | AI 검색용 사이트 요약 (Shrimprium·ShrimpCave) |
| `src/site.js` | 게임 주소, ShrimpCave 주소·스토어 주소(비우면 Coming soon), 문의 이메일 |
| `public/privacy.html` | 개인정보처리방침 |
| `src/pages/booth.astro` | 전시 부스 수조 링크 `/booth/#<토큰>` — 헤더 아래 화면에 게임의 단일 수조 뷰어(`/mytank/<토큰>?single=1`)만 맞춰 띄움. 바닥글 없음, 검색·사이트맵 제외 |

## 데브로그 글 쓰기

`src/content/devlog/YYYY-MM-DD-slug.md`

```md
---
title: 글 제목
date: 2026-09-25
summary: 목록에 보일 한 줄 (선택)
---

본문
```

## 폰트

- [Pretendard](https://github.com/orioncactus/pretendard) — SIL OFL 1.1, 상업적 이용 가능
- [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) — SIL OFL 1.1, 상업적 이용 가능 (로고)
