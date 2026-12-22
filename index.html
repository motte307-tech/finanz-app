<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Finanzen – Jahreszeiten-App</title>
  <style>
    :root {
      --bg: #eef6ff;
      --surface: #ffffff;
      --surface-alt: #f5f9ff;
      --text: #1b2a4a;
      --muted: #5c6f91;
      --accent: #3b82f6;
      --accent-soft: #dbeafe;
      --border: #cfe0f5;
      --grid: #dbe7f5;
      --plus: #15803d;
      --minus: #b91c1c;
    }

    body[data-season="spring"] {
      --bg: #eef8f1;
      --surface: #ffffff;
      --surface-alt: #f3fbf5;
      --text: #183624;
      --muted: #4f735c;
      --accent: #2e8b57;
      --accent-soft: #d9f2e2;
      --border: #bfe3cb;
      --grid: #d6ede0;
    }

    body[data-season="summer"] {
      --bg: #f4effc;
      --surface: #ffffff;
      --surface-alt: #f8f5fd;
      --text: #2a1e47;
      --muted: #68588f;
      --accent: #7c5dfa;
      --accent-soft: #e6defe;
      --border: #d5c8f7;
      --grid: #e4dcf9;
    }

    body[data-season="autumn"] {
      --bg: #f8f3ec;
      --surface: #ffffff;
      --surface-alt: #fbf7f2;
      --text: #3a2b1d;
      --muted: #7c6550;
      --accent: #a66e38;
      --accent-soft: #f2e4d5;
      --border: #e3d2bf;
      --grid: #ede1d3;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 14px;
      position: relative;
      overflow-x: hidden;
    }

    .snowflakes {
      pointer-events: none;
      position: fixed;
      inset: 0;
      overflow: hidden;
      z-index: 0;
      display: none;
    }

    body[data-season="winter"] .snowflakes {
      display: block;
    }

    .flake {
      position: absolute;
      top: -12px;
      color: rgba(255, 255, 255, 0.85);
      font-size: 14px;
      animation: fall linear infinite;
    }

    @keyframes fall {
      to { transform: translateY(108vh) rotate(360deg); }
    }

    .app {
      position: relative;
      z-index: 1;
      max-width: 960px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.06);
      overflow: hidden;
    }

    header {
      padding: 16px 18px;
      background: var(--accent-soft);
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    h1 {
      margin: 0;
      font-size: 1.2rem;
    }

    .badge {
      font-size: 0.85rem;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 999px;
      background: var(--surface);
      border: 1px solid var(--border);
    }

    .tabs {
      display: flex;
      overflow-x: auto;
      background: var(--surface-alt);
      border-bottom: 1px solid var(--border);
      scrollbar-width: thin;
    }

    .tab-btn {
      flex: 1 0 auto;
      border: 0;
      background: transparent;
      color: var(--muted);
      font-weight: 600;
      font-size: 0.92rem;
      padding: 12px 14px;
      cursor: pointer;
      border-bottom: 3px solid transparent;
      white-space: nowrap;
    }

    .tab-btn.active {
      color: var(--text);
      background: var(--surface);
      border-bottom-color: var(--accent);
    }

    main {
      padding: 16px;
    }

    .kpis {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 10px;
      margin-bottom: 16px;
    }

    .kpi {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
    }

    .kpi small {
      display: block;
      color: var(--muted);
      font-size: 0.8rem;
      margin-bottom: 4px;
    }

    .kpi strong {
      font-size: 1.15rem;
    }

    .form-bar {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr auto;
      gap: 8px;
      margin-bottom: 14px;
    }

    input, select, button.primary, button.ghost {
      font: inherit;
      border-radius: 10px;
      border: 1px solid var(--border);
      padding: 10px 12px;
    }

    input, select {
      background: var(--surface);
      color: var(--text);
      min-width: 0;
    }

    button.primary {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
      font-weight: 600;
      cursor: pointer;
    }

    button.ghost {
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
      font-size: 0.85rem;
      padding: 6px 10px;
    }

    .table-wrap {
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: 12px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 560px;
      font-size: 0.92rem;
    }

    th, td {
      border-bottom: 1px solid var(--grid);
      border-right: 1px solid var(--grid);
      padding: 9px 11px;
      white-space: nowrap;
      text-align: left;
    }

    th:last-child, td:last-child { border-right: 0; }
    tr:last-child td { border-bottom: 0; }

    th {
      background: var(--surface-alt);
      font-weight: 700;
      color: var(--muted);
    }

    .num { text-align: right; font-variant-numeric: tabular-nums; }
    .pos { color: var(--plus); font-weight: 600; }
    .neg { color: var(--minus); font-weight: 600; }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-top: 14px;
    }

    @media (max-width: 680px) {
      .form-bar {
        grid-template-columns: 1fr 1fr;
      }
      .form-bar input[name="title"] {
        grid-column: 1 / -1;
      }
      .form-bar button.primary {
        grid-column: 1 / -1;
      }
    }
  </style>
</head>
<body>
  <div class="snowflakes" id="snowflakes" aria-hidden="true"></div>

  <div class="app">
    <header>
      <div>
        <h1>Meine Finanzen</h1>
      </div>
      <div class="badge" id="seasonBadge">Jahreszeit</div>
    </header>

    <nav class="tabs" id="tabs" role="tablist"></nav>

    <main>
      <section class="kpis" id="kpis"></section>

      <form class="form-bar" id="entryForm">
        <input type="text" name="title" placeholder="Bezeichnung (z. B. Supermarkt)" required />
        <input type="number" name="amount" step="0.01" placeholder="Betrag (€)" required />
        <select name="type">
          <option value="expense">Ausgabe (-)</option>
          <option value="income">Einnahme (+)</option>
        </select>
        <button type="submit" class="primary">+ Eintragen</button>
      </form>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Datum</th>
              <th>Kategorie</th>
              <th>Bezeichnung</th>
              <th class="num">Betrag</th>
              <th>Aktion</th>
            </tr>
          </thead>
          <tbody id="rows"></tbody>
        </table>
      </div>

      <div class="toolbar">
        <small id="statusText" style="color: var(--muted);"></small>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button type="button" class="ghost" id="exportCsvBtn">CSV exportieren</button>
          <button type="button" class="ghost" id="resetDemoBtn">Beispielwerte</button>
        </div>
      </div>
    </main>
  </div>

  <script>
    const STORAGE_KEY = "finanzen_app_v1_data";
    const TABS = ["Übersicht", "Rente", "Kindergeld", "Unterhalt", "Einkäufe"];

    const SEASON_META = {
      spring: "Frühling · Grün",
      summer: "Sommer · Lavendel",
      autumn: "Herbst · Beige",
      winter: "Winter · Eisblau ❄️"
    };

    function detectSeason(date = new Date()) {
      const m = date.getMonth() + 1;
      if (m >= 3 && m <= 5) return "spring";
      if (m >= 6 && m <= 8) return "summer";
      if (m >= 9 && m <= 11) return "autumn";
      return "winter";
    }

    function applySeason() {
      const season = detectSeason();
      document.body.dataset.season = season;
      document.getElementById("seasonBadge").textContent = SEASON_META[season];

      if (season === "winter") {
        const container = document.getElementById("snowflakes");
        container.innerHTML = "";
        for (let i = 0; i < 24; i++) {
          const flake = document.createElement("span");
          flake.className = "flake";
          flake.textContent = "❄";
          flake.style.left = `${Math.random() * 100}%`;
          flake.style.animationDuration = `${7 + Math.random() * 8}s`;
          flake.style.animationDelay = `${Math.random() * 6}s`;
          flake.style.opacity = `${0.4 + Math.random() * 0.6}`;
          container.appendChild(flake);
        }
      }
    }

    function defaultEntries() {
      const today = new Date().toISOString().slice(0, 10);
      return [
        { id: crypto.randomUUID(), date: today, category: "Rente", title: "Monatsrente", amount: 1250, type: "income" },
        { id: crypto.randomUUID(), date: today, category: "Kindergeld", title: "Kindergeld", amount: 255, type: "income" },
        { id: crypto.randomUUID(), date: today, category: "Unterhalt", title: "Unterhaltseingang", amount: 300, type: "income" },
        { id: crypto.randomUUID(), date: today, category: "Einkäufe", title: "Wocheneinkauf", amount: 84.5, type: "expense" }
      ];
    }

    function loadEntries() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return defaultEntries();
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) ? parsed : defaultEntries();
      } catch {
        return defaultEntries();
      }
    }

    function saveEntries(entries) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entries));
    }

    let activeTab = "Übersicht";
    let entries = loadEntries();

    const fmtEur = (n) =>
      new Intl.NumberFormat("de-DE", { style: "currency", currency: "EUR" }).format(n);

    function renderTabs() {
      const nav = document.getElementById("tabs");
      nav.innerHTML = "";
      TABS.forEach((tab) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.role = "tab";
        btn.className = `tab-btn ${tab === activeTab ? "active" : ""}`;
        btn.textContent = tab;
        btn.addEventListener("click", () => {
          activeTab = tab;
          render();
        });
        nav.appendChild(btn);
      });
    }

    function getVisibleEntries() {
      if (activeTab === "Übersicht") return entries;
      return entries.filter((e) => e.category === activeTab);
    }

    function renderKpis(visible) {
      const income = visible.filter((e) => e.type === "income").reduce((s, e) => s + e.amount, 0);
      const expense = visible.filter((e) => e.type === "expense").reduce((s, e) => s + e.amount, 0);
      const balance = income - expense;

      document.getElementById("kpis").innerHTML = `
        <div class="kpi"><small>Einnahmen (${activeTab})</small><strong class="pos">${fmtEur(income)}</strong></div>
        <div class="kpi"><small>Ausgaben (${activeTab})</small><strong class="neg">${fmtEur(expense)}</strong></div>
        <div class="kpi"><small>Saldo</small><strong>${fmtEur(balance)}</strong></div>
      `;
    }

    function renderTable(visible) {
      const tbody = document.getElementById("rows");
      if (!visible.length) {
        tbody.innerHTML = `<tr><td colspan="5" style="color:var(--muted);">Noch keine Einträge in diesem Reiter.</td></tr>`;
        return;
      }

      tbody.innerHTML = visible
        .map((e) => {
          const signed = e.type === "income" ? e.amount : -e.amount;
          return `
            <tr>
              <td>${e.date}</td>
              <td>${e.category}</td>
              <td>${escapeHtml(e.title)}</td>
              <td class="num ${e.type === "income" ? "pos" : "neg"}">${fmtEur(signed)}</td>
              <td><button type="button" class="ghost" data-del="${e.id}">Löschen</button></td>
            </tr>
          `;
        })
        .join("");

      tbody.querySelectorAll("[data-del]").forEach((btn) => {
        btn.addEventListener("click", () => {
          entries = entries.filter((item) => item.id !== btn.dataset.del);
          saveEntries(entries);
          render();
        });
      });
    }

    function escapeHtml(str) {
      return String(str)
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;");
    }

    function render() {
      renderTabs();
      const visible = getVisibleEntries();
      renderKpis(visible);
      renderTable(visible);
      document.getElementById("statusText").textContent =
        `${visible.length} Einträge angezeigt · lokal gespeichert`;
    }

    document.getElementById("entryForm").addEventListener("submit", (ev) => {
      ev.preventDefault();
      const fd = new FormData(ev.currentTarget);
      const title = String(fd.get("title") || "").trim();
      const amount = Math.abs(parseFloat(String(fd.get("amount") || "0")));
      const type = fd.get("type") === "income" ? "income" : "expense";
      if (!title || !Number.isFinite(amount) || amount <= 0) return;

      const category = activeTab === "Übersicht" ? "Einkäufe" : activeTab;
      entries.unshift({
        id: crypto.randomUUID(),
        date: new Date().toISOString().slice(0, 10),
        category,
        title,
        amount,
        type
      });
      saveEntries(entries);
      ev.currentTarget.reset();
      render();
    });

    document.getElementById("exportCsvBtn").addEventListener("click", () => {
      const lines = ["Datum;Kategorie;Bezeichnung;Typ;Betrag"];
      entries.forEach((e) => {
        const val = (e.type === "income" ? e.amount : -e.amount).toFixed(2).replace(".", ",");
        lines.push(`${e.date};${e.category};"${e.title.replaceAll('"', '""')}";${e.type};${val}`);
      });
      const blob = new Blob([lines.join("\n")], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "finanzen-export.csv";
      a.click();
      URL.revokeObjectURL(url);
    });

    document.getElementById("resetDemoBtn").addEventListener("click", () => {
      entries = defaultEntries();
      saveEntries(entries);
      render();
    });

    applySeason();
    render();
  </script>
</body>
</html>
