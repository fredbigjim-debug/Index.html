# Index.html<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <title>Siminvest – Simulateur d’investissement</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #0f172a;
      color: #e5e7eb;
    }
    .app {
      max-width: 1200px;
      margin: 0 auto;
      padding: 16px;
    }
    h1 {
      font-size: 1.6rem;
      margin-bottom: 0.5rem;
      text-align: center;
    }
    h2 {
      font-size: 1.1rem;
      margin: 1rem 0 0.5rem;
    }
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      flex-wrap: wrap;
      gap: 8px;
    }
    .card {
      background: #020617;
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 18px 45px rgba(15,23,42,0.8);
      border: 1px solid #1f2937;
    }
    .grid {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
    }
    .controls {
      flex: 1 1 320px;
      min-width: 0;
    }
    .outputs {
      flex: 1 1 380px;
      min-width: 0;
    }
    .control-group {
      margin-bottom: 0.75rem;
    }
    label {
      display: flex;
      justify-content: space-between;
      font-size: 0.85rem;
      margin-bottom: 0.25rem;
      color: #9ca3af;
    }
    .label-main {
      font-weight: 500;
      color: #e5e7eb;
    }
    .scenario-title {
      font-size: 0.95rem;
      font-weight: 600;
      margin-bottom: 0.5rem;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .scenario-dot {
      width: 10px;
      height: 10px;
      border-radius: 999px;
    }
    .dot-a { background: #22c55e; }
    .dot-b { background: #3b82f6; }
    input[type="number"] {
      width: 100%;
      padding: 6px 8px;
      border-radius: 8px;
      border: 1px solid #374151;
      background: #020617;
      color: #e5e7eb;
      font-size: 0.9rem;
    }
    input[type="range"] {
      width: 100%;
    }
    .inline-inputs {
      display: flex;
      gap: 8px;
      align-items: center;
    }
    .inline-inputs input[type="number"] {
      flex: 0 0 90px;
    }
    .summary {
      font-size: 0.9rem;
      margin-top: 0.75rem;
      line-height: 1.5;
    }
    .summary strong {
      color: #e5e7eb;
    }
    .summary-block {
      margin-top: 0.5rem;
      padding: 8px 10px;
      border-radius: 10px;
      border: 1px solid #1f2937;
      background: rgba(15,23,42,0.8);
      font-size: 0.85rem;
    }
    .summary-block h3 {
      margin: 0 0 4px;
      font-size: 0.9rem;
    }
    .table-wrapper {
      margin-top: 0.5rem;
      max-height: 260px;
      overflow: auto;
      border-radius: 12px;
      border: 1px solid #1f2937;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.8rem;
      min-width: 450px;
    }
    th, td {
      padding: 6px 8px;
      text-align: right;
      border-bottom: 1px solid #111827;
    }
    th:first-child, td:first-child {
      text-align: left;
    }
    th {
      position: sticky;
      top: 0;
      background: #020617;
      z-index: 1;
      font-weight: 500;
    }
    tr:nth-child(even) td { background: #020617; }
    tr:nth-child(odd) td { background: #020617; }
    .hit {
      color: #22c55e;
      font-weight: 600;
    }
    .not-hit {
      color: #9ca3af;
    }
    .pill {
      display: inline-flex;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.75rem;
      border: 1px solid #4b5563;
      margin-left: 4px;
    }
    .pill-fast { border-color: #22c55e; color: #22c55e; }
    .pill-medium { border-color: #eab308; color: #eab308; }
    .pill-slow { border-color: #ef4444; color: #ef4444; }
    canvas {
      background: radial-gradient(circle at top, #1e293b 0, #020617 55%);
      border-radius: 14px;
    }
    @media (max-width: 900px) {
      .grid { flex-direction: column; }
    }
  </style>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
  <div class="app">
    <div class="top-bar">
      <h1>Siminvest – Simulateur d’investissement</h1>
    </div>
    <p style="text-align:center;font-size:0.9rem;color:#9ca3af;margin-bottom:1rem;">
      Comparez deux scénarios (A et B) en ajustant les curseurs. Le graphique et le tableau s’adaptent en temps réel.
    </p>

    <div class="card">
      <div class="grid">
        <div class="controls">
          <div style="margin-bottom:1rem;">
            <h2>Objectif</h2>
            <div class="control-group">
              <label>
                <span class="label-main">Montant à atteindre (commun aux 2 scénarios)</span>
              </label>
              <div class="inline-inputs">
                <input type="range" id="targetRange" min="10000" max="500000" step="5000" value="150000" />
                <input type="number" id="targetInput" value="150000" step="1000" />
              </div>
            </div>
          </div>

          <h2>Scénario A</h2>
          <div class="scenario-title"><span class="scenario-dot" style="background:#22c55e;"></span>Scénario A (ligne verte)</div>

          <div class="control-group">
            <label><span class="label-main">Capital initial A</span></label>
            <div class="inline-inputs">
              <input type="range" id="capitalARange" min="0" max="200000" step="1000" value="20000" />
              <input type="number" id="capitalAInput" value="20000" />
            </div>
          </div>

          <div class="control-group">
            <label><span class="label-main">Taux annuel A</span></label>
            <div class="inline-inputs">
              <input type="range" id="rateARange" min="1" max="12" step="0.1" value="6" />
              <input type="number" id="rateAInput" value="6" step="0.1" />
              <span>%</span>
            </div>
          </div>

          <div class="control-group">
            <label><span class="label-main">Apport mensuel A</span></label>
            <div class="inline-inputs">
              <input type="range" id="monthlyARange" min="0" max="3000" step="50" value="300" />
              <input type="number" id="monthlyAInput" value="300" step="10" />
            </div>
          </div>

          <div class="control-group">
            <label><span class="label-main">Durée A</span></label>
            <div class="inline-inputs">
              <input type="range" id="yearsARange" min="1" max="40" step="1" value="20" />
              <input type="number" id="yearsAInput" value="20" step="1" />
              <span>ans</span>
            </div>
          </div>

          <hr style="border-color:#1f2937;margin:1rem 0;">

          <h2>Scénario B</h2>
          <div class="scenario-title"><span class="scenario-dot" style="background:#3b82f6;"></span>Scénario B (ligne bleue)</div>

          <div class="control-group">
            <label><span class="label-main">Capital initial B</span></label>
            <div class="inline-inputs">
              <input type="range" id="capitalBRange" min="0" max="200000" step="1000" value="30000" />
              <input type="number" id="capitalBInput" value="30000" />
            </div>
          </div>

          <div class="control-group">
            <label><span class="label-main">Taux annuel B</span></label>
            <div class="inline-inputs">
              <input type="range" id="rateBRange" min="1" max="12" step="0.1" value="5" />
              <input type="number" id="rateBInput" value="5" step="0.1" />
              <span>%</span>
            </div>
          </div>

          <div class="control-group">
            <label><span class="label-main">Apport mensuel B</span></label>
            <div class="inline-inputs">
              <input type="range" id="monthlyBRange" min="0" max="3000" step="50" value="400" />
              <input type="number" id="monthlyBInput" value="400" step="10" />
            </div>
          </div>

          <div class="control-group">
            <label><span class="label-main">Durée B</span></label>
            <div class="inline-inputs">
              <input type="range" id="yearsBRange" min="1" max="40" step="1" value="20" />
              <input type="number" id="yearsBInput" value="20" step="1" />
              <span>ans</span>
            </div>
          </div>
        </div>

        <div class="outputs">
          <h2>Graphique comparatif</h2>
          <div style="height:230px;">
            <canvas id="chart"></canvas>
          </div>

          <div id="summary" class="summary"></div>

          <div class="summary-block" id="summaryA"></div>
          <div class="summary-block" id="summaryB"></div>
        </div>
      </div>

      <h2>Tableau annuel (Scénario A)</h2>
      <div class="table-wrapper">
        <table id="tableA">
          <thead>
            <tr>
              <th>Année</th>
              <th>Capital début</th>
              <th>Intérêts</th>
              <th>Apports</th>
              <th>Capital fin</th>
              <th>Objectif</th>
            </tr>
          </thead>
          <tbody></tbody>
        </table>
      </div>

    </div>
  </div>

  <script>
    const targetRange = document.getElementById('targetRange');
    const targetInput = document.getElementById('targetInput');

    const capitalARange = document.getElementById('capitalARange');
    const capitalAInput = document.getElementById('capitalAInput');
    const rateARange   = document.getElementById('rateARange');
    const rateAInput   = document.getElementById('rateAInput');
    const monthlyARange= document.getElementById('monthlyARange');
    const monthlyAInput= document.getElementById('monthlyAInput');
    const yearsARange  = document.getElementById('yearsARange');
    const yearsAInput  = document.getElementById('yearsAInput');

    const capitalBRange = document.getElementById('capitalBRange');
    const capitalBInput = document.getElementById('capitalBInput');
    const rateBRange   = document.getElementById('rateBRange');
    const rateBInput   = document.getElementById('rateBInput');
    const monthlyBRange= document.getElementById('monthlyBRange');
    const monthlyBInput= document.getElementById('monthlyBInput');
    const yearsBRange  = document.getElementById('yearsBRange');
    const yearsBInput  = document.getElementById('yearsBInput');

    const summaryEl  = document.getElementById('summary');
    const summaryAEl = document.getElementById('summaryA');
    const summaryBEl = document.getElementById('summaryB');
    const tableABody = document.querySelector('#tableA tbody');

    let chart;

    function syncPair(rangeEl, inputEl) {
      rangeEl.addEventListener('input', () => {
        inputEl.value = rangeEl.value;
        update();
      });
      inputEl.addEventListener('input', () => {
        if (inputEl.value === '') return;
        rangeEl.value = inputEl.value;
        update();
      });
    }

    syncPair(targetRange, targetInput);

    syncPair(capitalARange, capitalAInput);
    syncPair(rateARange, rateAInput);
    syncPair(monthlyARange, monthlyAInput);
    syncPair(yearsARange, yearsAInput);

    syncPair(capitalBRange, capitalBInput);
    syncPair(rateBRange, rateBInput);
    syncPair(monthlyBRange, monthlyBInput);
    syncPair(yearsBRange, yearsBInput);

    function simulate(capitalInitial, rateAnnual, monthly, years) {
      const rm = rateAnnual / 100 / 12;
      let capital = capitalInitial;
      const dataYears = [];

      for (let year = 1; year <= years; year++) {
        const start = capital;
        let interestYear = 0;
        for (let m = 0; m < 12; m++) {
          const interest = capital * rm;
          interestYear += interest;
          capital += interest + monthly;
        }
        const end = capital;
        dataYears.push({
          year,
          start,
          interest: interestYear,
          deposits: monthly * 12,
          end
        });
      }
      return dataYears;
    }

    function formatMoney(v) {
      return v.toLocaleString('fr-FR', { maximumFractionDigits: 0 }) + ' €';
    }

    function getSpeedLabel(year) {
      if (year === null) {
        return { label: "Objectif non atteint", cls: "pill-slow" };
      }
      if (year <= 10) {
        return { label: "Objectif atteint rapidement", cls: "pill-fast" };
      } else if (year <= 20) {
        return { label: "Objectif atteint à rythme modéré", cls: "pill-medium" };
      } else {
        return { label: "Objectif atteint mais lentement", cls: "pill-slow" };
      }
    }

    function analyzeScenario(C, r, m, years, target) {
      const data = simulate(C, r, m, years);
      let firstHit = null;
      data.forEach(d => {
        if (firstHit === null && d.end >= target) {
          firstHit = d.year;
        }
      });
      const last = data[data.length - 1];
      const totalDeposits = m * 12 * years;
      const interests = last.end - C - totalDeposits;

      return {
        data,
        firstHit,
        last,
        totalDeposits,
        interests
      };
    }

    function update() {
      const target = parseFloat(targetInput.value) || 0;

      const CA = parseFloat(capitalAInput.value) || 0;
      const rA = parseFloat(rateAInput.value) || 0;
      const mA = parseFloat(monthlyAInput.value) || 0;
      const nA = parseInt(yearsAInput.value) || 1;

      const CB = parseFloat(capitalBInput.value) || 0;
      const rB = parseFloat(rateBInput.value) || 0;
      const mB = parseFloat(monthlyBInput.value) || 0;
      const nB = parseInt(yearsBInput.value) || 1;

      const resA = analyzeScenario(CA, rA, mA, nA, target);
      const resB = analyzeScenario(CB, rB, mB, nB, target);

      const maxYears = Math.max(nA, nB);
      const labels = [];
      const valuesA = [];
      const valuesB = [];
      for (let year = 1; year <= maxYears; year++) {
        labels.push(year.toString());
        const rowA = resA.data.find(d => d.year === year);
        const rowB = resB.data.find(d => d.year === year);
        valuesA.push(rowA ? rowA.end : null);
        valuesB.push(rowB ? rowB.end : null);
      }
      const targetLine = new Array(labels.length).fill(target);

      if (!chart) {
        const ctx = document.getElementById('chart').getContext('2d');
        chart = new Chart(ctx, {
          type: 'line',
          data: {
            labels,
            datasets: [
              {
                label: 'Scénario A',
                data: valuesA,
                borderColor: '#22c55e',
                backgroundColor: 'rgba(34,197,94,0.15)',
                borderWidth: 2,
                tension: 0.25,
                spanGaps: true,
                fill: true
              },
              {
                label: 'Scénario B',
                data: valuesB,
                borderColor: '#3b82f6',
                backgroundColor: 'rgba(59,130,246,0.15)',
                borderWidth: 2,
                tension: 0.25,
                spanGaps: true,
                fill: true
              },
              {
                label: 'Objectif',
                data: targetLine,
                borderColor: '#ef4444',
                borderWidth: 1.5,
                borderDash: [6,4],
                pointRadius: 0,
                fill: false
              }
            ]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: {
                labels: {
                  color: '#e5e7eb',
                  font: { size: 11 }
                }
              }
            },
            scales: {
              x: {
                ticks: { color: '#9ca3af' },
                grid: { color: '#111827' }
              },
              y: {
                ticks: { color: '#9ca3af' },
                grid: { color: '#111827' }
              }
            }
          }
        });
      } else {
        chart.data.labels = labels;
        chart.data.datasets[0].data = valuesA;
        chart.data.datasets[1].data = valuesB;
        chart.data.datasets[2].data = targetLine;
        chart.update();
      }

      const speedA = getSpeedLabel(resA.firstHit);
      const speedB = getSpeedLabel(resB.firstHit);

      let winnerText = "";
      if (resA.last.end > resB.last.end) {
        winnerText = "Sur la période choisie, <strong>le Scénario A</strong> mène à un capital final plus élevé.";
      } else if (resB.last.end > resA.last.end) {
        winnerText = "Sur la période choisie, <strong>le Scénario B</strong> mène à un capital final plus élevé.";
      } else {
        winnerText = "Les deux scénarios aboutissent à un capital final similaire sur la période choisie.";
      }

      summaryEl.innerHTML = `
        <div>
          Objectif commun : <strong>${formatMoney(target)}</strong><br>
          ${winnerText}
        </div>
      `;

      summaryAEl.innerHTML = `
        <h3>Scénario A</h3>
        Capital final : <strong>${formatMoney(resA.last.end)}</strong><br>
        Total apports : <strong>${formatMoney(resA.totalDeposits)}</strong><br>
        Intérêts générés : <strong>${formatMoney(resA.interests)}</strong><br>
        ${
          resA.firstHit
            ? \`Objectif atteint vers l’année <strong>\${resA.firstHit}</strong>
               <span class="pill \${speedA.cls}">\${speedA.label}</span>\`
            : \`<span class="pill pill-slow">\${speedA.label}</span>\`
        }
      `;

      summaryBEl.innerHTML = `
        <h3>Scénario B</h3>
        Capital final : <strong>${formatMoney(resB.last.end)}</strong><br>
        Total apports : <strong>${formatMoney(resB.totalDeposits)}</strong><br>
        Intérêts générés : <strong>${formatMoney(resB.interests)}</strong><br>
        ${
          resB.firstHit
            ? \`Objectif atteint vers l’année <strong>\${resB.firstHit}</strong>
               <span class="pill \${speedB.cls}">\${speedB.label}</span>\`
            : \`<span class="pill pill-slow">\${speedB.label}</span>\`
        }
      `;

      tableABody.innerHTML = "";
      resA.data.forEach(row => {
        const tr = document.createElement('tr');
        const hit = row.end >= target;
        tr.innerHTML = `
          <td>${row.year}</td>
          <td>${formatMoney(row.start)}</td>
          <td>${formatMoney(row.interest)}</td>
          <td>${formatMoney(row.deposits)}</td>
          <td>${formatMoney(row.end)}</td>
          <td class="${hit ? 'hit' : 'not-hit'}">${hit ? 'Atteint' : '-'}</td>
        `;
        tableABody.appendChild(tr);
      });
    }

    update();
  </script>
</body>
</html>
