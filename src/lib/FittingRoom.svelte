<script>
  import { onMount, onDestroy } from 'svelte';
  
  let videoEl, canvasEl, ctx;
  let active = $state(false);
  let filter = $state('glasses');
  let statusText = $state('Enter the fitting room to begin');
  let scanning = $state(false);
  let faceDetected = $state(false);
  let camera;

  const filters = [
    { id: 'glasses', label: 'CBK Shades', sub: 'No. 01', desc: 'Carolyn Bessette-Kennedy — the woman who made sunglasses a statement of restraint.' },
    { id: 'mood', label: 'Mood Lighting', sub: 'No. 02', desc: 'Your presence shifts the editorial palette. The magazine reads you.' },
    { id: 'headband', label: 'Silk Headband', sub: 'No. 03', desc: 'The minimal accessory that defined an era. Tracked live to your head.' }
  ];

  const compliments = [
    'Looking chic.',
    'Effortlessly you.',
    'That\'s a look.',
    'Très élégant.',
    'Wear the moment.',
    'Undeniably chic.',
    'Pure Wearable.',
    'She knows.',
  ];

  let compliment = $state('');
  let showCompliment = $state(false);
  let complimentTimer;

  function triggerCompliment() {
    const rand = compliments[Math.floor(Math.random() * compliments.length)];
    compliment = rand;
    showCompliment = true;
    clearTimeout(complimentTimer);
    complimentTimer = setTimeout(() => {
      showCompliment = false;
      setTimeout(() => {
        if (faceDetected) triggerCompliment();
      }, 1500);
    }, 6000);
    
  }

  async function startFitting() {
    try {
      const stream = await navigator.mediaDevices.getUserMedia({ video: true });
      videoEl.srcObject = stream;
      videoEl.play();
      active = true;
      scanning = true;
      statusText = 'Scanning — face mesh initializing';
      initFaceMesh();
    } catch(e) {
      statusText = 'Camera access denied — allow camera in browser settings';
    }
  }

  function initFaceMesh() {
    const faceMesh = new FaceMesh({
      locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/${file}`
    });

    faceMesh.setOptions({
      maxNumFaces: 1,
      refineLandmarks: true,
      minDetectionConfidence: 0.5,
      minTrackingConfidence: 0.5
    });

    faceMesh.onResults(onResults);

    camera = new Camera(videoEl, {
      onFrame: async () => { await faceMesh.send({ image: videoEl }); },
      width: 640,
      height: 480
    });

    camera.start();
  }

  function onResults(results) {
    if (!canvasEl) return;
    ctx = canvasEl.getContext('2d');
    ctx.save();
    ctx.clearRect(0, 0, canvasEl.width, canvasEl.height);
    ctx.translate(canvasEl.width, 0);
    ctx.scale(-1, 1);
    
    const imgRatio = results.image.width / results.image.height;
    const canvasRatio = canvasEl.width / canvasEl.height;
    let sx = 0, sy = 0, sw = results.image.width, sh = results.image.height;
    
    if (imgRatio > canvasRatio) {
      sw = results.image.height * canvasRatio;
      sx = (results.image.width - sw) / 2;
    } else {
      sh = results.image.width / canvasRatio;
      sy = (results.image.height - sh) / 2;
    }
    
    ctx.drawImage(results.image, sx, sy, sw, sh, 0, 0, canvasEl.width, canvasEl.height);
    ctx.restore();

    if (results.multiFaceLandmarks && results.multiFaceLandmarks.length > 0) {
      const lm = results.multiFaceLandmarks[0];
      faceDetected = true;
      if (!showCompliment) triggerCompliment();
      scanning = false;
      statusText = filter === 'glasses' ? 'CBK Shades — face mesh locked' :
                   filter === 'mood' ? 'Mood lighting — reading your presence' :
                   'Silk headband — tracking head position';

      // Always draw mesh dots subtly underneath
      drawScanMesh(lm, 0.18);

      if (filter === 'glasses') drawGlasses(lm);
      if (filter === 'mood') drawMoodOverlay(lm);
      if (filter === 'headband') drawHeadband(lm);

    } else {
      faceDetected = false;
      scanning = active;
      statusText = 'No face detected — move closer';
    }
  }

  function lmPx(lm, i) {
    const w = canvasEl.width, h = canvasEl.height;
    return { x: w - lm[i].x * w, y: lm[i].y * h };
  }

  function drawScanMesh(lm, opacity = 0.35) {
    const w = canvasEl.width, h = canvasEl.height;
    const meshIndices = [10,338,297,332,284,251,389,356,454,323,361,288,397,365,379,378,400,377,152,148,176,149,150,136,172,58,132,93,234,127,162,21,54,103,67,109];

    ctx.save();
    ctx.globalAlpha = opacity;

    meshIndices.forEach(i => {
      const x = w - lm[i].x * w;
      const y = lm[i].y * h;
      ctx.beginPath();
      ctx.arc(x, y, 1.2, 0, Math.PI * 2);
      ctx.fillStyle = '#B5D4F4';
      ctx.fill();
    });

    const eyeIndices = [33,7,163,144,145,153,154,155,133,246,161,160,159,158,157,173,263,249,390,373,374,380,381,382,362,466,388,387,386,385,384,398];
    eyeIndices.forEach(i => {
      const x = w - lm[i].x * w;
      const y = lm[i].y * h;
      ctx.beginPath();
      ctx.arc(x, y, 1, 0, Math.PI * 2);
      ctx.fillStyle = '#85B7EB';
      ctx.fill();
    });

    const lipsIndices = [61,84,17,314,405,320,307,308,415,310,311,312,13,82,81,80,191,78];
    lipsIndices.forEach(i => {
      const x = w - lm[i].x * w;
      const y = lm[i].y * h;
      ctx.beginPath();
      ctx.arc(x, y, 0.8, 0, Math.PI * 2);
      ctx.fillStyle = '#D3D1C7';
      ctx.fill();
    });

    ctx.restore();
  }

  function drawGlasses(lm) {
    const leftEye = lmPx(lm, 33);
    const rightEye = lmPx(lm, 263);
    const noseBridge = lmPx(lm, 6);
    const leftTemple = lmPx(lm, 234);
    const rightTemple = lmPx(lm, 454);

    const eyeWidth = Math.abs(rightEye.x - leftEye.x);
    const lensW = eyeWidth * 0.62;
    const lensH = lensW * 0.48;
    const angle = Math.atan2(rightEye.y - leftEye.y, rightEye.x - leftEye.x);
    const cx = (leftEye.x + rightEye.x) / 2;
    const cy = (leftEye.y + rightEye.y) / 2 + lensH * 0.05;

    ctx.save();
    ctx.translate(cx, cy);
    ctx.rotate(angle);

    const gap = eyeWidth * 0.06;
    const lx = -eyeWidth * 0.5 - lensW * 0.5 + gap;
    const rx = eyeWidth * 0.5 - lensW * 0.5 - gap;

    // Left oval lens
    ctx.beginPath();
    ctx.ellipse(lx + lensW/2, 0, lensW/2, lensH/2, 0, 0, Math.PI*2);
    ctx.fillStyle = '#0d0d0c';
    ctx.globalAlpha = 0.92;
    ctx.fill();

    // Right oval lens
    ctx.beginPath();
    ctx.ellipse(rx + lensW/2, 0, lensW/2, lensH/2, 0, 0, Math.PI*2);
    ctx.fill();

    // Frame outline — thin silver
    ctx.strokeStyle = '#4a4a48';
    ctx.lineWidth = 1.2;
    ctx.globalAlpha = 0.8;
    ctx.beginPath();
    ctx.ellipse(lx + lensW/2, 0, lensW/2, lensH/2, 0, 0, Math.PI*2);
    ctx.stroke();
    ctx.beginPath();
    ctx.ellipse(rx + lensW/2, 0, lensW/2, lensH/2, 0, 0, Math.PI*2);
    ctx.stroke();

    // Bridge
    ctx.beginPath();
    ctx.moveTo(lx + lensW, -lensH * 0.05);
    ctx.quadraticCurveTo(cx - (cx), 0, rx, -lensH * 0.05);
    ctx.strokeStyle = '#3a3a38';
    ctx.lineWidth = 1;
    ctx.globalAlpha = 0.85;
    ctx.stroke();

    // Arms to temples
    const armLen = Math.abs(leftTemple.x - leftEye.x) * 0.55;
    ctx.strokeStyle = '#2a2a28';
    ctx.lineWidth = 1.5;
    ctx.globalAlpha = 0.9;
    ctx.beginPath();
    ctx.moveTo(lx, lensH * 0.05);
    ctx.lineTo(lx - armLen, lensH * 0.4);
    ctx.stroke();
    ctx.beginPath();
    ctx.moveTo(rx + lensW, lensH * 0.05);
    ctx.lineTo(rx + lensW + armLen, lensH * 0.4);
    ctx.stroke();

    // Sheen
    ctx.globalAlpha = 0.07;
    ctx.fillStyle = '#ffffff';
    ctx.beginPath();
    ctx.ellipse(lx + lensW/2, -lensH*0.1, lensW*0.3, lensH*0.2, -0.2, 0, Math.PI*2);
    ctx.fill();
    ctx.beginPath();
    ctx.ellipse(rx + lensW/2, -lensH*0.1, lensW*0.3, lensH*0.2, -0.2, 0, Math.PI*2);
    ctx.fill();

    ctx.restore();

    ctx.save();
    ctx.font = '300 9px Jost, sans-serif';
    ctx.fillStyle = '#F7F5F0';
    ctx.globalAlpha = 0.45;
    ctx.fillText('CBK — WEARABLE', 20, canvasEl.height - 18);
    ctx.restore();
  }

  function drawMoodOverlay(lm) {
    const forehead = lmPx(lm, 10);
    const chin = lmPx(lm, 152);
    const leftCheek = lmPx(lm, 234);
    const rightCheek = lmPx(lm, 454);
    const faceW = Math.abs(rightCheek.x - leftCheek.x);
    const faceH = Math.abs(chin.y - forehead.y);
    const cx = (leftCheek.x + rightCheek.x) / 2;
    const cy = (forehead.y + chin.y) / 2;

    // Sample brightness from face region
    const sampleX = Math.max(0, Math.floor(cx - faceW * 0.3));
    const sampleY = Math.max(0, Math.floor(cy - faceH * 0.3));
    const sampleW = Math.min(Math.floor(faceW * 0.6), canvasEl.width - sampleX);
    const sampleH = Math.min(Math.floor(faceH * 0.6), canvasEl.height - sampleY);

    let brightness = 128;
    try {
      const sampleData = ctx.getImageData(sampleX, sampleY, sampleW, sampleH);
      let total = 0;
      for (let i = 0; i < sampleData.data.length; i += 4) {
        total += (sampleData.data[i] + sampleData.data[i+1] + sampleData.data[i+2]) / 3;
      }
      brightness = Math.round(total / (sampleData.data.length / 4));
    } catch(e) {}

    // Map brightness to mood
    let detectedMood, overlayColor, strokeColor, moodLabel;
    if (brightness > 160) {
      detectedMood = 'Minimal';
      overlayColor = '#F7F5F0';
      strokeColor = '#B4B2A9';
      moodLabel = 'MINIMAL — CALM & BRIGHT';
    } else if (brightness > 110) {
      detectedMood = 'Dreamy';
      overlayColor = '#9B7FA6';
      strokeColor = '#D4B8E0';
      moodLabel = 'DREAMY — SOFT & ETHEREAL';
    } else if (brightness > 60) {
      detectedMood = 'Power';
      overlayColor = '#0C1829';
      strokeColor = '#378ADD';
      moodLabel = 'POWER — COOL & COMMANDING';
    } else {
      detectedMood = 'Bold';
      overlayColor = '#0D0D0B';
      strokeColor = '#F7F5F0';
      moodLabel = 'BOLD — DARK & INTENSE';
    }

    // Vignette overlay
    ctx.save();
    ctx.globalAlpha = 0.25;
    ctx.fillStyle = overlayColor;
    ctx.fillRect(0, 0, canvasEl.width, canvasEl.height);
    ctx.restore();

    // Scanning lines
    ctx.save();
    ctx.globalAlpha = 0.1;
    ctx.strokeStyle = strokeColor;
    ctx.lineWidth = 0.5;
    for (let y = 0; y < canvasEl.height; y += 8) {
      ctx.beginPath();
      ctx.moveTo(0, y);
      ctx.lineTo(canvasEl.width, y);
      ctx.stroke();
    }
    ctx.restore();

    // Face outline ellipse
    ctx.save();
    ctx.globalAlpha = 0.5;
    ctx.strokeStyle = strokeColor;
    ctx.lineWidth = 1;
    ctx.setLineDash([3, 8]);
    ctx.beginPath();
    ctx.ellipse(cx, cy, faceW * 0.58, faceH * 0.62, 0, 0, Math.PI * 2);
    ctx.stroke();
    ctx.restore();

    // Corner brackets
    const bSize = 16;
    const bx = cx - faceW * 0.62;
    const by = cy - faceH * 0.65;
    const bw = faceW * 1.24;
    const bh = faceH * 1.3;

    ctx.save();
    ctx.strokeStyle = strokeColor;
    ctx.lineWidth = 1.5;
    ctx.globalAlpha = 0.8;
    [[bx,by],[bx+bw,by],[bx,by+bh],[bx+bw,by+bh]].forEach(([x,y],i) => {
      ctx.beginPath();
      const dx = i%2===0?1:-1, dy = i<2?1:-1;
      ctx.moveTo(x,y+dy*bSize);
      ctx.lineTo(x,y);
      ctx.lineTo(x+dx*bSize,y);
      ctx.stroke();
    });
    ctx.restore();

    // Brightness readout on screen
    ctx.save();
    ctx.font = '500 11px Jost, sans-serif';
    ctx.fillStyle = strokeColor;
    ctx.globalAlpha = 0.95;
    ctx.fillText(`MOOD: ${moodLabel}`, 20, canvasEl.height - 36);
    ctx.fillText(`BRIGHTNESS: ${brightness} / 255`, 20, canvasEl.height - 18);
    ctx.restore();
  }

  function drawHeadband(lm) {
    const leftTemple = lmPx(lm, 234);
    const rightTemple = lmPx(lm, 454);
    const topHead = lmPx(lm, 10);
    const crownL = lmPx(lm, 338);
    const crownR = lmPx(lm, 109);

    const midX = (leftTemple.x + rightTemple.x) / 2;
    const bandY = topHead.y - 8;
    const angle = Math.atan2(rightTemple.y - leftTemple.y, rightTemple.x - leftTemple.x);
    const bandW = Math.abs(rightTemple.x - leftTemple.x) * 1.05;

    ctx.save();
    ctx.translate(midX, bandY);
    ctx.rotate(angle);

    // Shadow
    ctx.globalAlpha = 0.18;
    ctx.strokeStyle = '#111';
    ctx.lineWidth = 16;
    ctx.lineCap = 'round';
    ctx.beginPath();
    ctx.moveTo(-bandW/2, 8);
    ctx.quadraticCurveTo(0, -22, bandW/2, 8);
    ctx.stroke();

    // Main tortoiseshell band — warm brown
    ctx.globalAlpha = 0.93;
    ctx.strokeStyle = '#8B6340';
    ctx.lineWidth = 13;
    ctx.lineCap = 'round';
    ctx.beginPath();
    ctx.moveTo(-bandW/2, 0);
    ctx.quadraticCurveTo(0, -26, bandW/2, 0);
    ctx.stroke();

    // Tortoise pattern overlay
    ctx.globalAlpha = 0.35;
    ctx.strokeStyle = '#5C3D1E';
    ctx.lineWidth = 13;
    ctx.setLineDash([6, 9]);
    ctx.beginPath();
    ctx.moveTo(-bandW/2, 0);
    ctx.quadraticCurveTo(0, -26, bandW/2, 0);
    ctx.stroke();
    ctx.setLineDash([]);

    // Top highlight
    ctx.globalAlpha = 0.4;
    ctx.strokeStyle = '#C49A6C';
    ctx.lineWidth = 4;
    ctx.beginPath();
    ctx.moveTo(-bandW/2 + 14, -2);
    ctx.quadraticCurveTo(0, -27, bandW/2 - 14, -2);
    ctx.stroke();

    // Bottom edge
    ctx.globalAlpha = 0.25;
    ctx.strokeStyle = '#4A2C0A';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(-bandW/2 + 8, 5);
    ctx.quadraticCurveTo(0, -20, bandW/2 - 8, 5);
    ctx.stroke();

    ctx.restore();

    // Label
    ctx.save();
    ctx.font = '300 9px Jost, sans-serif';
    ctx.fillStyle = '#F7F5F0';
    ctx.globalAlpha = 0.45;
    ctx.fillText('TORTOISESHELL — WEARABLE', 20, canvasEl.height - 18);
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

  onDestroy(() => { if (camera) camera.stop(); });
</script>

<section class="fitting-room">
  <div class="fr-top">
    <div class="fr-header">
      <div class="fr-kicker">Interactive — MediaPipe Face Mesh</div>
      <div class="fr-title">The Fitting<br/>Room.</div>
      <div class="fr-sub">468 facial landmarks. Real-time tracking.<br/>Your face. Wearable's vision.</div>
    </div>
    <div class="fr-intro-stats">
      <div class="fr-stat">
        <div class="fr-stat-num">468</div>
        <div class="fr-stat-label">Landmarks tracked</div>
      </div>
      <div class="fr-stat">
        <div class="fr-stat-num">30fps</div>
        <div class="fr-stat-label">Real-time detection</div>
      </div>
      <div class="fr-stat">
        <div class="fr-stat-num">0kb</div>
        <div class="fr-stat-label">Data uploaded</div>
      </div>
    </div>
  </div>

  <div class="fr-stage">
    <div class="fr-cam-wrap">
      <video bind:this={videoEl} style="display:none" playsinline></video>
      <canvas bind:this={canvasEl} width="640" height="480" class="fr-canvas"></canvas>

      {#if !active}
        <div class="fr-start-overlay">
          <div class="fr-start-inner">
            <div class="fr-start-ring">
              <svg width="48" height="48" viewBox="0 0 48 48" fill="none">
                <circle cx="24" cy="18" r="7" stroke="#F7F5F0" stroke-width="1"/>
                <path d="M10 40c0-7.732 6.268-14 14-14s14 6.268 14 14" stroke="#F7F5F0" stroke-width="1" stroke-linecap="round"/>
                <circle cx="24" cy="24" r="22" stroke="#F7F5F0" stroke-width="0.5" opacity="0.3"/>
              </svg>
            </div>
            <div class="fr-start-title">Enter the fitting room</div>
            <div class="fr-start-desc">Your feed stays entirely local.<br/>Nothing is recorded or uploaded.</div>
            <!-- svelte-ignore event_directive_deprecated -->
            <button class="fr-start-btn" on:click={startFitting}>
              <span>Allow camera</span>
              <div class="fr-btn-line"></div>
            </button>
          </div>
        </div>
      {/if}

      {#if active && scanning}
        <div class="fr-scanning-badge">
          <div class="fr-scan-dot"></div>
          Initializing face mesh
        </div>
      {/if}

     {#if active && faceDetected}
        <div class="fr-detected-badge">
          <div class="fr-det-dot"></div>
          Face detected
        </div>
      {/if}

      {#if showCompliment}
        <div class="fr-compliment">{compliment}</div>
      {/if}
    </div>

    <div class="fr-controls">
      <div class="fr-status-row">
        <div class="fr-status-dot" class:active class:detected={faceDetected}></div>
        <div class="fr-status-text">{statusText}</div>
      </div>

      <div class="fr-filter-label">Choose your look</div>

      {#each filters as f, i}
        <!-- svelte-ignore event_directive_deprecated -->
        <button
          class="fr-filter-btn"
          class:selected={filter === f.id}
          on:click={() => filter = f.id}
        >
          <div class="fr-filter-top">
            <div class="fr-filter-sub">{f.sub}</div>
            <div class="fr-filter-name">{f.label}</div>
          </div>
          <div class="fr-filter-desc">{f.desc}</div>
          {#if filter === f.id}
            <div class="fr-filter-active-line"></div>
          {/if}
        </button>
      {/each}

      <div class="fr-hci-note">
        <div class="fr-hci-top">
          <div class="fr-hci-dot"></div>
          <div class="fr-hci-label">HCI system active</div>
        </div>
        <div class="fr-hci-detail">MediaPipe Face Mesh runs entirely in-browser via WebGL. 468 landmarks are detected per frame — eye corners, lip edges, temple points — enabling precise accessory tracking without any server round-trip.</div>
      </div>
    </div>
  </div>
</section>

<style>
  .fitting-room {
    background: #F7F5F0;
    border-top: 0.5px solid #e8e6e0;
  }

  .fr-top {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0;
    padding: 72px 48px 52px;
    border-bottom: 0.5px solid #e8e6e0;
    align-items: end;
  }

  .fr-kicker {
    font-size: 9px;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: #B4B2A9;
    margin-bottom: 16px;
  }

  .fr-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(48px, 6vw, 88px);
    font-weight: 200;
    font-style: italic;
    color: #1a1a18;
    line-height: 0.95;
    margin-bottom: 20px;
  }

  .fr-sub {
    font-size: 12px;
    color: #888780;
    letter-spacing: 0.04em;
    line-height: 1.8;
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
  }

  .fr-intro-stats {
    display: flex;
    flex-direction: column;
    gap: 28px;
    align-items: flex-end;
  }

  .fr-stat { text-align: right; }
  .fr-stat-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 42px;
    font-weight: 200;
    color: #1a1a18;
    line-height: 1;
    margin-bottom: 4px;
  }
  .fr-stat-label {
    font-size: 9px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #B4B2A9;
  }

 .fr-stage {
    display: flex;
    flex-direction: row;
    background: #1a1a18;
    width: 100%;
    overflow: hidden;
  }

  .fr-cam-wrap {
    position: relative;
    background: #111;
    overflow: hidden;
    flex: 1;
    min-width: 0;
  }

  .fr-canvas {
    width: 100%;
    height: auto;
    display: block;
  }

  .fr-start-overlay {
    position: absolute;
    inset: 0;
    background: rgba(17,17,15,0.94);
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .fr-start-inner { text-align: center; padding: 40px; }
  .fr-start-ring { margin-bottom: 20px; opacity: 0.5; }

  .fr-start-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 28px;
    font-weight: 200;
    font-style: italic;
    color: #F7F5F0;
    margin-bottom: 12px;
  }

  .fr-start-desc {
    font-size: 11px;
    color: #5F5E5A;
    line-height: 1.8;
    margin-bottom: 28px;
  }

  .fr-start-btn {
    display: inline-flex;
    align-items: center;
    gap: 14px;
    background: transparent;
    border: 0.5px solid #444441;
    color: #F7F5F0;
    padding: 12px 28px;
    font-family: 'Jost', sans-serif;
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.3s ease;
    border-radius: 0;
  }

  .fr-start-btn:hover {
    border-color: #F7F5F0;
    background: rgba(247,245,240,0.05);
  }

  .fr-btn-line { width: 20px; height: 0.5px; background: #F7F5F0; }

  .fr-scanning-badge, .fr-detected-badge {
    position: absolute;
    top: 16px;
    left: 16px;
    display: flex;
    align-items: center;
    gap: 7px;
    background: rgba(17,17,15,0.8);
    border: 0.5px solid #2C2C2A;
    padding: 6px 12px;
    font-size: 9px;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: #5F5E5A;
    border-radius: 2px;
  }

  .fr-detected-badge { color: #1D9E75; border-color: #1D9E75; }

  .fr-scan-dot {
    width: 5px; height: 5px; border-radius: 50%;
    background: #378ADD;
    animation: scan 1s ease-in-out infinite;
  }

  .fr-det-dot {
    width: 5px; height: 5px; border-radius: 50%;
    background: #1D9E75;
    animation: pulse2 2s ease-in-out infinite;
  }

  @keyframes scan { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.3;transform:scale(0.6)} }
  @keyframes pulse2 { 0%,100%{opacity:1} 50%{opacity:0.3} }

  .fr-controls {
    padding: 28px 24px;
    background: #1a1a18;
    display: flex;
    flex-direction: column;
    gap: 0;
    border-left: 0.5px solid #2C2C2A;
    width: 280px;
    flex-shrink: 0;
    overflow-y: auto;
  }
  
  .fr-status-row {
    display: flex;
    align-items: center;
    gap: 8px;
    padding-bottom: 20px;
    border-bottom: 0.5px solid #2C2C2A;
    margin-bottom: 24px;
  }

  .fr-status-dot {
    width: 5px; height: 5px; border-radius: 50%;
    background: #2C2C2A;
    transition: background 0.3s;
  }
  .fr-status-dot.active { background: #378ADD; animation: scan 1.5s ease-in-out infinite; }
  .fr-status-dot.detected { background: #1D9E75; animation: pulse2 2s ease-in-out infinite; }

  .fr-status-text {
    font-size: 9px;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: #444441;
  }

  .fr-filter-label {
    font-size: 9px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: #444441;
    margin-bottom: 12px;
  }

  .fr-filter-btn {
    width: 100%;
    text-align: left;
    background: transparent;
    border: none;
    border-bottom: 0.5px solid #2C2C2A;
    padding: 16px 0;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
  }

  .fr-filter-btn:hover .fr-filter-name { color: #F7F5F0; }

  .fr-filter-top { display: flex; align-items: baseline; gap: 10px; margin-bottom: 5px; }
  .fr-filter-sub { font-size: 9px; letter-spacing: 0.14em; color: #444441; text-transform: uppercase; }
  .fr-filter-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 18px;
    font-weight: 300;
    font-style: italic;
    color: #888780;
    transition: color 0.2s;
  }
  .fr-filter-btn.selected .fr-filter-name { color: #F7F5F0; }
  .fr-filter-desc {
    font-size: 10px;
    color: #2C2C2A;
    line-height: 1.6;
    transition: color 0.2s;
  }
  .fr-filter-btn.selected .fr-filter-desc { color: #5F5E5A; }

  .fr-filter-active-line {
    position: absolute;
    left: 0;
    top: 0;
    width: 1px;
    height: 100%;
    background: #F7F5F0;
  }

  .fr-hci-note {
    margin-top: 20px;
    padding-top: 20px;
    border-top: 0.5px solid #2C2C2A;
  }

  .fr-hci-top {
    display: flex;
    align-items: center;
    gap: 7px;
    margin-bottom: 10px;
  }

  .fr-hci-dot {
    width: 4px; height: 4px; border-radius: 50%;
    background: #1D9E75;
    animation: pulse2 2s ease-in-out infinite;
  }

  .fr-hci-label {
    font-size: 9px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #1D9E75;
  }

  .fr-hci-detail {
    font-size: 10px;
    color: #444441;
    line-height: 1.7;
  }

  .fr-compliment {
    position: absolute;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    font-family: 'Cormorant Garamond', serif;
    font-size: 26px;
    font-weight: 200;
    font-style: italic;
    color: #F7F5F0;
    letter-spacing: 0.08em;
    text-align: center;
    pointer-events: none;
    animation: fadeup 5s ease forwards;
    white-space: nowrap;
    text-shadow: 0 2px 30px rgba(0,0,0,0.6);
  }
  @keyframes fadeup {
    0% { opacity: 0; transform: translateX(-50%) translateY(6px); }
    10% { opacity: 1; transform: translateX(-50%) translateY(0); }
    70% { opacity: 1; }
    100% { opacity: 0; transform: translateX(-50%) translateY(-3px); }
  }

  @keyframes fadeup {
    0% { opacity: 0; transform: translateX(-50%) translateY(6px); }
    8% { opacity: 1; transform: translateX(-50%) translateY(0); }
    80% { opacity: 1; }
    100% { opacity: 0; transform: translateX(-50%) translateY(-3px); }
  }

</style>