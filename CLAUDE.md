# CLAUDE.md — FGS Ranking Mock

This file provides guidance for AI assistants working on this repository.

---

## Project Overview

**FGS Ranking Mock** is a static HTML prototype for a Japanese business performance ranking dashboard. It simulates a mobile-first business intelligence app where company members can view their ranking positions across various KPIs and enter financial data.

The project has no build system, no dependencies, and no server-side code. Everything runs directly in the browser.

---

## Repository Structure

```
fgs-ranking-mock/
├── index.html    — Ranking dashboard (display page)
├── input.html    — Company master settings + financial data entry form
└── CLAUDE.md     — This file
```

There are only two source files. All HTML, CSS, and JavaScript are co-located inside each file (no separate `.css` or `.js` files).

---

## Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Markup      | HTML5 (`lang="ja"`)                 |
| Styling     | CSS3 with custom properties (`:root`) |
| Scripting   | Vanilla JavaScript (ES6+), minified inline |
| Fonts       | Google Fonts — Noto Sans JP, DM Sans |
| Build tools | None                                |
| Tests       | None                                |
| CI/CD       | None                                |
| Package mgr | None                                |

---

## File Descriptions

### `index.html` — Ranking Dashboard

The main display screen for a user's ranking position.

**UI sections:**
- **Sticky header** — App logo (≋), title "新ランキング", notification badge, and "無礼塞" action button
- **Profile area** — Avatar (avatar initial "H"), username "098 ほーりーのランキング"
- **Rival button** — "ライバル設定" (rival settings)
- **Ranking card grid** — 2-column grid of 13 cards, each showing `current / total` rank out of 89 participants
- **Bottom nav** — 6 tabs: ホーム, ダイアリー, 実行記録, 数値記録, ポイント, more

**Card color categories:**
| Color  | CSS class | Meaning              | Count |
|--------|-----------|----------------------|-------|
| Red    | `.red`    | 無礼塞ランキング (primary KPI) | 1 |
| Yellow | `.yellow` | Financial metrics    | 3     |
| Blue   | `.blue`   | Point-based metrics  | 9     |

**Card data (current/total):**
- 無礼塞ランキング: 66/89
- 経常利益額（決算）: 65/89
- 売上伸び率（前年比）: 45/89
- 売上ランキング: 81/89
- P人気投票ポイント: 31/89
- Pサイト投稿ポイント: 49/89
- P経営者スキル・ポイント: 1/89
- P経営革新性ポイント: 47/89
- P経営力ポイント: 67/89
- P売上伸び率ポイント: 56/89
- P経常利益額（決算）ポイント: 48/89
- P経常利益伸額（決算）ポイント: 35/89
- P塞生貢献ポイント: 19/89

**CSS design tokens (`:root` in `index.html`):**
```css
--red: #E53935
--yellow: #FFD600
--blue: #03A9F4
--dark: #1a1a2e
--card-radius: 14px
--header-h: 56px
```

**Animation:** Cards use staggered `cardIn` keyframe animation with 0.05s delay increments per card.

**Responsive breakpoint:** `≤480px` — reduced padding, font sizes, and card dimensions.

---

### `input.html` — Data Entry Form

A two-tab interface for company setup and financial data input.

**Tab 1 — 会社マスター設定 (Company Master):**
- Company name field (default: `ITサービス株式会社`)
- Fiscal month selector (月: 1–12, default: 3 = March)
- Fiscal year selector (2024–2027, default: 2026)
- Live fiscal period preview showing 期首 (start), 期末 (end), 期名称 (period name)
- Save button that transitions to Tab 2

**Tab 2 — 売上・経常利益入力 (Sales & Profit Entry):**
- Dynamically generated 12-column table (months auto-calculated from fiscal settings)
- Two data rows: 売上（税抜）(Sales excl. tax) and 経常利益 (Operating Profit)
- Per-cell numeric inputs with inline validation (negative values styled red)
- Auto-calculated 年間合計 (annual total) column
- Clear and Save buttons with toast notifications

**Key JavaScript state:**
```js
let config = {
  companyName: 'ITサービス株式会社',
  fiscalMonth: 3,
  fiscalYear: 2026
};
```

**CSS design tokens (`:root` in `input.html`):**
```css
--primary: #3b7dd8
--primary-light: #e8f0fe
--primary-dark: #2a5ea0
--bg: #f2f4f7
--negative: #dc2626   /* red for negative values */
--success: #16a34a
--radius: 10px
```

---

## Development Conventions

### No build step
Open files directly in a browser. There is no `npm install`, `npm run dev`, or compilation step required.

### Inline code structure
All CSS is in `<style>` blocks and all JavaScript is in `<script>` blocks within each HTML file. Keep this pattern — do not split into separate files unless explicitly requested.

### JavaScript is minified inline
The JavaScript in both files is minified (single-line). When editing:
- Maintain the minified style for consistency, OR
- Add a comment block above explaining what a new function does
- Do not introduce external libraries or modules

### Japanese language
All user-facing text is in Japanese. Maintain Japanese for UI strings. Use Unicode escape sequences (`\uXXXX`) when adding text inside minified JS strings (as seen in `input.html`).

### No persistent storage
The current mock has no localStorage, sessionStorage, or API calls. The `saveData()` and `saveMaster()` functions only show toast notifications — they do not persist data. This is intentional for a mock/prototype.

### Responsive design
Both files support mobile viewports. Keep styles mobile-first and test at `≤480px` widths when making layout changes.

---

## Making Changes

### Editing cards in `index.html`
Each card follows this HTML pattern:
```html
<div class="card [red|yellow|blue]">
  <div class="card-title">カード名</div>
  <div class="card-body">
    <div class="card-icon">emoji</div>
    <div class="card-rank">
      <span class="current">NN</span>
      <span class="separator">／</span>
      <span class="total">89</span>
    </div>
  </div>
  <!-- optional: -->
  <div class="card-prev">前回 NN／89</div>
</div>
```

### Editing fiscal logic in `input.html`
The `getMonthYear(fm, fy, i)` function calculates the month/year for index `i` (0–11) in the fiscal year. It accounts for fiscal years that cross calendar years (e.g., April–March).

### Adding a new page/tab
Follow the pattern in `input.html`:
1. Add a `.page-tab` button with `onclick="showSection('id')"`
2. Add a `<div id="section-id" class="section">` container
3. The `showSection(n)` function handles visibility toggling

---

## Git Workflow

- **Active branch:** `claude/claude-md-mm203scr4viggsla-9TFGK`
- **Remote:** `http://local_proxy@127.0.0.1:55140/git/pcshop99/fgs-ranking-mock`
- Push with: `git push -u origin claude/claude-md-mm203scr4viggsla-9TFGK`
- Commits use the style: `"Add files via upload"` (simple, direct messages)

---

## Known Limitations (Mock Scope)

- All data is hardcoded — no API or database integration
- No user authentication
- No routing (direct file URLs only)
- Fiscal year dropdown only covers 2024–2027
- The `saveData()` function does not actually persist any data
- No accessibility (ARIA) attributes
- No PWA/service worker support
