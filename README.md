<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RRB Technician Grade 1 – Basic Science & Engineering Notes</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&family=Noto+Sans:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0f1a;
    --surface: #111827;
    --surface2: #1a2332;
    --border: #1e3a5f;
    --accent: #00d4ff;
    --accent2: #ff6b35;
    --accent3: #00ff9f;
    --accent4: #ffcc00;
    --text: #e2e8f0;
    --muted: #64748b;
    --tag-bg: rgba(0,212,255,0.08);
    --glow: 0 0 20px rgba(0,212,255,0.15);
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior:smooth; }
  body {
    font-family:'Noto Sans',sans-serif;
    background:var(--bg);
    color:var(--text);
    min-height:100vh;
    overflow-x:hidden;
  }
  /* === BACKGROUND GRID === */
  body::before {
    content:'';
    position:fixed;
    inset:0;
    background-image:
      linear-gradient(rgba(0,212,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,212,255,0.03) 1px, transparent 1px);
    background-size:48px 48px;
    pointer-events:none;
    z-index:0;
  }
  /* === HERO === */
  .hero {
    position:relative;
    text-align:center;
    padding:60px 20px 40px;
    z-index:1;
    border-bottom:1px solid var(--border);
    background:linear-gradient(180deg, rgba(0,212,255,0.05) 0%, transparent 100%);
  }
  .hero-badge {
    display:inline-block;
    background:rgba(255,107,53,0.12);
    border:1px solid rgba(255,107,53,0.4);
    color:var(--accent2);
    font-family:'Rajdhani',sans-serif;
    font-weight:600;
    font-size:0.78rem;
    letter-spacing:0.18em;
    text-transform:uppercase;
    padding:4px 16px;
    border-radius:2px;
    margin-bottom:18px;
  }
  .hero h1 {
    font-family:'Rajdhani',sans-serif;
    font-weight:700;
    font-size:clamp(1.8rem,4vw,3.2rem);
    line-height:1.1;
    letter-spacing:0.02em;
    margin-bottom:10px;
  }
  .hero h1 span { color:var(--accent); }
  .hero p {
    color:var(--muted);
    font-size:0.95rem;
    max-width:600px;
    margin:0 auto 28px;
    line-height:1.6;
  }
  /* === STAT CHIPS === */
  .stats {
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:12px;
    margin-bottom:20px;
  }
  .stat {
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:6px;
    padding:10px 20px;
    text-align:center;
  }
  .stat-val {
    font-family:'Rajdhani',sans-serif;
    font-size:1.5rem;
    font-weight:700;
    color:var(--accent);
    display:block;
  }
  .stat-label { font-size:0.72rem; color:var(--muted); text-transform:uppercase; letter-spacing:0.1em; }
  /* === PRINT BUTTON === */
  .btn {
    display:inline-flex;
    align-items:center;
    gap:8px;
    background:transparent;
    border:1px solid var(--accent);
    color:var(--accent);
    font-family:'Rajdhani',sans-serif;
    font-weight:600;
    font-size:0.9rem;
    letter-spacing:0.05em;
    padding:10px 24px;
    border-radius:4px;
    cursor:pointer;
    transition:all 0.2s;
    text-decoration:none;
    margin:4px;
  }
  .btn:hover { background:rgba(0,212,255,0.1); box-shadow:var(--glow); }
  /* === NAV === */
  .nav-pills {
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:8px;
    padding:16px 20px;
    background:var(--surface);
    border-bottom:1px solid var(--border);
    position:sticky;
    top:0;
    z-index:100;
  }
  .nav-pill {
    background:transparent;
    border:1px solid var(--border);
    color:var(--muted);
    font-family:'Rajdhani',sans-serif;
    font-weight:600;
    font-size:0.8rem;
    letter-spacing:0.05em;
    padding:5px 14px;
    border-radius:3px;
    cursor:pointer;
    transition:all 0.2s;
    text-decoration:none;
    white-space:nowrap;
  }
  .nav-pill:hover { border-color:var(--accent); color:var(--accent); }
  /* === MAIN LAYOUT === */
  .container {
    max-width:1100px;
    margin:0 auto;
    padding:32px 20px;
    position:relative;
    z-index:1;
  }
  /* === SECTION CARD === */
  .section {
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:8px;
    margin-bottom:24px;
    overflow:hidden;
    transition:box-shadow 0.2s;
  }
  .section:hover { box-shadow:var(--glow); }
  .section-header {
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:16px 20px;
    cursor:pointer;
    user-select:none;
    border-bottom:1px solid transparent;
    transition:border-color 0.2s;
  }
  .section-header.open { border-color:var(--border); }
  .section-title {
    display:flex;
    align-items:center;
    gap:12px;
    font-family:'Rajdhani',sans-serif;
    font-weight:700;
    font-size:1.15rem;
    letter-spacing:0.03em;
  }
  .section-num {
    background:var(--accent);
    color:var(--bg);
    font-family:'JetBrains Mono',monospace;
    font-size:0.72rem;
    font-weight:600;
    width:26px;
    height:26px;
    display:flex;
    align-items:center;
    justify-content:center;
    border-radius:3px;
    flex-shrink:0;
  }
  .section-marks {
    font-family:'JetBrains Mono',monospace;
    font-size:0.75rem;
    color:var(--accent2);
    background:rgba(255,107,53,0.1);
    border:1px solid rgba(255,107,53,0.3);
    padding:3px 10px;
    border-radius:3px;
  }
  .chevron {
    font-size:1rem;
    color:var(--muted);
    transition:transform 0.25s;
  }
  .chevron.open { transform:rotate(180deg); }
  .section-body {
    display:none;
    padding:20px;
  }
  .section-body.open { display:block; }
  /* === SUBTOPIC === */
  .subtopic {
    margin-bottom:24px;
  }
  .subtopic:last-child { margin-bottom:0; }
  .subtopic-title {
    font-family:'Rajdhani',sans-serif;
    font-weight:600;
    font-size:0.95rem;
    color:var(--accent3);
    letter-spacing:0.06em;
    text-transform:uppercase;
    margin-bottom:12px;
    padding-bottom:6px;
    border-bottom:1px dashed rgba(0,255,159,0.2);
    display:flex;
    align-items:center;
    gap:8px;
  }
  .subtopic-title::before { content:'▸'; color:var(--accent3); font-size:0.8rem; }
  /* === FORMULA GRID === */
  .formula-grid {
    display:grid;
    grid-template-columns:repeat(auto-fill,minmax(240px,1fr));
    gap:10px;
  }
  .formula-card {
    background:var(--surface2);
    border:1px solid var(--border);
    border-radius:6px;
    padding:12px 14px;
    transition:border-color 0.2s, transform 0.15s;
  }
  .formula-card:hover { border-color:var(--accent); transform:translateY(-1px); }
  .formula-name {
    font-size:0.72rem;
    color:var(--muted);
    text-transform:uppercase;
    letter-spacing:0.08em;
    margin-bottom:6px;
  }
  .formula-expr {
    font-family:'JetBrains Mono',monospace;
    font-size:0.95rem;
    color:var(--accent4);
    font-weight:600;
    word-break:break-all;
  }
  .formula-note {
    font-size:0.73rem;
    color:var(--muted);
    margin-top:5px;
    line-height:1.4;
  }
  /* === BULLET LIST === */
  .bullet-list {
    list-style:none;
    display:flex;
    flex-direction:column;
    gap:7px;
  }
  .bullet-list li {
    font-size:0.88rem;
    color:#b0bec5;
    padding-left:16px;
    position:relative;
    line-height:1.5;
  }
  .bullet-list li::before {
    content:'•';
    position:absolute;
    left:0;
    color:var(--accent);
  }
  /* === TABLE === */
  .data-table {
    width:100%;
    border-collapse:collapse;
    font-size:0.82rem;
    margin-top:8px;
  }
  .data-table th {
    background:rgba(0,212,255,0.08);
    border:1px solid var(--border);
    padding:8px 12px;
    font-family:'Rajdhani',sans-serif;
    font-weight:600;
    letter-spacing:0.05em;
    text-align:left;
    color:var(--accent);
  }
  .data-table td {
    border:1px solid var(--border);
    padding:8px 12px;
    color:#b0bec5;
    font-family:'JetBrains Mono',monospace;
    font-size:0.78rem;
  }
  .data-table tr:hover td { background:rgba(0,212,255,0.04); }
  /* === IMPORTANT BOX === */
  .important-box {
    background:rgba(255,204,0,0.06);
    border:1px solid rgba(255,204,0,0.25);
    border-left:3px solid var(--accent4);
    border-radius:4px;
    padding:12px 16px;
    margin-top:12px;
    font-size:0.84rem;
    color:#c8b97a;
    line-height:1.6;
  }
  .important-box strong { color:var(--accent4); }
  /* === QUICK CARD (two-col) === */
  .quick-grid {
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:10px;
  }
  @media(max-width:600px){ .quick-grid { grid-template-columns:1fr; } }
  /* === FORMULA QUICK-REVISION BAR === */
  .qr-section {
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:8px;
    padding:24px;
    margin-bottom:24px;
  }
  .qr-title {
    font-family:'Rajdhani',sans-serif;
    font-weight:700;
    font-size:1.1rem;
    color:var(--accent);
    margin-bottom:16px;
    letter-spacing:0.05em;
  }
  .qr-group { margin-bottom:16px; }
  .qr-group-title {
    font-family:'Rajdhani',sans-serif;
    font-size:0.8rem;
    color:var(--accent2);
    text-transform:uppercase;
    letter-spacing:0.12em;
    margin-bottom:8px;
  }
  .qr-chips {
    display:flex;
    flex-wrap:wrap;
    gap:6px;
  }
  .qr-chip {
    background:var(--surface2);
    border:1px solid var(--border);
    padding:5px 12px;
    border-radius:3px;
    font-family:'JetBrains Mono',monospace;
    font-size:0.78rem;
    color:var(--accent4);
    transition:all 0.15s;
    cursor:default;
  }
  .qr-chip:hover { border-color:var(--accent4); background:rgba(255,204,0,0.06); }
  /* === EXPAND ALL === */
  .toolbar { display:flex; gap:10px; flex-wrap:wrap; justify-content:center; padding:20px; }
  /* === PRINT === */
  @media print {
    body { background:#fff; color:#000; }
    .nav-pills, .btn, .toolbar { display:none; }
    .section-body { display:block !important; }
    .section { border:1px solid #ccc; }
    .formula-expr { color:#333; }
    .formula-card { background:#f5f5f5; border:1px solid #ddd; }
  }
  /* === SCROLL ANIMATION === */
  .section { animation:fadeUp 0.4s ease both; }
  @keyframes fadeUp {
    from { opacity:0; transform:translateY(16px); }
    to   { opacity:1; transform:translateY(0); }
  }
  .section:nth-child(2)  { animation-delay:0.06s; }
  .section:nth-child(3)  { animation-delay:0.12s; }
  .section:nth-child(4)  { animation-delay:0.18s; }
  .section:nth-child(5)  { animation-delay:0.24s; }
  .section:nth-child(6)  { animation-delay:0.30s; }
  .section:nth-child(7)  { animation-delay:0.36s; }
  .tag { display:inline-block; background:var(--tag-bg); border:1px solid rgba(0,212,255,0.2); color:var(--accent); font-size:0.7rem; padding:2px 8px; border-radius:2px; font-family:'JetBrains Mono',monospace; margin-right:6px; margin-top:4px; }
</style>
</head>
<body>

<!-- HERO -->
<div class="hero">
  <div class="hero-badge">🚆 RRB Technician Grade 1 Signal · CEN 02/2025</div>
  <h1>Basic Science &<br><span>Engineering Notes</span></h1>
  <p>Complete quick-revision reference covering Physics, Electricity & Magnetism, Electronics, and Measurement Systems — all topics from the official syllabus.</p>
  <div class="stats">
    <div class="stat"><span class="stat-val">35</span><span class="stat-label">Marks</span></div>
    <div class="stat"><span class="stat-val">35%</span><span class="stat-label">Weightage</span></div>
    <div class="stat"><span class="stat-val">100</span><span class="stat-label">Total Questions</span></div>
    <div class="stat"><span class="stat-val">90</span><span class="stat-label">Minutes</span></div>
  </div>
  <button class="btn" onclick="window.print()">🖨 Print / Save PDF</button>
  <button class="btn" onclick="expandAll()">📖 Expand All</button>
  <button class="btn" onclick="collapseAll()">📕 Collapse All</button>
</div>

<!-- NAV PILLS -->
<div class="nav-pills">
  <a class="nav-pill" href="#physics">⚛ Physics</a>
  <a class="nav-pill" href="#electricity">⚡ Electricity & Magnetism</a>
  <a class="nav-pill" href="#electronics">🔌 Electronics</a>
  <a class="nav-pill" href="#digital">💾 Digital</a>
  <a class="nav-pill" href="#measurements">📡 Measurements</a>
  <a class="nav-pill" href="#devices">🖥 Devices</a>
  <a class="nav-pill" href="#quickrev">⚡ Quick Rev</a>
</div>

<div class="container">

<!-- ═══════════════════════════════════════════════════════ -->
<!-- SECTION 1 — PHYSICS FUNDAMENTALS -->
<!-- ═══════════════════════════════════════════════════════ -->
<div class="section" id="physics">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-title">
      <div class="section-num">1</div>
      Physics Fundamentals
    </div>
    <div style="display:flex;gap:10px;align-items:center;">
      <span class="section-marks">★ HIGH WEIGHTAGE</span>
      <span class="chevron">▾</span>
    </div>
  </div>
  <div class="section-body">

    <!-- Units & Measurements -->
    <div class="subtopic">
      <div class="subtopic-title">Units & Measurements</div>
      <div class="formula-grid">
        <div class="formula-card">
          <div class="formula-name">SI Base Units (7)</div>
          <div class="formula-expr">m, kg, s, A, K, mol, cd</div>
          <div class="formula-note">Length, Mass, Time, Current, Temp, Substance, Luminous Intensity</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Error in Measurement</div>
          <div class="formula-expr">% error = (ΔX/X) × 100</div>
          <div class="formula-note">ΔX = absolute error</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Dimensions</div>
          <div class="formula-expr">Force = [M¹L¹T⁻²]</div>
          <div class="formula-note">Used to verify equations & unit conversions</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Pressure</div>
          <div class="formula-expr">P = F/A</div>
          <div class="formula-note">Unit: Pascal (Pa) = N/m²</div>
        </div>
      </div>
      <div class="important-box"><strong>Remember:</strong> 1 kgf = 9.8 N · 1 bar = 10⁵ Pa · 1 atm = 101325 Pa</div>
    </div>

    <!-- Mass, Weight, Density -->
    <div class="subtopic">
      <div class="subtopic-title">Mass, Weight & Density</div>
      <div class="formula-grid">
        <div class="formula-card">
          <div class="formula-name">Weight</div>
          <div class="formula-expr">W = mg</div>
          <div class="formula-note">g = 9.8 m/s² (standard), 9.81 m/s² (precise)</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Density</div>
          <div class="formula-expr">ρ = m/V</div>
          <div class="formula-note">Unit: kg/m³ · Water: 1000 kg/m³</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Relative Density (RD)</div>
          <div class="formula-expr">RD = ρ_substance / ρ_water</div>
          <div class="formula-note">Dimensionless · Also called Specific Gravity</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Buoyancy (Archimedes)</div>
          <div class="formula-expr">F_b = ρ_fluid × V × g</div>
          <div class="formula-note">Object floats if ρ_obj < ρ_fluid</div>
        </div>
      </div>
    </div>

    <!-- Work, Power, Energy -->
    <div class="subtopic">
      <div class="subtopic-title">Work, Power & Energy</div>
      <div class="formula-grid">
        <div class="formula-card">
          <div class="formula-name">Work</div>
          <div class="formula-expr">W = F·s·cosθ</div>
          <div class="formula-note">Unit: Joule (J) · Scalar quantity</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Kinetic Energy</div>
          <div class="formula-expr">KE = ½mv²</div>
          <div class="formula-note">Always positive · depends on speed squared</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Potential Energy (Gravity)</div>
          <div class="formula-expr">PE = mgh</div>
          <div class="formula-note">Relative to reference level</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Power</div>
          <div class="formula-expr">P = W/t = F·v</div>
          <div class="formula-note">Unit: Watt (W) = J/s · 1 HP = 746 W</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Work-Energy Theorem</div>
          <div class="formula-expr">W_net = ΔKE</div>
          <div class="formula-note">Net work = change in kinetic energy</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Conservation of Energy</div>
          <div class="formula-expr">KE + PE = constant</div>
          <div class="formula-note">Total mechanical energy conserved (no friction)</div>
        </div>
      </div>
    </div>

    <!-- Speed & Velocity -->
    <div class="subtopic">
      <div class="subtopic-title">Speed, Velocity & Motion</div>
      <div class="formula-grid">
        <div class="formula-card">
          <div class="formula-name">Equations of Motion</div>
          <div class="formula-expr">v = u + at</div>
          <div class="formula-note">u=initial, v=final, a=acceleration, t=time</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Displacement</div>
          <div class="formula-expr">s = ut + ½at²</div>
          <div class="formula-note">Area under v-t graph</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Velocity-Displacement</div>
          <div class="formula-expr">v² = u² + 2as</div>
          <div class="formula-note">Time-independent equation</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Momentum</div>
          <div class="formula-expr">p = mv · F = Δp/Δt</div>
          <div class="formula-note">Unit: kg·m/s · Conserved in collisions</div>
        </div>
      </div>
    </div>

    <!-- Heat & Temperature -->
    <div class="subtopic">
      <div class="subtopic-title">Heat & Temperature</div>
      <div class="formula-grid">
        <div class="formula-card">
          <div class="formula-name">Heat Transfer</div>
          <div class="formula-expr">Q = mcΔT</div>
          <div class="formula-note">m=mass, c=specific heat, ΔT=temp change</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Latent Heat</div>
          <div class="formula-expr">Q = mL</div>
          <div class="formula-note">Phase change · L_ice=336kJ/kg · L_steam=2260kJ/kg</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Temperature Conversion</div>
          <div class="formula-expr">K = °C + 273</div>
          <div class="formula-note">F = (9/5)°C + 32 · Water boils: 373K / 212°F</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Thermal Expansion (Linear)</div>
          <div class="formula-expr">ΔL = αL₀ΔT</div>
          <div class="formula-note">α = coeff of linear expansion · Vol: ΔV = γV₀ΔT · γ = 3α</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Heat Conduction</div>
          <div class="formula-expr">Q/t = kA(T₁-T₂)/L</div>
          <div class="formula-note">k = thermal conductivity · Metals: high k</div>
        </div>
        <div class="formula-card">
          <div class="formula-name">Stefan-Boltzmann (Radiation)</div>
          <div class="formula-expr">P = σAT⁴</div>
          <div class="formula-note">σ = 5.67×10⁻⁸ W/m²K⁴ · Black body radiation</div>
        </div>
      </div>
      <div class="important-box"><strong>Specific Heats:</strong> Water = 4200 J/kg·K · Iron = 460 · Copper = 385 · Aluminium = 900 J/kg·K</div>
    </div>

  </div>
</div>

<!-- ═══════════════════
