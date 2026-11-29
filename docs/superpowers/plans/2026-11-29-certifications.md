# 證照與學習歷程區塊 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在「關於我」加證照摘要，並新增獨立的 `#certifications` 區塊，用精選作品集的卡片設計展示專業證照和課程證書，兩組都預設顯示 6 張。

**Architecture:** 全部改在 `index.html`（專案的慣例是單一檔案）。新增 `certifications` 資料陣列，由 JS 渲染卡片，點開時重用現有的 `openLightbox(index, gallery)`。Tailwind 是預先編譯的，新增 class 後要重新 build CSS。

**Tech Stack:** 靜態 HTML、Tailwind CSS 3.4（`npm run build:css`）、原生 JS。

**Spec:** `docs/superpowers/specs/2026-11-29-certifications-design.md`

## Global Constraints

- 只改 `index.html`；圖片放在 `assets/images/certs/`。
- 不動作品集的篩選、`#project-count`、`#project-modal`。
- 只做繁中；新增文字直接寫在 HTML/JS 裡，不加進 `translations`。
- 卡片樣式沿用 `bg-canvas rounded-xl card-shadow overflow-hidden group`、`grid sm:grid-cols-2 lg:grid-cols-3 gap-5 md:gap-8`。
- 改完任何 class 後執行 `npm run build:css`。
- 專案沒有測試框架：每個 task 用內建瀏覽器打開 `index.html`，用 `javascript_tool` 斷言 DOM 狀態，這就是該 task 的測試。

## Review Focus

1. **證照沒有圖片或圖片路徑錯誤**：縮圖用 `imgFallback(this, name)` 顯示名稱佔位圖，不可以出現破圖。
2. **某一組剛好 6 張或更少**：該組不顯示「顯示更多」按鈕。
3. **沒有任何 `featured` 證照**：開場不顯示標籤，只留「查看證照」連結；完全沒有證照時，整行都隱藏。
4. **點卡片上的「驗證 →」連結**：開新分頁，不能同時開 lightbox（連結的 z-index 要高過卡片按鈕）。
5. **暗黑模式與手機寬度（375px）**：卡片文字要看得清楚、開場的標籤要能換行，不可以超出畫面。

---

### Task 1: 資料、區塊骨架與卡片（兩組共用）

**Files:**
- Modify: `index.html`：在 `#ai-workflows` 的 `</section>` 之後、`#contact` 之前插入區塊；在 `const projects = [` 前面加資料；在 `renderProjects` 附近加渲染函式。

**Interfaces:**
- Produces:
  - `const certifications = [{ id, type: 'license'|'course', name, issuer, date, image, verifyUrl?, featured? }]`：先放 8 筆 license（其中 3 筆 `featured: true`、1 筆有 `verifyUrl`、1 筆 image 指到不存在的檔案）和 8 筆 course 示意資料。
  - DOM：`<section id="certifications">`、`#license-grid`、`#license-count`、`#course-grid`。
  - `function renderCertCard(cert, index): string`：兩組共用。
  - `function renderCertifications(): void`：渲染兩組並寫入 `#license-count`。

- [ ] **Step 1: 寫斷言**（打開頁面後在 `javascript_tool` 執行）

```js
const s = document.getElementById('certifications');
const cards = document.querySelectorAll('#license-grid article, #course-grid article');
[
  !!s,
  s.previousElementSibling.id === 'ai-workflows' && s.nextElementSibling.id === 'contact',
  cards.length === certifications.length,
  [...cards].every(a => a.querySelector('.h-48 img') && a.querySelector('h4')),
  document.getElementById('license-count').textContent === '8'
]
```

- [ ] **Step 2: 執行，確認失敗**：`s` 為 null，報錯。

- [ ] **Step 3: 實作**
  - 區塊標題照 `#portfolio` 的寫法：大標「證照與學習歷程」、副標「Certifications」、`h-1 w-16 bg-primary` 底線。
  - 兩組 h3 照 `skills.ownTitle` 的寫法：「專業證照 (<span id="license-count">)」、「課程證書」。
  - `renderCertCard` 直接照 `renderProjects` 的卡片結構：`h-48` 縮圖（`object-contain bg-canvas-soft`，hover 放大，`onerror="imgFallback(this, name)"`）、左下角 `bg-black/60` 小標籤放 issuer、`hr`、`p-6` 內放 h4 名稱（hover 變 `text-primary`）和日期。整張卡片覆蓋一個 `<button data-cert-type data-cert-index>`；有 `verifyUrl` 時，加 `relative z-30` 的「驗證 →」連結，`target="_blank" rel="noopener"`。
  - 用事件委派監聽兩個 grid 的點擊：`openLightbox(index, certs.filter(sameType).map(c => ({ src: c.image, caption: c.name })))`。

- [ ] **Step 4: 執行 Step 1 斷言**：全部為 `true`。壞圖那筆的 `src` 以 `data:image/svg` 開頭（Review Focus 1）。點一張卡片後截圖，確認 lightbox 有顯示，左右鍵只在同一組內切換。點「驗證 →」只開新分頁，`lightbox.open === false`（Review Focus 4）。

- [ ] **Step 5: Commit**：`feat: 新增證照區塊與卡片`

### Task 2: 兩組都預設顯示 6 張與「顯示更多」

**Files:**
- Modify: `index.html`（Task 1 的區塊與 `renderCertifications`）

**Interfaces:**
- Consumes: `renderCertCard`、`#license-grid`、`#course-grid`
- Produces: `#license-more-btn`、`#course-more-btn`；常數 `CERT_PREVIEW = 6`

- [ ] **Step 1: 寫斷言**

```js
const r = ['license', 'course'].map(t => {
  const visible = () => [...document.querySelectorAll(`#${t}-grid article`)].filter(a => a.offsetParent).length;
  const btn = document.getElementById(`${t}-more-btn`);
  const before = [visible() === 6, !btn.hidden];
  btn.click();
  return [...before, visible() === 8, btn.hidden];
});
r.flat()
```

- [ ] **Step 2: 執行，確認失敗**：`btn` 為 null。

- [ ] **Step 3: 實作**：每一組的第 7 張以後加 `hidden` class。該組數量 `<= CERT_PREVIEW` 時按鈕設 `hidden`。按下後移除該組所有 `hidden` 並隱藏按鈕。按鈕樣式沿用 `pill-button`，置中放在 grid 下方。

- [ ] **Step 4: 執行 Step 1 斷言**：全部為 `true`。把課程資料暫時改成 6 筆，確認 `#course-more-btn` 是 hidden（Review Focus 2），確認後還原。

- [ ] **Step 5: Commit**：`feat: 證照預設顯示 6 張與顯示更多`

### Task 3: 「關於我」證照摘要與導覽列

**Files:**
- Modify: `index.html`：`#about` 的 bio `<p>` 與按鈕列之間；桌機 nav（`desktop-nav-link`）和 `#mobile-menu`，加在 `#ai-workflows` 和 `#contact` 連結之間。

**Interfaces:**
- Consumes: `certifications`
- Produces: `#hero-certs`（容器）；`function renderHeroCerts(): void`

- [ ] **Step 1: 寫斷言**

```js
const h = document.getElementById('hero-certs');
const link = h.querySelector('a[href="#certifications"]');
[
  h.querySelectorAll('.hero-cert-tag').length === certifications.filter(c => c.featured).length,
  link.textContent.trim() === '查看證照 →',
  document.querySelector('.desktop-nav-link[href="#certifications"]').textContent.trim() === '證照',
  document.querySelector('#mobile-menu a[href="#certifications"]').textContent.trim() === '證照'
]
```

- [ ] **Step 2: 執行，確認失敗**：`h` 為 null。

- [ ] **Step 3: 實作**
  - `#hero-certs`：`flex flex-wrap items-center gap-2 justify-center md:justify-start mb-8`。每個 featured 證照產生一個 `<span class="hero-cert-tag tech-tag">`；最後一個是連結「查看證照 →」，`text-primary font-semibold hover:underline text-sm`。
  - bio `<p>` 的 `mb-8` 改成 `mb-4`，讓摘要貼近自我介紹。
  - 沒有 featured 時不產生標籤；license 為 0 時把 `#hero-certs` 設成 `hidden`。
  - 桌機連結照 `#ai-workflows` 那條的 class 與 `data-color="border-primary" data-text="text-primary"`；手機連結照 `#ai-workflows` 那條的 class。

- [ ] **Step 4: 執行 Step 1 斷言**：全部為 `true`。捲到 `#certifications`，確認桌機導覽列的「證照」變成高亮。暫時把所有 `featured` 拿掉，確認只剩連結（Review Focus 3），確認後還原。

- [ ] **Step 5: Commit**：`feat: 關於我加入證照摘要與導覽列連結`

### Task 4: 編譯 CSS 與整體檢查

**Files:**
- Modify: `assets/css/tailwind.css`（產出檔）

- [ ] **Step 1: 執行 `npm run build:css`**：預期沒有錯誤，產出檔有更新。
- [ ] **Step 2: 截圖檢查**：純白、漸層、暗黑三種主題各截一張證照區塊；用 `resize_window` 的 mobile preset 截開場和證照區塊（Review Focus 5）。文字要看得清楚、不能超出畫面，三欄 / 兩欄 / 一欄的版面要正確。
- [ ] **Step 3: 確認 console 沒有錯誤**：`read_console_messages` 的 `onlyErrors` 結果是空的。
- [ ] **Step 4: Commit**：`style: 重新編譯 Tailwind CSS`
