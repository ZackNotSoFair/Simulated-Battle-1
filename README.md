# Simulated-Battle-1
Simulated Battle between Team Red and Team Blue
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tactical Battle Simulation — War Room</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-void: #11100d;
      --bg-parchment: #1a1814;
      --panel-bg: rgba(20, 18, 15, 0.88);
      --panel-border: rgba(205, 179, 130, 0.22);
      --gold: #d4b47c;
      --gold-dim: #9a8054;
      --text-main: #ede6d6;
      --text-muted: #a69c88;
      --blue: #4e9af1;
      --blue-glow: rgba(78, 154, 241, 0.45);
      --red: #e05a47;
      --red-glow: rgba(224, 90, 71, 0.45);
      --danger: #d94c3a;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: var(--bg-void);
      color: var(--text-main);
      font-family: 'Inter', sans-serif;
    }

    /* Fullscreen battlefield container */
    #sim-wrapper {
      position: relative;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      background: radial-gradient(circle at center, #221f19 0%, #14120e 70%, #0d0c09 100%);
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: crosshair;
    }

    /* Subtle tactical vignette overlay */
    .vignette {
      pointer-events: none;
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, transparent 58%, rgba(8, 7, 5, 0.72) 100%);
      z-index: 2;
    }

    /* Top Live Battle Stats Bar */
    #hud-top {
      position: absolute;
      top: 14px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10;
      display: flex;
      align-items: center;
      gap: 18px;
      padding: 10px 20px;
      background: var(--panel-bg);
      border: 1px solid var(--panel-border);
      border-radius: 12px;
      backdrop-filter: blur(10px);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.55);
      transition: opacity 0.3s ease, transform 0.3s ease;
      max-width: 96vw;
    }

    .army-stat {
      display: flex;
      flex-direction: column;
      min-width: 150px;
      gap: 4px;
    }

    .army-stat.right {
      text-align: right;
    }

    .army-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.04em;
    }

    .army-stat.right .army-header {
      flex-direction: row-reverse;
    }

    .army-name.blue { color: var(--blue); font-family: 'Cinzel', serif; font-size: 13px; }
    .army-name.red { color: var(--red); font-family: 'Cinzel', serif; font-size: 13px; }

    .mono { font-family: 'JetBrains Mono', monospace; }

    .bar-track {
      width: 100%;
      height: 6px;
      background: rgba(255, 255, 255, 0.08);
      border-radius: 99px;
      overflow: hidden;
    }

    .bar-fill {
      height: 100%;
      border-radius: 99px;
      transition: width 0.15s linear;
    }

    .bar-fill.blue-hp { background: linear-gradient(90deg, #2b6cb8, #5ca6fa); }
    .bar-fill.red-hp { background: linear-gradient(90deg, #e05a47, #b53224); margin-left: auto; }
    .bar-fill.blue-morale { background: rgba(145, 202, 255, 0.75); }
    .bar-fill.red-morale { background: rgba(255, 166, 152, 0.75); margin-left: auto; }

    .sub-metrics {
      display: flex;
      justify-content: space-between;
      font-size: 10px;
      color: var(--text-muted);
    }

    .center-clock {
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 0 12px;
      border-left: 1px solid rgba(205, 179, 130, 0.16);
      border-right: 1px solid rgba(205, 179, 130, 0.16);
    }

    .clock-title {
      font-family: 'Cinzel', serif;
      font-size: 10px;
      letter-spacing: 0.14em;
      color: var(--gold);
      text-transform: uppercase;
    }

    #elapsed-time {
      font-family: 'JetBrains Mono', monospace;
      font-size: 18px;
      font-weight: 600;
      color: var(--text-main);
    }

    #terrain-badge {
      font-size: 10px;
      color: var(--text-muted);
      letter-spacing: 0.04em;
    }

    /* Victory Banner */
    #victory-banner {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0.92);
      z-index: 15;
      padding: 20px 42px;
      background: rgba(16, 14, 11, 0.92);
      border: 1px solid var(--gold);
      border-radius: 14px;
      text-align: center;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.8);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.35s ease, transform 0.35s ease;
    }

    #victory-banner.show {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
    }

    #victory-title {
      font-family: 'Cinzel', serif;
      font-size: 28px;
      letter-spacing: 0.12em;
      margin-bottom: 6px;
    }

    #victory-sub {
      font-size: 13px;
      color: var(--text-muted);
    }

    /* Floating Toggle Button for Clean Screen Recording */
    #record-toggle {
      position: absolute;
      top: 14px;
      right: 16px;
      z-index: 30;
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 8px 12px;
      background: var(--panel-bg);
      border: 1px solid var(--panel-border);
      color: var(--gold);
      border-radius: 10px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      backdrop-filter: blur(8px);
      transition: all 0.2s ease;
    }

    #record-toggle:hover {
      border-color: var(--gold);
      background: rgba(34, 30, 24, 0.95);
    }

    /* Collapsible Control Panel */
    #control-panel {
      position: absolute;
      bottom: 16px;
      left: 16px;
      z-index: 20;
      width: 310px;
      max-height: calc(100vh - 100px);
      overflow-y: auto;
      background: var(--panel-bg);
      border: 1px solid var(--panel-border);
      border-radius: 14px;
      backdrop-filter: blur(12px);
      box-shadow: 0 12px 38px rgba(0, 0, 0, 0.65);
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    .panel-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 14px;
      border-bottom: 1px solid rgba(205, 179, 130, 0.14);
      cursor: pointer;
    }

    .panel-title {
      font-family: 'Cinzel', serif;
      font-size: 13px;
      letter-spacing: 0.08em;
      color: var(--gold);
    }

    .panel-body {
      padding: 12px 14px 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    #control-panel.collapsed .panel-body {
      display: none;
    }

    .btn-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    button.ctrl-btn {
      padding: 9px 10px;
      border-radius: 8px;
      border: 1px solid var(--panel-border);
      background: rgba(255, 255, 255, 0.04);
      color: var(--text-main);
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    button.ctrl-btn:hover {
      background: rgba(212, 180, 124, 0.14);
      border-color: var(--gold-dim);
    }

    button.ctrl-btn.primary {
      background: linear-gradient(135deg, #c9a76c, #9a7942);
      color: #14120e;
      border-color: #e0c38e;
    }

    button.ctrl-btn.primary:hover {
      filter: brightness(1.08);
    }

    .seg-group {
      display: flex;
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(205, 179, 130, 0.14);
      border-radius: 8px;
      padding: 2px;
      gap: 2px;
    }

    .seg-btn {
      flex: 1;
      padding: 6px 4px;
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 11px;
      font-weight: 600;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .seg-btn.active {
      background: rgba(212, 180, 124, 0.22);
      color: var(--gold);
    }

    .section-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--gold-dim);
      margin-bottom: 4px;
      display: flex;
      justify-content: space-between;
    }

    .slider-row {
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .slider-head {
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      color: var(--text-muted);
    }

    .slider-head span.val {
      font-family: 'JetBrains Mono', monospace;
      color: var(--text-main);
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--gold);
      cursor: pointer;
      height: 5px;
    }

    .seed-row {
      display: flex;
      gap: 6px;
    }

    input[type="text"].seed-input {
      flex: 1;
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(205, 179, 130, 0.2);
      border-radius: 7px;
      padding: 6px 9px;
      color: var(--text-main);
      font-family: 'JetBrains Mono', monospace;
      font-size: 12px;
      outline: none;
    }

    input[type="text"].seed-input:focus {
      border-color: var(--gold);
    }

    .legend {
      display: flex;
      justify-content: space-between;
      padding-top: 6px;
      border-top: 1px solid rgba(205, 179, 130, 0.12);
      font-size: 10px;
      color: var(--text-muted);
    }

    .legend-item {
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .shape-icon {
      display: inline-block;
      width: 9px;
      height: 9px;
      border: 1.5px solid var(--gold);
    }
    .shape-icon.inf { border-radius: 2px; background: var(--gold); }
    .shape-icon.arc { clip-path: polygon(50% 0%, 100% 100%, 0% 100%); background: var(--gold); border: none; }
    .shape-icon.cav { transform: rotate(45deg); width: 7px; height: 7px; background: var(--gold); }

    /* Hidden UI mode for clean screen recording */
    body.ui-hidden #hud-top,
    body.ui-hidden #control-panel {
      opacity: 0;
      pointer-events: none;
      transform: translateY(10px);
    }

    body.ui-hidden #hud-top {
      transform: translate(-50%, -12px);
    }

    body.ui-hidden #record-toggle {
      opacity: 0.4;
    }

    body.ui-hidden #record-toggle:hover {
      opacity: 1;
    }

    @media (max-width: 720px) {
      #hud-top {
        gap: 10px;
        padding: 8px 12px;
      }
      .army-stat { min-width: 95px; }
      #control-panel { width: calc(100vw - 32px); max-height: 55vh; }
    }
  </style>
</head>
<body>
  <div id="sim-wrapper">
    <canvas id="battle-canvas"></canvas>
    <div class="vignette"></div>

    <!-- Top Battle Telemetry Overlay -->
    <div id="hud-top">
      <div class="army-stat left">
        <div class="army-header">
          <span class="army-name blue">BLUE VANGUARD</span>
          <span class="mono" id="blue-alive">200</span>
        </div>
        <div class="bar-track"><div class="bar-fill blue-hp" id="blue-hp-bar" style="width:100%"></div></div>
        <div class="bar-track" style="height:4px;"><div class="bar-fill blue-morale" id="blue-morale-bar" style="width:100%"></div></div>
        <div class="sub-metrics">
          <span>Losses: <span class="mono" id="blue-losses">0</span></span>
          <span>Morale: <span class="mono" id="blue-morale-txt">100%</span></span>
        </div>
      </div>

      <div class="center-clock">
        <span class="clock-title">War Room</span>
        <span id="elapsed-time">00:00</span>
        <span id="terrain-badge">River Crossing</span>
      </div>

      <div class="army-stat right">
        <div class="army-header">
          <span class="army-name red">RED LEGION</span>
          <span class="mono" id="red-alive">200</span>
        </div>
        <div class="bar-track"><div class="bar-fill red-hp" id="red-hp-bar" style="width:100%"></div></div>
        <div class="bar-track" style="height:4px;"><div class="bar-fill red-morale" id="red-morale-bar" style="width:100%"></div></div>
        <div class="sub-metrics">
          <span>Morale: <span class="mono" id="red-morale-txt">100%</span></span>
          <span>Losses: <span class="mono" id="red-losses">0</span></span>
        </div>
      </div>
    </div>

    <!-- Hide UI Toggle for Clean Recording -->
    <button id="record-toggle" title="Toggle UI visibility for screen recording (H)">
      <span id="record-icon">👁</span>
      <span id="record-label">Hide UI</span>
    </button>

    <!-- Victory Banner -->
    <div id="victory-banner">
      <div id="victory-title">VICTORY</div>
      <div id="victory-sub">Press Reset to replay or adjust the seed.</div>
    </div>

    <!-- Collapsible Control Panel -->
    <div id="control-panel">
      <div class="panel-header" id="panel-toggle">
        <span class="panel-title">Command &amp; Setup</span>
        <span id="panel-caret" style="color:var(--gold); font-size:12px;">▼</span>
      </div>
      <div class="panel-body">
        <div class="btn-row">
          <button class="ctrl-btn primary" id="btn-play">Pause</button>
          <button class="ctrl-btn" id="btn-reset">Reset Battle</button>
        </div>

        <div>
          <div class="section-label"><span>Simulation Speed</span><span class="mono" id="fps-display">60 fps</span></div>
          <div class="seg-group" id="speed-group">
            <button class="seg-btn" data-speed="0.5">0.5×</button>
            <button class="seg-btn active" data-speed="1">1×</button>
            <button class="seg-btn" data-speed="2">2×</button>
            <button class="seg-btn" data-speed="4">4×</button>
          </div>
        </div>

        <div>
          <div class="section-label"><span>Terrain Preset</span></div>
          <div class="seg-group" id="terrain-group">
            <button class="seg-btn" data-terrain="open">Open Field</button>
            <button class="seg-btn active" data-terrain="river">River Crossing</button>
            <button class="seg-btn" data-terrain="hill">High Ground</button>
          </div>
        </div>

        <div>
          <div class="section-label"><span>Army Sizes</span></div>
          <div class="slider-row">
            <div class="slider-head"><span>Blue Units</span><span class="val" id="val-blue-count">200</span></div>
            <input type="range" id="slider-blue-count" min="50" max="500" step="10" value="200">
          </div>
          <div class="slider-row" style="margin-top:6px;">
            <div class="slider-head"><span>Red Units</span><span class="val" id="val-red-count">200</span></div>
            <input type="range" id="slider-red-count" min="50" max="500" step="10" value="200">
          </div>
        </div>

        <div>
          <div class="section-label"><span>Unit Composition (Shared Ratio)</span></div>
          <div class="slider-row">
            <div class="slider-head"><span>Infantry (Frontline)</span><span class="val" id="val-inf">60%</span></div>
            <input type="range" id="slider-inf" min="20" max="90" step="5" value="60">
          </div>
          <div class="slider-row" style="margin-top:5px;">
            <div class="slider-head"><span>Archers (Ranged)</span><span class="val" id="val-arc">25%</span></div>
            <input type="range" id="slider-arc" min="5" max="60" step="5" value="25">
          </div>
          <div class="slider-row" style="margin-top:5px;">
            <div class="slider-head"><span>Cavalry (Flankers)</span><span class="val" id="val-cav">15%</span></div>
            <input type="range" id="slider-cav" min="0" max="50" step="5" value="15">
          </div>
        </div>

        <div>
          <div class="section-label"><span>Deterministic Seed</span></div>
          <div class="seed-row">
            <input type="text" class="seed-input" id="seed-input" value="1066" />
            <button class="ctrl-btn" id="btn-rand-seed" style="padding:6px 10px;">Random</button>
          </div>
        </div>

        <div class="legend">
          <div class="legend-item"><span class="shape-icon inf"></span> Infantry</div>
          <div class="legend-item"><span class="shape-icon arc"></span> Archers</div>
          <div class="legend-item"><span class="shape-icon cav"></span> Cavalry</div>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // DETERMINISTIC PRNG (Mulberry32)
    // Ensures identical battle replays for any given string/numeric seed.
    // =========================================================================
    function hashSeed(str) {
      let h = 2166136261 >>> 0;
      const s = String(str || '1066');
      for (let i = 0; i < s.length; i++) {
        h ^= s.charCodeAt(i);
        h = Math.imul(h, 16777619);
      }
      return h >>> 0;
    }

    function createRNG(seedStr) {
      let a = hashSeed(seedStr);
      return function () {
        a |= 0;
        a = (a + 0x6d2b79f5) | 0;
        let t = Math.imul(a ^ (a >>> 15), 1 | a);
        t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
        return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
      };
    }

    // =========================================================================
    // UNIT ARCHETYPE DEFINITIONS
    // =========================================================================
    const UNIT_TYPES = {
      infantry: {
        name: 'Infantry',
        maxHp: 120,
        attack: 14,
        range: 14,
        speed: 44,
        cooldown: 0.95,
        radius: 5.2,
        chargeBonus: 0,
      },
      archer: {
        name: 'Archer',
        maxHp: 62,
        attack: 11,
        range: 185,
        speed: 38,
        cooldown: 1.55,
        radius: 4.5,
        chargeBonus: 0,
      },
      cavalry: {
        name: 'Cavalry',
        maxHp: 98,
        attack: 18,
        range: 16,
        speed: 96,
        cooldown: 1.05,
        radius: 6.2,
        chargeBonus: 18,
      },
    };

    // =========================================================================
    // GLOBAL SIMULATION STATE
    // =========================================================================
    const canvas = document.getElementById('battle-canvas');
    const ctx = canvas.getContext('2d');

    let width = window.innerWidth;
    let height = window.innerHeight;
    let dpr = Math.min(window.devicePixelRatio || 1, 2);

    let rng = createRNG('1066');
    let units = [];
    let projectiles = [];
    let particles = [];
    let decals = []; // persistent battlefield marks (scorch, fallen banners, blood specks)

    let running = true;
    let simSpeed = 1;
    let terrainType = 'river'; // 'open' | 'river' | 'hill'
    let elapsedTime = 0;
    let battleEnded = false;

    let initialBlue = 200;
    let initialRed = 200;
    let blueLosses = 0;
    let redLosses = 0;

    // Spatial Hashing Grid
    const CELL_SIZE = 32;
    let gridCols = 1;
    let gridRows = 1;
    let grid = [];

    // River / Bridge / Hill geometry (recomputed on resize)
    let terrainGeom = {
      riverX: 0,
      riverHalfW: 28,
      bridges: [], // { y, halfH }
      hill: { cx: 0, cy: 0, rx: 140, ry: 180 },
    };

    // FPS tracking
    let frameCount = 0;
    let lastFpsTime = performance.now();
    let lastFrameTime = performance.now();

    // =========================================================================
    // TERRAIN & RESIZE HANDLING
    // =========================================================================
    function updateTerrainGeometry() {
      terrainGeom.riverX = width * 0.5;
      terrainGeom.riverHalfW = Math.max(24, Math.min(38, width * 0.025));
      terrainGeom.bridges = [
        { y: height * 0.32, halfH: 38 },
        { y: height * 0.68, halfH: 38 },
      ];
      terrainGeom.hill = {
        cx: width * 0.5,
        cy: height * 0.5,
        rx: Math.max(110, width * 0.14),
        ry: Math.max(130, height * 0.24),
      };
    }

    function resizeCanvas() {
      width = window.innerWidth;
      height = window.innerHeight;
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.floor(width * dpr);
      canvas.height = Math.floor(height * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      gridCols = Math.ceil(width / CELL_SIZE) + 1;
      gridRows = Math.ceil(height / CELL_SIZE) + 1;
      updateTerrainGeometry();
    }

    window.addEventListener('resize', () => {
      resizeCanvas();
      initBattle();
    });

    function getRiverCenterX(y) {
      return terrainGeom.riverX + Math.sin((y / height) * Math.PI * 2.2) * 28;
    }

    function isOnBridge(x, y) {
      for (const b of terrainGeom.bridges) {
        if (Math.abs(y - b.y) <= b.halfH) return true;
      }
      return false;
    }

    function isInRiver(x, y) {
      if (terrainType !== 'river') return false;
      const rx = getRiverCenterX(y);
      return Math.abs(x - rx) < terrainGeom.riverHalfW && !isOnBridge(x, y);
    }

    function getElevation(x, y) {
      if (terrainType !== 'hill') return 0;
      const { cx, cy, rx, ry } = terrainGeom.hill;
      const dx = (x - cx) / rx;
      const dy = (y - cy) / ry;
      const distSq = dx * dx + dy * dy;
      if (distSq >= 1) return 0;
      return 1 - distSq; // 0 at edge, 1 at crest
    }

    // =========================================================================
    // SPATIAL HASHING
    // =========================================================================
    function rebuildGrid() {
      const total = gridCols * gridRows;
      if (grid.length !== total) {
        grid = new Array(total);
        for (let i = 0; i < total; i++) grid[i] = [];
      } else {
        for (let i = 0; i < total; i++) grid[i].length = 0;
      }
      for (let i = 0; i < units.length; i++) {
        const u = units[i];
        if (u.hp <= 0) continue;
        const cx = Math.max(0, Math.min(gridCols - 1, Math.floor(u.x / CELL_SIZE)));
        const cy = Math.max(0, Math.min(gridRows - 1, Math.floor(u.y / CELL_SIZE)));
        grid[cy * gridCols + cx].push(u);
      }
    }

    // =========================================================================
    // COMPOSITION & ARMY SPAWNING
    // =========================================================================
    function getNormalizedComposition() {
      const inf = Number(document.getElementById('slider-inf').value);
      const arc = Number(document.getElementById('slider-arc').value);
      const cav = Number(document.getElementById('slider-cav').value);
      const sum = inf + arc + cav || 1;
      return { inf: inf / sum, arc: arc / sum, cav: cav / sum };
    }

    function spawnArmy(team, count, comp) {
      const nInf = Math.round(count * comp.inf);
      const nArc = Math.round(count * comp.arc);
      const nCav = Math.max(0, count - nInf - nArc);

      const isBlue = team === 'blue';
      const baseInfX = isBlue ? width * 0.24 : width * 0.76;
      const baseArcX = isBlue ? width * 0.14 : width * 0.86;
      const baseCavX = isBlue ? width * 0.19 : width * 0.81;

      const pushUnit = (type, x, y) => {
        const spec = UNIT_TYPES[type];
        units.push({
          id: units.length,
          team,
          type,
          x: Math.max(24, Math.min(width - 24, x)),
          y: Math.max(84, Math.min(height - 32, y)),
          vx: isBlue ? 1 : -1,
          vy: 0,
          hp: spec.maxHp,
          maxHp: spec.maxHp,
          attack: spec.attack,
          range: spec.range,
          speed: spec.speed * (0.94 + rng() * 0.12),
          cooldown: rng() * spec.cooldown,
          maxCooldown: spec.cooldown,
          radius: spec.radius,
          morale: 100,
          routing: false,
          routeTimer: 0,
          chargeReady: type === 'cavalry',
          chargeTimer: 0,
          hitFlash: 0,
        });
      };

      // Infantry block (compact tactical formation)
      const infCols = Math.max(2, Math.ceil(nInf / 28));
      const infRows = Math.ceil(nInf / infCols);
      const infSpanY = Math.min(height * 0.62, Math.max(120, infRows * 14));
      for (let i = 0; i < nInf; i++) {
        const col = i % infCols;
        const row = Math.floor(i / infCols);
        const x = baseInfX + (isBlue ? -col : col) * 14 + (rng() - 0.5) * 4;
        const y = height * 0.5 - infSpanY * 0.5 + (row / Math.max(1, infRows - 1)) * infSpanY + (rng() - 0.5) * 4;
        pushUnit('infantry', x, y);
      }

      // Archers line behind infantry
      const arcCols = Math.max(2, Math.ceil(nArc / 24));
      const arcRows = Math.ceil(nArc / arcCols);
      const arcSpanY = Math.min(height * 0.58, Math.max(100, arcRows * 15));
      for (let i = 0; i < nArc; i++) {
        const col = i % arcCols;
        const row = Math.floor(i / arcCols);
        const x = baseArcX + (isBlue ? -col : col) * 14 + (rng() - 0.5) * 5;
        const y = height * 0.5 - arcSpanY * 0.5 + (row / Math.max(1, arcRows - 1)) * arcSpanY + (rng() - 0.5) * 5;
        pushUnit('archer', x, y);
      }

      // Cavalry split onto North & South flanks
      for (let i = 0; i < nCav; i++) {
        const north = i % 2 === 0;
        const flankIdx = Math.floor(i / 2);
        const col = flankIdx % 4;
        const row = Math.floor(flankIdx / 4);
        const baseY = north ? height * 0.19 : height * 0.81;
        const x = baseCavX + (isBlue ? -col : col) * 16 + (rng() - 0.5) * 6;
        const y = baseY + (north ? row * 14 : -row * 14) + (rng() - 0.5) * 6;
        pushUnit('cavalry', x, y);
      }
    }

    function initBattle() {
      const seedStr = document.getElementById('seed-input').value.trim() || '1066';
      rng = createRNG(seedStr);
      units = [];
      projectiles = [];
      particles = [];
      decals = [];
      elapsedTime = 0;
      battleEnded = false;
      blueLosses = 0;
      redLosses = 0;
      document.getElementById('victory-banner').classList.remove('show');

      initialBlue = Number(document.getElementById('slider-blue-count').value);
      initialRed = Number(document.getElementById('slider-red-count').value);
      const comp = getNormalizedComposition();

      spawnArmy('blue', initialBlue, comp);
      spawnArmy('red', initialRed, comp);
      updateHUD();
    }

    // =========================================================================
    // PARTICLE & PROJECTILE HELPERS
    // =========================================================================
    function spawnParticles(x, y, color, count, speedScale = 1, size = 2.2, life = 0.4) {
      if (particles.length > 900) return;
      for (let i = 0; i < count; i++) {
        const ang = rng() * Math.PI * 2;
        const spd = (20 + rng() * 65) * speedScale;
        particles.push({
          x,
          y,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd,
          color,
          size: size * (0.6 + rng() * 0.8),
          life: life * (0.6 + rng() * 0.7),
          maxLife: life,
        });
      }
    }

    function addDecal(x, y, color, r) {
      if (decals.length > 420) decals.shift();
      decals.push({ x, y, color, r });
    }

    function fireArrow(shooter, target) {
      const elevBonus = getElevation(shooter.x, shooter.y) * 0.25;
      const spread = 14 + (1 - elevBonus) * 10;
      const tx = target.x + (rng() - 0.5) * spread;
      const ty = target.y + (rng() - 0.5) * spread;
      const dx = tx - shooter.x;
      const dy = ty - shooter.y;
      const dist = Math.hypot(dx, dy) || 1;
      const speed = 290;
      const flightTime = dist / speed;

      projectiles.push({
        team: shooter.team,
        x: shooter.x,
        y: shooter.y,
        startX: shooter.x,
        startY: shooter.y,
        targetX: tx,
        targetY: ty,
        vx: (dx / dist) * speed,
        vy: (dy / dist) * speed,
        t: 0,
        flightTime,
        damage: shooter.attack * (1 + elevBonus),
        arcHeight: Math.min(36, dist * 0.16),
      });
    }

    // =========================================================================
    // SIMULATION UPDATE TICK
    // =========================================================================
    function findNearestEnemy(u, maxSearchCells = 6) {
      const cx = Math.max(0, Math.min(gridCols - 1, Math.floor(u.x / CELL_SIZE)));
      const cy = Math.max(0, Math.min(gridRows - 1, Math.floor(u.y / CELL_SIZE)));
      let best = null;
      let bestDistSq = Infinity;
      let nearbyEnemies = 0;

      // Local ring search for fast targeting
      for (let r = 0; r <= maxSearchCells; r++) {
        for (let oy = -r; oy <= r; oy++) {
          const ny = cy + oy;
          if (ny < 0 || ny >= gridRows) continue;
          for (let ox = -r; ox <= r; ox++) {
            if (Math.abs(ox) !== r && Math.abs(oy) !== r) continue;
            const nx = cx + ox;
            if (nx < 0 || nx >= gridCols) continue;
            const bucket = grid[ny * gridCols + nx];
            for (let i = 0; i < bucket.length; i++) {
              const other = bucket[i];
              if (other.team === u.team || other.hp <= 0) continue;
              const dx = other.x - u.x;
              const dy = other.y - u.y;
              const dSq = dx * dx + dy * dy;
              if (dSq < 46 * 46) nearbyEnemies++;
              if (dSq < bestDistSq) {
                bestDistSq = dSq;
                best = other;
              }
            }
          }
        }
        if (best && r >= 2) break;
      }

      // Fallback global scan if no enemy found in local grid
      if (!best) {
        for (let i = 0; i < units.length; i++) {
          const other = units[i];
          if (other.team === u.team || other.hp <= 0) continue;
          const dx = other.x - u.x;
          const dy = other.y - u.y;
          const dSq = dx * dx + dy * dy;
          if (dSq < bestDistSq) {
            bestDistSq = dSq;
            best = other;
          }
        }
      }

      return { target: best, dist: Math.sqrt(bestDistSq), nearbyEnemies };
    }

    function stepSimulation(dt) {
      if (battleEnded) return;
      elapsedTime += dt;
      rebuildGrid();

      // Update units
      for (let i = 0; i < units.length; i++) {
        const u = units[i];
        if (u.hp <= 0) continue;

        if (u.hitFlash > 0) u.hitFlash -= dt;
        if (u.cooldown > 0) u.cooldown -= dt;

        const { target, dist, nearbyEnemies } = findNearestEnemy(u, u.type === 'archer' ? 7 : 4);

        // Separation force & ally count (for flanking/morale)
        let sepX = 0, sepY = 0, nearbyAllies = 0;
        const cx = Math.max(0, Math.min(gridCols - 1, Math.floor(u.x / CELL_SIZE)));
        const cy = Math.max(0, Math.min(gridRows - 1, Math.floor(u.y / CELL_SIZE)));
        for (let oy = -1; oy <= 1; oy++) {
          const ny = cy + oy;
          if (ny < 0 || ny >= gridRows) continue;
          for (let ox = -1; ox <= 1; ox++) {
            const nx = cx + ox;
            if (nx < 0 || nx >= gridCols) continue;
            const bucket = grid[ny * gridCols + nx];
            for (let j = 0; j < bucket.length; j++) {
              const other = bucket[j];
              if (other === u || other.hp <= 0) continue;
              const dx = u.x - other.x;
              const dy = u.y - other.y;
              const dSq = dx * dx + dy * dy;
              const minD = u.radius + other.radius + 2.2;
              if (other.team === u.team && dSq < 46 * 46) nearbyAllies++;
              if (dSq > 0 && dSq < minD * minD) {
                const d = Math.sqrt(dSq);
                const push = (minD - d) / minD;
                sepX += (dx / d) * push * 85;
                sepY += (dy / d) * push * 85;
              }
            }
          }
        }

        // Morale & flanking pressure
        const elev = getElevation(u.x, u.y);
        if (nearbyEnemies > nearbyAllies + 1) {
          const pressure = (nearbyEnemies - nearbyAllies) * (1 - elev * 0.45);
          u.morale = Math.max(0, u.morale - pressure * 4.2 * dt);
        } else if (u.morale < 100) {
          u.morale = Math.min(100, u.morale + (4.5 + elev * 3) * dt);
        }

        if (!u.routing && u.morale < 22) {
          u.routing = true;
          u.routeTimer = 2.6 + rng() * 1.4;
        }
        if (u.routing) {
          u.routeTimer -= dt;
          if (u.routeTimer <= 0 && u.morale > 32) {
            u.routing = false;
          }
        }

        // Movement steering
        let desiredX = 0, desiredY = 0;
        const effectiveRange = u.range + (u.type === 'archer' ? elev * 42 : 0);

        if (u.routing) {
          // Retreat toward own side
          desiredX = u.team === 'blue' ? -1 : 1;
          desiredY = (u.y < height * 0.5 ? -0.15 : 0.15);
        } else if (target) {
          let goalX = target.x;
          let goalY = target.y;

          // River crossing pathfinding: funnel through nearest bridge if on opposite sides
          if (terrainType === 'river') {
            const uSide = u.x < getRiverCenterX(u.y) ? -1 : 1;
            const tSide = target.x < getRiverCenterX(target.y) ? -1 : 1;
            if (uSide !== tSide && !isOnBridge(u.x, u.y)) {
              let bestBridge = terrainGeom.bridges[0];
              let bestBD = Math.abs(u.y - bestBridge.y);
              for (const b of terrainGeom.bridges) {
                const bd = Math.abs(u.y - b.y);
                if (bd < bestBD) {
                  bestBD = bd;
                  bestBridge = b;
                }
              }
              goalX = getRiverCenterX(bestBridge.y) + uSide * 8;
              goalY = bestBridge.y;
            }
          }

          const gdx = goalX - u.x;
          const gdy = goalY - u.y;
          const gDist = Math.hypot(gdx, gdy) || 1;

          if (u.type === 'archer' && dist < 82) {
            // Archers kite slightly back if melee closes in
            desiredX = -(target.x - u.x) / (dist || 1);
            desiredY = -(target.y - u.y) / (dist || 1);
          } else if (dist > effectiveRange * 0.92) {
            desiredX = gdx / gDist;
            desiredY = gdy / gDist;
          }

          // Attack if in range
          if (!u.routing && dist <= effectiveRange && u.cooldown <= 0) {
            u.cooldown = u.maxCooldown * (0.9 + rng() * 0.2);
            if (u.type === 'archer') {
              fireArrow(u, target);
            } else {
              // Melee attack with charge & high ground modifiers
              const targetElev = getElevation(target.x, target.y);
              const elevMult = 1 + (elev - targetElev) * 0.22;
              let dmg = u.attack * elevMult;
              if (u.type === 'cavalry' && u.chargeReady) {
                dmg += UNIT_TYPES.cavalry.chargeBonus;
                u.chargeReady = false;
                u.chargeTimer = 4.5;
                spawnParticles(target.x, target.y, '#f5d48a', 7, 1.3, 2.6, 0.35);
              }
              applyDamage(target, dmg);
              spawnParticles(
                (u.x + target.x) * 0.5,
                (u.y + target.y) * 0.5,
                '#ffd791',
                2,
                0.7,
                1.8,
                0.2
              );
            }
          }
        }

        if (u.type === 'cavalry' && !u.chargeReady) {
          u.chargeTimer -= dt;
          if (u.chargeTimer <= 0) u.chargeReady = true;
        }

        const speedMult = u.routing ? 1.18 : (u.type === 'cavalry' && u.chargeReady ? 1.15 : 1);
        const moveVx = desiredX * u.speed * speedMult + sepX;
        const moveVy = desiredY * u.speed * speedMult + sepY;

        u.vx = moveVx;
        u.vy = moveVy;

        const nextX = u.x + moveVx * dt;
        const nextY = u.y + moveVy * dt;

        // Prevent walking straight into deep river off-bridge
        if (isInRiver(nextX, nextY)) {
          if (!isInRiver(u.x, nextY)) u.y = nextY;
          else u.x -= Math.sign(moveVx || 1) * 0.6;
        } else {
          u.x = Math.max(16, Math.min(width - 16, nextX));
          u.y = Math.max(76, Math.min(height - 20, nextY));
        }
      }

      // Update arrow projectiles
      for (let i = projectiles.length - 1; i >= 0; i--) {
        const p = projectiles[i];
        p.t += dt;
        p.x += p.vx * dt;
        p.y += p.vy * dt;

        if (p.t >= p.flightTime) {
          // Check hit on landing
          const cx = Math.max(0, Math.min(gridCols - 1, Math.floor(p.x / CELL_SIZE)));
          const cy = Math.max(0, Math.min(gridRows - 1, Math.floor(p.y / CELL_SIZE)));
          let hit = false;
          for (let oy = -1; oy <= 1 && !hit; oy++) {
            const ny = cy + oy;
            if (ny < 0 || ny >= gridRows) continue;
            for (let ox = -1; ox <= 1 && !hit; ox++) {
              const nx = cx + ox;
              if (nx < 0 || nx >= gridCols) continue;
              const bucket = grid[ny * gridCols + nx];
              for (let j = 0; j < bucket.length; j++) {
                const u = bucket[j];
                if (u.team === p.team || u.hp <= 0) continue;
                const dSq = (u.x - p.x) ** 2 + (u.y - p.y) ** 2;
                if (dSq < (u.radius + 7) ** 2) {
                  applyDamage(u, p.damage);
                  hit = true;
                  break;
                }
              }
            }
          }
          if (!hit) {
            spawnParticles(p.x, p.y, '#8d7d63', 2, 0.35, 1.4, 0.25);
          }
          projectiles.splice(i, 1);
        }
      }

      // Update particles
      for (let i = particles.length - 1; i >= 0; i--) {
        const pt = particles[i];
        pt.life -= dt;
        if (pt.life <= 0) {
          particles.splice(i, 1);
          continue;
        }
        pt.x += pt.vx * dt;
        pt.y += pt.vy * dt;
        pt.vx *= 0.94;
        pt.vy *= 0.94;
      }

      // Check victory condition
      let bAlive = 0, rAlive = 0;
      for (let i = 0; i < units.length; i++) {
        if (units[i].hp > 0) {
          if (units[i].team === 'blue') bAlive++;
          else rAlive++;
        }
      }

      if (bAlive === 0 || rAlive === 0) {
        battleEnded = true;
        const banner = document.getElementById('victory-banner');
        const title = document.getElementById('victory-title');
        const sub = document.getElementById('victory-sub');
        if (bAlive > rAlive) {
          title.textContent = 'BLUE VANGUARD VICTORY';
          title.style.color = 'var(--blue)';
          sub.textContent = `${bAlive} survivors remaining in ${formatTime(elapsedTime)}`;
        } else if (rAlive > bAlive) {
          title.textContent = 'RED LEGION VICTORY';
          title.style.color = 'var(--red)';
          sub.textContent = `${rAlive} survivors remaining in ${formatTime(elapsedTime)}`;
        } else {
          title.textContent = 'MUTUAL ANNIHILATION';
          title.style.color = 'var(--gold)';
          sub.textContent = `Draw reached in ${formatTime(elapsedTime)}`;
        }
        banner.classList.add('show');
      }
    }

    function applyDamage(target, dmg) {
      target.hp -= dmg;
      target.hitFlash = 0.11;
      target.morale = Math.max(0, target.morale - dmg * 0.25);
      if (target.hp <= 0) {
        if (target.team === 'blue') blueLosses++;
        else redLosses++;
        const col = target.team === 'blue' ? '#4e9af1' : '#e05a47';
        spawnParticles(target.x, target.y, col, 6, 0.9, 2.3, 0.45);
        addDecal(
          target.x,
          target.y,
          target.team === 'blue' ? 'rgba(54, 108, 178, 0.28)' : 'rgba(178, 60, 48, 0.28)',
          3.2 + rng() * 2.5
        );
      }
    }

    // =========================================================================
    // RENDERING (DARK TACTICAL PARCHMENT / WAR-ROOM AESTHETIC)
    // =========================================================================
    function drawBackground() {
      ctx.fillStyle = '#191713';
      ctx.fillRect(0, 0, width, height);

      // Subtle tactical grid
      ctx.strokeStyle = 'rgba(205, 179, 130, 0.05)';
      ctx.lineWidth = 1;
      const step = 64;
      ctx.beginPath();
      for (let x = 0; x < width; x += step) {
        ctx.moveTo(x, 0);
        ctx.lineTo(x, height);
      }
      for (let y = 0; y < height; y += step) {
        ctx.moveTo(0, y);
        ctx.lineTo(width, y);
      }
      ctx.stroke();

      // Terrain rendering
      if (terrainType === 'hill') {
        const { cx, cy, rx, ry } = terrainGeom.hill;
        for (let ring = 4; ring >= 1; ring--) {
          const frac = ring / 4;
          ctx.beginPath();
          ctx.ellipse(cx, cy, rx * frac, ry * frac, 0, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(110, 96, 68, ${0.07 + (1 - frac) * 0.14})`;
          ctx.fill();
          ctx.strokeStyle = `rgba(212, 180, 124, ${0.14 + (1 - frac) * 0.18})`;
          ctx.lineWidth = ring === 1 ? 1.5 : 1;
          ctx.stroke();
        }
        ctx.fillStyle = 'rgba(212, 180, 124, 0.38)';
        ctx.font = '600 10px Cinzel, serif';
        ctx.textAlign = 'center';
        ctx.fillText('HIGH GROUND', cx, cy + 4);
      }

      if (terrainType === 'river') {
        // River banks
        ctx.save();
        ctx.beginPath();
        for (let y = 0; y <= height; y += 12) {
          const rx = getRiverCenterX(y) - terrainGeom.riverHalfW;
          if (y === 0) ctx.moveTo(rx, y);
          else ctx.lineTo(rx, y);
        }
        for (let y = height; y >= 0; y -= 12) {
          const rx = getRiverCenterX(y) + terrainGeom.riverHalfW;
          ctx.lineTo(rx, y);
        }
        ctx.closePath();
        ctx.fillStyle = '#142b38';
        ctx.fill();
        ctx.strokeStyle = 'rgba(130, 175, 196, 0.25)';
        ctx.lineWidth = 2;
        ctx.stroke();

        // Subtle water current lines
        ctx.strokeStyle = 'rgba(120, 190, 220, 0.12)';
        ctx.lineWidth = 1;
        for (let y = 16; y < height; y += 28) {
          const rx = getRiverCenterX(y);
          ctx.beginPath();
          ctx.moveTo(rx - terrainGeom.riverHalfW * 0.45, y);
          ctx.lineTo(rx + terrainGeom.riverHalfW * 0.45, y + 8);
          ctx.stroke();
        }

        // Stone/timber bridges
        for (const b of terrainGeom.bridges) {
          const rx = getRiverCenterX(b.y);
          const bw = terrainGeom.riverHalfW * 2.55;
          const bh = b.halfH * 2;
          ctx.fillStyle = '#383024';
          ctx.fillRect(rx - bw * 0.5, b.y - bh * 0.5, bw, bh);
          ctx.strokeStyle = '#9a8054';
          ctx.lineWidth = 2;
          ctx.strokeRect(rx - bw * 0.5, b.y - bh * 0.5, bw, bh);
          // Plank details
          ctx.strokeStyle = 'rgba(20, 16, 12, 0.45)';
          ctx.lineWidth = 1;
          for (let px = -bw * 0.42; px <= bw * 0.42; px += 10) {
            ctx.beginPath();
            ctx.moveTo(rx + px, b.y - bh * 0.48);
            ctx.lineTo(rx + px, b.y + bh * 0.48);
            ctx.stroke();
          }
        }
        ctx.restore();
      }
    }

    function render() {
      drawBackground();

      // Fallen decals
      for (let i = 0; i < decals.length; i++) {
        const d = decals[i];
        ctx.fillStyle = d.color;
        ctx.beginPath();
        ctx.arc(d.x, d.y, d.r, 0, Math.PI * 2);
        ctx.fill();
      }

      // Render Units
      for (let i = 0; i < units.length; i++) {
        const u = units[i];
        if (u.hp <= 0) continue;

        const baseColor = u.team === 'blue' ? '#4e9af1' : '#e05a47';
        const color = u.hitFlash > 0 ? '#ffffff' : baseColor;
        const r = u.radius;
        const ang = Math.atan2(u.vy, u.vx);

        ctx.save();
        ctx.translate(u.x, u.y);

        // Routing indicator ring
        if (u.routing) {
          ctx.strokeStyle = 'rgba(255, 220, 120, 0.55)';
          ctx.lineWidth = 1;
          ctx.beginPath();
          ctx.arc(0, 0, r + 3.5, 0, Math.PI * 2);
          ctx.stroke();
        }

        ctx.rotate(ang);
        ctx.fillStyle = color;
        ctx.strokeStyle = '#0e0d0a';
        ctx.lineWidth = 1;

        if (u.type === 'infantry') {
          // Crisp rectangular shield/bar
          ctx.fillRect(-r * 0.78, -r * 0.92, r * 1.56, r * 1.84);
          ctx.strokeRect(-r * 0.78, -r * 0.92, r * 1.56, r * 1.84);
        } else if (u.type === 'archer') {
          // Directional triangle
          ctx.beginPath();
          ctx.moveTo(r * 1.2, 0);
          ctx.lineTo(-r * 0.9, -r * 0.85);
          ctx.lineTo(-r * 0.9, r * 0.85);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
        } else {
          // Cavalry chevron / diamond with charge highlight
          ctx.beginPath();
          ctx.moveTo(r * 1.35, 0);
          ctx.lineTo(0, -r * 0.92);
          ctx.lineTo(-r * 1.15, 0);
          ctx.lineTo(0, r * 0.92);
          ctx.closePath();
          ctx.fill();
          if (u.chargeReady) {
            ctx.strokeStyle = '#f5d48a';
            ctx.lineWidth = 1.4;
          }
          ctx.stroke();
        }

        ctx.restore();
      }

      // Render Arrows with fading parabolic trails
      for (let i = 0; i < projectiles.length; i++) {
        const p = projectiles[i];
        const frac = p.t / (p.flightTime || 1);
        const arcY = Math.sin(frac * Math.PI) * p.arcHeight;
        const drawX = p.x;
        const drawY = p.y - arcY;

        const trailFrac = Math.max(0, frac - 0.14);
        const trailX = p.startX + (p.targetX - p.startX) * trailFrac;
        const trailY =
          p.startY +
          (p.targetY - p.startY) * trailFrac -
          Math.sin(trailFrac * Math.PI) * p.arcHeight;

        ctx.strokeStyle =
          p.team === 'blue' ? 'rgba(135, 198, 255, 0.82)' : 'rgba(255, 160, 140, 0.82)';
        ctx.lineWidth = 1.4;
        ctx.beginPath();
        ctx.moveTo(trailX, trailY);
        ctx.lineTo(drawX, drawY);
        ctx.stroke();
      }

      // Render Particles
      for (let i = 0; i < particles.length; i++) {
        const pt = particles[i];
        ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
        ctx.fillStyle = pt.color;
        ctx.beginPath();
        ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.globalAlpha = 1;
    }

    // =========================================================================
    // HUD & UI WIRING
    // =========================================================================
    function formatTime(sec) {
      const m = Math.floor(sec / 60);
      const s = Math.floor(sec % 60);
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    }

    function updateHUD() {
      let bAlive = 0, rAlive = 0;
      let bHp = 0, rHp = 0, bMaxHp = 0, rMaxHp = 0;
      let bMor = 0, rMor = 0;

      for (let i = 0; i < units.length; i++) {
        const u = units[i];
        if (u.team === 'blue') {
          bMaxHp += u.maxHp;
          if (u.hp > 0) {
            bAlive++;
            bHp += u.hp;
            bMor += u.morale;
          }
        } else {
          rMaxHp += u.maxHp;
          if (u.hp > 0) {
            rAlive++;
            rHp += u.hp;
            rMor += u.morale;
          }
        }
      }

      const bHpPct = bMaxHp ? Math.max(0, (bHp / bMaxHp) * 100) : 0;
      const rHpPct = rMaxHp ? Math.max(0, (rHp / rMaxHp) * 100) : 0;
      const bMorAvg = bAlive ? Math.round(bMor / bAlive) : 0;
      const rMorAvg = rAlive ? Math.round(rMor / rAlive) : 0;

      document.getElementById('blue-alive').textContent = bAlive;
      document.getElementById('red-alive').textContent = rAlive;
      document.getElementById('blue-losses').textContent = blueLosses;
      document.getElementById('red-losses').textContent = redLosses;
      document.getElementById('blue-hp-bar').style.width = `${bHpPct}%`;
      document.getElementById('red-hp-bar').style.width = `${rHpPct}%`;
      document.getElementById('blue-morale-bar').style.width = `${bMorAvg}%`;
      document.getElementById('red-morale-bar').style.width = `${rMorAvg}%`;
      document.getElementById('blue-morale-txt').textContent = `${bMorAvg}%`;
      document.getElementById('red-morale-txt').textContent = `${rMorAvg}%`;
      document.getElementById('elapsed-time').textContent = formatTime(elapsedTime);
    }

    // Play / Pause
    const btnPlay = document.getElementById('btn-play');
    btnPlay.addEventListener('click', () => {
      running = !running;
      btnPlay.textContent = running ? 'Pause' : 'Play';
    });

    // Reset
    document.getElementById('btn-reset').addEventListener('click', () => {
      initBattle();
      running = true;
      btnPlay.textContent = 'Pause';
    });

    // Speed toggles
    document.querySelectorAll('#speed-group .seg-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('#speed-group .seg-btn').forEach((b) => b.classList.remove('active'));
        btn.classList.add('active');
        simSpeed = Number(btn.dataset.speed);
      });
    });

    // Terrain toggles
    const terrainNames = { open: 'Open Field', river: 'River Crossing', hill: 'High Ground' };
    document.querySelectorAll('#terrain-group .seg-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('#terrain-group .seg-btn').forEach((b) => b.classList.remove('active'));
        btn.classList.add('active');
        terrainType = btn.dataset.terrain;
        document.getElementById('terrain-badge').textContent = terrainNames[terrainType];
        initBattle();
      });
    });

    // Sliders
    const bindSlider = (id, labelId, suffix = '') => {
      const el = document.getElementById(id);
      const lbl = document.getElementById(labelId);
      el.addEventListener('input', () => {
        lbl.textContent = `${el.value}${suffix}`;
      });
      el.addEventListener('change', initBattle);
    };
    bindSlider('slider-blue-count', 'val-blue-count');
    bindSlider('slider-red-count', 'val-red-count');

    const updateCompLabels = () => {
      const c = getNormalizedComposition();
      document.getElementById('val-inf').textContent = `${Math.round(c.inf * 100)}%`;
      document.getElementById('val-arc').textContent = `${Math.round(c.arc * 100)}%`;
      document.getElementById('val-cav').textContent = `${Math.round(c.cav * 100)}%`;
    };
    ['slider-inf', 'slider-arc', 'slider-cav'].forEach((id) => {
      const el = document.getElementById(id);
      el.addEventListener('input', updateCompLabels);
      el.addEventListener('change', initBattle);
    });

    // Random Seed
    document.getElementById('btn-rand-seed').addEventListener('click', () => {
      const s = Math.floor(1000 + Math.random() * 8999);
      document.getElementById('seed-input').value = String(s);
      initBattle();
    });
    document.getElementById('seed-input').addEventListener('change', initBattle);

    // Collapse Panel
    document.getElementById('panel-toggle').addEventListener('click', () => {
      const panel = document.getElementById('control-panel');
      panel.classList.toggle('collapsed');
      document.getElementById('panel-caret').textContent = panel.classList.contains('collapsed') ? '▲' : '▼';
    });

    // Hide UI for screen recording
    const toggleUI = () => {
      document.body.classList.toggle('ui-hidden');
      const hidden = document.body.classList.contains('ui-hidden');
      document.getElementById('record-label').textContent = hidden ? 'Show UI' : 'Hide UI';
    };
    document.getElementById('record-toggle').addEventListener('click', toggleUI);
    window.addEventListener('keydown', (e) => {
      if (e.target.tagName === 'INPUT') return;
      if (e.key.toLowerCase() === 'h') toggleUI();
      if (e.code === 'Space') {
        e.preventDefault();
        running = !running;
        btnPlay.textContent = running ? 'Pause' : 'Play';
      }
      if (e.key.toLowerCase() === 'r') initBattle();
    });

    // =========================================================================
    // MAIN LOOP
    // =========================================================================
    function animate(now) {
