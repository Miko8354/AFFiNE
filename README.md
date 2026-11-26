<div align="center">

<h1 style="border-bottom: none">
    <b><a href="https://affine.pro">AFFiNE.Pro</a></b><br />
    Write, Draw and Plan All at Once
    <br>
</h1>
<a href="https://affine.pro/download">
    <img alt="affine logo" src="https://cdn.affine.pro/Github_hero_image2.png" style="width: 100%">
</a>
<br/>
<p align="center">
  A privacy-focused, local-first, open-source, and ready-to-use alternative for Notion & Miro. <br />
  One hyper-fused platform for wildly creative minds.
</p>

<br/>
<!DOCTYPE html>
<html lang="am">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>የዶሮ ቤት የቀን ውሎ መመዝገቢያ</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --primary: #1b5e20;
      --primary-light: #2e7d32;
      --accent: #f9a825;
      --bg: #f4f6f4;
      --card: #ffffff;
      --text: #1f2933;
      --muted: #52606d;
      --danger: #c62828;
      --danger-bg: #ffebee;
      --warn: #ef6c00;
      --warn-bg: #fff3e0;
      --border: #dce2dc;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans Ethiopic", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 16px;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
    }

    header {
      background: linear-gradient(135deg, var(--primary), var(--primary-light));
      color: #fff;
      padding: 20px 24px;
      border-radius: 14px;
      margin-bottom: 18px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      box-shadow: 0 4px 12px rgba(27, 94, 32, 0.18);
    }

    header h1 { font-size: 1.45rem; font-weight: 700; }
    header p { font-size: 0.9rem; opacity: 0.92; margin-top: 2px; }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 8px;
      padding: 10px 14px;
      font-size: 0.9rem;
      font-weight: 600;
      transition: transform 0.08s ease, opacity 0.15s ease;
    }

    button:active { transform: scale(0.98); }
    button:hover { opacity: 0.92; }

    .btn-primary { background: var(--primary-light); color: #fff; }
    .btn-accent { background: var(--accent); color: #1a1a1a; }
    .btn-outline {
      background: rgba(255, 255, 255, 0.16);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.35);
    }
    .btn-danger-outline {
      background: #fff;
      color: var(--danger);
      border: 1px solid #ef9a9a;
      padding: 6px 10px;
      font-size: 0.8rem;
    }
    .btn-clear-all {
      background: #fff;
      color: var(--danger);
      border: 1px solid #ef9a9a;
    }

    .alerts {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 18px;
    }

    .alert {
      padding: 12px 16px;
      border-radius: 10px;
      font-size: 0.92rem;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .alert-warn {
      background: var(--warn-bg);
      color: var(--warn);
      border-left: 5px solid var(--warn);
    }

    .alert-med {
      background: var(--danger-bg);
      color: var(--danger);
      border-left: 5px solid var(--danger);
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin-bottom: 20px;
    }

    .stat-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
    }

    .stat-label { font-size: 0.85rem; color: var(--muted); }
    .stat-value { font-size: 1.55rem; font-weight: 700; color: var(--primary); margin: 4px 0; }
    .stat-sub { font-size: 0.8rem; color: var(--muted); }

    .main-grid {
      display: grid;
      grid-template-columns: 360px 1fr;
      gap: 18px;
      align-items: start;
    }

    @media (max-width: 880px) {
      .main-grid { grid-template-columns: 1fr; }
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
      margin-bottom: 18px;
    }

    .card h2 {
      font-size: 1.1rem;
      margin-bottom: 14px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
      color: var(--primary);
    }

    .form-group { margin-bottom: 12px; }
    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 4px;
      color: var(--text);
    }

    input {
      width: 100%;
      padding: 9px 11px;
      border: 1px solid #cbd2d9;
      border-radius: 8px;
      font-size: 0.92rem;
      font-family: inherit;
    }

    input:focus {
      outline: none;
      border-color: var(--primary-light);
      box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.14);
    }

    .form-actions {
      display: flex;
      gap: 8px;
      margin-top: 14px;
    }

    .form-actions .btn-primary { flex: 1; }

    .table-wrap {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
    }

    th, td {
      padding: 10px 8px;
      text-align: left;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }

    th {
      background: #f0f4f0;
      color: var(--primary);
      font-weight: 700;
    }

    tr:hover td { background: #fafcfa; }

    .badge-med {
      display: inline-block;
      background: #e8f5e9;
      color: var(--primary);
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
    }

    .empty-state {
      text-align: center;
      padding: 28px 12px;
      color: var(--muted);
      font-size: 0.92rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>🐔 የዶሮ ቤት የቀን ውሎ መመዝገቢያ</h1>
        <p>የእንቁላል ምርት፣ የመኖ እና የውሃ ፍጆታ እንዲሁም የመድሃኒት ቀጠሮ መከታተያ</p>
      </div>
      <div class="header-actions">
        <button class="btn-accent" onclick="exportCSV()">📥 ወደ CSV / Excel አውርድ</button>
        <button class="btn-clear-all" onclick="clearAllLogs()">🗑️ ሁሉንም አጥፋ</button>
      </div>
    </header>

    <div id="alertsContainer" class="alerts"></div>

    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-label">ጠቅላላ የተጣለ እንቁላል</div>
        <div id="totalEggs" class="stat-value">0</div>
        <div id="latestLayRate" class="stat-sub">የምርት መቶኛ: 0%</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">ጠቅላላ የተበላ መኖ</div>
        <div id="totalFeed" class="stat-value">0 ኪ.ግ</div>
        <div id="feedPerEgg" class="stat-sub">ለ1 እንቁላል: 0 ግ</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">ጠቅላላ የተጠጣ ውሃ</div>
        <div id="totalWater" class="stat-value">0 ሊ</div>
        <div id="avgWater" class="stat-sub">የቀን አማካይ: 0 ሊ</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">የተመዘገቡ ቀናት / ሞት</div>
        <div id="totalDays" class="stat-value">0 ቀን</div>
        <div id="totalDeaths" class="stat-sub">ጠቅላላ ሞት: 0</div>
      </div>
    </div>

    <div class="main-grid">
      <div class="card">
        <h2>➕ ዕለታዊ ውሎ መመዝገቢያ</h2>
        <form id="logForm" onsubmit="handleSaveLog(event)">
          <div class="form-row">
            <div class="form-group">
              <label for="logDate">እንቁላል የወጣበት ቀን *</label>
              <input type="date" id="logDate" required />
            </div>
            <div class="form-group">
              <label for="flockSize">የዶሮ ብዛት *</label>
              <input type="number" id="flockSize" min="1" placeholder="ለምሳሌ 1700" required />
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="eggsCount">የተጣለ እንቁላል *</label>
              <input type="number" id="eggsCount" min="0" placeholder="0" required />
            </div>
            <div class="form-group">
              <label for="deathsCount">የሞተ ዶሮ</label>
              <input type="number" id="deathsCount" min="0" value="0" />
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="feedKg">የበሉት ምግብ (ኪ.ግ) *</label>
              <input type="number" step="0.1" id="feedKg" min="0" placeholder="0.0" required />
            </div>
            <div class="form-group">
              <label for="waterLiters">የጠጡት ውሃ (ሊትር) *</label>
              <input type="number" step="0.1" id="waterLiters" min="0" placeholder="0.0" required />
            </div>
          </div>

          <div class="form-group">
            <label for="medName">የመድሃኒት / ክትባት ስም</label>
            <input type="text" id="medName" placeholder="ለምሳሌ፡ ኒውካስል ክትባት / ቫይታሚን" />
          </div>

          <div class="form-group">
            <label for="nextMedDate">ቀጣይ የመድሃኒት ቀን</label>
            <input type="date" id="nextMedDate" />
          </div>

          <div class="form-actions">
            <button type="submit" class="btn-primary">መዝግብ / አስቀምጥ</button>
            <button type="button" class="btn-outline" style="color: var(--text); border-color: #cbd2d9;" onclick="resetForm()">አጽዳ</button>
          </div>
        </form>
      </div>

      <div>
        <div class="card">
          <h2>📈 ዕለታዊ የእንቁላል፣ የመኖ እና የውሃ ግራፍ</h2>
          <canvas id="poultryChart" height="140"></canvas>
        </div>

        <div class="card">
          <h2>📋 የተመዘገቡ የቀን ውሎዎች</h2>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>ቀን</th>
                  <th>እንቁላል</th>
                  <th>መኖ (ኪ.ግ)</th>
                  <th>ውሃ (ሊ)</th>
                  <th>ዶሮ / ሞት</th>
                  <th>መድሃኒት</th>
                  <th>ቀጣይ መድሃኒት</th>
                  <th>ድርጊት</th>
                </tr>
              </thead>
              <tbody id="logsTableBody"></tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "poultry_daily_logs_v1";
    let chartInstance = null;

    const sampleLogs = [
      { id: 1, date: "2026-11-21", flockSize: 1700, eggs: 1510, deaths: 0, feedKg: 192, waterLiters: 380, medName: "ቫይታሚን AD3E", nextMedDate: "2026-11-28" },
      { id: 2, date: "2026-11-22", flockSize: 1700, eggs: 1525, deaths: 1, feedKg: 194, waterLiters: 385, medName: "", nextMedDate: "" },
      { id: 3, date: "2026-11-23", flockSize: 1699, eggs: 1518, deaths: 0, feedKg: 193, waterLiters: 382, medName: "", nextMedDate: "" },
      { id: 4, date: "2026-11-24", flockSize: 1699, eggs: 1532, deaths: 0, feedKg: 195, waterLiters: 390, medName: "", nextMedDate: "" },
      { id: 5, date: "2026-11-25", flockSize: 1699, eggs: 1520, deaths: 1, feedKg: 191, waterLiters: 378, medName: "", nextMedDate: "" }
    ];

    function getLogs() {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw === null) {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(sampleLogs));
        return [...sampleLogs];
      }
      try {
        return JSON.parse(raw);
      } catch {
        return [];
      }
    }

    function saveLogs(logs) {
      logs.sort((a, b) => a.date.localeCompare(b.date));
      localStorage.setItem(STORAGE_KEY, JSON.stringify(logs));
      renderAll();
    }

    function handleSaveLog(e) {
      e.preventDefault();
      const date = document.getElementById("logDate").value;
      const flockSize = Number(document.getElementById("flockSize").value);
      const eggs = Number(document.getElementById("eggsCount").value);
      const deaths = Number(document.getElementById("deathsCount").value || 0);
      const feedKg = Number(document.getElementById("feedKg").value);
      const waterLiters = Number(document.getElementById("waterLiters").value);
      const medName = document.getElementById("medName").value.trim();
      const nextMedDate = document.getElementById("nextMedDate").value;

      const logs = getLogs();
      const existingIndex = logs.findIndex(item => item.date === date);
      const entry = {
        id: existingIndex >= 0 ? logs[existingIndex].id : Date.now(),
        date,
        flockSize,
        eggs,
        deaths,
        feedKg,
        waterLiters,
        medName,
        nextMedDate
      };

      if (existingIndex >= 0) {
        logs[existingIndex] = entry;
      } else {
        logs.push(entry);
      }

      saveLogs(logs);
      resetForm();
    }

    function deleteLog(id) {
      const logs = getLogs().filter(item => item.id !== id);
      saveLogs(logs);
    }

    function clearAllLogs() {
      if (confirm("ሁሉንም የተመዘገቡ መረጃዎች ማጥፋት ይፈልጋሉ?")) {
        localStorage.setItem(STORAGE_KEY, JSON.stringify([]));
        renderAll();
      }
    }

    function resetForm() {
      document.getElementById("logForm").reset();
      document.getElementById("deathsCount").value = 0;
      document.getElementById("logDate").valueAsDate = new Date();
    }

    function renderStats(logs) {
      const totalEggs = logs.reduce((s, r) => s + Number(r.eggs || 0), 0);
      const totalFeed = logs.reduce((s, r) => s + Number(r.feedKg || 0), 0);
      const totalWater = logs.reduce((s, r) => s + Number(r.waterLiters || 0), 0);
      const totalDeaths = logs.reduce((s, r) => s + Number(r.deaths || 0), 0);

      document.getElementById("totalEggs").textContent = totalEggs.toLocaleString();
      document.getElementById("totalFeed").textContent = `${totalFeed.toFixed(1)} ኪ.ግ`;
      document.getElementById("totalWater").textContent = `${totalWater.toFixed(1)} ሊ`;
      document.getElementById("totalDays").textContent = `${logs.length} ቀን`;
      document.getElementById("totalDeaths").textContent = `ጠቅላላ ሞት: ${totalDeaths}`;

      if (logs.length > 0) {
        const latest = logs[logs.length - 1];
        const rate = latest.flockSize > 0 ? ((latest.eggs / latest.flockSize) * 100).toFixed(1) : 0;
        document.getElementById("latestLayRate").textContent = `የቅርብ ቀን ምርት: ${rate}%`;
      } else {
        document.getElementById("latestLayRate").textContent = "የምርት መቶኛ: 0%";
      }

      const gramsPerEgg = totalEggs > 0 ? ((totalFeed * 1000) / totalEggs).toFixed(0) : 0;
      document.getElementById("feedPerEgg").textContent = `ለ1 እንቁላል: ${gramsPerEgg} ግ`;

      const avgWater = logs.length > 0 ? (totalWater / logs.length).toFixed(1) : 0;
      document.getElementById("avgWater").textContent = `የቀን አማካይ: ${avgWater} ሊ`;
    }

    function renderAlerts(logs) {
      const container = document.getElementById("alertsContainer");
      container.innerHTML = "";
      const todayStr = new Date().toISOString().slice(0, 10);

      logs.forEach(r => {
        if (r.nextMedDate && r.nextMedDate <= todayStr) {
          const div = document.createElement("div");
          div.className = "alert alert-med";
          div.textContent = `💊 የመድሃኒት / ክትባት ቀጠሮ ደርሷል (${r.nextMedDate})${r.medName ? " — " + r.medName : ""}።`;
          container.appendChild(div);
        }
      });

      if (logs.length >= 2) {
        const prev = logs[logs.length - 2];
        const curr = logs[logs.length - 1];

        if (prev.waterLiters > 0 && ((prev.waterLiters - curr.waterLiters) / prev.waterLiters) >= 0.15) {
          const div = document.createElement("div");
          div.className = "alert alert-warn";
          div.textContent = `⚠️ የውሃ ፍጆታ ከበፊቱ ቀን (${prev.waterLiters} ሊ) ወደ ${curr.waterLiters} ሊ ቀንሷል (15%+ ቅናሽ)።`;
          container.appendChild(div);
        }

        if (prev.feedKg > 0 && ((prev.feedKg - curr.feedKg) / prev.feedKg) >= 0.15) {
          const div = document.createElement("div");
          div.className = "alert alert-warn";
          div.textContent = `⚠️ የመኖ ፍጆታ ከበፊቱ ቀን (${prev.feedKg} ኪ.ግ) ወደ ${curr.feedKg} ኪ.ግ ቀንሷል (15%+ ቅናሽ)።`;
          container.appendChild(div);
        }
      }
    }

    function renderTable(logs) {
      const tbody = document.getElementById("logsTableBody");
      tbody.innerHTML = "";

      if (logs.length === 0) {
        tbody.innerHTML = `<tr><td colspan="8" class="empty-state">እስካሁን የተመዘገበ ውሎ የለም። በግራ በኩል ያለውን ቅጽ በመሙላት ይመዝግቡ።</td></tr>`;
        return;
      }

      [...logs].reverse().forEach(r => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td><strong>${r.date}</strong></td>
          <td>${Number(r.eggs).toLocaleString()}</td>
          <td>${Number(r.feedKg).toFixed(1)}</td>
          <td>${Number(r.waterLiters).toFixed(1)}</td>
          <td>${r.flockSize} / ${r.deaths || 0}</td>
          <td>${r.medName ? `<span class="badge-med">${r.medName}</span>` : "-"}</td>
          <td>${r.nextMedDate || "-"}</td>
          <td><button class="btn-danger-outline" onclick="deleteLog(${r.id})">አጥፋ</button></td>
        `;
        tbody.appendChild(tr);
      });
    }

    function renderChart(logs) {
      const ctx = document.getElementById("poultryChart").getContext("2d");
      if (chartInstance) {
        chartInstance.destroy();
      }

      chartInstance = new Chart(ctx, {
        type: "line",
        data: {
          labels: logs.map(r => r.date),
          datasets: [
            {
              label: "የተጣለ እንቁላል",
              data: logs.map(r => r.eggs),
              borderColor: "#1b5e20",
              backgroundColor: "rgba(27, 94, 32, 0.12)",
              tension: 0.25
            },
            {
              label: "መኖ (ኪ.ግ)",
              data: logs.map(r => r.feedKg),
              borderColor: "#f9a825",
              backgroundColor: "rgba(249, 168, 37, 0.12)",
              tension: 0.25
            },
            {
              label: "ውሃ (ሊትር)",
              data: logs.map(r => r.waterLiters),
              borderColor: "#0288d1",
              backgroundColor: "rgba(2, 136, 209, 0.12)",
              tension: 0.25
            }
          ]
        },
        options: {
          responsive: true,
          plugins: { legend: { position: "top" } }
        }
      });
    }

    function exportCSV() {
      const logs = getLogs();
      if (logs.length === 0) {
        alert("የሚወርድ መረጃ የለም።");
        return;
      }
      const headers = ["ቀን", "የዶሮ ብዛት", "የተጣለ እንቁላል", "የሞተ ዶሮ", "የበሉት ምግብ (ኪ.ግ)", "የጠጡት ውሃ (ሊትር)", "መድሃኒት", "ቀጣይ የመድሃኒት ቀን"];
      const rows = logs.map(r => [
        r.date,
        r.flockSize,
        r.eggs,
        r.deaths,
        r.feedKg,
        r.waterLiters,
        `"${(r.medName || "").replace(/"/g, '""')}"`,
        r.nextMedDate || ""
      ]);
      const csvContent = "\uFEFF" + [headers.join(","), ...rows.map(e => e.join(","))].join("\n");
      const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `poultry_daily_log_${new Date().toISOString().slice(0, 10)}.csv`;
      a.click();
      URL.revokeObjectURL(url);
    }

    function renderAll() {
      const logs = getLogs();
      renderStats(logs);
      renderAlerts(logs);
      renderTable(logs);
      renderChart(logs);
    }

    document.getElementById("logDate").valueAsDate = new Date();
    renderAll();
  </script>
</body>
</html>
<br/>
<a href="https://www.producthunt.com/posts/affine-3?utm_source=badge-featured&utm_medium=badge&utm_souce=badge-affine&#0045;3" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=440671&theme=light" alt="AFFiNE - One&#0032;app&#0032;for&#0032;all&#0032;&#0045;&#0032;Where&#0032;Notion&#0032;meets&#0032;Miro | Product Hunt" style="width: 250px; height: 54px;" width="250" height="54" /></a>
<br/>
<br/>

<div align="center">
    <a href="https://affine.pro">Home Page</a> |
    <a href="https://affine.pro/redirect/discord">Discord</a> |
    <a href="https://app.affine.pro">Live Demo</a> |
    <a href="https://affine.pro/blog/">Blog</a> |
    <a href="https://docs.affine.pro/">Documentation</a>
</div>
<br/>

[![Releases](https://img.shields.io/github/downloads/toeverything/AFFiNE/total)](https://github.com/toeverything/AFFiNE/releases/latest)
[![All Contributors][all-contributors-badge]](#contributors)
[![TypeScript-version-icon]](https://www.typescriptlang.org/)

</div>

<br />
<div align="center">
<em>Docs, canvas and tables are hyper-merged with AFFiNE - just like the word affine (əˈfʌɪn | a-fine).</em>
</div>
<br />

<div align="center">
<img src="https://github.com/toeverything/AFFiNE/assets/79301703/49a426bb-8d2b-4216-891a-fa5993642253" style="width: 100%"/>
</div>

## Getting started & staying tuned with us.

Star us, and you will receive all release notifications from GitHub without any delay!

<img src="https://user-images.githubusercontent.com/79301703/230891830-0110681e-8c7e-483b-b6d9-9e42b291b9ef.gif" style="width: 100%"/>

## What is AFFiNE

[AFFiNE](https://affine.pro) is an open-source, all-in-one workspace and an operating system for all the building blocks that assemble your knowledge base and much more -- wiki, knowledge management, presentation and digital assets. It's a better alternative to Notion and Miro.

## Features

**A true canvas for blocks in any form. Docs and whiteboard are now fully merged.**

- Many editor apps claim to be a canvas for productivity, but AFFiNE is one of the very few which allows you to put any building block on an edgeless canvas -- rich text, sticky notes, any embedded web pages, multi-view databases, linked pages, shapes and even slides. We have it all.

**Multimodal AI partner ready to kick in any work**

- Write up a professional work report? Turn an outline into expressive and presentable slides? Summarize an article into a well-structured mindmap? Sort your job plan and backlog tasks? Or... draw and code prototype apps and web pages directly, all with one prompt? [AFFiNE AI](https://affine.pro/ai) pushes your creativity to the edge of your imagination, just like [Canvas AI](https://affine.pro/blog/best-canvas-ai) to generate mind maps for brainstorming.

**Local-first & Real-time collaborative**

- We love the idea of local-first -- you always own your data on your disk, independent of the cloud. Furthermore, AFFiNE supports real-time sync and collaborations on web and cross-platform clients.

**Self-host & Shape your own AFFiNE**

- You have the freedom to manage, self-host, fork and build your own AFFiNE. Plugin community and third-party blocks are coming soon. More tractions on [Blocksuite](https://blocksuite.io). Check there to learn how to [self-host AFFiNE](https://docs.affine.pro/self-host-affine).

## Acknowledgement

“We shape our tools and thereafter our tools shape us.” A lot of pioneers have inspired us along the way, e.g.:

- Quip & Notion with their great concept of “everything is a block”
- Trello with their Kanban
- Airtable & Miro with their no-code programmable datasheets
- Miro & Whimsical with their edgeless visual whiteboard
- Remote & Capacities with their object-based tag system

There is a large overlap of their atomic “building blocks” between these apps. They are not open source, nor do they have a plugin system like Vscode for contributors to customize. We want to have something that contains all the features we love and also goes one step further.

Thanks for checking us out, we appreciate your interest and sincerely hope that AFFiNE resonates with you! 🎵 Check https://affine.pro/ for more details.

## Contributing

| Bug Reports                                                                                                                                         | Feature Requests                                                                                                                                               | Questions/Discussions                                                         | AFFiNE Community                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [Create a bug report](https://github.com/toeverything/AFFiNE/issues/new?assignees=&labels=bug%2Cproduct-review&template=BUG-REPORT.yml&title=TITLE) | [Submit a feature request](https://github.com/toeverything/AFFiNE/issues/new?assignees=&labels=feat%2Cproduct-review&template=FEATURE-REQUEST.yml&title=TITLE) | [Check GitHub Discussion](https://github.com/toeverything/AFFiNE/discussions) | [Visit the AFFiNE's Discord](https://affine.pro/redirect/discord) |
| Something isn't working as expected                                                                                                                 | An idea for a new feature, or improvements                                                                                                                     | Discuss and ask questions                                                     | A place to ask, learn and engage with others                      |

Calling all developers, testers, tech writers and more! Contributions of all types are more than welcome, you can read more in [docs/types-of-contributions.md](docs/types-of-contributions.md). If you are interested in contributing code, read our [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) and feel free to check out our GitHub issues to show us what you’re made of.

**Before you start contributing, please sign our [Contributor License Agreement] — it takes less than a minute with your GitHub account. Pull requests cannot be merged until every committer has signed (the `license/cla` check on your PR). Full text: [CLA.md](.github/CLA.md).**

For **bug reports**, **feature requests** and other **suggestions** you can also [create a new issue](https://github.com/toeverything/AFFiNE/issues/new/choose) and choose the most appropriate template for your feedback.

For **translation** and **language support** you can visit our [Discord](https://affine.pro/redirect/discord).

If you have questions, you are welcome to contact us. One of the best places to get more info and learn more is in the [Discord](https://affine.pro/redirect/discord) where you can engage with other like-minded individuals.

## Templates

AFFiNE now provides pre-built [templates](https://affine.pro/templates) from our team. Following are the Top 10 most popular templates among AFFiNE users. You can contribute your own template so other people can use it too.

- [vision board template](https://affine.pro/templates/category-vision-board-template)
- [one pager template](https://affine.pro/templates/category-one-pager-template-free)
- [sample lesson plan math template](https://affine.pro/templates/sample-lesson-plan-math-template)
- [grr lesson plan template free](https://affine.pro/templates/grr-lesson-plan-template-free)
- [free editable lesson plan template for pre k](https://affine.pro/templates/free-editable-lesson-plan-template-for-pre-k)
- [high note collection planners](https://affine.pro/templates/high-note-collection-planners)
- [digital planner](https://affine.pro/templates/category-digital-planner)
- [ADHD Planner](https://affine.pro/templates/adhd-planner)
- [Reading Log](https://affine.pro/templates/reading-log)
- [Cornell Notes Template](https://affine.pro/templates/category-cornell-notes-template)

## Blog

Welcome to the AFFiNE blog section! Here, you’ll find the latest insights, tips, and guides on how to maximize your experience with AFFiNE and AFFiNE AI, the leading Canvas AI tool for flexible note-taking and creative organization.

- [vision board template](https://affine.pro/blog/8-free-printable-vision-board-templates-examples-2023)
- [ai homework helper](https://affine.pro/blog/ai-homework-helper)
- [vision board maker](https://affine.pro/blog/vision-board-maker)
- [itinerary template](https://affine.pro/blog/free-customized-travel-itinerary-planner-templates)
- [one pager template](https://affine.pro/blog/top-12-one-pager-examples-how-to-create-your-own)
- [cornell notes template](https://affine.pro/blog/the-cornell-notes-template-and-system-learning-tips)
- [swot chart template](https://affine.pro/blog/top-10-free-editable-swot-analysis-template-examples)
- [apps like luna task](https://affine.pro/blog/apps-like-luna-task)
- [note taking ai from rough notes to mind map](https://affine.pro/blog/dynamic-AI-notes)
- [canvas ai](https://affine.pro/blog/best-canvas-ai)
- [one pager](https://affine.pro/blog/top-12-one-pager-examples-how-to-create-your-own)
- [SOP Template](https://affine.pro/blog/how-to-write-sop-step-by-step-guide-5-best-free-tools-templates)
- [Chore Chart](https://affine.pro/blog/10-best-free-chore-chart-templates-kids-adults)

## Ecosystem

| Name                                             |                            |                                                                                                                                         |
| ------------------------------------------------ | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| [@affine/component](packages/frontend/component) | AFFiNE Component Resources | ![](https://img.shields.io/codecov/c/github/toeverything/affine?style=flat-square)                                                      |
| [@toeverything/theme](packages/common/theme)     | AFFiNE theme               | [![](https://img.shields.io/npm/dm/@toeverything/theme?style=flat-square&color=eee)](https://www.npmjs.com/package/@toeverything/theme) |

## Upstreams

We would also like to give thanks to open-source projects that make AFFiNE possible:

- [Blocksuite](https://github.com/toeverything/BlockSuite) - 💠 BlockSuite is the open-source collaborative editor project behind AFFiNE.
- [y-octo](https://github.com/y-crdt/y-octo) - 🐙 y-octo is a native, high-performance, thread-safe YJS CRDT implementation, serving as the core engine enabling the AFFiNE Client/Server to achieve "local-first" functionality.
- [OctoBase](https://github.com/toeverything/OctoBase) - 🐙 OctoBase is the open-source database behind AFFiNE, local-first, yet collaborative. A light-weight, scalable, data engine written in Rust.

- [yjs](https://github.com/yjs/yjs) - Fundamental support of CRDTs for our implementation on state management and data sync on web.
- [electron](https://github.com/electron/electron) - Build cross-platform desktop apps with JavaScript, HTML, and CSS.
- [React](https://github.com/facebook/react) - The library for web and native user interfaces.
- [napi-rs](https://github.com/napi-rs/napi-rs) - A framework for building compiled Node.js add-ons in Rust via Node-API.
- [Jotai](https://github.com/pmndrs/jotai) - Primitive and flexible state management for React.
- [async-call-rpc](https://github.com/Jack-Works/async-call-rpc) - A lightweight JSON RPC client & server.
- [Vite](https://github.com/vitejs/vite) - Next generation frontend tooling.
- Other upstream [dependencies](https://github.com/toeverything/AFFiNE/network/dependencies).

Thanks a lot to the community for providing such powerful and simple libraries, so that we can focus more on the implementation of the product logic, and we hope that in the future our projects will also provide an easier-to-use knowledge base for everyone.

## Contributors

We would like to express our gratitude to all the individuals who have already contributed to AFFiNE! If you have any AFFiNE-related project, documentation, tool or template, please feel free to contribute it by submitting a pull request to our curated list on GitHub: [awesome-affine](https://github.com/toeverything/awesome-affine).

<a href="https://github.com/toeverything/affine/graphs/contributors">
  <img alt="contributors" src="https://opencollective.com/affine/contributors.svg?width=890&button=false" />
</a>

## Self-Host

Begin with Docker to deploy your own feature-rich, unrestricted version of AFFiNE. Our team is diligently updating to the latest version. For more information on how to self-host AFFiNE, please refer to our [documentation](https://docs.affine.pro/self-host-affine).

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/toeverything/AFFiNE)

[![Run on Sealos](https://sealos.io/Deploy-on-Sealos.svg)](https://sealos.io/products/app-store/affine)

## Feature Request

For feature requests, please see [discussions](https://github.com/toeverything/AFFiNE/discussions/categories/ideas).

## Building

### Codespaces

From the GitHub repo main page, click the green "Code" button and select "Create codespace on master". This will open a new Codespace with the (supposedly auto-forked
AFFiNE repo cloned, built, and ready to go).

### Local

See [BUILDING.md] for instructions on how to build AFFiNE from source code.

## Contributing

We welcome contributions from everyone.
See [docs/contributing/tutorial.md](./docs/contributing/tutorial.md) for details.

## License

### Editions

- AFFiNE Community Edition (CE) is the currently available version. It's free for self-hosting under the MIT license.

- AFFiNE Enterprise Edition (EE) is yet to be published, it will have more advanced features and enterprise-oriented offerings, including but not exclusive to rebranding and SSO, advanced admin and audit, etc. You may refer to https://affine.pro/pricing for more information.

See [LICENSE] for details.

[all-contributors-badge]: https://img.shields.io/github/contributors/toeverything/AFFiNE
[license]: ./LICENSE
[building.md]: ./docs/BUILDING.md
[update page]: https://affine.pro/blog?tag=Release%20Note
[jobs available]: ./docs/jobs.md
[latest packages]: https://github.com/toeverything/AFFiNE/pkgs/container/affine-self-hosted
[contributor license agreement]: https://cla-assistant.io/toeverything/AFFiNE
[stars-icon]: https://img.shields.io/github/stars/toeverything/AFFiNE.svg?style=flat&logo=github&colorB=red&label=stars
[codecov]: https://codecov.io/gh/toeverything/affine/branch/canary/graphs/badge.svg?branch=canary
[typescript-version-icon]: https://img.shields.io/github/package-json/dependency-version/toeverything/affine/dev/typescript
[react-version-icon]: https://img.shields.io/github/package-json/dependency-version/toeverything/AFFiNE/react?filename=packages%2Ffrontend%2Fcore%2Fpackage.json&color=rgb(97%2C228%2C251)
[blocksuite-icon]: https://img.shields.io/github/package-json/dependency-version/toeverything/AFFiNE/@blocksuite/store?color=6880ff&filename=packages%2Ffrontend%2Fcore%2Fpackage.json&label=blocksuite
