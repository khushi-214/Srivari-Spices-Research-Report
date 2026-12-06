# Srivari-Spices-Research-Report
<!DOCTYPE html>
<html lang="en" data-theme="obsidian">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Srivari Spices &amp; Foods Ltd (NSE: SSFL) — Equity Research Initiation Terminal | Khushi Sharma</title>
  <meta name="description" content="Interactive Equity Research Initiation Terminal for Srivari Spices &amp; Foods Ltd (NSE SME: SSFL) by Khushi Sharma, MSc Finance (University College Cork). BUY rating, relative valuation simulator, financial screener, and forensic working capital analysis." />
  <meta name="author" content="Khushi Sharma" />

  <!-- Inline Geometric SSFL Favicon -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='12' fill='%230E0D0C'/%3E%3Crect x='4' y='4' width='56' height='56' rx='9' fill='none' stroke='%23D97706' stroke-width='2.5'/%3E%3Ctext x='50%25' y='54%25' dominant-baseline='middle' text-anchor='middle' fill='%23F59E0B' font-family='Georgia,serif' font-size='20' font-weight='700'%3ESSFL%3C/text%3E%3C/svg%3E" />

  <!-- Google Fonts: Newsreader, Plus Jakarta Sans, JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;0,6..72,600;0,6..72,700;1,6..72,400&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Apache ECharts 5 CDN -->
  <script src="https://cdn.jsdelivr.net/npm/echarts@5.5.0/dist/echarts.min.js"></script>

  <!-- Restore saved theme before first paint -->
  <script>
    (function () {
      try {
        var saved = localStorage.getItem('ssfl-theme');
        if (saved === 'obsidian' || saved === 'paper') {
          document.documentElement.setAttribute('data-theme', saved);
        }
      } catch (e) {}
    })();
  </script>

  <style>
    /* =========================================================================
       1. DESIGN TOKENS — OBSIDIAN DESK (DEFAULT DARK) & RESEARCH PAPER (LIGHT)
       ========================================================================= */
    :root,
    [data-theme="obsidian"] {
      --bg: #0E0D0C;
      --bg-sidebar: #121110;
      --bg-card: #161412;
      --bg-card-elev: #1C1917;
      --bg-subtle: #221F1D;
      --bg-topbar: rgba(14, 13, 12, 0.88);
      --border: #2B2623;
      --border-strong: #3D3631;
      --text: #F5F3EF;
      --text-soft: #D6D2C9;
      --muted: #9C958B;
      --accent: #F59E0B;
      --accent-strong: #D97706;
      --accent-soft: rgba(245, 158, 11, 0.12);
      --accent-border: rgba(245, 158, 11, 0.35);
      --emerald: #10B981;
      --emerald-soft: rgba(16, 185, 129, 0.13);
      --emerald-border: rgba(16, 185, 129, 0.35);
      --red: #EF4444;
      --red-soft: rgba(239, 68, 68, 0.13);
      --red-border: rgba(239, 68, 68, 0.35);
      --blue: #38BDF8;
      --shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
      --shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.30);
    }

    [data-theme="paper"] {
      --bg: #FAF8F4;
      --bg-sidebar: #F4F0E8;
      --bg-card: #FFFFFF;
      --bg-card-elev: #F7F4EE;
      --bg-subtle: #EFEAE0;
      --bg-topbar: rgba(250, 248, 244, 0.90);
      --border: #E5E0D8;
      --border-strong: #D0C8BC;
      --text: #1C1917;
      --text-soft: #3D3833;
      --muted: #6B655D;
      --accent: #B45309;
      --accent-strong: #92400E;
      --accent-soft: rgba(180, 83, 9, 0.10);
      --accent-border: rgba(180, 83, 9, 0.30);
      --emerald: #047857;
      --emerald-soft: rgba(4, 120, 87, 0.10);
      --emerald-border: rgba(4, 120, 87, 0.30);
      --red: #DC2626;
      --red-soft: rgba(220, 38, 38, 0.10);
      --red-border: rgba(220, 38, 38, 0.28);
      --blue: #0284C7;
      --shadow: 0 12px 30px rgba(28, 25, 23, 0.08);
      --shadow-sm: 0 2px 8px rgba(28, 25, 23, 0.05);
    }

    :root {
      --font-serif: 'Newsreader', Georgia, 'Times New Roman', serif;
      --font-sans: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
      --sidebar-w: 248px;
      --topbar-h: 62px;
      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --ease: cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* =========================================================================
       2. RESET & BASE TYPOGRAPHY
       ========================================================================= */
    *, *::before, *::after { box-sizing: border-box; }

    html {
      scroll-behavior: smooth;
      -webkit-text-size-adjust: 100%;
    }

    body {
      margin: 0;
      font-family: var(--font-sans);
      font-size: 14.5px;
      line-height: 1.6;
      color: var(--text);
      background-color: var(--bg);
      transition: background-color 0.25s ease, color 0.25s ease;
      overflow-x: hidden;
    }

    h1, h2, h3, .font-serif {
      font-family: var(--font-serif);
      font-weight: 600;
      letter-spacing: -0.015em;
    }

    .font-mono {
      font-family: var(--font-mono);
      font-variant-numeric: tabular-nums;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button, input, select {
      font-family: inherit;
    }

    button {
      cursor: pointer;
    }

    :focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: 2px;
      border-radius: 6px;
    }

    /* =========================================================================
       3. APP SHELL: COLLAPSIBLE SIDEBAR & STICKY TOPBAR
       ========================================================================= */
    .sidebar-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.55);
      backdrop-filter: blur(3px);
      z-index: 80;
    }

    .sidebar-backdrop.is-open {
      display: block;
    }

    .sidebar {
      position: fixed;
      top: 0;
      left: 0;
      bottom: 0;
      width: var(--sidebar-w);
      background: var(--bg-sidebar);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      z-index: 90;
      transition: transform 0.28s var(--ease);
    }

    .sidebar-head {
      height: var(--topbar-h);
      padding: 0 18px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-shrink: 0;
    }

    .brand-lockup {
      display: flex;
      align-items: center;
      gap: 11px;
    }

    .monogram {
      width: 36px;
      height: 36px;
      border-radius: 9px;
      background: var(--bg-card-elev);
      border: 1.5px solid var(--accent-border);
      display: grid;
      place-items: center;
      font-family: var(--font-serif);
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      color: var(--accent);
      flex-shrink: 0;
    }

    .brand-title {
      font-family: var(--font-serif);
      font-size: 1.02rem;
      font-weight: 600;
      line-height: 1.15;
      color: var(--text);
    }

    .brand-sub {
      font-family: var(--font-mono);
      font-size: 0.67rem;
      color: var(--muted);
      letter-spacing: 0.04em;
    }

    .sidebar-close {
      display: none;
      background: transparent;
      border: 1px solid var(--border);
      color: var(--muted);
      width: 30px;
      height: 30px;
      border-radius: 7px;
      place-items: center;
    }

    .sidebar-nav {
      flex: 1;
      overflow-y: auto;
      padding: 14px 12px;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .nav-group-label {
      font-family: var(--font-mono);
      font-size: 0.65rem;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      color: var(--muted);
      padding: 10px 10px 4px;
      font-weight: 600;
    }

    .nav-btn {
      width: 100%;
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 9px 11px;
      border-radius: 9px;
      border: 1px solid transparent;
      background: transparent;
      color: var(--text-soft);
      font-size: 0.84rem;
      font-weight: 500;
      text-align: left;
      transition: all 0.18s ease;
    }

    .nav-btn:hover {
      background: var(--bg-subtle);
      color: var(--text);
    }

    .nav-btn.is-active {
      background: var(--accent-soft);
      border-color: var(--accent-border);
      color: var(--accent);
      font-weight: 600;
    }

    .nav-num {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      color: var(--muted);
      width: 18px;
      flex-shrink: 0;
    }

    .nav-btn.is-active .nav-num {
      color: var(--accent);
    }

    .sidebar-footer {
      padding: 14px 14px 16px;
      border-top: 1px solid var(--border);
      background: var(--bg-card);
      flex-shrink: 0;
    }

    .files-title {
      font-family: var(--font-mono);
      font-size: 0.66rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted);
      margin-bottom: 8px;
      font-weight: 600;
    }

    .file-links {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .file-link {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 7px 10px;
      border-radius: 7px;
      border: 1px solid var(--border);
      background: var(--bg-card-elev);
      font-size: 0.76rem;
      font-weight: 600;
      color: var(--text-soft);
      transition: all 0.18s ease;
    }

    .file-link:hover {
      border-color: var(--accent-border);
      color: var(--accent);
    }

    .file-link--portfolio {
      background: transparent;
      border-style: dashed;
      color: var(--muted);
      font-weight: 500;
      margin-top: 2px;
    }

    /* Main Layout Wrapper */
    .shell-main {
      margin-left: var(--sidebar-w);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      transition: margin-left 0.28s var(--ease);
    }

    body.sidebar-collapsed .sidebar {
      transform: translateX(-100%);
    }

    body.sidebar-collapsed .shell-main {
      margin-left: 0;
    }

    @media (max-width: 1024px) {
      .sidebar {
        transform: translateX(-100%);
        box-shadow: var(--shadow);
      }
      .sidebar.is-open {
        transform: translateX(0);
      }
      .sidebar-close {
        display: grid;
      }
      .shell-main {
        margin-left: 0;
      }
    }

    /* Sticky Topbar */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 60;
      height: var(--topbar-h);
      padding: 0 clamp(14px, 2.5vw, 28px);
      background: var(--bg-topbar);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .topbar-left {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .icon-btn {
      width: 36px;
      height: 36px;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: var(--bg-card);
      color: var(--text);
      display: grid;
      place-items: center;
      flex-shrink: 0;
      transition: all 0.18s ease;
    }

    .icon-btn:hover {
      border-color: var(--accent-border);
      color: var(--accent);
    }

    .ticker-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 5px 11px;
      border-radius: 8px;
      background: var(--bg-card);
      border: 1px solid var(--border);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--text);
      white-space: nowrap;
    }

    .ticker-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--emerald);
      box-shadow: 0 0 8px var(--emerald);
    }

    .verdict-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 11px;
      border-radius: 999px;
      background: var(--emerald-soft);
      border: 1px solid var(--emerald-border);
      color: var(--emerald);
      font-family: var(--font-mono);
      font-size: 0.71rem;
      font-weight: 700;
      letter-spacing: 0.03em;
      white-space: nowrap;
    }

    @media (max-width: 680px) {
      .verdict-pill { display: none; }
    }

    .topbar-right {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }

    .segmented {
      display: inline-flex;
      padding: 3px;
      border-radius: 9px;
      background: var(--bg-card);
      border: 1px solid var(--border);
      gap: 2px;
    }

    .seg-btn {
      border: 0;
      background: transparent;
      color: var(--muted);
      font-family: var(--font-mono);
      font-size: 0.72rem;
      font-weight: 600;
      padding: 5px 10px;
      border-radius: 6px;
      transition: all 0.18s ease;
      white-space: nowrap;
    }

    .seg-btn.is-active {
      background: var(--accent);
      color: #FFFFFF;
    }

    .search-trigger {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      height: 36px;
      padding: 0 12px;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: var(--bg-card);
      color: var(--muted);
      font-size: 0.78rem;
      font-weight: 500;
      transition: all 0.18s ease;
    }

    .search-trigger:hover {
      border-color: var(--accent-border);
      color: var(--text);
    }

    .kbd {
      font-family: var(--font-mono);
      font-size: 0.66rem;
      padding: 2px 5px;
      border-radius: 4px;
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      color: var(--muted);
    }

    @media (max-width: 600px) {
      .search-trigger span.search-label,
      .search-trigger .kbd { display: none; }
    }

    .theme-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      height: 36px;
      padding: 0 11px;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: var(--bg-card);
      color: var(--text-soft);
      font-size: 0.76rem;
      font-weight: 600;
      transition: all 0.18s ease;
    }

    .theme-btn:hover {
      border-color: var(--accent-border);
      color: var(--accent);
    }

    @media (max-width: 780px) {
      .theme-btn .theme-label { display: none; }
    }

    /* =========================================================================
       4. CONTENT CANVAS, CARDS, GRIDS & TABLES
       ========================================================================= */
    .canvas {
      flex: 1;
      width: 100%;
      max-width: 1260px;
      margin: 0 auto;
      padding: clamp(20px, 3vw, 34px) clamp(14px, 3vw, 32px) 56px;
    }

    .view-header {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-end;
      justify-content: space-between;
      gap: 14px;
      margin-bottom: 24px;
      padding-bottom: 18px;
      border-bottom: 1px solid var(--border);
    }

    .kicker {
      font-family: var(--font-mono);
      font-size: 0.71rem;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 6px;
    }

    .view-title {
      margin: 0;
      font-family: var(--font-serif);
      font-size: clamp(1.65rem, 3vw, 2.3rem);
      line-height: 1.12;
      color: var(--text);
    }

    .view-sub {
      margin: 6px 0 0;
      color: var(--muted);
      font-size: 0.88rem;
      max-width: 740px;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 20px;
      box-shadow: var(--shadow-sm);
    }

    .card-elev {
      background: var(--bg-card-elev);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 18px;
    }

    .card-head {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }

    .card-title {
      margin: 0;
      font-family: var(--font-serif);
      font-size: 1.18rem;
      color: var(--text);
    }

    .card-note {
      font-size: 0.78rem;
      color: var(--muted);
      margin: 2px 0 0;
    }

    .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; }
    .grid-4 { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; }
    .grid-6 { display: grid; grid-template-columns: repeat(6, minmax(0, 1fr)); gap: 12px; }

    @media (max-width: 1120px) {
      .grid-6 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .grid-4 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }
    @media (max-width: 820px) {
      .grid-2, .grid-3 { grid-template-columns: 1fr; }
    }
    @media (max-width: 560px) {
      .grid-6, .grid-4 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    .stack { display: flex; flex-direction: column; gap: 18px; }

    /* Hero Verdict Banner */
    .verdict-hero {
      background: linear-gradient(135deg, var(--bg-card) 0%, var(--bg-card-elev) 100%);
      border: 1px solid var(--accent-border);
      border-radius: var(--radius-lg);
      padding: clamp(20px, 3vw, 28px);
      display: grid;
      grid-template-columns: 1.45fr 1fr;
      gap: 24px;
      align-items: center;
      position: relative;
      overflow: hidden;
    }

    @media (max-width: 900px) {
      .verdict-hero { grid-template-columns: 1fr; }
    }

    .verdict-badges {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 12px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 4px 10px;
      border-radius: 999px;
      font-family: var(--font-mono);
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 0.03em;
    }

    .badge--emerald { background: var(--emerald-soft); color: var(--emerald); border: 1px solid var(--emerald-border); }
    .badge--amber { background: var(--accent-soft); color: var(--accent); border: 1px solid var(--accent-border); }
    .badge--red { background: var(--red-soft); color: var(--red); border: 1px solid var(--red-border); }
    .badge--neutral { background: var(--bg-subtle); color: var(--text-soft); border: 1px solid var(--border); }

    .verdict-metrics {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }

    .vm-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px 15px;
    }

    .vm-label {
      font-family: var(--font-mono);
      font-size: 0.67rem;
      text-transform: uppercase;
      letter-spacing: 0.07em;
      color: var(--muted);
    }

    .vm-val {
      font-family: var(--font-mono);
      font-size: 1.38rem;
      font-weight: 700;
      margin-top: 4px;
      color: var(--text);
    }

    .vm-val--emerald { color: var(--emerald); }
    .vm-val--amber { color: var(--accent); }
    .vm-sub { font-size: 0.73rem; color: var(--muted); margin-top: 2px; }

    /* KPI Card with Source Tooltip */
    .kpi-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 15px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .kpi-card:hover {
      border-color: var(--accent-border);
      transform: translateY(-2px);
    }

    .kpi-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 6px;
      margin-bottom: 8px;
    }

    .kpi-label {
      font-family: var(--font-mono);
      font-size: 0.67rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--muted);
      font-weight: 600;
    }

    .cite-wrap {
      position: relative;
      display: inline-flex;
    }

    .cite-icon {
      width: 17px;
      height: 17px;
      border-radius: 50%;
      border: 1px solid var(--border-strong);
      color: var(--muted);
      font-family: var(--font-mono);
      font-size: 0.64rem;
      display: grid;
      place-items: center;
      cursor: help;
    }

    .cite-tip {
      position: absolute;
      bottom: calc(100% + 8px);
      right: 0;
      width: 210px;
      padding: 8px 10px;
      border-radius: 8px;
      background: var(--text);
      color: var(--bg);
      font-size: 0.7rem;
      line-height: 1.4;
      opacity: 0;
      pointer-events: none;
      transform: translateY(4px);
      transition: all 0.16s ease;
      z-index: 30;
      box-shadow: var(--shadow);
    }

    .cite-wrap:hover .cite-tip,
    .cite-wrap:focus-within .cite-tip {
      opacity: 1;
      transform: translateY(0);
    }

    .kpi-value {
      font-family: var(--font-mono);
      font-size: 1.28rem;
      font-weight: 700;
      color: var(--text);
      line-height: 1.2;
    }

    .kpi-delta {
      font-family: var(--font-mono);
      font-size: 0.71rem;
      margin-top: 6px;
      font-weight: 600;
    }

    .text-emerald { color: var(--emerald); }
    .text-amber { color: var(--accent); }
    .text-red { color: var(--red); }
    .text-muted { color: var(--muted); }

    /* Charts */
    .chart-box {
      width: 100%;
      height: 330px;
    }

    .chart-box--sm { height: 270px; }
    .chart-box--lg { height: 370px; }

    /* Tables */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
    }

    table.fin-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.82rem;
    }

    .fin-table th,
    .fin-table td {
      padding: 10px 13px;
      border-bottom: 1px solid var(--border);
      text-align: right;
      white-space: nowrap;
    }

    .fin-table th:first-child,
    .fin-table td:first-child {
      text-align: left;
      position: sticky;
      left: 0;
      background: var(--bg-card);
      z-index: 2;
    }

    .fin-table thead th {
      background: var(--bg-subtle);
      color: var(--muted);
      font-family: var(--font-mono);
      font-size: 0.69rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      font-weight: 600;
    }

    .fin-table thead th:first-child {
      background: var(--bg-subtle);
      z-index: 3;
    }

    .fin-table tbody tr:hover td {
      background: var(--bg-card-elev);
    }

    .fin-table tbody tr.row-highlight td {
      background: var(--accent-soft);
      font-weight: 700;
      color: var(--text);
    }

    .fin-table tbody tr.row-total td {
      background: var(--bg-subtle);
      font-weight: 700;
      color: var(--text);
      border-top: 1px solid var(--border-strong);
    }

    .sortable {
      cursor: pointer;
      user-select: none;
    }

    .sortable:hover {
      color: var(--accent);
    }

    /* Sliders & Controls */
    .slider-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .slider-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.8rem;
      font-weight: 600;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .sub-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 16px;
    }

    .tab-pill {
      padding: 7px 13px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg-card);
      color: var(--text-soft);
      font-size: 0.79rem;
      font-weight: 600;
      transition: all 0.18s ease;
    }

    .tab-pill:hover {
      border-color: var(--accent-border);
      color: var(--accent);
    }

    .tab-pill.is-active {
      background: var(--accent);
      border-color: var(--accent);
      color: #FFFFFF;
    }

    .select-input {
      width: 100%;
      padding: 9px 12px;
      border-radius: 8px;
      border: 1px solid var(--border-strong);
      background: var(--bg-card-elev);
      color: var(--text);
      font-size: 0.82rem;
      font-weight: 500;
    }

    /* Capacity Progress Bars */
    .cap-row {
      display: flex;
      flex-direction: column;
      gap: 7px;
      padding: 14px;
      border-radius: 10px;
      background: var(--bg-card-elev);
      border: 1px solid var(--border);
    }

    .cap-bar-track {
      width: 100%;
      height: 10px;
      border-radius: 999px;
      background: var(--bg-subtle);
      overflow: hidden;
    }

    .cap-bar-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.8s var(--ease);
    }

    /* Timeline */
    .timeline {
      border-left: 2px solid var(--border-strong);
      margin-left: 8px;
      padding-left: 20px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .tl-item {
      position: relative;
      background: var(--bg-card-elev);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px 16px;
    }

    .tl-item::before {
      content: "";
      position: absolute;
      left: -27px;
      top: 18px;
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: var(--accent);
      border: 2px solid var(--bg);
    }

    .tl-date {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      color: var(--accent);
      font-weight: 700;
    }

    /* Command Palette Modal */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 120;
      background: rgba(0, 0, 0, 0.65);
      backdrop-filter: blur(5px);
      align-items: flex-start;
      justify-content: center;
      padding: 10vh 16px 24px;
    }

    .modal-overlay.is-open {
      display: flex;
    }

    .modal-box {
      width: 100%;
      max-width: 580px;
      background: var(--bg-card);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow);
      overflow: hidden;
    }

    .modal-input-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 14px 16px;
      border-bottom: 1px solid var(--border);
    }

    .modal-input {
      flex: 1;
      border: 0;
      background: transparent;
      color: var(--text);
      font-size: 0.95rem;
      outline: none;
    }

    .modal-results {
      max-height: 360px;
      overflow-y: auto;
      padding: 8px;
    }

    .cmd-item {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 10px 12px;
      border-radius: 8px;
      border: 0;
      background: transparent;
      color: var(--text);
      text-align: left;
      transition: background 0.15s ease;
    }

    .cmd-item:hover {
      background: var(--bg-subtle);
    }

    .cmd-cat {
      font-family: var(--font-mono);
      font-size: 0.68rem;
      color: var(--accent);
    }

    /* Footer */
    .terminal-footer {
      margin-top: 32px;
      padding-top: 18px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.77rem;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <!-- Mobile Sidebar Backdrop -->
  <div class="sidebar-backdrop" id="sidebarBackdrop"></div>

  <!-- Left Navigation Sidebar -->
  <aside class="sidebar" id="sidebar" aria-label="Research Terminal Navigation">
    <div class="sidebar-head">
      <div class="brand-lockup">
        <div class="monogram" aria-hidden="true">SSFL</div>
        <div>
          <div class="brand-title">Srivari Spices</div>
          <div class="brand-sub">NSE SME · INITIATION</div>
        </div>
      </div>
      <button class="sidebar-close" id="closeSidebarBtn" aria-label="Close navigation">&times;</button>
    </div>

    <nav class="sidebar-nav" id="sidebarNav">
      <div class="nav-group-label">Research Desk</div>
      <button class="nav-btn is-active" data-view="summary"><span class="nav-num">01</span>Initiation Summary</button>
      <button class="nav-btn" data-view="valuation"><span class="nav-num">02</span>Valuation &amp; Simulator</button>
      <button class="nav-btn" data-view="financials"><span class="nav-num">03</span>Financials &amp; Screener</button>
      <button class="nav-btn" data-view="operations"><span class="nav-num">04</span>Operations &amp; Industry</button>

      <div class="nav-group-label">Forensic &amp; Market</div>
      <button class="nav-btn" data-view="forensic"><span class="nav-num">05</span>Working Capital &amp; Forensic</button>
      <button class="nav-btn" data-view="stock"><span class="nav-num">06</span>Stock &amp; Beta Regression</button>
      <button class="nav-btn" data-view="governance"><span class="nav-num">07</span>Governance &amp; Timeline</button>
      <button class="nav-btn" data-view="risks"><span class="nav-num">08</span>Risk Matrix &amp; Disclosures</button>
    </nav>

    <div class="sidebar-footer">
      <div class="files-title">Report &amp; Model Files</div>
      <div class="file-links">
        <a class="file-link" href="assets/srivari-spices-research-report.pdf" target="_blank" rel="noopener">
          <span>Research Report (PDF)</span>
          <span class="font-mono">&darr;</span>
        </a>
        <a class="file-link" href="assets/srivari-spices-valuation-model.xlsx" download>
          <span>Valuation Model (XLSX)</span>
          <span class="font-mono">&darr;</span>
        </a>
        <a class="file-link file-link--portfolio" href="https://khushisharma2124.github.io/" target="_blank" rel="noopener">
          <span>&larr; Khushi Sharma Portfolio</span>
        </a>
      </div>
    </div>
  </aside>

  <!-- Main Shell -->
  <div class="shell-main">
    <!-- Sticky Topbar -->
    <header class="topbar">
      <div class="topbar-left">
        <button class="icon-btn" id="toggleSidebarBtn" aria-label="Toggle sidebar">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
        </button>
        <div class="ticker-badge">
          <span class="ticker-dot" aria-hidden="true"></span>
          <span>NSE: SSFL</span>
          <span class="text-muted">₹253.50</span>
        </div>
        <div class="verdict-pill">BUY &middot; High-Risk SME</div>
      </div>

      <div class="topbar-right">
        <!-- Unit Switcher: ₹ Crores / ₹ Lakhs -->
        <div class="segmented" role="group" aria-label="Currency display unit">
          <button class="seg-btn is-active" id="unitCrBtn" data-unit="cr">₹ Crores</button>
          <button class="seg-btn" id="unitLkBtn" data-unit="lk">₹ Lakhs</button>
        </div>

        <!-- Quick Search Button -->
        <button class="search-trigger" id="openSearchBtn" aria-label="Quick search">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
          <span class="search-label">Search</span>
          <span class="kbd">Ctrl K</span>
        </button>

        <!-- Theme Switcher -->
        <button class="theme-btn" id="themeToggleBtn" aria-label="Switch colour theme">
          <span id="themeIcon" aria-hidden="true">&#9788;</span>
          <span class="theme-label" id="themeLabel">Paper</span>
        </button>
      </div>
    </header>

    <!-- Dynamic View Canvas -->
    <main class="canvas" id="mainCanvas"></main>
  </div>

  <!-- Quick Search Command Palette Modal -->
  <div class="modal-overlay" id="searchModal" role="dialog" aria-modal="true" aria-label="Quick Search">
    <div class="modal-box">
      <div class="modal-input-wrap">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" style="color:var(--muted)"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
        <input type="text" class="modal-input" id="searchInput" placeholder="Search sections, peers, risks, financials, beta, FPO..." autocomplete="off" />
        <span class="kbd">ESC</span>
      </div>
      <div class="modal-results" id="searchResults"></div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      /* =======================================================================
         1. VERIFIED DATA STORE — SRIVARI SPICES & FOODS LTD (NSE: SSFL)
         ======================================================================= */
      const SRIVARI_DATA = {
        meta: {
          name: 'Srivari Spices & Foods Limited',
          ticker: 'NSE SME Emerge: SSFL',
          reportDate: '29 July 2026',
          author: 'Khushi Sharma, MSc Finance (University College Cork)',
          rating: 'BUY',
          riskProfile: 'High-Risk SME',
          incorporated: 'January 2019 (Public Ltd Dec 2022)',
          listing: 'NSE Emerge (Aug 2023 · IPO raised ₹8.99 Cr)',
          hq: 'Hyderabad, Telangana',
          plants: '2 Units in Ranga Reddy District (Kattedan & Shadnagar)',
          retailReach: '18,000+ outlets (Spices) & 15,000+ outlets (Atta) across TS & AP',
          channels: 'General Trade, Modern Trade (KPN, DMart, Vijetha, Ushodaya, Balaji Grand Bazar), Quick/E-Comm (BigBasket, JioMart), B2B (SOLV), D2C (Poushtik)',
          brands: '88+ SKUs across Srivari, Farm Fresh, Poushtik (D2C), Neihaa Narayan (Pooja); Edible Oils (10 May 2025) & Soya Chunks',
          cmp: 253.50,
          sharesCr: 0.86,
          exactSharesCr: 0.857,
          mcapCr: 218.01,
          exactMcapCr: 217.26,
          netDebtCr: 34.04,
          evCr: 252.05,
          high52: 295.10,
          low52: 86.00,
          ath: 382.36,
          athDate: 'Apr 2024',
          atl: 99.55,
          atlDate: 'Jan 2026',
          avgVol: 12000,
          rawBeta: 0.43,
          adjBeta: 0.57,
          rSquared: 0.0055,
          weeklyObs: 136,
          catalyst: 'Shareholder-approved FPO (postal ballot Feb 2026) to fund capacity expansion & enhance free float; next domestic states: Karnataka, Gujarat, Odisha; exports (Middle East, Singapore, US) deferred to FY27.',
          recognition: 'ET Excellence Award 2025 (FMCG Spices Brand, Telangana), ET Women’s Conclave 2025 Visionary Entrepreneur Award, Forbes India Feature (Aug 2025)'
        },
        historical: {
          years: ['FY20A', 'FY21A', 'FY22A', 'FY23A', 'FY24A', 'FY25A', 'FY26A'],
          sales: [0.19, 11.40, 17.60, 35.81, 78.24, 106.75, 171.81],
          cogs: [0.19, 9.83, 15.74, 27.89, 61.72, 84.70, 125.02],
          grossProfit: [0.00, 1.57, 1.86, 7.92, 16.52, 22.05, 46.79],
          grossMargin: [0.0, 13.77, 10.57, 22.12, 21.11, 20.66, 27.23],
          opex: [0.02, 0.76, 0.22, 2.11, 3.74, 3.69, 17.10],
          ebitda: [-0.02, 0.82, 1.64, 5.82, 12.78, 18.44, 30.30],
          ebitdaExOther: [-0.02, 0.81, 1.64, 5.81, 12.78, 18.36, 29.69],
          ebitdaMargin: [-10.53, 7.19, 9.32, 16.25, 16.33, 17.27, 17.64],
          depreciation: [0.06, 0.34, 0.52, 0.70, 0.85, 1.90, 3.51],
          interest: [0.00, 0.00, 0.11, 0.86, 1.90, 2.45, 3.79],
          pbt: [-0.08, 0.47, 1.01, 4.26, 10.03, 14.08, 23.00],
          tax: [0.00, 0.13, 0.28, 1.17, 3.00, 4.37, 6.83],
          pat: [-0.08, 0.35, 0.73, 3.09, 7.03, 9.72, 16.17],
          netMargin: [-42.11, 3.07, 4.15, 8.63, 8.99, 9.11, 9.41],
          eps: [-0.10, 0.50, 0.90, 3.70, 8.20, 11.30, 18.87],
          bs: {
            equityCap: [1.88, 4.02, 4.02, 5.00, 7.14, 8.57, 8.57],
            reserves: [-0.08, 0.25, 0.97, 4.14, 16.85, 50.13, 65.87],
            netWorth: [1.80, 4.27, 4.99, 9.14, 23.99, 58.70, 74.44],
            borrowings: [0.00, 0.00, 2.77, 12.83, 19.27, 16.55, 34.04],
            otherLiab: [0.42, 2.00, 2.91, 3.71, 11.60, 6.83, 13.43],
            totalAssets: [2.22, 6.27, 10.67, 25.68, 54.86, 82.08, 121.91],
            fixedAssets: [1.58, 3.20, 4.46, 4.86, 5.80, 21.27, 18.32],
            receivables: [0.00, 1.70, 4.13, 11.51, 18.42, 29.84, 57.24],
            inventory: [0.06, 1.02, 1.95, 8.34, 29.44, 26.41, 45.65],
            cash: [0.24, 0.26, 0.05, 0.01, 0.01, 0.00, 0.00]
          },
          cfYears: ['FY21A', 'FY22A', 'FY23A', 'FY24A', 'FY25A', 'FY26A'],
          cf: {
            profitOps: [0.81, 1.63, 5.82, 12.69, 18.14, 28.98],
            wcChanges: [-0.91, -2.63, -14.54, -22.40, -13.60, -42.07],
            taxesPaid: [-0.08, -0.09, -0.40, -1.00, -7.29, -0.95],
            cfo: [-0.18, -1.09, -9.12, -10.71, -2.75, -14.04],
            capex: [-1.95, -1.78, -1.10, -1.79, -17.37, -0.56],
            cfi: [-1.95, -1.78, -1.10, -1.80, -17.37, 0.06],
            equityProceeds: [2.00, 0.00, 1.00, 8.00, 25.00, 0.00],
            netBorrowings: [0.00, 3.00, 10.00, 6.00, -3.00, 17.00],
            cff: [2.00, 3.00, 10.00, 12.00, 20.00, 14.00]
          },
          ratios: {
            roce: [11.01, 14.43, 23.26, 27.58, 21.87, 24.13],
            roe: [7.96, 14.63, 33.70, 29.30, 16.42, 20.90],
            de: [0.00, 0.56, 1.40, 0.80, 0.28, 0.46],
            intCov: [null, 10.18, 5.94, 6.28, 6.72, 6.91],
            debtorDays: [54.4, 85.7, 117.3, 85.9, 102.0, 121.6],
            invDays: [32.7, 40.4, 85.0, 137.3, 90.3, 97.0],
            payDays: [64.0, 60.3, 37.8, 54.1, 23.4, 28.5],
            ccc: [23.1, 65.7, 164.5, 169.2, 169.0, 190.1]
          }
        },
        forecast: {
          years: ['FY27E', 'FY28E', 'FY29E', 'FY30E'],
          sales: [169.71, 197.08, 224.44, 251.81],
          ebitda: [29.59, 34.49, 39.40, 44.30],
          eps: [18.45, 21.52, 24.58, 27.65]
        },
        peers: [
          { name: 'Srivari Spices & Foods', tier: 'Subject · NSE SME', cmp: 253.50, shares: 0.86, mcap: 218.01, netDebt: 34.04, ev: 252.05, rev: 171.81, ebit: 26.79, ebitda: 30.30, pat: 16.17, ebitdaPct: 17.64, patPct: 9.41, roe: 20.9, roce: 24.1, evRev: 1.47, evEbitda: 8.32, evEbit: 9.41, pe: 13.48, isSubject: true },
          { name: 'Annapurna Swadisht', tier: 'Regional Peer', cmp: 125.55, shares: 2.18, mcap: 273.70, netDebt: 214.25, ev: 487.95, rev: 520.08, ebit: 61.80, ebitda: 73.91, pat: 31.38, ebitdaPct: 14.21, patPct: 6.03, roe: 9.69, roce: 12.6, evRev: 0.94, evEbitda: 6.60, evEbit: 7.90, pe: 8.72 },
          { name: 'Sarveshwar Foods', tier: 'Regional Peer', cmp: 3.33, shares: 123.00, mcap: 409.59, netDebt: 246.94, ev: 656.53, rev: 1346.00, ebit: 69.60, ebitda: 71.05, pat: 31.80, ebitdaPct: 5.28, patPct: 2.36, roe: 8.30, roce: 10.4, evRev: 0.49, evEbitda: 9.24, evEbit: 9.43, pe: 12.88 },
          { name: 'Bikaji Foods', tier: 'National Peer', cmp: 641.85, shares: 25.07, mcap: 16091.18, netDebt: -30.76, ev: 16060.42, rev: 2817.18, ebit: 383.72, ebitda: 456.48, pat: 269.07, ebitdaPct: 16.20, patPct: 9.55, roe: 17.8, roce: 22.0, evRev: 5.70, evEbitda: 35.18, evEbit: 41.85, pe: 59.80 },
          { name: 'Tasty Bite Eatables', tier: 'National Peer', cmp: 9300.00, shares: 0.26, mcap: 2418.00, netDebt: 14.58, ev: 2432.58, rev: 548.66, ebit: 53.87, ebitda: 84.90, pat: 35.30, ebitdaPct: 15.47, patPct: 6.43, roe: 10.9, roce: 14.0, evRev: 4.43, evEbitda: 28.65, evEbit: 45.16, pe: 68.50 },
          { name: 'Gopal Snacks', tier: 'National Peer', cmp: 264.30, shares: 12.47, mcap: 3295.82, netDebt: 153.28, ev: 3449.10, rev: 1508.23, ebit: 67.04, ebitda: 105.70, pat: 73.65, ebitdaPct: 7.01, patPct: 4.88, roe: 10.1, roce: 12.1, evRev: 2.29, evEbitda: 32.63, evEbit: 51.45, pe: 44.75 },
          { name: 'ADF Foods', tier: 'National Peer', cmp: 301.80, shares: 10.99, mcap: 3316.78, netDebt: -17.32, ev: 3299.46, rev: 683.23, ebit: 128.62, ebitda: 149.75, pat: 89.92, ebitdaPct: 21.92, patPct: 13.16, roe: 17.7, roce: 21.8, evRev: 4.83, evEbitda: 22.03, evEbit: 25.65, pe: 36.89 }
        ],
        priceHistory: [
          { d: 'Aug 23', p: 125.78, n: 19435.3 }, { d: 'Sep 23', p: 101.71, n: 19638.3 },
          { d: 'Oct 23', p: 110.55, n: 19230.6 }, { d: 'Nov 23', p: 176.91, n: 20267.9 },
          { d: 'Dec 23', p: 229.01, n: 21710.8 }, { d: 'Jan 24', p: 250.00, n: 21853.8 },
          { d: 'Feb 24', p: 254.88, n: 22338.8 }, { d: 'Mar 24', p: 337.30, n: 22513.7 },
          { d: 'Apr 24', p: 293.35, n: 22475.8 }, { d: 'May 24', p: 271.17, n: 22530.7 },
          { d: 'Jun 24', p: 241.25, n: 24323.8 }, { d: 'Jul 24', p: 237.48, n: 24717.7 },
          { d: 'Aug 24', p: 302.19, n: 25235.9 }, { d: 'Sep 24', p: 325.65, n: 25014.6 },
          { d: 'Oct 24', p: 215.65, n: 24304.3 }, { d: 'Nov 24', p: 224.00, n: 24131.1 },
          { d: 'Dec 24', p: 213.15, n: 24004.8 }, { d: 'Jan 25', p: 192.15, n: 23508.4 },
          { d: 'Feb 25', p: 145.35, n: 22124.7 }, { d: 'Mar 25', p: 173.00, n: 22904.5 },
          { d: 'Apr 25', p: 194.85, n: 24346.7 }, { d: 'May 25', p: 205.65, n: 24750.7 },
          { d: 'Jun 25', p: 150.00, n: 25461.0 }, { d: 'Jul 25', p: 170.90, n: 24565.3 },
          { d: 'Aug 25', p: 160.50, n: 24741.0 }, { d: 'Sep 25', p: 151.40, n: 24894.2 },
          { d: 'Oct 25', p: 136.00, n: 25722.1 }, { d: 'Nov 25', p: 145.00, n: 26186.5 },
          { d: 'Dec 25', p: 129.85, n: 26328.5 }, { d: 'Jan 26', p: 99.70, n: 25320.7 },
          { d: 'Feb 26', p: 137.70, n: 25178.7 }, { d: 'Mar 26', p: 110.40, n: 22713.1 }
        ],
        operations: {
          capacities: [
            { name: 'Atta (Whole Wheat / Sharbati)', installed: 14400, utilised: 12650, pct: 88, note: 'Running near full capacity — primary CapEx driver behind shareholder-approved Feb 2026 FPO.' },
            { name: 'Spices & Masalas', installed: 3600, utilised: 2637, pct: 73, note: 'Core high-margin origin-sourced engine (Guntur chilli, turmeric, coriander, regional blends).' },
            { name: 'Edible Oil (Groundnut / Safflower)', installed: 7200, utilised: 720, pct: 10, note: 'Launched 10 May 2025 — large spare capacity acting as FY27–FY28 revenue swing factor.' }
          ],
          segmentRevFY25: [
            { name: 'Atta (Wheat Flour)', pct: 51, impliedCr: 57.08 },
            { name: 'Spices & Masalas', pct: 49, impliedCr: 54.84 }
          ],
          industry: [
            { segment: 'India Spices Market', val2025: 221830, val2034: 528990, cagr: '10.14%' },
            { segment: 'Packaged Wheat Flour (Atta)', val2025: 9510, val2034: 28640, cagr: '12.64%' }
          ]
        },
        governance: {
          shareholding: [
            { name: 'Promoter & Promoter Group', pct: 58.28, detail: 'Mr. Narayan Das Rathi (29.59%) & Ms. Neihaa Rathi (28.69%)' },
            { name: 'Public & Corporate Bodies', pct: 41.52, detail: 'Includes 1.35% stake by Generational Capital Breakout Fund 1' },
            { name: 'Foreign Institutional Investors (FII)', pct: 0.20, detail: 'Nascent institutional participation beginning to register' }
          ],
          board: [
            { name: 'Mr. Narayan Das Rathi', role: 'Founder & Managing Director', badge: 'Promoter', detail: 'Defines growth trajectory, origin-based sourcing (Guntur chillies, Sharbati wheat), and multi-state expansion.' },
            { name: 'Ms. Neihaa Rathi', role: 'Founder, Chairperson & Whole-Time Director', badge: 'Promoter', detail: 'Directs organizational culture and operational profitability; Visionary Entrepreneur Award (ET Women’s Conclave 2025).' },
            { name: 'Mr. Uday Kiran Reddy Sama', role: 'Independent Director', badge: 'Committee Chair', detail: 'Chairs Audit, Nomination & Remuneration, Stakeholders Relationship, and CSR Committees.' },
            { name: 'Ms. Rashida Younus Ahmedabadwala', role: 'Independent Director', badge: 'Independent', detail: 'Provides independent board oversight on governance and compliance.' },
            { name: 'Ms. Naveena Chepur', role: 'Chief Financial Officer (CFO)', badge: 'KMP', detail: 'Leads financial reporting, working capital management, and capital allocation.' },
            { name: 'Ms. Sushma Barla', role: 'Company Secretary & Compliance Officer', badge: 'KMP', detail: 'Oversees SEBI SME listing compliance, secretarial governance, and disclosures.' }
          ],
          timeline: [
            { date: 'Jan 2019', title: 'Incorporation in Hyderabad', desc: 'Founded by Narayan Das Rathi and Neihaa Rathi to build a purity-focused South Indian spices brand.' },
            { date: 'Dec 2022', title: 'Conversion to Public Limited', desc: 'Transitioned corporate structure ahead of capital market listing.' },
            { date: 'Aug 2023', title: 'NSE SME (Emerge) IPO', desc: 'Successfully listed on NSE Emerge, raising ₹8.99 Cr to expand processing and distribution.' },
            { date: 'Apr 2024', title: 'All-Time High (₹382.36)', desc: 'Strong re-rating following 118% FY24 revenue surge and regional formalization tailwinds.' },
            { date: 'May 2025', title: 'Edible Oils & Soya Chunks Launch', desc: 'Expanded into Groundnut/Safflower oils (7,200 TPA) and Soya Chunks alongside Poushtik D2C & Neihaa Narayan.' },
            { date: 'Aug 2025', title: 'Forbes India & ET Excellence Award', desc: 'Awarded ET Excellence Award 2025 (FMCG Spices Brand, Telangana) and featured in Forbes India.' },
            { date: 'Feb 2026', title: 'FPO Shareholder Approval', desc: 'Shareholders approved Follow-on Public Offer via postal ballot to unlock Atta capacity and broaden free float.' }
          ]
        },
        risks: [
          { title: 'High Working Capital Intensity & Negative CFO', severity: 'High', detail: 'Cash Conversion Cycle stretched from 23 days (FY21) to 190 days (FY26), with Receivables (₹57.24 Cr) and Inventory (₹45.65 Cr) absorbing 84% of total assets and driving FY26 True CFO to -₹14.04 Cr.', monitor: 'Track debtor days (<100d) and positive operating cash flow conversion in FY27.' },
          { title: 'SME Platform Illiquidity & Price Volatility', severity: 'High', detail: 'Listed on NSE Emerge with low average volume (~12,000 shares) and wide swings (ATH ₹382.36 to ATL ₹99.55). Lot-size constraints amplify drawdowns.', monitor: 'FPO free-float expansion and eventual Mainboard migration are key re-rating catalysts.' },
          { title: 'Raw Material & Monsoon Price Volatility', severity: 'High', detail: 'Prices of red chillies, turmeric, cumin, and wheat fluctuate sharply with monsoon output. Historical gross margins swung by >10 percentage points between FY22 (10.6%) and FY23 (22.1%).', monitor: 'Watch quarterly gross margin stability around the 24–27% band.' },
          { title: 'Geographic Concentration in Telangana & Andhra Pradesh', severity: 'Medium-High', detail: 'Core revenue remains heavily anchored to 18,000+ outlets across TS and AP, exposing earnings to localized demand or competitive shocks.', monitor: 'Execution of planned rollouts into Karnataka, Gujarat, Odisha, and Mumbai.' },
          { title: 'New Category Execution Risk (Edible Oils & Soya)', severity: 'Medium-High', detail: 'Edible oils currently run at 10% utilisation (~5% revenue share in H1 FY26) and Soya Chunks CapEx is deferred pending initial response; scaling carries marketing and margin-dilution risk.', monitor: 'Edible oil utilisation ramping above 35–40% without compressing blended EBITDA margins.' },
          { title: 'FSSAI / Adulteration & Quality Control Risk', severity: 'Medium', detail: 'Stricter food-safety scrutiny (e.g., 2024 international ethylene oxide probes on major spice brands) makes hygiene and traceability mission-critical.', monitor: 'Zero regulatory notices and continued origin-based lab testing.' },
          { title: 'Intense Competition from National Incumbents', severity: 'Medium', detail: 'Faces well-capitalized rivals including ITC (Aashirvaad), Tata Consumer (Tata Sampann), MDH, Everest, and Aachi fighting for kirana and quick-commerce shelf space.', monitor: 'Defending regional shelf share and sustaining >15% EBITDA margins.' }
        ]
      };

      /* =======================================================================
         2. APPLICATION STATE & HELPERS
         ======================================================================= */
      const state = {
        view: 'summary',
        unit: 'cr', // 'cr' or 'lk'
        theme: document.documentElement.getAttribute('data-theme') || 'obsidian',
        valBasis: 'audit', // 'audit' or 'report'
        simDiscount: 30,
        simRevGrowth: 15,
        simEbitdaMargin: 17.6,
        peerSortCol: 'pe',
        peerSortDir: 'asc',
        finTab: 'pnl', // 'pnl', 'bs', 'cf', 'forecast'
        screenerM1: 'sales',
        screenerM2: 'ebitdaMargin',
        stockMode: 'indexed', // 'price' or 'indexed'
        riskFilter: 'All'
      };

      let activeCharts = [];

      function disposeCharts() {
        activeCharts.forEach(c => { try { c.dispose(); } catch (e) {} });
        activeCharts = [];
      }

      function initChart(elId) {
        const el = document.getElementById(elId);
        if (!el || !window.echarts) return null;
        const chart = echarts.init(el);
        activeCharts.push(chart);
        return chart;
      }

      function getThemeColors() {
        const isPaper = state.theme === 'paper';
        return {
          text: isPaper ? '#1C1917' : '#F5F3EF',
          muted: isPaper ? '#6B655D' : '#9C958B',
          grid: isPaper ? 'rgba(28, 25, 23, 0.08)' : 'rgba(245, 243, 239, 0.08)',
          accent: isPaper ? '#B45309' : '#F59E0B',
          emerald: isPaper ? '#047857' : '#10B981',
          red: isPaper ? '#DC2626' : '#EF4444',
          blue: isPaper ? '#0284C7' : '#38BDF8',
          card: isPaper ? '#FFFFFF' : '#161412',
          border: isPaper ? '#E5E0D8' : '#2B2623'
        };
      }

      // Dynamic ₹ Crores / ₹ Lakhs formatter
      function fmtAmt(crVal, decimals) {
        if (crVal === null || crVal === undefined || isNaN(crVal)) return '—';
        const isLk = state.unit === 'lk';
        const val = isLk ? crVal * 100 : crVal;
        const dec = decimals !== undefined ? decimals : (isLk ? 0 : 2);
        const sign = val < 0 ? '-' : '';
        const abs = Math.abs(val).toLocaleString('en-IN', { minimumFractionDigits: dec, maximumFractionDigits: dec });
        return `${sign}₹${abs} ${isLk ? 'L' : 'Cr'}`;
      }

      function fmtNum(crVal, decimals) {
        if (crVal === null || crVal === undefined || isNaN(crVal)) return '—';
        const isLk = state.unit === 'lk';
        const val = isLk ? crVal * 100 : crVal;
        const dec = decimals !== undefined ? decimals : (isLk ? 0 : 2);
        return val.toLocaleString('en-IN', { minimumFractionDigits: dec, maximumFractionDigits: dec });
      }

      function unitLabel() {
        return state.unit === 'lk' ? '₹ Lakhs' : '₹ Crores';
      }

      function renderFooter() {
        return `
          <footer class="terminal-footer">
            <div>Equity Research &amp; Financial Modelling by <strong>Khushi Sharma</strong>, MSc Finance (UCC). Interactive terminal built with AI-assisted front-end code and hosted on GitHub Pages.</div>
            <div class="font-mono">NSE: SSFL &middot; Report Date: 29 July 2026</div>
          </footer>
        `;
      }

      /* =======================================================================
         3. VIEW 1 — INITIATION SUMMARY
         ======================================================================= */
      function renderSummary() {
        const d = SRIVARI_DATA.meta;
        const canvas = document.getElementById('mainCanvas');
        canvas.innerHTML = `
          <div class="stack">
            <!-- Hero Verdict Card -->
            <section class="verdict-hero">
              <div>
                <div class="verdict-badges">
                  <span class="badge badge--emerald">INITIATION: BUY</span>
                  <span class="badge badge--amber">HIGH-RISK SME</span>
                  <span class="badge badge--neutral">NSE EMERGE: SSFL</span>
                </div>
                <h1 class="view-title" style="font-size:clamp(1.85rem, 3.6vw, 2.6rem);">Srivari Spices &amp; Foods Limited</h1>
                <p class="view-sub" style="margin-top:8px;">
                  Fast-scaling South Indian FMCG spices &amp; staples play combining 4x+ four-year revenue expansion (${fmtAmt(17.60)} in FY22 to ${fmtAmt(171.81)} in FY26) and peer-leading return ratios (20.9% ROE, 24.1% ROCE) at a steep SME valuation discount (13.48x P/E).
                </p>
              </div>
              <div class="verdict-metrics">
                <div class="vm-box">
                  <div class="vm-label">Current Market Price</div>
                  <div class="vm-val">₹253.50</div>
                  <div class="vm-sub">MCap: ${fmtAmt(d.mcapCr)}</div>
                </div>
                <div class="vm-box">
                  <div class="vm-label">Fair Value Range</div>
                  <div class="vm-val vm-val--amber">₹537 – ₹585</div>
                  <div class="vm-sub">Audit-Verified (30% SME Disc.)</div>
                </div>
                <div class="vm-box">
                  <div class="vm-label">Implied Upside</div>
                  <div class="vm-val vm-val--emerald">+112% – +131%</div>
                  <div class="vm-sub">Baseline Report: ₹589–₹696</div>
                </div>
                <div class="vm-box">
                  <div class="vm-label">Key Re-Rating Catalyst</div>
                  <div class="vm-val" style="font-size:1.05rem;">Feb 2026 FPO</div>
                  <div class="vm-sub">Atta CapEx + Free Float</div>
                </div>
              </div>
            </section>

            <!-- 6 KPI Cards with Source Citation Tooltips -->
            <section class="grid-6">
              <div class="kpi-card">
                <div class="kpi-top">
                  <span class="kpi-label">FY26 Revenue</span>
                  <span class="cite-wrap"><span class="cite-icon" tabindex="0">i</span><span class="cite-tip">Source: Standalone P&amp;L (Data Sheet). FY23–FY26 CAGR ~69%.</span></span>
                </div>
                <div class="kpi-value">${fmtAmt(171.81)}</div>
                <div class="kpi-delta text-emerald">+60.9% YoY</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-top">
                  <span class="kpi-label">FY26 EBITDA</span>
                  <span class="cite-wrap"><span class="cite-icon" tabindex="0">i</span><span class="cite-tip">Source: Operating EBITDA from Data Sheet (17.64% margin vs 9.32% in FY22).</span></span>
                </div>
                <div class="kpi-value">${fmtAmt(30.30)}</div>
                <div class="kpi-delta text-emerald">17.64% Margin</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-top">
                  <span class="kpi-label">FY26 Net Profit</span>
                  <span class="cite-wrap"><span class="cite-icon" tabindex="0">i</span><span class="cite-tip">Source: Standalone P&amp;L. FY26 EPS rose to ₹18.87 vs ₹11.30 in FY25.</span></span>
                </div>
                <div class="kpi-value">${fmtAmt(16.17)}</div>
                <div class="kpi-delta text-emerald">EPS ₹18.87 (+67%)</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-top">
                  <span class="kpi-label">ROCE / ROE</span>
                  <span class="cite-wrap"><span class="cite-icon" tabindex="0">i</span><span class="cite-tip">Source: Ratio Analysis tab. Highest capital efficiency across 7-company peer set.</span></span>
                </div>
                <div class="kpi-value">24.1% / 20.9%</div>
                <div class="kpi-delta text-emerald">#1 in Peer Group</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-top">
                  <span class="kpi-label">Trailing P/E</span>
                  <span class="cite-wrap"><span class="cite-icon" tabindex="0">i</span><span class="cite-tip">Source: Peer Comps tab. Trades at 67% discount to 6-peer median P/E of 40.82x.</span></span>
                </div>
                <div class="kpi-value">13.48x</div>
                <div class="kpi-delta text-amber">Peer Med: 40.82x</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-top">
                  <span class="kpi-label">FY26 True CFO</span>
                  <span class="cite-wrap"><span class="cite-icon" tabindex="0">i</span><span class="cite-tip">Source: Cash Flow tab. Negative due to ₹42.07 Cr working capital build (190d CCC).</span></span>
                </div>
                <div class="kpi-value text-red">${fmtAmt(-14.04)}</div>
                <div class="kpi-delta text-red">CCC: 190.1 Days</div>
              </div>
            </section>

            <!-- Revenue & EBITDA Margin Combo Chart -->
            <section class="card">
              <div class="card-head">
                <div>
                  <h2 class="card-title">Revenue Scale-Up &amp; Margin Expansion (FY20A – FY26A)</h2>
                  <p class="card-note">Standalone Revenue (${unitLabel()}) plotted against Operating EBITDA Margin (%) showing operating leverage.</p>
                </div>
                <span class="badge badge--neutral">Unit: ${unitLabel()}</span>
              </div>
              <div class="chart-box" id="chartSummaryCombo"></div>
            </section>

            <!-- 4 Investment Thesis Pillars -->
            <section class="grid-2">
              <div class="card">
                <div class="kicker">Thesis Pillar 01</div>
                <h3 class="card-title" style="margin-bottom:6px;">High-Velocity Branded Formalization</h3>
                <p style="margin:0;color:var(--text-soft);font-size:0.86rem;">Scaled from ${fmtAmt(17.60)} (FY22) to ${fmtAmt(171.81)} (FY26) across 18,000+ retail outlets in Telangana &amp; Andhra Pradesh, capturing the structural shift from loose spices (~60% unorganised) to hygienic sealed packets.</p>
              </div>
              <div class="card">
                <div class="kicker">Thesis Pillar 02</div>
                <h3 class="card-title" style="margin-bottom:6px;">Margin Expansion via Operating Leverage</h3>
                <p style="margin:0;color:var(--text-soft);font-size:0.86rem;">Gross margins expanded from 10.6% (FY22) to 27.2% (FY26) as origin-based sourcing and volume scale drove EBITDA margins to 17.64%—second only to export-focused ADF Foods among peers.</p>
              </div>
              <div class="card">
                <div class="kicker">Thesis Pillar 03</div>
                <h3 class="card-title" style="margin-bottom:6px;">Peer-Leading Returns at a Steep SME Discount</h3>
                <p style="margin:0;color:var(--text-soft);font-size:0.86rem;">Despite leading peers on ROE (20.9%) and ROCE (24.1%), SSFL trades at 13.48x P/E and 8.32x EV/EBITDA versus national peers at 37x–69x P/E—creating substantial re-rating headroom.</p>
              </div>
              <div class="card">
                <div class="kicker">Thesis Pillar 04</div>
                <h3 class="card-title" style="margin-bottom:6px;">FPO Capacity Catalyst &amp; Edible Oil Optionality</h3>
                <p style="margin:0;color:var(--text-soft);font-size:0.86rem;">With Atta at 88% utilisation, the Feb 2026 shareholder-approved FPO unlocks capacity and free float, while the new 7,200 TPA Edible Oil unit (10% utilised) provides high-leverage FY27–FY28 upside.</p>
              </div>
            </section>
            ${renderFooter()}
          </div>
        `;

        const chart = initChart('chartSummaryCombo');
        if (chart) {
          const c = getThemeColors();
          const mult = state.unit === 'lk' ? 100 : 1;
          chart.setOption({
            tooltip: { trigger: 'axis', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
            legend: { bottom: 0, textStyle: { color: c.muted } },
            grid: { left: '3%', right: '3%', top: '10%', bottom: '14%', containLabel: true },
            xAxis: { type: 'category', data: SRIVARI_DATA.historical.years, axisLabel: { color: c.muted }, axisLine: { lineStyle: { color: c.grid } } },
            yAxis: [
              { type: 'value', name: unitLabel(), nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted }, splitLine: { lineStyle: { color: c.grid } } },
              { type: 'value', name: 'EBITDA %', nameTextStyle: { color: c.emerald }, axisLabel: { color: c.emerald, formatter: '{value}%' }, splitLine: { show: false } }
            ],
            series: [
              { name: `Revenue (${unitLabel()})`, type: 'bar', barMaxWidth: 38, itemStyle: { color: c.accent, borderRadius: [5, 5, 0, 0] }, data: SRIVARI_DATA.historical.sales.map(v => +(v * mult).toFixed(2)) },
              { name: 'EBITDA Margin (%)', type: 'line', yAxisIndex: 1, smooth: true, symbolSize: 7, lineStyle: { width: 3, color: c.emerald }, itemStyle: { color: c.emerald }, data: SRIVARI_DATA.historical.ebitdaMargin }
            ]
          });
        }
      }

      /* =======================================================================
         4. VIEW 2 — VALUATION & INTERACTIVE SIMULATOR
         ======================================================================= */
      function computeValuation() {
        const isAudit = state.valBasis === 'audit';
        const discFactor = 1 - (state.simDiscount / 100);
        const revScale = 1 + ((state.simRevGrowth - 15) / 100); // baseline 15% = 1.0x FY26 run-rate
        const projRev = 171.81 * revScale;
        const projEbitda = projRev * (state.simEbitdaMargin / 100);
        const projEbit = projEbitda - 3.51;
        const projPat = Math.max(1, (projEbit - 3.79) * (1 - 0.297)); // ~29.7% effective tax rate

        const medEvRev = 3.36;
        const medEvOp = isAudit ? 25.34 : 33.75; // True EV/EBITDA vs Report EV/EBIT
        const medPe = isAudit ? 40.82 : 44.75;

        const tgtEvRev = medEvRev * discFactor;
        const tgtEvOp = medEvOp * discFactor;
        const tgtPe = medPe * discFactor;

        const shares = 0.86;
        const netDebt = 34.04;

        // When sliders are at default (30%, 15%, 17.6%), align cleanly with exact FY26 base figures
        const isDefaultSliders = state.simRevGrowth === 15 && Math.abs(state.simEbitdaMargin - 17.6) < 0.05;
        const useRev = isDefaultSliders ? 171.81 : projRev;
        const useOp = isDefaultSliders ? (isAudit ? 30.30 : 26.79) : (isAudit ? projEbitda : projEbit);
        const usePat = isDefaultSliders ? 16.17 : projPat;

        const priceEvRev = Math.max(0, ((useRev * tgtEvRev) - netDebt) / shares);
        const priceEvOp = Math.max(0, ((useOp * tgtEvOp) - netDebt) / shares);
        const pricePe = Math.max(0, (usePat * tgtPe) / shares);

        return {
          isAudit, medEvRev, medEvOp, medPe,
          tgtEvRev, tgtEvOp, tgtPe,
          priceEvRev, priceEvOp, pricePe,
          upEvRev: ((priceEvRev / 253.50) - 1) * 100,
          upEvOp: ((priceEvOp / 253.50) - 1) * 100,
          upPe: ((pricePe / 253.50) - 1) * 100
        };
      }

      function renderValuation() {
        const canvas = document.getElementById('mainCanvas');
        const v = computeValuation();
        const opLabel = v.isAudit ? 'EV/EBITDA' : 'EV/EBIT';

        const sortedPeers = [...SRIVARI_DATA.peers].sort((a, b) => {
          const mul = state.peerSortDir === 'asc' ? 1 : -1;
          const av = a[state.peerSortCol];
          const bv = b[state.peerSortCol];
          if (typeof av === 'string') return av.localeCompare(bv) * mul;
          return (av - bv) * mul;
        });

        canvas.innerHTML = `
          <div class="stack">
            <div class="view-header">
              <div>
                <div class="kicker">Section 02 &middot; Relative Valuation</div>
                <h1 class="view-title">Valuation Simulator &amp; Peer Comps</h1>
                <p class="view-sub">Stress-test SSFL’s implied share price by adjusting the SME/illiquidity discount, revenue growth, and EBITDA margin—or switch between the Audit-Verified and Original Report valuation baselines.</p>
              </div>
              <div class="segmented" role="group" aria-label="Valuation basis">
                <button class="seg-btn ${state.valBasis === 'audit' ? 'is-active' : ''}" data-basis="audit">Audit-Verified (6-Peer EBITDA)</button>
                <button class="seg-btn ${state.valBasis === 'report' ? 'is-active' : ''}" data-basis="report">Original Report (EV/EBIT)</button>
              </div>
            </div>

            <!-- Interactive Simulator + Football Field -->
            <section class="grid-2">
              <div class="card stack">
                <div>
                  <h2 class="card-title">Live Multiple &amp; Margin Simulator</h2>
                  <p class="card-note">Peer Medians: EV/Rev ${v.medEvRev.toFixed(2)}x &middot; ${opLabel} ${v.medEvOp.toFixed(2)}x &middot; P/E ${v.medPe.toFixed(2)}x</p>
                </div>

                <div class="slider-group">
                  <div class="slider-top"><span>SME / Illiquidity Discount</span><span class="font-mono text-amber" id="lblDisc">${state.simDiscount}%</span></div>
                  <input type="range" id="slDisc" min="0" max="50" step="1" value="${state.simDiscount}" />
                </div>
                <div class="slider-group">
                  <div class="slider-top"><span>Forward Revenue Growth Assumption</span><span class="font-mono text-amber" id="lblRevG">${state.simRevGrowth}%</span></div>
                  <input type="range" id="slRevG" min="0" max="40" step="1" value="${state.simRevGrowth}" />
                </div>
                <div class="slider-group">
                  <div class="slider-top"><span>Operating EBITDA Margin</span><span class="font-mono text-emerald" id="lblEbitdaM">${state.simEbitdaMargin.toFixed(1)}%</span></div>
                  <input type="range" id="slEbitdaM" min="10" max="24" step="0.2" value="${state.simEbitdaMargin}" />
                </div>

                <div class="grid-3" style="margin-top:4px;">
                  <div class="vm-box">
                    <div class="vm-label">EV/Rev (${v.tgtEvRev.toFixed(2)}x)</div>
                    <div class="vm-val" id="outEvRev">₹${Math.round(v.priceEvRev)}</div>
                    <div class="vm-sub font-mono ${v.upEvRev >= 0 ? 'text-emerald' : 'text-red'}" id="upEvRev">${v.upEvRev >= 0 ? '+' : ''}${v.upEvRev.toFixed(0)}% vs CMP</div>
                  </div>
                  <div class="vm-box">
                    <div class="vm-label">P/E (${v.tgtPe.toFixed(2)}x)</div>
                    <div class="vm-val vm-val--amber" id="outPe">₹${Math.round(v.pricePe)}</div>
                    <div class="vm-sub font-mono ${v.upPe >= 0 ? 'text-emerald' : 'text-red'}" id="upPe">${v.upPe >= 0 ? '+' : ''}${v.upPe.toFixed(0)}% vs CMP</div>
                  </div>
                  <div class="vm-box">
                    <div class="vm-label">${opLabel} (${v.tgtEvOp.toFixed(2)}x)</div>
                    <div class="vm-val vm-val--emerald" id="outEvOp">₹${Math.round(v.priceEvOp)}</div>
                    <div class="vm-sub font-mono ${v.upEvOp >= 0 ? 'text-emerald' : 'text-red'}" id="upEvOp">${v.upEvOp >= 0 ? '+' : ''}${v.upEvOp.toFixed(0)}% vs CMP</div>
                  </div>
                </div>
              </div>

              <div class="card">
                <div class="card-head">
                  <div>
                    <h2 class="card-title">Valuation Football Field vs. CMP (₹253.50)</h2>
                    <p class="card-note">Implied per-share value across valuation methodologies (updates live with sliders).</p>
                  </div>
                </div>
                <div class="chart-box chart-box--sm" id="chartFootball"></div>
              </div>
            </section>

            <!-- Sortable 7-Company Peer Comps Table -->
            <section class="card">
              <div class="card-head">
                <div>
                  <h2 class="card-title">7-Company Peer Benchmarking Matrix (${unitLabel()})</h2>
                  <p class="card-note">Click any column header to sort. Compares Regional SME/Small-Cap peers against National Packaged Food leaders.</p>
                </div>
              </div>
              <div class="table-wrap">
                <table class="fin-table">
                  <thead>
                    <tr>
                      <th class="sortable" data-sort="name">Company</th>
                      <th>Tier</th>
                      <th class="sortable" data-sort="mcap">MCap (${state.unit === 'lk' ? 'L' : 'Cr'})</th>
                      <th class="sortable" data-sort="rev">Revenue</th>
                      <th class="sortable" data-sort="ebitdaPct">EBITDA %</th>
                      <th class="sortable" data-sort="roe">ROE %</th>
                      <th class="sortable" data-sort="roce">ROCE %</th>
                      <th class="sortable" data-sort="evRev">EV/Rev</th>
                      <th class="sortable" data-sort="evEbitda">EV/EBITDA</th>
                      <th class="sortable" data-sort="pe">P/E (x)</th>
                    </tr>
                  </thead>
                  <tbody>
                    ${sortedPeers.map(p => `
                      <tr class="${p.isSubject ? 'row-highlight' : ''}">
                        <td>${p.name}</td>
                        <td><span class="badge ${p.isSubject ? 'badge--amber' : (p.tier.includes('Regional') ? 'badge--neutral' : 'badge--emerald')}">${p.tier}</span></td>
                        <td class="font-mono">${fmtNum(p.mcap, state.unit === 'lk' ? 0 : 1)}</td>
                        <td class="font-mono">${fmtNum(p.rev, state.unit === 'lk' ? 0 : 1)}</td>
                        <td class="font-mono">${p.ebitdaPct.toFixed(2)}%</td>
                        <td class="font-mono">${p.roe.toFixed(1)}%</td>
                        <td class="font-mono">${p.roce.toFixed(1)}%</td>
                        <td class="font-mono">${p.evRev.toFixed(2)}x</td>
                        <td class="font-mono">${p.evEbitda.toFixed(2)}x</td>
                        <td class="font-mono">${p.pe.toFixed(2)}x</td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>
            </section>

            <!-- ROE vs P/E Scatter Chart -->
            <section class="card">
              <div class="card-head">
                <div>
                  <h2 class="card-title">Quality vs. Valuation: ROE (%) vs. Trailing P/E (x)</h2>
                  <p class="card-note">Srivari sits in the attractive bottom-right quadrant: highest ROE (20.9%) at a deep SME P/E multiple (13.48x).</p>
                </div>
              </div>
              <div class="chart-box" id="chartPeerScatter"></div>
            </section>
            ${renderFooter()}
          </div>
        `;

        // Bind Basis Toggle
        canvas.querySelectorAll('[data-basis]').forEach(btn => {
          btn.addEventListener('click', () => {
            state.valBasis = btn.getAttribute('data-basis');
            renderCurrentView();
          });
        });

        // Bind Sort Headers
        canvas.querySelectorAll('.sortable').forEach(th => {
          th.addEventListener('click', () => {
            const col = th.getAttribute('data-sort');
            if (state.peerSortCol === col) {
              state.peerSortDir = state.peerSortDir === 'asc' ? 'desc' : 'asc';
            } else {
              state.peerSortCol = col;
              state.peerSortDir = 'desc';
            }
            renderCurrentView();
          });
        });

        const fbChart = initChart('chartFootball');
        function updateFootballChart() {
          const val = computeValuation();
          const c = getThemeColors();
          const opLbl = val.isAudit ? 'EV/EBITDA' : 'EV/EBIT';
          document.getElementById('lblDisc').textContent = state.simDiscount + '%';
          document.getElementById('lblRevG').textContent = state.simRevGrowth + '%';
          document.getElementById('lblEbitdaM').textContent = state.simEbitdaMargin.toFixed(1) + '%';
          document.getElementById('outEvRev').textContent = '₹' + Math.round(val.priceEvRev);
          document.getElementById('outPe').textContent = '₹' + Math.round(val.pricePe);
          document.getElementById('outEvOp').textContent = '₹' + Math.round(val.priceEvOp);
          document.getElementById('upEvRev').textContent = `${val.upEvRev >= 0 ? '+' : ''}${val.upEvRev.toFixed(0)}% vs CMP`;
          document.getElementById('upPe').textContent = `${val.upPe >= 0 ? '+' : ''}${val.upPe.toFixed(0)}% vs CMP`;
          document.getElementById('upEvOp').textContent = `${val.upEvOp >= 0 ? '+' : ''}${val.upEvOp.toFixed(0)}% vs CMP`;

          if (fbChart) {
            fbChart.setOption({
              tooltip: { trigger: 'axis', axisPointer: { type: 'shadow' }, backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
              grid: { left: '3%', right: '10%', top: '12%', bottom: '10%', containLabel: true },
              xAxis: { type: 'value', name: '₹ / Share', nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted, formatter: '₹{value}' }, splitLine: { lineStyle: { color: c.grid } } },
              yAxis: { type: 'category', data: ['EV / Revenue', 'P / E Multiple', opLbl], axisLabel: { color: c.text, fontWeight: 600 } },
              series: [{
                name: 'Implied Price',
                type: 'bar',
                barMaxWidth: 30,
                label: { show: true, position: 'right', formatter: '₹{c}', color: c.text, fontFamily: 'JetBrains Mono', fontWeight: 700 },
                data: [
                  { value: Math.round(val.priceEvRev), itemStyle: { color: c.blue, borderRadius: [0, 6, 6, 0] } },
                  { value: Math.round(val.pricePe), itemStyle: { color: c.accent, borderRadius: [0, 6, 6, 0] } },
                  { value: Math.round(val.priceEvOp), itemStyle: { color: c.emerald, borderRadius: [0, 6, 6, 0] } }
                ],
                markLine: {
                  symbol: 'none',
                  label: { formatter: 'CMP ₹253.5', color: c.red, fontWeight: 700, position: 'end' },
                  lineStyle: { color: c.red, width: 2, type: 'dashed' },
                  data: [{ xAxis: 253.50 }]
                }
              }]
            });
          }
        }
        updateFootballChart();

        ['slDisc', 'slRevG', 'slEbitdaM'].forEach(id => {
          const el = document.getElementById(id);
          if (el) {
            el.addEventListener('input', () => {
              state.simDiscount = parseFloat(document.getElementById('slDisc').value);
              state.simRevGrowth = parseFloat(document.getElementById('slRevG').value);
              state.simEbitdaMargin = parseFloat(document.getElementById('slEbitdaM').value);
              updateFootballChart();
            });
          }
        });

        // Scatter Chart: ROE vs P/E
        const scChart = initChart('chartPeerScatter');
        if (scChart) {
          const c = getThemeColors();
          scChart.setOption({
            tooltip: {
              backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text },
              formatter: p => `<strong>${p.data.name}</strong><br/>ROE: ${p.data.value[0]}%<br/>P/E: ${p.data.value[1]}x<br/>EBITDA Margin: ${p.data.ebitdaPct}%`
            },
            grid: { left: '5%', right: '8%', top: '12%', bottom: '12%', containLabel: true },
            xAxis: { type: 'value', name: 'ROE (%)', nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted, formatter: '{value}%' }, splitLine: { lineStyle: { color: c.grid } } },
            yAxis: { type: 'value', name: 'Trailing P/E (x)', nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted, formatter: '{value}x' }, splitLine: { lineStyle: { color: c.grid } } },
            series: [{
              type: 'scatter',
              symbolSize: d => d.isSubject ? 22 : 14,
              label: { show: true, position: 'top', formatter: p => p.data.name.split(' ')[0], color: c.text, fontSize: 11 },
              data: SRIVARI_DATA.peers.map(p => ({
                name: p.name,
                value: [p.roe, p.pe],
                ebitdaPct: p.ebitdaPct,
                isSubject: p.isSubject,
                itemStyle: { color: p.isSubject ? c.accent : (p.tier.includes('Regional') ? c.blue : c.emerald) }
              }))
            }]
          });
        }
      }

      /* =======================================================================
         5. VIEW 3 — FINANCIALS & SCREENER RATIO EXPLORER
         ======================================================================= */
      function renderFinancials() {
        const h = SRIVARI_DATA.historical;
        const f = SRIVARI_DATA.forecast;
        const mult = state.unit === 'lk' ? 100 : 1;
        const u = state.unit === 'lk' ? '₹L' : '₹Cr';

        const metrics = {
          sales: { name: `Revenue (${u})`, unit: u, data: h.sales.slice(1).map(v => +(v * mult).toFixed(2)) },
          ebitda: { name: `EBITDA (${u})`, unit: u, data: h.ebitda.slice(1).map(v => +(v * mult).toFixed(2)) },
          pat: { name: `Net Profit (${u})`, unit: u, data: h.pat.slice(1).map(v => +(v * mult).toFixed(2)) },
          grossMargin: { name: 'Gross Margin (%)', unit: '%', data: h.grossMargin.slice(1) },
          ebitdaMargin: { name: 'EBITDA Margin (%)', unit: '%', data: h.ebitdaMargin.slice(1) },
          netMargin: { name: 'Net Margin (%)', unit: '%', data: h.netMargin.slice(1) },
          eps: { name: 'EPS (₹)', unit: '₹', data: h.eps.slice(1) },
          roce: { name: 'ROCE (%)', unit: '%', data: h.ratios.roce },
          roe: { name: 'ROE (%)', unit: '%', data: h.ratios.roe },
          de: { name: 'Debt / Equity (x)', unit: 'x', data: h.ratios.de },
          cfo: { name: `True CFO (${u})`, unit: u, data: h.cf.cfo.map(v => +(v * mult).toFixed(2)) },
          ccc: { name: 'Cash Conversion Cycle (Days)', unit: 'd', data: h.ratios.ccc }
        };

        const renderFinTable = () => {
          if (state.finTab === 'pnl') {
            const rows = [
              ['Revenue from Operations', h.sales, 'row-total'],
              ['Cost of Goods Sold (COGS)', h.cogs, ''],
              ['Gross Profit', h.grossProfit, 'row-total'],
              ['Gross Margin (%)', h.grossMargin, 'pct'],
              ['SG&A & Other OpEx', h.opex, ''],
              ['Operating EBITDA', h.ebitda, 'row-highlight'],
              ['EBITDA Margin (%)', h.ebitdaMargin, 'pct'],
              ['Depreciation', h.depreciation, ''],
              ['Interest Expense', h.interest, ''],
              ['Profit Before Tax (PBT)', h.pbt, ''],
              ['Tax Expense', h.tax, ''],
              ['Net Profit (PAT)', h.pat, 'row-highlight'],
              ['Net Margin (%)', h.netMargin, 'pct'],
              ['Basic EPS (₹)', h.eps, 'raw']
            ];
            return `
              <table class="fin-table">
                <thead><tr><th>Particulars (${unitLabel()})</th>${h.years.map(y => `<th>${y}</th>`).join('')}</tr></thead>
                <tbody>
                  ${rows.map(([lbl, arr, cls]) => `
                    <tr class="${cls === 'pct' || cls === 'raw' ? '' : cls}">
                      <td>${lbl}</td>
                      ${arr.map(v => `<td class="font-mono">${cls === 'pct' ? v.toFixed(2) + '%' : (cls === 'raw' ? '₹' + v.toFixed(2) : fmtNum(v))}</td>`).join('')}
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            `;
          }
          if (state.finTab === 'bs') {
            const bs = h.bs;
            const rows = [
              ['Equity Share Capital', bs.equityCap, ''],
              ['Reserves & Surplus', bs.reserves, ''],
              ['Total Net Worth', bs.netWorth, 'row-total'],
              ['Total Borrowings', bs.borrowings, 'row-highlight'],
              ['Other Liabilities', bs.otherLiab, ''],
              ['Total Assets', bs.totalAssets, 'row-total'],
              ['Fixed Assets (Net Block)', bs.fixedAssets, ''],
              ['Trade Receivables', bs.receivables, ''],
              ['Inventory', bs.inventory, ''],
              ['Cash & Bank Balance', bs.cash, '']
            ];
            return `
              <table class="fin-table">
                <thead><tr><th>Balance Sheet (${unitLabel()})</th>${h.years.map(y => `<th>${y}</th>`).join('')}</tr></thead>
                <tbody>
                  ${rows.map(([lbl, arr, cls]) => `
                    <tr class="${cls}"><td>${lbl}</td>${arr.map(v => `<td class="font-mono">${fmtNum(v)}</td>`).join('')}</tr>
                  `).join('')}
                </tbody>
              </table>
            `;
          }
          if (state.finTab === 'cf') {
            const cf = h.cf;
            const rows = [
              ['Profit from Operations', cf.profitOps, ''],
              ['Working Capital Changes', cf.wcChanges, ''],
              ['Direct Taxes Paid', cf.taxesPaid, ''],
              ['Cash from Operating Activity (True CFO)', cf.cfo, 'row-highlight'],
              ['CapEx (Fixed Assets Purchased)', cf.capex, ''],
              ['Cash from Investing Activity', cf.cfi, 'row-total'],
              ['Proceeds from Equity Shares', cf.equityProceeds, ''],
              ['Net Borrowings (Proceeds - Repayments)', cf.netBorrowings, ''],
              ['Cash from Financing Activity', cf.cff, 'row-total']
            ];
            return `
              <table class="fin-table">
                <thead><tr><th>True Cash Flow (${unitLabel()})</th>${h.cfYears.map(y => `<th>${y}</th>`).join('')}</tr></thead>
                <tbody>
                  ${rows.map(([lbl, arr, cls]) => `
                    <tr class="${cls}"><td>${lbl}</td>${arr.map(v => `<td class="font-mono ${v < 0 ? 'text-red' : ''}">${fmtNum(v)}</td>`).join('')}</tr>
                  `).join('')}
                </tbody>
              </table>
            `;
          }
          return `
            <table class="fin-table">
              <thead><tr><th>Linear Trend Forecast (${unitLabel()})</th>${f.years.map(y => `<th>${y}</th>`).join('')}</tr></thead>
              <tbody>
                <tr class="row-total"><td>Projected Revenue</td>${f.sales.map(v => `<td class="font-mono">${fmtNum(v)}</td>`).join('')}</tr>
                <tr class="row-highlight"><td>Projected EBITDA</td>${f.ebitda.map(v => `<td class="font-mono">${fmtNum(v)}</td>`).join('')}</tr>
                <tr><td>Projected EPS (₹)</td>${f.eps.map(v => `<td class="font-mono">₹${v.toFixed(2)}</td>`).join('')}</tr>
              </tbody>
            </table>
          `;
        };

        const canvas = document.getElementById('mainCanvas');
        canvas.innerHTML = `
          <div class="stack">
            <div class="view-header">
              <div>
                <div class="kicker">Section 03 &middot; Financial Statements</div>
                <h1 class="view-title">Financials &amp; Screener Ratio Explorer</h1>
                <p class="view-sub">Overlay any two of 12 financial metrics on a dual-axis ECharts canvas (FY21A–FY26A) and inspect full historical statements and FY27E–FY30E trend forecasts.</p>
              </div>
            </div>

            <!-- Dual-Axis Screener Explorer -->
            <section class="card">
              <div class="card-head">
                <div>
                  <h2 class="card-title">Dual-Axis Screener Ratio Explorer (FY21A – FY26A)</h2>
                  <p class="card-note">Pick any two metrics or use one-click analytical presets.</p>
                </div>
                <div class="sub-tabs" style="margin:0;">
                  <button class="tab-pill" data-preset="sales,ebitdaMargin">Rev vs EBITDA%</button>
                  <button class="tab-pill" data-preset="pat,cfo">PAT vs True CFO</button>
                  <button class="tab-pill" data-preset="roce,roe">ROCE vs ROE</button>
                  <button class="tab-pill" data-preset="de,ccc">D/E vs CCC Days</button>
                </div>
              </div>
              <div class="grid-2" style="margin-bottom:14px;">
                <div>
                  <div class="vm-label" style="margin-bottom:4px;">Primary Axis (Left)</div>
                  <select class="select-input" id="selM1">
                    ${Object.keys(metrics).map(k => `<option value="${k}" ${state.screenerM1 === k ? 'selected' : ''}>${metrics[k].name}</option>`).join('')}
                  </select>
                </div>
                <div>
                  <div class="vm-label" style="margin-bottom:4px;">Secondary Axis (Right)</div>
                  <select class="select-input" id="selM2">
                    ${Object.keys(metrics).map(k => `<option value="${k}" ${state.screenerM2 === k ? 'selected' : ''}>${metrics[k].name}</option>`).join('')}
                  </select>
                </div>
              </div>
              <div class="chart-box" id="chartScreener"></div>
            </section>

            <!-- Financial Statement Sub-Tabs -->
            <section class="card">
              <div class="sub-tabs">
                <button class="tab-pill ${state.finTab === 'pnl' ? 'is-active' : ''}" data-fintab="pnl">Income Statement (FY20–FY26A)</button>
                <button class="tab-pill ${state.finTab === 'bs' ? 'is-active' : ''}" data-fintab="bs">Balance Sheet (FY20–FY26A)</button>
                <button class="tab-pill ${state.finTab === 'cf' ? 'is-active' : ''}" data-fintab="cf">True Cash Flow (FY21–FY26A)</button>
                <button class="tab-pill ${state.finTab === 'forecast' ? 'is-active' : ''}" data-fintab="forecast">Trend Forecast (FY27E–FY30E)</button>
              </div>
              <div class="table-wrap">${renderFinTable()}</div>
            </section>
            ${renderFooter()}
          </div>
        `;

        canvas.querySelectorAll('[data-fintab]').forEach(b => {
          b.addEventListener('click', () => { state.finTab = b.getAttribute('data-fintab'); renderCurrentView(); });
        });
        canvas.querySelectorAll('[data-preset]').forEach(b => {
          b.addEventListener('click', () => {
            const [m1, m2] = b.getAttribute('data-preset').split(',');
            state.screenerM1 = m1; state.screenerM2 = m2;
            renderCurrentView();
          });
        });
        document.getElementById('selM1').addEventListener('change', e => { state.screenerM1 = e.target.value; renderCurrentView(); });
        document.getElementById('selM2').addEventListener('change', e => { state.screenerM2 = e.target.value; renderCurrentView(); });

        const ch = initChart('chartScreener');
        if (ch) {
          const c = getThemeColors();
          const m1 = metrics[state.screenerM1];
          const m2 = metrics[state.screenerM2];
          ch.setOption({
            tooltip: { trigger: 'axis', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
            legend: { bottom: 0, textStyle: { color: c.muted } },
            grid: { left: '3%', right: '3%', top: '10%', bottom: '14%', containLabel: true },
            xAxis: { type: 'category', data: h.cfYears, axisLabel: { color: c.muted } },
            yAxis: [
              { type: 'value', name: m1.name, nameTextStyle: { color: c.accent }, axisLabel: { color: c.accent }, splitLine: { lineStyle: { color: c.grid } } },
              { type: 'value', name: m2.name, nameTextStyle: { color: c.emerald }, axisLabel: { color: c.emerald }, splitLine: { show: false } }
            ],
            series: [
              { name: m1.name, type: 'bar', barMaxWidth: 34, itemStyle: { color: c.accent, borderRadius: [5, 5, 0, 0] }, data: m1.data },
              { name: m2.name, type: 'line', yAxisIndex: 1, smooth: true, symbolSize: 8, lineStyle: { width: 3, color: c.emerald }, itemStyle: { color: c.emerald }, data: m2.data }
            ]
          });
        }
      }

      /* =======================================================================
         6. VIEW 4 — OPERATIONS & INDUSTRY
         ======================================================================= */
      function renderOperations() {
        const ops = SRIVARI_DATA.operations;
        const canvas = document.getElementById('mainCanvas');
        canvas.innerHTML = `
          <div class="stack">
            <div class="view-header">
              <div>
                <div class="kicker">Section 04 &middot; Operating Engine</div>
                <h1 class="view-title">Operations, Capacity &amp; Industry TAM</h1>
                <p class="view-sub">Manufacturing utilisation across Ranga Reddy units (Kattedan &amp; Shadnagar), FY25 segment mix, omnichannel footprint, and Indian spices &amp; packaged atta structural tailwinds.</p>
              </div>
            </div>

            <section class="grid-2">
              <!-- Capacity Utilisation Bars -->
              <div class="card stack">
                <div>
                  <h2 class="card-title">Plant Capacity Utilisation &amp; FPO CapEx Thesis</h2>
                  <p class="card-note">Atta bottleneck (88%) explains the Feb 2026 FPO; Edible Oil (10%) offers FY27–FY28 swing upside.</p>
                </div>
                ${ops.capacities.map(cap => {
                  const color = cap.pct >= 80 ? 'var(--red)' : (cap.pct >= 60 ? 'var(--accent)' : 'var(--emerald)');
                  return `
                    <div class="cap-row">
                      <div style="display:flex;justify-content:space-between;align-items:baseline;gap:8px;">
                        <strong>${cap.name}</strong>
                        <span class="font-mono" style="color:${color};font-weight:700;">${cap.pct}% (${cap.utilised.toLocaleString()} / ${cap.installed.toLocaleString()} TPA)</span>
                      </div>
                      <div class="cap-bar-track"><div class="cap-bar-fill" style="width:${cap.pct}%;background:${color};"></div></div>
                      <div style="font-size:0.78rem;color:var(--muted);">${cap.note}</div>
                    </div>
                  `;
                }).join('')}
              </div>

              <!-- FY25 Segment Revenue Donut -->
              <div class="card">
                <div class="card-head">
                  <div>
                    <h2 class="card-title">FY25 Segment Revenue Mix</h2>
                    <p class="card-note">Balanced staples volume (Atta 51%) and high-margin spices (49%).</p>
                  </div>
                </div>
                <div class="chart-box chart-box--sm" id="chartSegDonut"></div>
              </div>
            </section>

            <!-- Brand & Channel Ecosystem -->
            <section class="grid-3">
              <div class="card">
                <div class="kicker">Brand Architecture</div>
                <h3 class="card-title" style="margin-bottom:6px;">88+ SKUs Across 4 Brands</h3>
                <p style="margin:0;font-size:0.84rem;color:var(--text-soft);">Core <strong>Srivari</strong> &amp; <strong>Farm Fresh</strong> spices/atta, <strong>Poushtik</strong> (D2C online grocery), <strong>Neihaa Narayan</strong> (Pooja products), plus Edible Oils (May 2025) &amp; Soya Chunks.</p>
              </div>
              <div class="card">
                <div class="kicker">Distribution Footprint</div>
                <h3 class="card-title" style="margin-bottom:6px;">18,000+ Retail Outlets</h3>
                <p style="margin:0;font-size:0.84rem;color:var(--text-soft);">Deep kirana penetration across Telangana &amp; Andhra Pradesh, expanding into Mumbai, Karnataka, Gujarat &amp; Odisha. B2B wholesale streamlined via <strong>SOLV</strong>.</p>
              </div>
              <div class="card">
                <div class="kicker">Modern &amp; Quick Trade</div>
                <h3 class="card-title" style="margin-bottom:6px;">Omnichannel Expansion</h3>
                <p style="margin:0;font-size:0.84rem;color:var(--text-soft);">Active across DMart, BigBasket, JioMart, KPN Stores, Vijetha, Ushodaya &amp; Balaji Grand Bazar—riding India’s 14.8% CAGR e-commerce/quick-commerce spice wave.</p>
              </div>
            </section>

            <!-- Industry TAM Chart -->
            <section class="card">
              <div class="card-head">
                <div>
                  <h2 class="card-title">India Spices &amp; Packaged Atta TAM Expansion (2025 vs. 2034E)</h2>
                  <p class="card-note">~60% of India’s spice market remains unorganised; sealed packets (67%) and clean-label organic (13.5% CAGR) lead formalization.</p>
                </div>
              </div>
              <div class="chart-box chart-box--sm" id="chartIndustry"></div>
            </section>
            ${renderFooter()}
          </div>
        `;

        const c = getThemeColors();
        const donut = initChart('chartSegDonut');
        if (donut) {
          donut.setOption({
            tooltip: { trigger: 'item', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text }, formatter: '{b}: {c}%' },
            legend: { bottom: 0, textStyle: { color: c.muted } },
            series: [{
              type: 'pie', radius: ['52%', '76%'], center: ['50%', '44%'],
              label: { color: c.text, formatter: '{b}\n{c}%' },
              data: [
                { name: 'Atta (Wheat Flour)', value: 51, itemStyle: { color: c.accent } },
                { name: 'Spices & Masalas', value: 49, itemStyle: { color: c.emerald } }
              ]
            }]
          });
        }

        const ind = initChart('chartIndustry');
        if (ind) {
          ind.setOption({
            tooltip: { trigger: 'axis', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
            legend: { bottom: 0, textStyle: { color: c.muted } },
            grid: { left: '4%', right: '4%', top: '12%', bottom: '16%', containLabel: true },
            xAxis: { type: 'category', data: ['India Spices Market (10.14% CAGR)', 'Packaged Atta Market (12.64% CAGR)'], axisLabel: { color: c.text } },
            yAxis: { type: 'value', name: '₹ Crores', nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted }, splitLine: { lineStyle: { color: c.grid } } },
            series: [
              { name: '2025E (₹ Cr)', type: 'bar', barMaxWidth: 46, itemStyle: { color: c.blue, borderRadius: [5, 5, 0, 0] }, data: [221830, 9510] },
              { name: '2034E (₹ Cr)', type: 'bar', barMaxWidth: 46, itemStyle: { color: c.accent, borderRadius: [5, 5, 0, 0] }, data: [528990, 28640] }
            ]
          });
        }
      }

      /* =======================================================================
         7. VIEW 5 — WORKING CAPITAL & FORENSIC LENS
         ======================================================================= */
      function renderForensic() {
        const h = SRIVARI_DATA.historical;
        const canvas = document.getElementById('mainCanvas');
        canvas.innerHTML = `
          <div class="stack">
            <div class="view-header">
              <div>
                <div class="kicker">Section 05 &middot; Buy-Side Forensic Lens</div>
                <h1 class="view-title">Working Capital, Cash Conversion &amp; Leverage Watch</h1>
                <p class="view-sub">Critical institutional check: while P&amp;L margins are best-in-class, rapid scale-up has stretched the Cash Conversion Cycle to 190 days and kept operating cash flow negative.</p>
              </div>
            </div>

            <!-- Forensic Watch Cards -->
            <section class="grid-4">
              <div class="kpi-card">
                <div class="kpi-label">FY26 Cash Conversion</div>
                <div class="kpi-value text-red">190.1 Days</div>
                <div class="kpi-delta text-muted">Up from 23.1d (FY21)</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-label">FY26 True CFO</div>
                <div class="kpi-value text-red">${fmtAmt(-14.04)}</div>
                <div class="kpi-delta text-muted">WC Drag: ${fmtAmt(-42.07)}</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-label">Debt / Equity (FY26)</div>
                <div class="kpi-value text-amber">0.46x</div>
                <div class="kpi-delta text-amber">Up from 0.28x (FY25)</div>
              </div>
              <div class="kpi-card">
                <div class="kpi-label">Interest Coverage / Cash</div>
                <div class="kpi-value text-emerald">6.91x / ₹0</div>
                <div class="kpi-delta text-muted">Zero Cash Balance</div>
              </div>
            </section>

            <section class="grid-2">
              <div class="card">
                <div class="card-head">
                  <div>
                    <h2 class="card-title">Cash Conversion Cycle Breakdown (FY21A – FY26A)</h2>
                    <p class="card-note">Debtor Days (122d) + Inventory Days (97d) − Payable Days (29d) = 190.1 Days.</p>
                  </div>
                </div>
                <div class="chart-box" id="chartCCC"></div>
              </div>

              <div class="card">
                <div class="card-head">
                  <div>
                    <h2 class="card-title">FY26 Balance Sheet Asset Intensity</h2>
                    <p class="card-note">Receivables + Inventory (${fmtAmt(102.89)}) represent 84.4% of Total Assets (${fmtAmt(121.91)}).</p>
                  </div>
                </div>
                <div class="chart-box" id="chartAssets"></div>
              </div>
            </section>
            ${renderFooter()}
          </div>
        `;

        const c = getThemeColors();
        const ccc = initChart('chartCCC');
        if (ccc) {
          ccc.setOption({
            tooltip: { trigger: 'axis', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
            legend: { bottom: 0, textStyle: { color: c.muted } },
            grid: { left: '3%', right: '3%', top: '10%', bottom: '15%', containLabel: true },
            xAxis: { type: 'category', data: h.cfYears, axisLabel: { color: c.muted } },
            yAxis: { type: 'value', name: 'Days', nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted }, splitLine: { lineStyle: { color: c.grid } } },
            series: [
              { name: 'Debtor Days', type: 'bar', stack: 'wc', itemStyle: { color: c.accent }, data: h.ratios.debtorDays },
              { name: 'Inventory Days', type: 'bar', stack: 'wc', itemStyle: { color: c.blue }, data: h.ratios.invDays },
              { name: 'Payable Days', type: 'bar', itemStyle: { color: c.emerald }, data: h.ratios.payDays },
              { name: 'Net CCC (Days)', type: 'line', smooth: true, symbolSize: 7, lineStyle: { width: 3, color: c.red }, itemStyle: { color: c.red }, data: h.ratios.ccc }
            ]
          });
        }

        const assets = initChart('chartAssets');
        if (assets) {
          const mult = state.unit === 'lk' ? 100 : 1;
          assets.setOption({
            tooltip: { trigger: 'axis', axisPointer: { type: 'shadow' }, backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
            legend: { bottom: 0, textStyle: { color: c.muted } },
            grid: { left: '4%', right: '6%', top: '14%', bottom: '16%', containLabel: true },
            xAxis: { type: 'value', name: unitLabel(), nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted }, splitLine: { lineStyle: { color: c.grid } } },
            yAxis: { type: 'category', data: ['FY24A', 'FY25A', 'FY26A'], axisLabel: { color: c.text, fontWeight: 600 } },
            series: [
              { name: 'Receivables', type: 'bar', stack: 'a', itemStyle: { color: c.accent }, data: [18.42, 29.84, 57.24].map(v => +(v * mult).toFixed(1)) },
              { name: 'Inventory', type: 'bar', stack: 'a', itemStyle: { color: c.red }, data: [29.44, 26.41, 45.65].map(v => +(v * mult).toFixed(1)) },
              { name: 'Fixed Assets', type: 'bar', stack: 'a', itemStyle: { color: c.emerald }, data: [5.80, 21.27, 18.32].map(v => +(v * mult).toFixed(1)) },
              { name: 'Other / Cash', type: 'bar', stack: 'a', itemStyle: { color: c.blue }, data: [1.20, 4.56, 0.70].map(v => +(v * mult).toFixed(1)) }
            ]
          });
        }
      }

      /* =======================================================================
         8. VIEW 6 — STOCK PERFORMANCE & BETA REGRESSION
         ======================================================================= */
      function renderStock() {
        const d = SRIVARI_DATA.meta;
        const canvas = document.getElementById('mainCanvas');
        canvas.innerHTML = `
          <div class="stack">
            <div class="view-header">
              <div>
                <div class="kicker">Section 06 &middot; Market Behaviour</div>
                <h1 class="view-title">Stock Performance &amp; NIFTY Beta Regression</h1>
                <p class="view-sub">32-month price history (Aug 2023 – Mar 2026) and two-year weekly regression diagnostics against NIFTY 50.</p>
              </div>
              <div class="segmented" role="group">
                <button class="seg-btn ${state.stockMode === 'indexed' ? 'is-active' : ''}" data-smode="indexed">Indexed vs NIFTY (Base 100)</button>
                <button class="seg-btn ${state.stockMode === 'price' ? 'is-active' : ''}" data-smode="price">SSFL Price (₹)</button>
              </div>
            </div>

            <section class="card">
              <div class="card-head">
                <div>
                  <h2 class="card-title">${state.stockMode === 'indexed' ? 'Indexed Relative Performance: SSFL vs. NIFTY 50 (Aug 2023 = 100)' : 'Srivari Spices & Foods — Monthly Close Price (₹)'}</h2>
                  <p class="card-note">All-Time High: ₹382.36 (Apr 2024) &middot; All-Time Low: ₹99.55 (Jan 2026) &middot; 52W Range: ₹86.00 – ₹295.10</p>
                </div>
              </div>
              <div class="chart-box chart-box--lg" id="chartStock"></div>
            </section>

            <section class="grid-4">
              <div class="kpi-card"><div class="kpi-label">Adjusted Beta</div><div class="kpi-value text-amber">${d.adjBeta}</div><div class="kpi-delta text-muted">Blume-Adjusted vs NIFTY</div></div>
              <div class="kpi-card"><div class="kpi-label">Raw Regression Beta</div><div class="kpi-value">${d.rawBeta}</div><div class="kpi-delta text-muted">${d.weeklyObs} Weekly Observations</div></div>
              <div class="kpi-card"><div class="kpi-label">R-Squared (R&sup2;)</div><div class="kpi-value text-emerald">${d.rSquared}</div><div class="kpi-delta text-muted">&lt;1% Market Correlation</div></div>
              <div class="kpi-card"><div class="kpi-label">Avg Daily Volume</div><div class="kpi-value">${d.avgVol.toLocaleString()}</div><div class="kpi-delta text-red">SME Low Free Float</div></div>
            </section>

            <section class="card-elev">
              <div class="kicker">Analyst Takeaway</div>
              <p style="margin:4px 0 0;font-size:0.88rem;color:var(--text-soft);">
                With an R&sup2; of <strong>0.0055</strong> against the NIFTY 50, over 99% of SSFL’s price variance is idiosyncratic—driven by company-specific catalysts (Atta capacity expansion, FPO execution, working capital normalization, and regional spice harvests) rather than macro index swings. This offers strong portfolio diversification for high-risk-tolerance investors who size positions appropriately for SME liquidity.
              </p>
            </section>
            ${renderFooter()}
          </div>
        `;

        canvas.querySelectorAll('[data-smode]').forEach(b => {
          b.addEventListener('click', () => { state.stockMode = b.getAttribute('data-smode'); renderCurrentView(); });
        });

        const ch = initChart('chartStock');
        if (ch) {
          const c = getThemeColors();
          const ph = SRIVARI_DATA.priceHistory;
          const labels = ph.map(x => x.d);
          if (state.stockMode === 'price') {
            ch.setOption({
              tooltip: { trigger: 'axis', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
              grid: { left: '3%', right: '3%', top: '10%', bottom: '10%', containLabel: true },
              xAxis: { type: 'category', data: labels, axisLabel: { color: c.muted } },
              yAxis: { type: 'value', axisLabel: { color: c.muted, formatter: '₹{value}' }, splitLine: { lineStyle: { color: c.grid } } },
              series: [{
                name: 'SSFL Price (₹)', type: 'line', smooth: true, symbolSize: 5,
                lineStyle: { width: 3, color: c.accent }, itemStyle: { color: c.accent },
                areaStyle: { color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [{ offset: 0, color: 'rgba(245,158,11,0.28)' }, { offset: 1, color: 'rgba(245,158,11,0.0)' }]) },
                data: ph.map(x => x.p)
              }]
            });
          } else {
            const p0 = ph[0].p, n0 = ph[0].n;
            ch.setOption({
              tooltip: { trigger: 'axis', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text } },
              legend: { bottom: 0, textStyle: { color: c.muted } },
              grid: { left: '3%', right: '3%', top: '10%', bottom: '14%', containLabel: true },
              xAxis: { type: 'category', data: labels, axisLabel: { color: c.muted } },
              yAxis: { type: 'value', name: 'Base = 100', nameTextStyle: { color: c.muted }, axisLabel: { color: c.muted }, splitLine: { lineStyle: { color: c.grid } } },
              series: [
                { name: 'SSFL (Indexed)', type: 'line', smooth: true, lineStyle: { width: 3, color: c.accent }, itemStyle: { color: c.accent }, data: ph.map(x => +((x.p / p0) * 100).toFixed(1)) },
                { name: 'NIFTY 50 (Indexed)', type: 'line', smooth: true, lineStyle: { width: 2.5, type: 'dashed', color: c.emerald }, itemStyle: { color: c.emerald }, data: ph.map(x => +((x.n / n0) * 100).toFixed(1)) }
              ]
            });
          }
        }
      }

      /* =======================================================================
         9. VIEW 7 — GOVERNANCE & CORPORATE TIMELINE
         ======================================================================= */
      function renderGovernance() {
        const g = SRIVARI_DATA.governance;
        const canvas = document.getElementById('mainCanvas');
        canvas.innerHTML = `
          <div class="stack">
            <div class="view-header">
              <div>
                <div class="kicker">Section 07 &middot; Ownership &amp; Oversight</div>
                <h1 class="view-title">Corporate Governance &amp; Milestones</h1>
                <p class="view-sub">Balanced promoter-independent board structure with independent committee chairmanship across Audit, NRC, SRC, and CSR.</p>
              </div>
            </div>

            <section class="grid-2">
              <div class="card">
                <div class="card-head">
                  <div>
                    <h2 class="card-title">Shareholding Pattern</h2>
                    <p class="card-note">High promoter alignment (58.28%) with nascent institutional ownership.</p>
                  </div>
                </div>
                <div class="chart-box chart-box--sm" id="chartShareholding"></div>
                <div class="stack" style="gap:8px;margin-top:8px;">
                  ${g.shareholding.map(s => `<div style="font-size:0.8rem;color:var(--text-soft);"><strong>${s.name} (${s.pct}%):</strong> ${s.detail}</div>`).join('')}
                </div>
              </div>

              <div class="card">
                <div class="card-head">
                  <div>
                    <h2 class="card-title">Corporate Milestones (2019 – 2026)</h2>
                    <p class="card-note">From Hyderabad startup to NSE Emerge listing and FPO expansion.</p>
                  </div>
                </div>
                <div class="timeline">
                  ${g.timeline.map(t => `
                    <div class="tl-item">
                      <div class="tl-date">${t.date}</div>
                      <div style="font-weight:700;margin:2px 0 4px;">${t.title}</div>
                      <div style="font-size:0.81rem;color:var(--muted);">${t.desc}</div>
                    </div>
                  `).join('')}
                </div>
              </div>
            </section>

            <section class="card">
              <div class="card-head">
                <h2 class="card-title">Board of Directors &amp; Key Managerial Personnel</h2>
              </div>
              <div class="grid-3">
                ${g.board.map(m => `
                  <div class="card-elev">
                    <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:8px;margin-bottom:6px;">
                      <strong style="font-size:0.92rem;">${m.name}</strong>
                      <span class="badge ${m.badge === 'Committee Chair' ? 'badge--emerald' : (m.badge === 'Promoter' ? 'badge--amber' : 'badge--neutral')}">${m.badge}</span>
                    </div>
                    <div style="font-size:0.78rem;color:var(--accent);font-weight:600;margin-bottom:6px;">${m.role}</div>
                    <div style="font-size:0.8rem;color:var(--muted);">${m.detail}</div>
                  </div>
                `).join('')}
              </div>
            </section>
            ${renderFooter()}
          </div>
        `;

        const ch = initChart('chartShareholding');
        if (ch) {
          const c = getThemeColors();
          ch.setOption({
            tooltip: { trigger: 'item', backgroundColor: c.card, borderColor: c.border, textStyle: { color: c.text }, formatter: '{b}: {c}%' },
            legend: { bottom: 0, textStyle: { color: c.muted } },
            series: [{
              type: 'pie', radius: ['52%', '76%'], center: ['50%', '43%'],
              label: { color: c.text, formatter: '{c}%' },
              data: [
                { name: 'Promoters', value: 58.28, itemStyle: { color: c.accent } },
                { name: 'Public & Corporate', value: 41.52, itemStyle: { color: c.emerald } },
                { name: 'FIIs', value: 0.20, itemStyle: { color: c.blue } }
              ]
            }]
          });
        }
      }

      /* =======================================================================
         10. VIEW 8 — RISK MATRIX & DISCLOSURES
         ======================================================================= */
      function renderRisks() {
        const filtered = SRIVARI_DATA.risks.filter(r => {
          if (state.riskFilter === 'All') return true;
          if (state.riskFilter === 'High') return r.severity === 'High';
          return r.severity !== 'High';
        });

        const canvas = document.getElementById('mainCanvas');
        canvas.innerHTML = `
          <div class="stack">
            <div class="view-header">
              <div>
                <div class="kicker">Section 08 &middot; Downside &amp; Compliance</div>
                <h1 class="view-title">Risk Matrix &amp; Research Disclosures</h1>
                <p class="view-sub">Key operational, financial, and SME-platform risks ranked by severity with active monitoring triggers.</p>
              </div>
              <div class="segmented" role="group">
                <button class="seg-btn ${state.riskFilter === 'All' ? 'is-active' : ''}" data-rfilt="All">All (${SRIVARI_DATA.risks.length})</button>
                <button class="seg-btn ${state.riskFilter === 'High' ? 'is-active' : ''}" data-rfilt="High">High Severity</button>
                <button class="seg-btn ${state.riskFilter === 'Medium' ? 'is-active' : ''}" data-rfilt="Medium">Medium / Med-High</button>
              </div>
            </div>

            <section class="grid-2">
              ${filtered.map(r => `
                <div class="card">
                  <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:10px;margin-bottom:8px;">
                    <h3 class="card-title" style="font-size:1.08rem;">${r.title}</h3>
                    <span class="badge ${r.severity === 'High' ? 'badge--red' : 'badge--amber'}">${r.severity}</span>
                  </div>
                  <p style="margin:0 0 10px;font-size:0.84rem;color:var(--text-soft);">${r.detail}</p>
                  <div style="font-size:0.78rem;padding:8px 10px;border-radius:7px;background:var(--bg-card-elev);border:1px solid var(--border);color:var(--muted);">
                    <strong style="color:var(--emerald);">Monitor:</strong> ${r.monitor}
                  </div>
                </div>
              `).join('')}
            </section>

            <section class="card-elev">
              <div class="kicker">General Disclaimer &amp; Legal Notice</div>
              <p style="margin:6px 0 0;font-size:0.82rem;color:var(--muted);line-height:1.65;">
                This interactive initiation terminal has been issued for <strong>educational and portfolio demonstration purposes only</strong> and should not be construed as a solicitation, recommendation, or offer to buy or sell any security. All figures are compiled from publicly available filings (FY20–FY26 financial statements, annual reports, FPO postal ballot disclosures, and peer market data as of 29 July 2026). Investment in NSE Emerge SME-listed equities carries heightened illiquidity, lot-size, and price volatility risks. The 30% SME/illiquidity discount applied in the relative valuation framework is an analytical estimate. Please consult a SEBI-registered Research Analyst or financial advisor before making any investment decision.
              </p>
            </section>
            ${renderFooter()}
          </div>
        `;

        canvas.querySelectorAll('[data-rfilt]').forEach(b => {
          b.addEventListener('click', () => { state.riskFilter = b.getAttribute('data-rfilt'); renderCurrentView(); });
        });
      }

      /* =======================================================================
         11. ROUTER, SEARCH PALETTE & GLOBAL CONTROLS
         ======================================================================= */
      function renderCurrentView() {
        disposeCharts();
        document.querySelectorAll('.nav-btn').forEach(btn => {
          btn.classList.toggle('is-active', btn.getAttribute('data-view') === state.view);
        });
        switch (state.view) {
          case 'summary': renderSummary(); break;
          case 'valuation': renderValuation(); break;
          case 'financials': renderFinancials(); break;
          case 'operations': renderOperations(); break;
          case 'forensic': renderForensic(); break;
          case 'stock': renderStock(); break;
          case 'governance': renderGovernance(); break;
          case 'risks': renderRisks(); break;
          default: renderSummary();
        }
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      // Build Search Index
      const searchIndex = [
        { title: 'Initiation Summary — BUY · ₹537–₹585 Fair Value', cat: 'Section 01', view: 'summary', kw: 'buy summary thesis cmp target price fpo' },
        { title: 'Valuation Simulator & 7-Company Peer Comps', cat: 'Section 02', view: 'valuation', kw: 'pe ev ebitda multiple discount football field' },
        { title: 'Financial Statements & Screener Ratio Explorer', cat: 'Section 03', view: 'financials', kw: 'pnl income balance sheet cash flow forecast eps' },
        { title: 'Operations, Plant Capacity & Industry TAM', cat: 'Section 04', view: 'operations', kw: 'atta spices edible oil capacity 88% 73% 10% tam' },
        { title: 'Working Capital & Forensic Cash Flow (190d CCC)', cat: 'Section 05', view: 'forensic', kw: 'ccc debtor inventory payable cfo negative debt' },
        { title: 'Stock Performance & NIFTY Beta Regression (0.57)', cat: 'Section 06', view: 'stock', kw: 'beta nifty price chart r-squared volatility' },
        { title: 'Corporate Governance, Board & Milestones', cat: 'Section 07', view: 'governance', kw: 'promoter rathi board shareholding timeline' },
        { title: 'Risk Matrix & Research Disclosures', cat: 'Section 08', view: 'risks', kw: 'risk monsoon fssai illiquidity competition disclaimer' },
        ...SRIVARI_DATA.peers.map(p => ({ title: `${p.name} — P/E ${p.pe}x · ROE ${p.roe}%`, cat: 'Peer Comp', view: 'valuation', kw: p.name.toLowerCase() + ' peer' })),
        ...SRIVARI_DATA.risks.map(r => ({ title: `${r.title} (${r.severity})`, cat: 'Risk Factor', view: 'risks', kw: r.title.toLowerCase() + ' ' + r.detail.toLowerCase() }))
      ];

      function renderSearch(q) {
        const box = document.getElementById('searchResults');
        const term = (q || '').trim().toLowerCase();
        const matches = term
          ? searchIndex.filter(x => x.title.toLowerCase().includes(term) || x.kw.includes(term)).slice(0, 12)
          : searchIndex.slice(0, 8);
        if (!matches.length) {
          box.innerHTML = `<div style="padding:18px;text-align:center;color:var(--muted);font-size:0.84rem;">No matches found for "${q}".</div>`;
          return;
        }
        box.innerHTML = matches.map(m => `
          <button class="cmd-item" data-jump="${m.view}">
            <div>
              <div style="font-size:0.85rem;font-weight:600;">${m.title}</div>
              <div class="cmd-cat">${m.cat}</div>
            </div>
            <span class="font-mono text-muted">&rarr;</span>
          </button>
        `).join('');
        box.querySelectorAll('[data-jump]').forEach(b => {
          b.addEventListener('click', () => {
            state.view = b.getAttribute('data-jump');
            closeSearch();
            renderCurrentView();
          });
        });
      }

      const searchModal = document.getElementById('searchModal');
      const searchInput = document.getElementById('searchInput');
      function openSearch() {
        searchModal.classList.add('is-open');
        searchInput.value = '';
        renderSearch('');
        setTimeout(() => searchInput.focus(), 40);
      }
      function closeSearch() { searchModal.classList.remove('is-open'); }

      // Sidebar Controls
      const sidebar = document.getElementById('sidebar');
      const backdrop = document.getElementById('sidebarBackdrop');
      function toggleSidebar() {
        if (window.innerWidth <= 1024) {
          sidebar.classList.toggle('is-open');
          backdrop.classList.toggle('is-open');
        } else {
          document.body.classList.toggle('sidebar-collapsed');
          setTimeout(() => activeCharts.forEach(c => c.resize()), 300);
        }
      }
      function closeMobileSidebar() {
        sidebar.classList.remove('is-open');
        backdrop.classList.remove('is-open');
      }

      // Theme Sync
      function syncThemeUI() {
        document.documentElement.setAttribute('data-theme', state.theme);
        document.getElementById('themeLabel').textContent = state.theme === 'obsidian' ? 'Paper' : 'Obsidian';
        document.getElementById('themeIcon').innerHTML = state.theme === 'obsidian' ? '&#9788;' : '&#9790;';
        try { localStorage.setItem('ssfl-theme', state.theme); } catch (e) {}
      }

      // Wire Global Event Listeners
      document.getElementById('toggleSidebarBtn').addEventListener('click', toggleSidebar);
      document.getElementById('closeSidebarBtn').addEventListener('click', closeMobileSidebar);
      backdrop.addEventListener('click', closeMobileSidebar);

      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.view = btn.getAttribute('data-view');
          closeMobileSidebar();
          renderCurrentView();
        });
      });

      document.querySelectorAll('[data-unit]').forEach(btn => {
        btn.addEventListener('click', () => {
          state.unit = btn.getAttribute('data-unit');
          document.getElementById('unitCrBtn').classList.toggle('is-active', state.unit === 'cr');
          document.getElementById('unitLkBtn').classList.toggle('is-active', state.unit === 'lk');
          renderCurrentView();
        });
      });

      document.getElementById('themeToggleBtn').addEventListener('click', () => {
        state.theme = state.theme === 'obsidian' ? 'paper' : 'obsidian';
        syncThemeUI();
        renderCurrentView();
      });

      document.getElementById('openSearchBtn').addEventListener('click', openSearch);
      searchModal.addEventListener('click', e => { if (e.target === searchModal) closeSearch(); });
      searchInput.addEventListener('input', e => renderSearch(e.target.value));

      document.addEventListener('keydown', e => {
        if (((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') || (e.key === '/' && document.activeElement.tagName !== 'INPUT')) {
          e.preventDefault();
          openSearch();
        } else if (e.key === 'Escape' && searchModal.classList.contains('is-open')) {
          closeSearch();
        }
      });

      window.addEventListener('resize', () => {
        activeCharts.forEach(c => { try { c.resize(); } catch (e) {} });
      });

      // Boot Terminal
      syncThemeUI();
      renderCurrentView();
    })();
  </script>
</body>
</html>
