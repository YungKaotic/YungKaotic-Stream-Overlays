<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=1282, initial-scale=1.0" />
  <title>Yung Kaotic // T2DG — Game Source Overlay (Lightstream 1282×721)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:ital,wght@0,600;0,700;1,700&family=Orbitron:wght@700;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      --obsidian: #05080f;
      --navy: #0b1322;
      --navy-panel: rgba(7, 13, 24, 0.94);
      --cyan: #38bdf8;
      --cyan-bright: #7dd3fc;
      --electric: #00e5ff;
      --white: #f8fafc;
      --silver: #cbd5e1;
      --loop: 10s;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: transparent !important;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Chakra Petch', 'Arial Narrow', sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    /* Native 1282x721 Stage — auto-scales cleanly to match any Lightstream Game Source layer */
    #stage {
      position: relative;
      z-index: 2;
      width: 1282px;
      height: 721px;
      overflow: hidden;
      background: transparent;
      transform-origin: center center;
      flex-shrink: 0;
      pointer-events: none;
      user-select: none;
    }

    /* Transparent 30 FPS Canvas for Perimeter Frame, Pulsating Glow & Bouncing Edge Lightning */
    #fx-canvas {
      position: absolute;
      inset: 0;
      width: 1282px;
      height: 721px;
      display: block;
      background: transparent;
    }

    /* Minimal mode toggle (?minimal=1 or exported with Notches OFF) */
    body.minimal .top-notch,
    body.minimal .bottom-notch {
      display: none !important;
    }

    /* =========================================================================
       TOP-CENTER COMPACT BRANDING NOTCH (Flush at top boundary)
       ========================================================================= */
    .top-notch {
      position: absolute;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      align-items: center;
      gap: 14px;
      height: 34px;
      padding: 0 28px;
      background: linear-gradient(180deg, rgba(11, 20, 36, 0.96) 0%, rgba(5, 8, 15, 0.94) 100%);
      border-top: 2px solid var(--electric);
      border-bottom: 2px solid var(--cyan);
      clip-path: polygon(0% 0%, 100% 0%, calc(100% - 14px) 100%, 14px 100%);
      box-shadow: 0 0 18px rgba(0, 229, 255, 0.35);
      overflow: hidden;
    }

    .top-notch::after {
      content: "";
      position: absolute;
      top: 0;
      left: -30%;
      width: 28%;
      height: 100%;
      background: linear-gradient(105deg, transparent, rgba(125, 211, 252, 0.28), transparent);
      animation: notchSweep 5s ease-in-out infinite;
    }

    @keyframes notchSweep {
      0%, 20% { transform: translateX(0); opacity: 0; }
      30% { opacity: 1; }
      68% { transform: translateX(520%); opacity: 0; }
      100% { transform: translateX(520%); opacity: 0; }
    }

    .live-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--electric);
      box-shadow: 0 0 8px var(--electric);
      animation: dotPulse 2s ease-in-out infinite;
      flex-shrink: 0;
    }

    @keyframes dotPulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.35; transform: scale(0.75); }
    }

    .brand-title {
      font-family: 'Orbitron', sans-serif;
      font-size: 16px;
      font-weight: 900;
      font-style: italic;
      letter-spacing: 3px;
      color: var(--white);
      text-shadow: 0 0 10px rgba(0, 229, 255, 0.78);
      white-space: nowrap;
    }

    .brand-divider {
      width: 2px;
      height: 16px;
      background: linear-gradient(to bottom, transparent, var(--electric), transparent);
      transform: skewX(-18deg);
    }

    .brand-sub {
      font-family: 'Orbitron', sans-serif;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 4px;
      color: var(--cyan-bright);
      white-space: nowrap;
    }

    .brand-sub span {
      color: var(--electric);
      letter-spacing: 1px;
    }

    /* Compact 4-Bar GPU Equalizer */
    .eq-bars {
      display: flex;
      align-items: flex-end;
      gap: 3px;
      height: 14px;
      margin-left: 2px;
    }

    .eq-bar {
      width: 3px;
      height: 14px;
      background: linear-gradient(to top, var(--cyan), var(--white));
      transform-origin: bottom center;
      animation: eqBounce 1.25s ease-in-out infinite;
    }
    .eq-bar:nth-child(1) { animation-delay: 0.00s; }
    .eq-bar:nth-child(2) { animation-delay: 0.25s; }
    .eq-bar:nth-child(3) { animation-delay: 0.50s; }
    .eq-bar:nth-child(4) { animation-delay: 0.15s; }

    @keyframes eqBounce {
      0%, 100% { transform: scaleY(0.25); }
      45% { transform: scaleY(1.0); }
      75% { transform: scaleY(0.45); }
    }

    /* =========================================================================
       BOTTOM-CENTER COMPACT SOCIAL & BRAND NOTCH (Flush at bottom boundary)
       ========================================================================= */
    .bottom-notch {
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      align-items: center;
      gap: 14px;
      height: 32px;
      padding: 0 26px;
      background: linear-gradient(0deg, rgba(11, 20, 36, 0.96) 0%, rgba(5, 8, 15, 0.93) 100%);
      border-top: 2px solid var(--cyan);
      border-bottom: 2px solid var(--electric);
      clip-path: polygon(14px 0%, calc(100% - 14px) 0%, 100% 100%, 0% 100%);
      box-shadow: 0 0 16px rgba(0, 229, 255, 0.28);
      overflow: hidden;
    }

    .site-tag {
      font-family: 'Orbitron', sans-serif;
      font-size: 11px;
      font-weight: 900;
      letter-spacing: 2px;
      color: var(--cyan-bright);
      padding-right: 12px;
      border-right: 1px solid rgba(56, 189, 248, 0.45);
      white-space: nowrap;
    }

    .social-rotator {
      position: relative;
      width: 184px;
      height: 22px;
      overflow: hidden;
    }

    .social-slide {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 0.7px;
      color: var(--white);
      white-space: nowrap;
      opacity: 0;
      transform: translateY(8px);
      animation: socialCycle 18s ease-in-out infinite;
    }

    .social-slide svg {
      width: 15px;
      height: 15px;
      fill: var(--electric);
      flex-shrink: 0;
    }

    /* 6 exact handles x 3s each = 18s seamless cycle */
    .social-slide:nth-child(1) { animation-delay: 0s; }
    .social-slide:nth-child(2) { animation-delay: 3s; }
    .social-slide:nth-child(3) { animation-delay: 6s; }
    .social-slide:nth-child(4) { animation-delay: 9s; }
    .social-slide:nth-child(5) { animation-delay: 12s; }
    .social-slide:nth-child(6) { animation-delay: 15s; }

    @keyframes socialCycle {
      0%     { opacity: 0; transform: translateY(8px); }
      3.5%   { opacity: 1; transform: translateY(0); }
      13.5%  { opacity: 1; transform: translateY(0); }
      16.66% { opacity: 0; transform: translateY(-8px); }
      100%   { opacity: 0; transform: translateY(-8px); }
    }
  </style>
</head>
<body>
<div id="stage">
    <!-- Transparent Hardware-Friendly 30 FPS Frame + Bouncing Lightning Canvas -->
    <canvas id="fx-canvas" width="1282" height="721"></canvas>

    <!-- Compact Top-Center Branding Notch (Flush at top: 0) -->
    <div class="top-notch">
      <span class="live-dot"></span>
      <span class="brand-title">YUNG KAOTIC</span>
      <span class="brand-divider"></span>
      <span class="brand-sub"><span>//</span> T2DG <span>//</span></span>
      <div class="eq-bars" aria-hidden="true">
        <div class="eq-bar"></div>
        <div class="eq-bar"></div>
        <div class="eq-bar"></div>
        <div class="eq-bar"></div>
      </div>
    </div>

    <!-- Compact Bottom-Center Social Cycler Notch (Flush at bottom: 0) -->
    <div class="bottom-notch">
      <div class="site-tag">T2DG-GEAR.COM</div>
      <div class="social-rotator">
        <!-- 1. Facebook -->
        <div class="social-slide">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.5 22v-8.2h2.8l.4-3.2h-3.2V8.6c0-.9.3-1.6 1.6-1.6h1.7V4.1c-.3 0-1.3-.1-2.5-.1-2.5 0-4.1 1.5-4.1 4.2v2.4H7.5v3.2h2.7V22h3.3z"></path></svg>
          <span>T2DGYungKaotic</span>
        </div>

        <!-- 2. Instagram -->
        <div class="social-slide">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7.8 2h8.4C19.4 2 22 4.6 22 7.8v8.4a5.8 5.8 0 0 1-5.8 5.8H7.8C4.6 22 2 19.4 2 16.2V7.8A5.8 5.8 0 0 1 7.8 2zm-.2 2A3.6 3.6 0 0 0 4 7.6v8.8C4 18.4 5.6 20 7.6 20h8.8a3.6 3.6 0 0 0 3.6-3.6V7.6C20 5.6 18.4 4 16.4 4H7.6zm9.65 1.5a1.25 1.25 0 1 1 0 2.5 1.25 1.25 0 0 1 0-2.5zM12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10zm0 2a3 3 0 1 0 0 6 3 3 0 0 0 0-6z"></path></svg>
          <span>yungkaotic.t2dg</span>
        </div>

        <!-- 3. Threads -->
        <div class="social-slide">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12.186 24h-.007c-3.581-.024-6.334-1.205-8.184-3.509C2.35 18.44 1.5 15.586 1.472 12.01v-.017c.03-3.579.879-6.43 2.525-8.482C5.845 1.205 8.6.024 12.18 0h.014c2.746.02 5.043.725 6.826 2.098 1.677 1.29 2.858 3.13 3.509 5.467l-2.04.569c-1.104-3.96-3.898-5.984-8.304-6.015-2.91.022-5.11.936-6.54 2.717C4.307 6.504 3.616 8.914 3.589 12c.027 3.086.718 5.496 2.057 7.164 1.43 1.783 3.631 2.698 6.54 2.717 2.623-.02 4.358-.631 5.8-2.045 1.647-1.613 1.618-3.593 1.09-4.798-.31-.71-.873-1.3-1.634-1.75-.192 1.352-.622 2.446-1.284 3.272-.886 1.102-2.14 1.704-3.73 1.79-1.202.065-2.361-.218-3.259-.801-1.063-.689-1.685-1.74-1.752-2.964-.065-1.19.408-2.285 1.33-3.082.88-.76 2.119-1.207 3.583-1.291a13.85 13.85 0 0 1 3.02.142c-.126-.742-.375-1.332-.75-1.757-.513-.586-1.308-.883-2.359-.89h-.029c-.844 0-1.992.232-2.721 1.32L7.734 7.847c.98-1.454 2.568-2.256 4.478-2.256h.044c3.194.02 5.097 1.975 5.287 5.388.108.046.216.094.321.142 1.49.7 2.58 1.761 3.154 3.07.797 1.82.871 4.79-1.548 7.158-1.85 1.81-4.094 2.628-7.277 2.65zm1.003-11.69c-.242 0-.487.007-.739.021-1.836.103-2.98.946-2.916 2.143.067 1.256 1.452 1.839 2.784 1.767 1.224-.065 2.818-.543 3.086-3.71a10.5 10.5 0 0 0-2.215-.221z"></path></svg>
          <span>@yungkaotic.t2dg</span>
        </div>

        <!-- 4. X (Twitter) -->
        <div class="social-slide">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"></path></svg>
          <span>YungKaotic45</span>
        </div>

        <!-- 5. TikTok -->
        <div class="social-slide">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-5.2 1.74 2.89 2.89 0 0 1 2.31-4.64c.298-.002.595.042.88.13V9.4a6.33 6.33 0 0 0-1-.08A6.34 6.34 0 0 0 5 20.1a6.34 6.34 0 0 0 10.86-4.43v-7a8.16 8.16 0 0 0 4.77 1.52v-3.4a4.85 4.85 0 0 1-1.04-.1z"></path></svg>
          <span>@ykdagr8</span>
        </div>

        <!-- 6. YouTube -->
        <div class="social-slide">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M23.5 6.2a3.02 3.02 0 0 0-2.12-2.14C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.38.56A3.02 3.02 0 0 0 .5 6.2 31.6 31.6 0 0 0 0 12a31.6 31.6 0 0 0 .5 5.8 3.02 3.02 0 0 0 2.12 2.14c1.88.56 9.38.56 9.38.56s7.5 0 9.38-.56a3.02 3.02 0 0 0 2.12-2.14A31.6 31.6 0 0 0 24 12a31.6 31.6 0 0 0-.5-5.8zM9.6 15.6V8.4l6.3 3.6-6.3 3.6z"></path></svg>
          <span>@yungkaotic.t2dg</span>
        </div>
      </div>
    </div>
  </div>
  <script>window.__OVERLAY_CONFIG = {"showNotches":true,"showLightning":true};</script>
  <script>
    (function () {
      const cfg = window.__OVERLAY_CONFIG || { showNotches: true, showLightning: true };
      const params = new URLSearchParams(window.location.search);

      // URL overrides (?minimal=1 hides notches, ?nolightning=1 hides lightning)
      if (params.get('minimal') === '1' || !cfg.showNotches) {
        document.body.classList.add('minimal');
        cfg.showNotches = false;
      }
      if (params.get('nolightning') === '1') {
        cfg.showLightning = false;
      }

      const W = 1282;
      const H = 721;
      const LOOP_MS = 10000;
      const FPS_CAP = 30; // Optimized for Lightstream cloud rendering
      const FRAME_INTERVAL = 1000 / FPS_CAP;

      const stage = document.getElementById('stage');
      const canvas = document.getElementById('fx-canvas');
      const loopReadout = document.getElementById('loop-readout');

      // alpha: true is essential so your gameplay shines through transparently
      const ctx = canvas.getContext('2d', { alpha: true });

      window.__overlayFitMode = true;
      window.__fitOverlayStage = function () {
        if (!window.__overlayFitMode) {
          stage.style.transform = 'scale(1)';
          return;
        }
        const scale = Math.min(window.innerWidth / W, window.innerHeight / H);
        stage.style.transform = 'scale(' + scale + ')';
      };
      window.__fitOverlayStage();
      window.addEventListener('resize', window.__fitOverlayStage);

      // Deterministic Mulberry32 PRNG for seamless 10-second loop
      function mulberry32(seed) {
        let a = seed >>> 0;
        return function () {
          a |= 0;
          a = (a + 0x6D2B79F5) | 0;
          let t = Math.imul(a ^ (a >>> 15), 1 | a);
          t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
          return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
        };
      }

      // Synchronized subtle energy surges at 0.0s-1.2s and 4.8s-6.0s
      function surgeEnvelope(t, center, width) {
        let d = Math.abs(t - center);
        if (d > 0.5) d = 1 - d;
        if (d >= width) return 0;
        const norm = 1 - d / width;
        return norm * norm * (3 - 2 * norm);
      }

      // Perimeter track geometry expanded flush to the outer 1282x721 boundary
      const PAD = 5;
      const X0 = PAD;
      const Y0 = PAD;
      const X1 = W - PAD;
      const Y1 = H - PAD;
      const RW = X1 - X0;
      const RH = Y1 - Y0;
      const PERIM = 2 * (RW + RH);

      // Maps perimeter distance s -> { x, y, nx, ny } (inward normal)
      function samplePerimeter(s) {
        s = ((s % PERIM) + PERIM) % PERIM;
        if (s < RW) {
          return { x: X0 + s, y: Y0, nx: 0, ny: 1 };
        }
        s -= RW;
        if (s < RH) {
          return { x: X1, y: Y0 + s, nx: -1, ny: 0 };
        }
        s -= RH;
        if (s < RW) {
          return { x: X1 - s, y: Y1, nx: 0, ny: -1 };
        }
        s -= RW;
        return { x: X0, y: Y1 - s, nx: 1, ny: 0 };
      }

      // Triangle wave (-1..1) for crisp bouncing lightning ricochets along the rail
      function bounceWave(phase) {
        const f = ((phase % 1) + 1) % 1;
        return f < 0.5 ? (f * 4 - 1) : (3 - f * 4);
      }

      // Chamfered octagon path helper
      function traceChamferRect(x, y, w, h, cut) {
        ctx.beginPath();
        ctx.moveTo(x + cut, y);
        ctx.lineTo(x + w - cut, y);
        ctx.lineTo(x + w, y + cut);
        ctx.lineTo(x + w, y + h - cut);
        ctx.lineTo(x + w - cut, y + h);
        ctx.lineTo(x + cut, y + h);
        ctx.lineTo(x, y + h - cut);
        ctx.lineTo(x, y + cut);
        ctx.closePath();
      }

      // Draw full-boundary dark-obsidian sci-fi frame & HUD reticle box
      function drawFrame(pulse, surge) {
        const glowAlpha = 0.24 + pulse * 0.22 + surge * 0.26;
        const rimAlpha = 0.72 + pulse * 0.2 + surge * 0.08;

        ctx.save();
        ctx.lineJoin = 'miter';

        // 1. Soft outer pulsating cyan aura flush at 1.5px boundary (layered fake-glow — zero shadowBlur)
        traceChamferRect(1.5, 1.5, W - 3, H - 3, 16);
        ctx.strokeStyle = 'rgba(0, 229, 255, ' + (glowAlpha * 0.34).toFixed(3) + ')';
        ctx.lineWidth = 10;
        ctx.stroke();

        ctx.strokeStyle = 'rgba(56, 189, 248, ' + (glowAlpha * 0.54).toFixed(3) + ')';
        ctx.lineWidth = 6;
        ctx.stroke();

        // 2. Dark obsidian metallic structural bezel at 4px inset
        traceChamferRect(4, 4, W - 8, H - 8, 15);
        ctx.strokeStyle = 'rgba(7, 13, 24, 0.95)';
        ctx.lineWidth = 6;
        ctx.stroke();

        // 3. Sharp outer electric cyan trim line at 2px inset
        traceChamferRect(2, 2, W - 4, H - 4, 16);
        ctx.strokeStyle = 'rgba(125, 211, 252, ' + rimAlpha.toFixed(3) + ')';
        ctx.lineWidth = 1.6;
        ctx.stroke();

        // 4. Inner fine HUD reticle hairline aligned flush at 10px inset
        traceChamferRect(10, 10, W - 20, H - 20, 11);
        ctx.strokeStyle = 'rgba(56, 189, 248, ' + (0.38 + pulse * 0.24).toFixed(3) + ')';
        ctx.lineWidth = 1.25;
        ctx.stroke();

        // 5. Precision HUD reticle alignment tick marks along Left, Right, Top & Bottom rails
        const tickAlpha = 0.48 + pulse * 0.28 + surge * 0.24;
        ctx.fillStyle = 'rgba(0, 229, 255, ' + tickAlpha.toFixed(3) + ')';

        // Left & Right mid-rail ticks
        for (let i = -2; i <= 2; i++) {
          const ty = H * 0.5 + i * 18;
          const tw = i === 0 ? 10 : 5;
          ctx.fillRect(10, ty - 1, tw, 2);
          ctx.fillRect(W - 10 - tw, ty - 1, tw, 2);
        }

        // Top & Bottom rail alignment ticks (positioned cleanly outside the center notches)
        const horizOffsets = [-270, -252, 252, 270];
        for (let hIdx = 0; hIdx < horizOffsets.length; hIdx++) {
          const tx = W * 0.5 + horizOffsets[hIdx];
          const th = Math.abs(horizOffsets[hIdx]) === 252 ? 8 : 5;
          ctx.fillRect(tx - 1, 10, 2, th);
          ctx.fillRect(tx - 1, H - 10 - th, 2, th);
        }
        ctx.restore();

        // 6. Four Heavy Angled Anime Corner Armor Plates flush to outer corners
        const corners = [
          { sx: 1, sy: 1, ox: 0, oy: 0 },
          { sx: -1, sy: 1, ox: W, oy: 0 },
          { sx: 1, sy: -1, ox: 0, oy: H },
          { sx: -1, sy: -1, ox: W, oy: H }
        ];

        for (let cIdx = 0; cIdx < corners.length; cIdx++) {
          const c = corners[cIdx];
          ctx.save();
          ctx.translate(c.ox, c.oy);
          ctx.scale(c.sx, c.sy);

          // Metallic obsidian armor L-plate flush to (1, 1)
          ctx.beginPath();
          ctx.moveTo(1, 18);
          ctx.lineTo(18, 1);
          ctx.lineTo(94, 1);
          ctx.lineTo(84, 9);
          ctx.lineTo(20, 9);
          ctx.lineTo(9, 20);
          ctx.lineTo(9, 76);
          ctx.lineTo(1, 86);
          ctx.closePath();
          ctx.fillStyle = 'rgba(8, 16, 30, 0.96)';
          ctx.fill();
          ctx.strokeStyle = 'rgba(0, 229, 255, ' + (0.72 + surge * 0.28).toFixed(3) + ')';
          ctx.lineWidth = 1.8;
          ctx.stroke();

          // Bright glowing cyan inner corner chevron
          ctx.beginPath();
          ctx.moveTo(12, 46);
          ctx.lineTo(12, 22);
          ctx.lineTo(22, 12);
          ctx.lineTo(48, 12);
          ctx.strokeStyle = 'rgba(224, 242, 254, ' + (0.68 + pulse * 0.32).toFixed(3) + ')';
          ctx.lineWidth = 2.4;
          ctx.stroke();

          // Small anime tech accent ticks along outer boundary rail
          ctx.fillStyle = 'rgba(56, 189, 248, ' + (0.68 + pulse * 0.3).toFixed(3) + ')';
          ctx.fillRect(102, 3, 14, 2.5);
          ctx.fillRect(120, 3, 6, 2.5);
          ctx.fillRect(3, 94, 2.5, 12);
          ctx.fillRect(3, 110, 2.5, 5);

          ctx.restore();
        }
      }

      // Layered fake-glow lightning stroke (fast & crisp at 30 FPS — no shadowBlur)
      function strokeBolt(pts, coreW, alpha) {
        if (pts.length < 2) return;
        ctx.beginPath();
        ctx.moveTo(pts[0][0], pts[0][1]);
        for (let i = 1; i < pts.length; i++) {
          ctx.lineTo(pts[i][0], pts[i][1]);
        }
        ctx.strokeStyle = 'rgba(0, 229, 255, ' + (alpha * 0.38).toFixed(3) + ')';
        ctx.lineWidth = coreW * 4.4;
        ctx.stroke();

        ctx.strokeStyle = 'rgba(125, 211, 252, ' + (alpha * 0.78).toFixed(3) + ')';
        ctx.lineWidth = coreW * 2.0;
        ctx.stroke();

        ctx.strokeStyle = 'rgba(255, 255, 255, ' + alpha.toFixed(3) + ')';
        ctx.lineWidth = coreW;
        ctx.stroke();
      }

      // Draw 2 opposing moderate-speed bouncing lightning ribbons circling the perimeter rails
      function drawBouncingEdgeLightning(t, surge) {
        const step = Math.floor(t * 150) % 150; // 15Hz anime lightning crackle
        const rng = mulberry32(45901 + step * 137);
        const BOUNCES_PER_LAP = 20;
        const TAIL_LEN = 220 + surge * 75;
        const SEGMENTS = 18;

        ctx.save();
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';

        for (let b = 0; b < 2; b++) {
          const headDist = ((t + b * 0.5) % 1) * PERIM;
          const pts = [];

          for (let i = 0; i <= SEGMENTS; i++) {
            const frac = i / SEGMENTS; // 0 = tail, 1 = head
            const dist = headDist - (1 - frac) * TAIL_LEN;
            const p = samplePerimeter(dist);

            // Bounce cleanly inside the tight 1px-10px outer boundary channel
            const bounce = bounceWave((dist / PERIM) * BOUNCES_PER_LAP);
            const jitter = (rng() - 0.5) * (4 + surge * 3.5);
            const offset = bounce * 3.8 + jitter;

            pts.push([
              p.x + p.nx * offset,
              p.y + p.ny * offset
            ]);
          }

          strokeBolt(pts, 1.35 + surge * 0.55, 0.72 + surge * 0.25);

          // Glowing plasma head flare
          const head = pts[pts.length - 1];
          ctx.fillStyle = 'rgba(0, 229, 255, 0.45)';
          ctx.beginPath();
          ctx.arc(head[0], head[1], 7 + surge * 3, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = '#ffffff';
          ctx.beginPath();
          ctx.arc(head[0], head[1], 2.5, 0, Math.PI * 2);
          ctx.fill();

          // Mini spark burst when ricocheting against the rail wall
          const headBounce = Math.abs(bounceWave((headDist / PERIM) * BOUNCES_PER_LAP));
          if (headBounce > 0.82) {
            for (let k = 0; k < 4; k++) {
              const ang = rng() * Math.PI * 2;
              const len = 5 + rng() * 12;
              ctx.strokeStyle = 'rgba(125, 211, 252, 0.85)';
              ctx.lineWidth = 1.2;
              ctx.beginPath();
              ctx.moveTo(head[0], head[1]);
              ctx.lineTo(head[0] + Math.cos(ang) * len, head[1] + Math.sin(ang) * len);
              ctx.stroke();
            }
          }
        }

        ctx.restore();
      }

      let lastRender = 0;

      function render(now) {
        requestAnimationFrame(render);
        if (now - lastRender < FRAME_INTERVAL) return;
        lastRender = now;

        const elapsed = now % LOOP_MS;
        const t = elapsed / LOOP_MS; // Exact 0.0 -> 1.0 seamless 10s cycle

        if (loopReadout) {
          loopReadout.textContent = (elapsed / 1000).toFixed(1) + 's / 10.0s';
        }

        const pulse = 0.5 + 0.5 * Math.sin(t * Math.PI * 4); // 2 smooth pulses per 10s
        const surge = Math.max(
          surgeEnvelope(t, 0.06, 0.06),
          surgeEnvelope(t, 0.54, 0.06)
        );

        // Clear to 100% transparent every frame so gameplay shows cleanly underneath
        ctx.clearRect(0, 0, W, H);

        drawFrame(pulse, surge);

        if (cfg.showLightning) {
          drawBouncingEdgeLightning(t, surge);
        }
      }

      window.addEventListener('load', function () {
        requestAnimationFrame(render);
      });
    })();
  </script>
</body>
</html>
