<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulasi Usaha dan Energi pada Gerak Roller Coaster</title>
<style>
  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }
  body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background: #EFF8FF;
    color: #12304D;
    padding: 12px 16px 18px;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .container {
    width: 100%;
    max-width: 1280px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  header {
    text-align: center;
    padding: 2px 0;
  }
  header h1 {
    font-size: clamp(1.15rem, 2.2vw, 1.55rem);
    color: #12304D;
    font-weight: 800;
    letter-spacing: -0.01em;
  }
  header p.subtitle {
    margin-top: 3px;
    font-size: clamp(0.75rem, 1.15vw, 0.9rem);
    color: #3A6073;
  }
  .canvas-card {
    background: #FFFFFF;
    border: 2px solid #5DA9D6;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 14px rgba(18, 48, 77, 0.08);
    position: relative;
  }
  #trackCanvas {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 13.2 / 4.4;
    background: #87CEEB;
  }
  .graphs-row {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 12px;
  }
  .graph-card {
    background: #FFFFFF;
    border: 1.5px solid #8ECAE6;
    border-radius: 12px;
    padding: 8px 10px 6px;
    box-shadow: 0 2px 8px rgba(18, 48, 77, 0.05);
  }
  .graph-card canvas {
    display: block;
    width: 100%;
    height: 180px;
  }
  .controls-panel {
    background: #FFFFFF;
    border: 1.6px solid #AED9F2;
    border-radius: 12px;
    padding: 12px 18px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 14px 22px;
    box-shadow: 0 2px 10px rgba(18, 48, 77, 0.05);
  }
  .sliders {
    flex: 1 1 460px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .slider-row {
    display: grid;
    grid-template-columns: 150px 1fr 58px;
    align-items: center;
    gap: 10px;
  }
  .slider-row label {
    font-size: 0.85rem;
    font-weight: 700;
    color: #1D3557;
  }
  .slider-row input[type="range"] {
    width: 100%;
    cursor: pointer;
    height: 7px;
    border-radius: 4px;
    outline: none;
  }
  #slV0 { accent-color: #FF6B9D; }
  #slL  { accent-color: #4CC9F0; }
  #slMu { accent-color: #FF9F1C; }
  .slider-val {
    font-family: 'Consolas', 'Courier New', monospace;
    font-size: 0.85rem;
    font-weight: 700;
    color: #12304D;
    text-align: right;
  }
  .buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
  }
  button {
    border: none;
    border-radius: 9px;
    padding: 11px 16px;
    font-size: 0.88rem;
    font-weight: 700;
    color: #FFFFFF;
    cursor: pointer;
    transition: transform 0.08s ease, filter 0.15s ease;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.12);
  }
  button:hover { filter: brightness(0.92); }
  button:active { transform: translateY(1px); }
  #btnTrack { background: #9B5DE5; }
  #btnPause { background: #06D6A0; min-width: 88px; }
  #btnReset { background: #FF4D6D; min-width: 80px; }

  @media (max-width: 820px) {
    .graphs-row {
      grid-template-columns: 1fr;
    }
    .graph-card canvas {
      height: 165px;
    }
    .slider-row {
      grid-template-columns: 125px 1fr 52px;
    }
  }
</style>
</head>
<body>
<div class="container">
  <header>
    <h1>Simulasi Usaha dan Energi pada Gerak Roller Coaster</h1>
    <p class="subtitle" id="subtitleText"></p>
  </header>

  <div class="canvas-card">
    <canvas id="trackCanvas" width="1320" height="440"></canvas>
  </div>

  <div class="graphs-row">
    <div class="graph-card">
      <canvas id="energyCanvas" width="760" height="190"></canvas>
    </div>
    <div class="graph-card">
      <canvas id="barCanvas" width="380" height="190"></canvas>
    </div>
  </div>

  <div class="controls-panel">
    <div class="sliders">
      <div class="slider-row">
        <label for="slV0">Kec. Awal v₀ (m/s)</label>
        <input id="slV0" type="range" min="0" max="22" step="0.5" value="6.0">
        <span class="slider-val" id="valV0">6.0</span>
      </div>
      <div class="slider-row">
        <label for="slL">Panjang L (m)</label>
        <input id="slL" type="range" min="70" max="200" step="5" value="120">
        <span class="slider-val" id="valL">120</span>
      </div>
      <div class="slider-row">
        <label for="slMu">Gesekan μ</label>
        <input id="slMu" type="range" min="0" max="0.25" step="0.005" value="0.03">
        <span class="slider-val" id="valMu">0.030</span>
      </div>
    </div>

    <div class="buttons">
      <button id="btnTrack">Ganti Bentuk Lintasan</button>
      <button id="btnPause">Pause</button>
      <button id="btnReset">Ulangi</button>
    </div>
  </div>
</div>

<script>
(() => {
  // =========================================================================
  // KONFIGURASI UTAMA
  // =========================================================================
  const MASSA_KERETA = 500.0;
  const GRAVITASI = 9.81;
  const MAKS_DT_SUBSTEP = 0.002;
  const JEDA_LOOP_DETIK = 2.0;
  const V_EPS = 1e-3;
  const TITIK_VISUAL_REL = 340;

  // =========================================================================
  // DEFINISI BENTUK LINTASAN (5 preset unik, termasuk Kustom)
  // =========================================================================
  const PRESET_LINTASAN = {
    "Pelangi Ceria": (u) => (
      9.0
      + 17.0 * Math.exp(-(((u - 0.00) / 0.145) ** 2))
      - 5.0 * Math.exp(-(((u - 0.24) / 0.115) ** 2))
      + 9.5 * Math.exp(-(((u - 0.48) / 0.110) ** 2))
      - 3.8 * Math.exp(-(((u - 0.72) / 0.105) ** 2))
      + 4.5 * Math.exp(-(((u - 0.88) / 0.090) ** 2))
      + 0.8 * Math.sin(2.0 * Math.PI * u)
    ),
    "Ombak Naga": (u) => {
      const base = 7.2 + 18.8 * Math.exp(-(((u - 0.00) / 0.13) ** 2));
      const wave = (1.0 - 0.35 * u) * 5.0 * Math.sin(4.5 * Math.PI * u - 0.35 * Math.PI);
      const t = Math.max(0.0, Math.min(1.0, (u - 0.08) / 0.92));
      const envelope = Math.sin(Math.PI * t) ** 1.05;
      return Math.max(2.6, base + envelope * wave + 2.2 * Math.exp(-(((u - 1.0) / 0.07) ** 2)));
    },
    "Lembah Permen": (u) => (
      4.2
      + 22.8 * Math.exp(-(((u - 0.00) / 0.19) ** 2))
      + 14.5 * Math.exp(-(((u - 0.74) / 0.16) ** 2))
      - 1.8 * Math.exp(-(((u - 0.42) / 0.14) ** 2))
      + 4.2 * Math.exp(-(((u - 1.00) / 0.11) ** 2))
    ),
    "Bukit Kembar": (u) => (
      5.5
      + 20.5 * Math.exp(-(((u - 0.00) / 0.14) ** 2))
      + 16.0 * Math.exp(-(((u - 0.45) / 0.13) ** 2))
      + 9.5 * Math.exp(-(((u - 0.80) / 0.11) ** 2))
      + 3.0 * Math.exp(-(((u - 1.00) / 0.08) ** 2))
      - 2.2 * Math.exp(-(((u - 0.23) / 0.09) ** 2))
    ),
    "Kustom": (u) => {
      const h = (
        10.5
        + 15.0 * Math.exp(-(((u - 0.00) / 0.15) ** 2))
        - 5.8 * Math.exp(-(((u - 0.28) / 0.12) ** 2))
        + 7.2 * Math.exp(-(((u - 0.56) / 0.11) ** 2))
        + 2.4 * Math.cos(4.0 * Math.PI * u) * Math.exp(-(((u - 0.65) / 0.35) ** 2))
        - 1.8 * Math.exp(-(((u - 0.86) / 0.08) ** 2))
      );
      return Math.max(2.5, h);
    }
  };
  const NAMA_PRESET = Object.keys(PRESET_LINTASAN);

  // =========================================================================
  // GEOMETRI LINTASAN BERBASIS PANJANG BUSUR
  // =========================================================================
  class TrackGeometry {
    constructor(nama, panjangL, nSamples = 2000) {
      this.nama = nama;
      this.func = PRESET_LINTASAN[nama];
      this.L = panjangL;
      this.nSamples = nSamples;

      this.uGrid = new Float64Array(nSamples);
      this.xGrid = new Float64Array(nSamples);
      this.yGrid = new Float64Array(nSamples);
      this.dsDuGrid = new Float64Array(nSamples);
      this.sGrid = new Float64Array(nSamples);

      let yMin = Infinity, yMax = -Infinity;
      for (let i = 0; i < nSamples; i++) {
        const u = i / (nSamples - 1);
        const y = this.evalH(u);
        const [dyDu] = this.evalDerivs(u);
        this.uGrid[i] = u;
        this.xGrid[i] = this.L * u;
        this.yGrid[i] = y;
        this.dsDuGrid[i] = Math.hypot(this.L, dyDu);
        if (y < yMin) yMin = y;
        if (y > yMax) yMax = y;
      }
      this.sGrid[0] = 0;
      const du = 1 / (nSamples - 1);
      for (let i = 1; i < nSamples; i++) {
        this.sGrid[i] = this.sGrid[i - 1] + 0.5 * (this.dsDuGrid[i - 1] + this.dsDuGrid[i]) * du;
      }
      this.sTotal = this.sGrid[nSamples - 1];
      this.yMin = yMin;
      this.yMax = yMax;
      this.hStart = this.yGrid[0];
      this.hFinish = this.yGrid[nSamples - 1];
    }

    evalH(u) {
      return Math.max(1.5, this.func(u));
    }

    evalDerivs(u) {
      const du = 1e-4;
      const hm2 = this.evalH(u - 2 * du);
      const hm1 = this.evalH(u - du);
      const h0  = this.evalH(u);
      const hp1 = this.evalH(u + du);
      const hp2 = this.evalH(u + 2 * du);
      const dyDu = (-hp2 + 8 * hp1 - 8 * hm1 + hm2) / (12 * du);
      const d2yDu2 = (-hp2 + 16 * hp1 - 30 * h0 + 16 * hm1 - hm2) / (12 * du * du);
      return [dyDu, d2yDu2];
    }

    uFromS(s) {
      if (s <= 0) return 0;
      if (s >= this.sTotal) return 1;
      let lo = 0, hi = this.nSamples - 1;
      while (hi - lo > 1) {
        const mid = (lo + hi) >> 1;
        if (this.sGrid[mid] <= s) lo = mid;
        else hi = mid;
      }
      const s0 = this.sGrid[lo], s1 = this.sGrid[hi];
      const ds = s1 - s0;
      const t = ds > 1e-15 ? (s - s0) / ds : 0;
      const m0 = ds / this.dsDuGrid[lo];
      const m1 = ds / this.dsDuGrid[hi];
      const t2 = t * t, t3 = t2 * t;
      const h00 = 2 * t3 - 3 * t2 + 1;
      const h10 = t3 - 2 * t2 + t;
      const h01 = -2 * t3 + 3 * t2;
      const h11 = t3 - t2;
      const u = h00 * this.uGrid[lo] + h10 * m0 + h01 * this.uGrid[hi] + h11 * m1;
      return Math.max(0, Math.min(1, u));
    }

    stateAtS(s) {
      const sc = Math.max(0, Math.min(this.sTotal, s));
      const u = this.uFromS(sc);
      const x = this.L * u;
      const y = this.evalH(u);
      const [dyDu, d2yDu2] = this.evalDerivs(u);
      const dsDu = Math.hypot(this.L, dyDu);
      const sinT = dyDu / dsDu;
      const cosT = this.L / dsDu;
      const theta = Math.atan2(sinT, cosT);
      const kappa = (this.L * d2yDu2) / (dsDu ** 3);
      return { x, y, theta, kappa };
    }
  }

  // =========================================================================
  // MESIN FISIKA USAHA & ENERGI (RK4 SUB-STEPPING)
  // =========================================================================
  class CoasterPhysics {
    constructor(track, massa = MASSA_KERETA, v0 = 6.0, mu = 0.03, g = GRAVITASI) {
      this.track = track;
      this.m = massa;
      this.v0 = v0;
      this.mu = Math.max(0, mu);
      this.g = g;
      this.reset();
    }

    reset(track = null, v0 = null, mu = null) {
      if (track) this.track = track;
      if (v0 !== null) this.v0 = v0;
      if (mu !== null) this.mu = Math.max(0, mu);

      this.t = 0;
      this.s = 0;
      this.v = this.v0;
      this.wGesek = 0;
      this.status = "Berjalan";
      this.finished = false;
      this.stopped = false;

      const h0 = this.track.stateAtS(0).y;
      this.em0 = this.m * this.g * h0 + 0.5 * this.m * (this.v0 ** 2);

      this.histT = [];
      this.histEp = [];
      this.histEk = [];
      this.histEm = [];
      this.histW = [];
      this.lastState = null;
      this.recordPoint();
    }

    deriv(s, v, signHint) {
      const { theta, kappa } = this.track.stateAtS(s);
      const sinT = Math.sin(theta);
      const cosT = Math.cos(theta);
      const normal = Math.max(0, this.m * (this.g * cosT + v * v * kappa));
      const aT = -this.g * sinT - this.mu * (normal / this.m) * signHint;
      const dwDt = -this.mu * normal * (signHint !== 0 ? v * signHint : Math.abs(v));
      return [v, aT, dwDt];
    }

    rk4Piece(s, v, w, dt, signHint) {
      const [k1s, k1v, k1w] = this.deriv(s, v, signHint);
      const [k2s, k2v, k2w] = this.deriv(s + 0.5 * dt * k1s, v + 0.5 * dt * k1v, signHint);
      const [k3s, k3v, k3w] = this.deriv(s + 0.5 * dt * k2s, v + 0.5 * dt * k2v, signHint);
      const [k4s, k4v, k4w] = this.deriv(s + dt * k3s, v + dt * k3v, signHint);
      return [
        s + (dt / 6) * (k1s + 2 * k2s + 2 * k3s + k4s),
        v + (dt / 6) * (k1v + 2 * k2v + 2 * k3v + k4v),
        w + (dt / 6) * (k1w + 2 * k2w + 2 * k3w + k4w),
      ];
    }

    substep(dt) {
      if (this.finished || this.stopped || dt <= 0) return;

      let signHint;
      if (Math.abs(this.v) <= V_EPS) {
        const { theta } = this.track.stateAtS(this.s);
        const aGrav = -this.g * Math.sin(theta);
        const aFricMax = this.mu * Math.max(0, this.g * Math.cos(theta));
        if (Math.abs(aGrav) <= aFricMax) {
          this.v = 0;
          this.stopped = true;
          this.status = "Berhenti (Gesekan)";
          return;
        }
        signHint = aGrav > 0 ? 1 : -1;
      } else {
        signHint = this.v > 0 ? 1 : -1;
      }

      const sOld = this.s, vOld = this.v, wOld = this.wGesek;
      const [sNew, vNew, wNew] = this.rk4Piece(sOld, vOld, wOld, dt, signHint);

      if (vOld * vNew < 0 && Math.abs(vOld) > V_EPS) {
        const alpha = Math.abs(vOld) / (Math.abs(vOld) + Math.abs(vNew));
        const dt1 = dt * alpha;
        const dt2 = dt - dt1;
        const [sMid, , wMid] = this.rk4Piece(sOld, vOld, wOld, dt1, signHint);
        this.t += dt1;
        this.s = Math.max(0, Math.min(this.track.sTotal, sMid));
        this.v = 0;
        this.wGesek = Math.min(wOld, wMid);
        if (this.s <= 0) {
          this.stopped = true;
          this.status = "Kembali ke START";
          return;
        }
        if (this.s >= this.track.sTotal) {
          this.finished = true;
          this.status = "FINISH!";
          return;
        }
        this.substep(dt2);
        return;
      }

      if (sNew >= this.track.sTotal) {
        const denom = Math.max(sNew - sOld, 1e-12);
        const alpha = Math.max(0, Math.min(1, (this.track.sTotal - sOld) / denom));
        const dtHit = dt * alpha;
        const [, vHit, wHit] = this.rk4Piece(sOld, vOld, wOld, dtHit, signHint);
        this.t += dtHit;
        this.s = this.track.sTotal;
        this.v = vHit;
        this.wGesek = Math.min(wOld, wHit);
        this.finished = true;
        this.status = "FINISH!";
        return;
      }

      if (sNew <= 0 && signHint < 0) {
        const denom = Math.max(sOld - sNew, 1e-12);
        const alpha = Math.max(0, Math.min(1, sOld / denom));
        const dtHit = dt * alpha;
        const [, , wHit] = this.rk4Piece(sOld, vOld, wOld, dtHit, signHint);
        this.t += dtHit;
        this.s = 0;
        this.v = 0;
        this.wGesek = Math.min(wOld, wHit);
        this.stopped = true;
        this.status = "Kembali ke START";
        return;
      }

      this.t += dt;
      this.s = Math.max(0, Math.min(this.track.sTotal, sNew));
      this.v = vNew;
      this.wGesek = Math.min(wOld, wNew);

      if (this.v < -V_EPS) {
        this.status = "Berbalik Arah";
      } else if (this.v > V_EPS) {
        const { theta } = this.track.stateAtS(this.s);
        const sinT = Math.sin(theta);
        if (sinT > 0.12) this.status = "Menanjak";
        else if (sinT < -0.12) this.status = "Menurun!";
        else this.status = "Berjalan";
      }
    }

    step(dtTotal) {
      if (this.finished || this.stopped) return;
      const nSub = Math.max(1, Math.ceil(dtTotal / MAKS_DT_SUBSTEP));
      const dtSub = dtTotal / nSub;
      for (let i = 0; i < nSub; i++) {
        if (this.finished || this.stopped) break;
        this.substep(dtSub);
      }
      this.recordPoint();
    }

    energiesKj() {
      const { x, y: h, theta, kappa } = this.track.stateAtS(this.s);
      const ep = this.m * this.g * h;
      const ek = 0.5 * this.m * this.v * this.v;
      const em = ep + ek;
      const wLost = Math.abs(this.wGesek);
      return {
        t: this.t,
        s: this.s,
        x, h, v: this.v, theta, kappa,
        epKj: ep / 1000,
        ekKj: ek / 1000,
        emKj: em / 1000,
        em0Kj: this.em0 / 1000,
        wLostKj: wLost / 1000,
      };
    }

    recordPoint() {
      const d = this.energiesKj();
      this.lastState = d;
      this.histT.push(d.t);
      this.histEp.push(d.epKj);
      this.histEk.push(d.ekKj);
      this.histEm.push(d.emKj);
      this.histW.push(d.wLostKj);
    }
  }

  // =========================================================================
  // APLIKASI & RENDERER CANVAS
  // =========================================================================
  const trackCanvas = document.getElementById("trackCanvas");
  const tCtx = trackCanvas.getContext("2d");
  const energyCanvas = document.getElementById("energyCanvas");
  const eCtx = energyCanvas.getContext("2d");
  const barCanvas = document.getElementById("barCanvas");
  const bCtx = barCanvas.getContext("2d");

  const subtitleEl = document.getElementById("subtitleText");
  const slV0 = document.getElementById("slV0");
  const slL  = document.getElementById("slL");
  const slMu = document.getElementById("slMu");
  const valV0 = document.getElementById("valV0");
  const valL  = document.getElementById("valL");
  const valMu = document.getElementById("valMu");
  const btnTrack = document.getElementById("btnTrack");
  const btnPause = document.getElementById("btnPause");
  const btnReset = document.getElementById("btnReset");

  let presetIdx = 0;
  let panjangL = 120.0;
  let v0 = 6.0;
  let mu = 0.03;
  let paused = false;
  let loopWait = 0.0;
  let tAnim = 0.0;
  let energyTMax = 14.0;

  let track = new TrackGeometry(NAMA_PRESET[presetIdx], panjangL);
  let physics = new CoasterPhysics(track, MASSA_KERETA, v0, mu, GRAVITASI);

  const clouds = [
    { x: 0.16, y: 0.24, s: 1.05, spd: 0.011 },
    { x: 0.44, y: 0.15, s: 0.88, spd: 0.008 },
    { x: 0.67, y: 0.22, s: 1.12, spd: 0.013 },
    { x: 0.82, y: 0.34, s: 0.78, spd: 0.009 },
    { x: 0.25, y: 0.39, s: 0.72, spd: 0.007 },
  ];

  const balloons = [
    { x: 0.57, y: 0.22, s: 0.96, spd: 0.0050, ph: 0.0, c1: "#FF6B9D", c2: "#FFE66D" },
    { x: 0.75, y: 0.29, s: 0.82, spd: 0.0038, ph: 1.8, c1: "#9B5DE5", c2: "#00F5D4" },
    { x: 0.33, y: 0.28, s: 0.70, spd: 0.0044, ph: 3.3, c1: "#FF9F1C", c2: "#FFFFFF" },
  ];

  function updateSubtitle() {
    subtitleEl.textContent =
      `Lintasan: ${track.nama}   |   Massa m = ${physics.m.toFixed(0)} kg   |   ` +
      `v₀ = ${v0.toFixed(1)} m/s   |   L = ${panjangL.toFixed(0)} m   |   ` +
      `μ = ${mu.toFixed(3)}   |   g = ${physics.g.toFixed(2)} m/s²`;
  }

  function resetSimulation(rebuildTrack = false) {
    if (rebuildTrack) {
      track = new TrackGeometry(NAMA_PRESET[presetIdx], panjangL);
    }
    physics.reset(track, v0, mu);
    loopWait = 0;
    energyTMax = Math.max(12.0, Math.round(panjangL / 9.0));
    updateSubtitle();
  }

  function computeLimits(W, H) {
    const aspect = W / H;
    const yLow = -5.5;
    const minYHigh = Math.max(44.0, track.yMax + 17.5);
    const ySpanBase = minYHigh - yLow;
    const xPad = Math.max(12.0, 0.09 * panjangL);
    const xSpanNeeded = panjangL + 2 * xPad;
    const xSpanFromY = ySpanBase * aspect;

    let xMin, xMax, yMax;
    if (xSpanNeeded >= xSpanFromY) {
      xMin = -xPad;
      xMax = panjangL + xPad;
      yMax = yLow + xSpanNeeded / aspect;
    } else {
      const extra = 0.5 * (xSpanFromY - xSpanNeeded);
      xMin = -xPad - extra;
      xMax = panjangL + xPad + extra;
      yMax = minYHigh;
    }
    return { xMin, xMax, yLow, yMax };
  }

  function drawTrackScene() {
    const W = trackCanvas.width;
    const H = trackCanvas.height;
    const ctx = tCtx;
    const { xMin, xMax, yLow, yMax } = computeLimits(W, H);
    const scaleX = W / (xMax - xMin);
    const scaleY = H / (yMax - yLow);
    const wx = (x) => (x - xMin) * scaleX;
    const wy = (y) => H - (y - yLow) * scaleY;
    const carScale = Math.max(0.78, Math.min(1.38, panjangL / 120.0));

    // 1. Gradasi langit
    const skyGrad = ctx.createLinearGradient(0, 0, 0, H);
    skyGrad.addColorStop(0.0, "#4CB5F5");
    skyGrad.addColorStop(0.45, "#85D6FA");
    skyGrad.addColorStop(0.78, "#C8EEFF");
    skyGrad.addColorStop(1.0, "#FFF6DC");
    ctx.fillStyle = skyGrad;
    ctx.fillRect(0, 0, W, H);

    // 2. Matahari ceria
    const sunX = W * 0.905, sunY = H * 0.185, sunR = H * 0.088;
    ctx.save();
    ctx.strokeStyle = "rgba(255, 209, 102, 0.88)";
    ctx.lineWidth = 4.5;
    ctx.lineCap = "round";
    for (let k = 0; k < 12; k++) {
      const ang = (k * 30) * Math.PI / 180;
      ctx.beginPath();
      ctx.moveTo(sunX + Math.cos(ang) * sunR * 1.15, sunY + Math.sin(ang) * sunR * 1.15);
      ctx.lineTo(sunX + Math.cos(ang) * sunR * 1.65, sunY + Math.sin(ang) * sunR * 1.65);
      ctx.stroke();
    }
    ctx.fillStyle = "rgba(255, 243, 176, 0.45)";
    ctx.beginPath();
    ctx.arc(sunX, sunY, sunR * 1.25, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "#FFD43B";
    ctx.strokeStyle = "#FFA94D";
    ctx.lineWidth = 2.2;
    ctx.beginPath();
    ctx.arc(sunX, sunY, sunR, 0, Math.PI * 2);
    ctx.fill();
    ctx.stroke();
    // Wajah matahari
    ctx.fillStyle = "#5C3D2E";
    ctx.beginPath(); ctx.arc(sunX - sunR * 0.30, sunY - sunR * 0.12, sunR * 0.10, 0, Math.PI * 2); ctx.fill();
    ctx.beginPath(); ctx.arc(sunX + sunR * 0.30, sunY - sunR * 0.12, sunR * 0.10, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = "rgba(255, 143, 163, 0.78)";
    ctx.beginPath(); ctx.ellipse(sunX - sunR * 0.48, sunY + sunR * 0.12, sunR * 0.16, sunR * 0.10, 0, 0, Math.PI * 2); ctx.fill();
    ctx.beginPath(); ctx.ellipse(sunX + sunR * 0.48, sunY + sunR * 0.12, sunR * 0.16, sunR * 0.10, 0, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = "#7A4419";
    ctx.lineWidth = 2.2;
    ctx.beginPath();
    ctx.arc(sunX, sunY + sunR * 0.08, sunR * 0.28, 0.2 * Math.PI, 0.8 * Math.PI);
    ctx.stroke();
    ctx.restore();

    // 3. Awan lembut
    ctx.fillStyle = "rgba(255, 255, 255, 0.88)";
    for (const c of clouds) {
      const cx = c.x * W, cy = c.y * H, s = c.s;
      ctx.beginPath(); ctx.ellipse(cx - 0.022 * W * s, cy, 0.021 * W * s, 0.023 * H * s, 0, 0, Math.PI * 2); ctx.fill();
      ctx.beginPath(); ctx.ellipse(cx, cy - 0.018 * H * s, 0.025 * W * s, 0.030 * H * s, 0, 0, Math.PI * 2); ctx.fill();
      ctx.beginPath(); ctx.ellipse(cx + 0.025 * W * s, cy - 0.002 * H * s, 0.022 * W * s, 0.024 * H * s, 0, 0, Math.PI * 2); ctx.fill();
      ctx.beginPath(); ctx.ellipse(cx + 0.002 * W * s, cy + 0.010 * H * s, 0.036 * W * s, 0.018 * H * s, 0, 0, Math.PI * 2); ctx.fill();
    }

    // 4. Balon udara
    for (const b of balloons) {
      const bx = b.x * W;
      const by = (b.y + 0.018 * Math.sin(0.9 * tAnim + b.ph)) * H;
      const s = b.s;
      const rx = 0.013 * W * s, ry = 0.048 * H * s;
      ctx.strokeStyle = "#7B5E57";
      ctx.lineWidth = 1.4;
      ctx.beginPath();
      ctx.moveTo(bx - rx * 0.3, by + ry * 0.85);
      ctx.lineTo(bx - rx * 0.25, by + ry * 1.15);
      ctx.moveTo(bx + rx * 0.3, by + ry * 0.85);
      ctx.lineTo(bx + rx * 0.25, by + ry * 1.15);
      ctx.stroke();

      ctx.fillStyle = b.c1;
      ctx.strokeStyle = "#FFFFFF";
      ctx.lineWidth = 1.3;
      ctx.beginPath();
      ctx.ellipse(bx, by, rx, ry, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = b.c2;
      ctx.beginPath();
      ctx.ellipse(bx, by, rx * 0.42, ry * 0.96, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#D4A373";
      ctx.strokeStyle = "#8D6E63";
      ctx.lineWidth = 1.1;
      ctx.fillRect(bx - rx * 0.38, by + ry * 1.12, rx * 0.76, ry * 0.32);
      ctx.strokeRect(bx - rx * 0.38, by + ry * 1.12, rx * 0.76, ry * 0.32);
    }

    // 5. Bukit berlapis & rumput
    const drawHill = (color, stroke, fn) => {
      ctx.beginPath();
      ctx.moveTo(0, H);
      for (let i = 0; i <= 180; i++) {
        const t = i / 180;
        const x = xMin + t * (xMax - xMin);
        ctx.lineTo(wx(x), wy(fn(t)));
      }
      ctx.lineTo(W, H);
      ctx.closePath();
      ctx.fillStyle = color;
      ctx.fill();
      if (stroke) {
        ctx.strokeStyle = stroke;
        ctx.lineWidth = 1.8;
        ctx.stroke();
      }
    };
    drawHill("#A8E6CF", null, (t) => 4.2 + 5.6 * (Math.sin(Math.PI * (1.7 * t + 0.12)) ** 2) + 2.8 * (Math.sin(Math.PI * (2.6 * t + 0.55)) ** 2));
    drawHill("#7AE582", null, (t) => 1.6 + 4.2 * (Math.sin(Math.PI * (2.2 * t + 0.4)) ** 2) + 1.8 * Math.cos(2.0 * Math.PI * t) ** 2);
    drawHill("#52B788", "#40916C", (t) => 1.15 * Math.sin(2.5 * Math.PI * t + 0.3) + 0.55 * Math.cos(4.0 * Math.PI * t));

    // Pohon-pohon imut
    const treeFracs = [0.03, 0.09, 0.18, 0.29, 0.41, 0.53, 0.65, 0.77, 0.87, 0.95];
    const treeCols = ["#2D6A4F", "#40916C", "#52B788", "#74C69D"];
    treeFracs.forEach((frac, idx) => {
      const tx = xMin + frac * (xMax - xMin);
      const ty = 1.15 * Math.sin(2.5 * Math.PI * frac + 0.3) + 0.55 * Math.cos(4.0 * Math.PI * frac);
      const ts = (0.9 + (idx % 3) * 0.14) * carScale;
      const cx = wx(tx), cy = wy(ty);
      ctx.fillStyle = "#8D5524";
      ctx.fillRect(cx - 0.29 * ts * scaleX, cy - 2.6 * ts * scaleY, 0.58 * ts * scaleX, 3.2 * ts * scaleY);
      ctx.fillStyle = treeCols[idx % treeCols.length];
      ctx.strokeStyle = "#1B4332";
      ctx.lineWidth = 1.1;
      if (idx % 3 === 0) {
        const drawTri = (yb, yt, hw, col) => {
          ctx.fillStyle = col;
          ctx.beginPath();
          ctx.moveTo(cx - hw * scaleX, wy(ty + yb));
          ctx.lineTo(cx + hw * scaleX, wy(ty + yb));
          ctx.lineTo(cx, wy(ty + yt));
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
        };
        drawTri(1.3 * ts, 4.4 * ts, 1.7 * ts, treeCols[idx % treeCols.length]);
        drawTri(2.8 * ts, 5.5 * ts, 1.25 * ts, "#52B788");
      } else {
        ctx.beginPath();
        ctx.arc(cx, wy(ty + 3.8 * ts), 1.55 * ts * scaleX, 0, Math.PI * 2);
        ctx.fill(); ctx.stroke();
        ctx.fillStyle = "#74C69D";
        ctx.beginPath();
        ctx.arc(cx + 0.72 * ts * scaleX, wy(ty + 3.45 * ts), 1.02 * ts * scaleX, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#FF6B9D";
        ctx.beginPath();
        ctx.arc(cx - 0.45 * ts * scaleX, wy(ty + 4.05 * ts), 0.22 * ts * scaleX, 0, Math.PI * 2);
        ctx.fill();
      }
    });

    // 6. Tiang penyangga warna-warni
    const pillarColors = ["#FF6B9D", "#FF9F1C", "#FFD166", "#06D6A0", "#4CC9F0", "#9B5DE5"];
    const nPillars = Math.max(8, Math.round(panjangL / 11.5));
    for (let i = 0; i < nPillars; i++) {
      const pu = 0.02 + (0.96 * i) / (nPillars - 1);
      const px = pu * panjangL;
      const py = track.evalH(pu);
      if (i < nPillars - 1) {
        const puN = 0.02 + (0.96 * (i + 1)) / (nPillars - 1);
        const pxN = puN * panjangL;
        const pyN = track.evalH(puN);
        const yMid = Math.min(py, pyN) * 0.48;
        if (yMid > 2.2) {
          ctx.strokeStyle = "rgba(255,255,255,0.45)";
          ctx.lineWidth = 1.6;
          ctx.beginPath();
          ctx.moveTo(wx(px), wy(yMid)); ctx.lineTo(wx(pxN), wy(0));
          ctx.moveTo(wx(px), wy(0)); ctx.lineTo(wx(pxN), wy(yMid));
          ctx.stroke();
        }
      }
      ctx.strokeStyle = pillarColors[i % pillarColors.length];
      ctx.lineWidth = 6.5;
      ctx.beginPath();
      ctx.moveTo(wx(px), wy(yLow));
      ctx.lineTo(wx(px), wy(py - 0.15));
      ctx.stroke();

      ctx.strokeStyle = "rgba(255,255,255,0.55)";
      ctx.lineWidth = 1.6;
      ctx.beginPath();
      ctx.moveTo(wx(px - 0.15), wy(yLow));
      ctx.lineTo(wx(px - 0.15), wy(py - 0.15));
      ctx.stroke();

      ctx.fillStyle = "#8D99AE";
      ctx.strokeStyle = "#4A4E69";
      ctx.lineWidth = 1;
      ctx.fillRect(wx(px - 1.05), wy(yLow + 1.2), 2.1 * scaleX, 1.2 * scaleY);
      ctx.strokeRect(wx(px - 1.05), wy(yLow + 1.2), 2.1 * scaleX, 1.2 * scaleY);
    }

    // 7. Rel utama gradasi pelangi
    const pts = [];
    for (let i = 0; i < TITIK_VISUAL_REL; i++) {
      const u = i / (TITIK_VISUAL_REL - 1);
      pts.push({ x: u * panjangL, y: track.evalH(u) });
    }

    // Bayangan bawah rel
    ctx.strokeStyle = "rgba(58, 80, 107, 0.55)";
    ctx.lineWidth = 9.5;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.beginPath();
    pts.forEach((p, i) => (i === 0 ? ctx.moveTo(wx(p.x), wy(p.y - 0.55)) : ctx.lineTo(wx(p.x), wy(p.y - 0.55))));
    ctx.stroke();

    // Bantalan rel
    ctx.strokeStyle = "rgba(255, 255, 255, 0.85)";
    ctx.lineWidth = 2.4;
    const stepTie = Math.max(3, Math.floor(pts.length / 58));
    for (let i = 0; i < pts.length - 1; i += stepTie) {
      const dx = pts[i + 1].x - pts[i].x;
      const dy = pts[i + 1].y - pts[i].y;
      const ang = Math.atan2(dy, dx);
      const nx = -Math.sin(ang), ny = Math.cos(ang);
      ctx.beginPath();
      ctx.moveTo(wx(pts[i].x), wy(pts[i].y));
      ctx.lineTo(wx(pts[i].x - nx * 0.72), wy(pts[i].y - ny * 0.72));
      ctx.stroke();
    }

    // Rel pelangi
    const railGrad = ctx.createLinearGradient(wx(0), 0, wx(panjangL), 0);
    railGrad.addColorStop(0.00, "#FF4D6D");
    railGrad.addColorStop(0.18, "#FF9F1C");
    railGrad.addColorStop(0.35, "#FFE66D");
    railGrad.addColorStop(0.52, "#06D6A0");
    railGrad.addColorStop(0.70, "#4CC9F0");
    railGrad.addColorStop(0.86, "#9B5DE5");
    railGrad.addColorStop(1.00, "#FF6B9D");
    ctx.strokeStyle = railGrad;
    ctx.lineWidth = 8;
    ctx.beginPath();
    pts.forEach((p, i) => (i === 0 ? ctx.moveTo(wx(p.x), wy(p.y)) : ctx.lineTo(wx(p.x), wy(p.y))));
    ctx.stroke();

    // Kilau atas rel
    ctx.strokeStyle = "rgba(255,255,255,0.72)";
    ctx.lineWidth = 1.8;
    ctx.beginPath();
    pts.forEach((p, i) => (i === 0 ? ctx.moveTo(wx(p.x), wy(p.y + 0.14)) : ctx.lineTo(wx(p.x), wy(p.y + 0.14))));
    ctx.stroke();

    // 8. Bendera START & FINISH
    const sx = 0, sy = track.hStart;
    ctx.strokeStyle = "#2B2D42";
    ctx.lineWidth = 3;
    ctx.beginPath(); ctx.moveTo(wx(sx), wy(sy)); ctx.lineTo(wx(sx), wy(sy + 3.8 * carScale)); ctx.stroke();
    ctx.fillStyle = "#06D6A0"; ctx.strokeStyle = "#048A67"; ctx.lineWidth = 1.8;
    ctx.beginPath();
    ctx.moveTo(wx(sx), wy(sy + 3.8 * carScale));
    ctx.lineTo(wx(sx), wy(sy + 2.1 * carScale));
    ctx.lineTo(wx(sx - 3.3 * carScale), wy(sy + 2.95 * carScale));
    ctx.closePath(); ctx.fill(); ctx.stroke();
    drawBadge(ctx, wx(sx - 1.4 * carScale), wy(sy - 3.0 * carScale), "START", "#06D6A0", "#048A67");

    const fx = panjangL, fy = track.hFinish;
    ctx.strokeStyle = "#2B2D42"; ctx.lineWidth = 3;
    ctx.beginPath(); ctx.moveTo(wx(fx), wy(fy)); ctx.lineTo(wx(fx), wy(fy + 4.4 * carScale)); ctx.stroke();
    const cw = 0.95 * carScale * scaleX, ch = 0.72 * carScale * scaleY;
    for (let r = 0; r < 2; r++) {
      for (let c = 0; c < 3; c++) {
        ctx.fillStyle = (r + c) % 2 === 0 ? "#2B2D42" : "#FFFFFF";
        ctx.fillRect(wx(fx) + c * cw, wy(fy + 4.4 * carScale) + r * ch, cw, ch);
        ctx.strokeStyle = "#2B2D42"; ctx.lineWidth = 0.8;
        ctx.strokeRect(wx(fx) + c * cw, wy(fy + 4.4 * carScale) + r * ch, cw, ch);
      }
    }
    drawBadge(ctx, wx(fx + 1.4 * carScale), wy(fy - 3.0 * carScale), "FINISH", "#FF4D6D", "#C9184A");

    // 9. Kereta 3 gerbong lucu
    const d = physics.lastState || physics.energiesKj();
    const carColors = ["#FF6B9D", "#FFD166", "#4CC9F0"];
    const trimColors = ["#FF3D7F", "#F4A261", "#0096C7"];
    const headColors = ["#FFE0BD", "#FCD5CE", "#F1C27D"];
    const hatColors  = ["#8338EC", "#06D6A0", "#EF476F"];
    const spacing = 4.95 * carScale;
    const states = [];
    for (let i = 0; i < 3; i++) {
      states.push(track.stateAtS(Math.max(0, Math.min(track.sTotal, d.s - i * spacing))));
    }

    // Gambar dari belakang ke depan
    for (let i = 2; i >= 0; i--) {
      const st = states[i];
      if (i > 0) {
        const pst = states[i - 1];
        const hx1 = pst.x - Math.sin(pst.theta) * 1.60 * carScale;
        const hy1 = pst.y + Math.cos(pst.theta) * 1.60 * carScale;
        const hx2 = st.x - Math.sin(st.theta) * 1.60 * carScale;
        const hy2 = st.y + Math.cos(st.theta) * 1.60 * carScale;
        ctx.strokeStyle = "#4A4E69";
        ctx.lineWidth = 4.2;
        ctx.lineCap = "round";
        ctx.beginPath(); ctx.moveTo(wx(hx1), wy(hy1)); ctx.lineTo(wx(hx2), wy(hy2)); ctx.stroke();
      }

      const nx = -Math.sin(st.theta), ny = Math.cos(st.theta);
      const tx = st.x + nx * 0.72 * carScale;
      const ty = st.y + ny * 0.72 * carScale;

      ctx.save();
      ctx.translate(wx(tx), wy(ty));
      ctx.rotate(-st.theta);
      ctx.scale(carScale * scaleX, -carScale * scaleY);

      // Penumpang imut
      ctx.fillStyle = hatColors[i];
      ctx.strokeStyle = "#FFFFFF";
      ctx.lineWidth = 0.08;
      ctx.fillRect(-0.68, 1.92, 1.36, 0.78);
      ctx.strokeRect(-0.68, 1.92, 1.36, 0.78);

      // Kepala penumpang
      ctx.fillStyle = headColors[i];
      ctx.strokeStyle = "#5C4033";
      ctx.lineWidth = 0.08;
      ctx.beginPath(); ctx.arc(0, 3.00, 0.68, 0, Math.PI * 2); ctx.fill(); ctx.stroke();

      // Rambut/topi
      ctx.fillStyle = hatColors[(i + 1) % 3];
      ctx.beginPath(); ctx.arc(0, 3.12, 0.70, 0, Math.PI); ctx.closePath(); ctx.fill();

      // Mata & senyum penumpang
      ctx.fillStyle = "#2B2D42";
      ctx.beginPath(); ctx.arc(-0.20, 2.98, 0.09, 0, Math.PI * 2); ctx.fill();
      ctx.beginPath(); ctx.arc(0.20, 2.98, 0.09, 0, Math.PI * 2); ctx.fill();
      ctx.strokeStyle = "#6D3B47"; ctx.lineWidth = 0.1;
      ctx.beginPath(); ctx.arc(0, 2.86, 0.18, 1.15 * Math.PI, 1.85 * Math.PI); ctx.stroke();

      // Badan gerbong
      ctx.fillStyle = carColors[i];
      ctx.strokeStyle = trimColors[i];
      ctx.lineWidth = 0.16;
      roundRect(ctx, -1.95, 0.52, 3.9, 1.75, 0.55);
      ctx.fill(); ctx.stroke();

      ctx.fillStyle = "rgba(255,255,255,0.55)";
      ctx.fillRect(-1.85, 0.98, 3.7, 0.36);

      if (i === 0) {
        // Wajah gerbong depan
        const drawEye = (ex, ey) => {
          ctx.fillStyle = "#FFFFFF"; ctx.strokeStyle = "#2B2D42"; ctx.lineWidth = 0.07;
          ctx.beginPath(); ctx.arc(ex, ey, 0.26, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
          ctx.fillStyle = "#2B2D42";
          ctx.beginPath(); ctx.arc(ex + 0.08, ey, 0.13, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = "#FFFFFF";
          ctx.beginPath(); ctx.arc(ex + 0.13, ey + 0.06, 0.052, 0, Math.PI * 2); ctx.fill();
        };
        drawEye(1.22, 1.62);
        drawEye(0.46, 1.62);
        ctx.fillStyle = "rgba(255,77,109,0.68)";
        ctx.beginPath(); ctx.ellipse(1.48, 1.22, 0.20, 0.11, 0, 0, Math.PI * 2); ctx.fill();
        ctx.beginPath(); ctx.ellipse(0.20, 1.22, 0.20, 0.11, 0, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = "#6D1A36"; ctx.lineWidth = 0.13;
        ctx.beginPath(); ctx.arc(0.84, 1.26, 0.20, 1.15 * Math.PI, 1.85 * Math.PI); ctx.stroke();

        // Bendera kecil
        ctx.fillStyle = "#6C757D"; ctx.strokeStyle = "#343A40"; ctx.lineWidth = 0.06;
        ctx.fillRect(-1.80, 2.15, 0.14, 1.95); ctx.strokeRect(-1.80, 2.15, 0.14, 1.95);
        const wave = 0.22 * Math.sin(10 * tAnim);
        ctx.fillStyle = "#FFBE0B"; ctx.strokeStyle = "#FB5607"; ctx.lineWidth = 0.09;
        ctx.beginPath();
        ctx.moveTo(-1.74, 4.05);
        ctx.lineTo(-1.74, 3.15);
        ctx.lineTo(-3.18, 3.60 + wave);
        ctx.closePath(); ctx.fill(); ctx.stroke();
      } else {
        ctx.fillStyle = "#FFFFFF"; ctx.strokeStyle = trimColors[i]; ctx.lineWidth = 0.08;
        ctx.beginPath(); ctx.arc(0, 1.48, 0.25, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      }

      // Roda
      for (const wxLocal of [-1.1, 1.1]) {
        ctx.fillStyle = "#2B2D42"; ctx.strokeStyle = "#EDF2F4"; ctx.lineWidth = 0.1;
        ctx.beginPath(); ctx.arc(wxLocal, 0.0, 0.62, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        ctx.fillStyle = "#FFD166";
        ctx.beginPath(); ctx.arc(wxLocal, 0.0, 0.22, 0, Math.PI * 2); ctx.fill();
      }
      ctx.restore();
    }

    // 10. Kartu HUD ringkas 2 baris
    const status = paused ? "Pause" : physics.status;
    ctx.save();
    ctx.fillStyle = "rgba(250, 253, 255, 0.95)";
    ctx.strokeStyle = "#4CC9F0";
    ctx.lineWidth = 2.2;
    roundRect(ctx, 16, 12, 540, 56, 10);
    ctx.fill(); ctx.stroke();
    ctx.fillStyle = "#12304D";
    ctx.font = "bold 14.5px 'Consolas', 'Courier New', monospace";
    ctx.textBaseline = "top";
    ctx.fillText(
      `t=${d.t.toFixed(2).padStart(5)}s  v=${Math.abs(d.v).toFixed(2).padStart(5)} m/s  h=${d.h.toFixed(2).padStart(5)}m  [${status}]`,
      28, 21
    );
    ctx.fillText(
      `Ep=${d.epKj.toFixed(2).padStart(6)}  Ek=${d.ekKj.toFixed(2).padStart(6)}  Em=${d.emKj.toFixed(2).padStart(6)}  |W|=${d.wLostKj.toFixed(2).padStart(5)} kJ`,
      28, 43
    );
    ctx.restore();
  }

  function roundRect(ctx, x, y, w, h, r) {
    ctx.beginPath();
    ctx.moveTo(x + r, y);
    ctx.lineTo(x + w - r, y);
    ctx.quadraticCurveTo(x + w, y, x + w, y + r);
    ctx.lineTo(x + w, y + h - r);
    ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
    ctx.lineTo(x + r, y + h);
    ctx.quadraticCurveTo(x, y + h, x, y + h - r);
    ctx.lineTo(x, y + r);
    ctx.quadraticCurveTo(x, y, x + r, y);
    ctx.closePath();
  }

  function drawBadge(ctx, cx, cy, text, bg, border) {
    ctx.save();
    ctx.font = "bold 12px 'Segoe UI', sans-serif";
    const tw = ctx.measureText(text).width;
    const bw = tw + 16, bh = 22;
    ctx.fillStyle = bg; ctx.strokeStyle = border; ctx.lineWidth = 1.6;
    roundRect(ctx, cx - bw / 2, cy - bh / 2, bw, bh, 6);
    ctx.fill(); ctx.stroke();
    ctx.fillStyle = "#FFFFFF";
    ctx.textAlign = "center"; ctx.textBaseline = "middle";
    ctx.fillText(text, cx, cy + 0.5);
    ctx.restore();
  }

  function drawEnergyGraph() {
    const W = energyCanvas.width, H = energyCanvas.height;
    const ctx = eCtx;
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = "#FFFFFF";
    ctx.fillRect(0, 0, W, H);

    const pad = { l: 54, r: 16, t: 30, b: 32 };
    const pw = W - pad.l - pad.r;
    const ph = H - pad.t - pad.b;

    const d = physics.lastState || physics.energiesKj();
    const ht = physics.histT;
    if (ht[ht.length - 1] > energyTMax * 0.96) {
      energyTMax = Math.max(energyTMax * 1.6, ht[ht.length - 1] * 1.35);
    }
    const eMax = Math.max(10, d.em0Kj * 1.4);

    // Judul
    ctx.fillStyle = "#12304D";
    ctx.font = "bold 14px 'Segoe UI', sans-serif";
    ctx.textAlign = "center";
    ctx.fillText("Grafik Energi terhadap Waktu", W / 2, 18);

    // Grid
    ctx.strokeStyle = "rgba(141, 169, 196, 0.38)";
    ctx.setLineDash([4, 4]);
    ctx.lineWidth = 1;
    for (let i = 0; i <= 4; i++) {
      const y = pad.t + (ph * i) / 4;
      ctx.beginPath(); ctx.moveTo(pad.l, y); ctx.lineTo(pad.l + pw, y); ctx.stroke();
      ctx.fillStyle = "#2A4D69";
      ctx.font = "11px 'Segoe UI', sans-serif";
      ctx.textAlign = "right";
      ctx.fillText(((eMax * (4 - i)) / 4).toFixed(0), pad.l - 7, y + 4);
    }
    for (let i = 0; i <= 5; i++) {
      const x = pad.l + (pw * i) / 5;
      ctx.beginPath(); ctx.moveTo(x, pad.t); ctx.lineTo(x, pad.t + ph); ctx.stroke();
      ctx.fillStyle = "#2A4D69";
      ctx.textAlign = "center";
      ctx.fillText(((energyTMax * i) / 5).toFixed(1), x, pad.t + ph + 15);
    }
    ctx.setLineDash([]);

    // Label sumbu
    ctx.fillStyle = "#1D3557";
    ctx.font = "bold 11.5px 'Segoe UI', sans-serif";
    ctx.fillText("Waktu t (s)", pad.l + pw / 2, H - 4);
    ctx.save();
    ctx.translate(14, pad.t + ph / 2);
    ctx.rotate(-Math.PI / 2);
    ctx.fillText("Energi (kJ)", 0, 0);
    ctx.restore();

    const sx = (t) => pad.l + (t / energyTMax) * pw;
    const sy = (e) => pad.t + ph - (e / eMax) * ph;

    // Garis Em0 putus-putus
    ctx.strokeStyle = "#6C757D";
    ctx.setLineDash([6, 4]);
    ctx.lineWidth = 1.8;
    ctx.beginPath();
    ctx.moveTo(pad.l, sy(d.em0Kj));
    ctx.lineTo(pad.l + pw, sy(d.em0Kj));
    ctx.stroke();
    ctx.setLineDash([]);

    const plotSeries = (arr, color, lw) => {
      ctx.strokeStyle = color;
      ctx.lineWidth = lw;
      ctx.beginPath();
      for (let i = 0; i < ht.length; i++) {
        const px = sx(ht[i]), py = sy(arr[i]);
        if (i === 0) ctx.moveTo(px, py);
        else ctx.lineTo(px, py);
      }
      ctx.stroke();
    };
    plotSeries(physics.histEp, "#06D6A0", 2.4);
    plotSeries(physics.histEk, "#FF6B9D", 2.4);
    plotSeries(physics.histEm, "#3A86FF", 2.6);

    // Bingkai sumbu
    ctx.strokeStyle = "#8ECAE6";
    ctx.lineWidth = 1.4;
    ctx.strokeRect(pad.l, pad.t, pw, ph);

    // Legenda ringkas
    const items = [
      { lbl: "Em₀", col: "#6C757D", dash: true },
      { lbl: "Ep", col: "#06D6A0" },
      { lbl: "Ek", col: "#FF6B9D" },
      { lbl: "Em", col: "#3A86FF" },
    ];
    let lx = pad.l + pw / 2 - 125;
    const ly = pad.t + 12;
    ctx.font = "bold 11px 'Segoe UI', sans-serif";
    ctx.textAlign = "left";
    for (const it of items) {
      ctx.strokeStyle = it.col;
      ctx.lineWidth = 2.4;
      ctx.setLineDash(it.dash ? [4, 3] : []);
      ctx.beginPath(); ctx.moveTo(lx, ly); ctx.lineTo(lx + 18, ly); ctx.stroke();
      ctx.setLineDash([]);
      ctx.fillStyle = "#1D3557";
      ctx.fillText(it.lbl, lx + 23, ly + 4);
      lx += 62;
    }
  }

  function drawBarGraph() {
    const W = barCanvas.width, H = barCanvas.height;
    const ctx = bCtx;
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = "#FFFFFF";
    ctx.fillRect(0, 0, W, H);

    const pad = { l: 48, r: 14, t: 30, b: 30 };
    const pw = W - pad.l - pad.r;
    const ph = H - pad.t - pad.b;

    const d = physics.lastState || physics.energiesKj();
    const vals = [d.epKj, d.ekKj, d.emKj, d.wLostKj];
    const labels = ["Ep", "Ek", "Em", "|W_gesek|"];
    const colors = ["#06D6A0", "#FF6B9D", "#3A86FF", "#FF9F1C"];
    const yMax = Math.max(10, d.em0Kj * 1.32, ...vals) * 1.05;

    ctx.fillStyle = "#12304D";
    ctx.font = "bold 14px 'Segoe UI', sans-serif";
    ctx.textAlign = "center";
    ctx.fillText("Diagram Batang Energi Live", W / 2, 18);

    // Grid horizontal
    ctx.strokeStyle = "rgba(141, 169, 196, 0.38)";
    ctx.setLineDash([4, 4]);
    ctx.lineWidth = 1;
    for (let i = 0; i <= 4; i++) {
      const y = pad.t + (ph * i) / 4;
      ctx.beginPath(); ctx.moveTo(pad.l, y); ctx.lineTo(pad.l + pw, y); ctx.stroke();
      ctx.fillStyle = "#2A4D69";
      ctx.font = "11px 'Segoe UI', sans-serif";
      ctx.textAlign = "right";
      ctx.fillText(((yMax * (4 - i)) / 4).toFixed(0), pad.l - 6, y + 4);
    }
    ctx.setLineDash([]);

    const slot = pw / vals.length;
    const bw = slot * 0.6;
    for (let i = 0; i < vals.length; i++) {
      const bh = Math.max(0, (vals[i] / yMax) * ph);
      const bx = pad.l + i * slot + (slot - bw) / 2;
      const by = pad.t + ph - bh;
      ctx.fillStyle = colors[i];
      ctx.fillRect(bx, by, bw, bh);
      ctx.strokeStyle = "#FFFFFF";
      ctx.lineWidth = 1.2;
      ctx.strokeRect(bx, by, bw, bh);

      ctx.fillStyle = "#1D3557";
      ctx.font = "bold 11px 'Segoe UI', sans-serif";
      ctx.textAlign = "center";
      ctx.fillText(`${vals[i].toFixed(1)} kJ`, bx + bw / 2, by - 5);
      ctx.fillText(labels[i], bx + bw / 2, pad.t + ph + 16);
    }

    ctx.strokeStyle = "#8ECAE6";
    ctx.lineWidth = 1.4;
    ctx.strokeRect(pad.l, pad.t, pw, ph);
  }

  // =========================================================================
  // EVENT LISTENER & LOOP ANIMASI
  // =========================================================================
  slV0.addEventListener("input", () => {
    v0 = parseFloat(slV0.value);
    valV0.textContent = v0.toFixed(1);
    resetSimulation(false);
  });
  slL.addEventListener("input", () => {
    panjangL = parseFloat(slL.value);
    valL.textContent = panjangL.toFixed(0);
    resetSimulation(true);
  });
  slMu.addEventListener("input", () => {
    mu = parseFloat(slMu.value);
    valMu.textContent = mu.toFixed(3);
    resetSimulation(false);
  });
  btnTrack.addEventListener("click", () => {
    presetIdx = (presetIdx + 1) % NAMA_PRESET.length;
    resetSimulation(true);
  });
  btnPause.addEventListener("click", () => {
    paused = !paused;
    btnPause.textContent = paused ? "Lanjut" : "Pause";
    btnPause.style.background = paused ? "#FF9F1C" : "#06D6A0";
  });
  btnReset.addEventListener("click", () => {
    paused = false;
    btnPause.textContent = "Pause";
    btnPause.style.background = "#06D6A0";
    resetSimulation(false);
  });

  updateSubtitle();

  let lastTime = performance.now();
  function loop(now) {
    const dt = Math.min(0.05, Math.max(0.001, (now - lastTime) / 1000));
    lastTime = now;

    if (!paused) {
      tAnim += dt;
      for (const c of clouds) {
        c.x += c.spd * dt;
        if (c.x > 1.12) c.x = -0.12;
      }
      for (const b of balloons) {
        b.x += b.spd * dt;
        if (b.x > 1.09) b.x = -0.09;
      }
      if (physics.finished || physics.stopped) {
        loopWait += dt;
        if (loopWait >= JEDA_LOOP_DETIK) {
          resetSimulation(false);
        }
      } else {
        physics.step(dt);
      }
    }

    drawTrackScene();
    drawEnergyGraph();
    drawBarGraph();
    requestAnimationFrame(loop);
  }
  requestAnimationFrame(loop);
})();
</script>
</body>
</html>
