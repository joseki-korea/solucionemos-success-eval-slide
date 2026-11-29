# solucionemos-success-eval-slide

솔루시오네모스 충북청창사 16기 성공평가 정적 HTML 발표자료 / Static HTML presentation deck (17 slides) for the Solucionemos Chungbuk Youth Startup Academy 16th evaluation.

## What / 개요
- **Purpose**: Self-contained browser slide deck with chapter navigation, search, table of contents, and presenter notes (`noindex,nofollow`).
- **Structure**: `index.html` (slide viewer & deck), `css/` (deck & IR component styles), `js/` (slide navigation, menu, interactions), `assets/` (media assets), `stock_출처.md` (stock asset attribution).

## Owner / 담당
- **Owner**: Solucionemos (`joseki-korea`)
- **Visibility**: Public
- **Live URL**: https://solucionemos-success-eval-slide.vercel.app

## Run / 로컬 실행
No build step is required. Serve the repository root with any static HTTP server:
```bash
python3 -m http.server 8080
# Open http://127.0.0.1:8080
```
Shortcuts: `T` (table of contents), `Ctrl/Cmd+K` (search), `S` (speaker notes).

## Deploy / 배포
- **Target**: Vercel Git-source static deployment from `main` (root static files).

## Status / 상태
- **Status**: Active presentation deck (`v36`).
- **Notes**: Public repository; never commit private credentials or internal-only data.
