# viewnew
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ASCII</title>
  <!-- Telegram Mini App SDK -->
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    :root {
      --bg-color: #0d1117;
      --fg-color: #c88a4b;
      --glow-color: rgba(200, 138, 75, 0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: var(--bg-color);
      color: var(--fg-color);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
    }

    /* Pure centered rotating ASCII canvas */
    #ascii {
      margin: 0;
      padding: 0;
      white-space: pre;
      text-align: center;
      font-weight: 700;
      line-height: 0.92;
      letter-spacing: 0.06em;
      font-size: clamp(7px, 2.35vw, 15px);
      text-shadow:
        0 0 8px var(--glow-color),
        0 0 20px rgba(200, 138, 75, 0.16);
      will-change: contents;
    }

    @media (max-height: 560px) {
      #ascii {
        font-size: clamp(6px, 2.2vh, 13px);
      }
    }
  </style>
</head>
<body>
  <pre id="ascii" aria-label="Rotating 3D ASCII poop"></pre>

  <script>
    (function () {
      // --- 1. Telegram Web App SDK initialization & theme adaptation ---
      const tg = window.Telegram && window.Telegram.WebApp ? window.Telegram.WebApp : null;

      function applyTelegramTheme() {
        const root = document.documentElement;
        if (!tg) return;

        const p = tg.themeParams || {};
        if (p.bg_color) {
          root.style.setProperty('--bg-color', p.bg_color);
        }

        if (tg.colorScheme === 'light') {
          root.style.setProperty('--fg-color', '#7c4a1d');
          root.style.setProperty('--glow-color', 'rgba(124, 74, 29, 0.22)');
        } else {
          root.style.setProperty('--fg-color', '#c88a4b');
          root.style.setProperty('--glow-color', 'rgba(200, 138, 75, 0.35)');
        }
      }

      if (tg) {
        try {
          tg.ready();
          tg.expand();
          applyTelegramTheme();
          tg.onEvent('themeChanged', applyTelegramTheme);
        } catch (err) {
          // Gracefully continue if opened outside Telegram
        }
      }

      // --- 2. 3D Pseudo-ASCII Poop Swirl Renderer ---
      const asciiEl = document.getElementById('ascii');

      // Character grid dimensions (kept compact & crisp for mobile + desktop)
      const WIDTH = 46;
      const HEIGHT = 26;

      // Luminance ramp from dark shadow to bright highlight
      const SHADE = " .,-~:;=!*#$@";

      // Lighting direction (normalized)
      const LX = -0.35;
      const LY = 0.65;
      const LZ = -0.68;

      let angleY = 0;
      let lastTime = performance.now();

      // Subtle vertical tilt for a classic 3D view
      const TILT_X = 0.28;
      const cosX = Math.cos(TILT_X);
      const sinX = Math.sin(TILT_X);

      // Build the 3D coiled swirl surface parametrically
      // t goes from 0 (bottom base coil) to 1 (top curled tip)
      function renderFrame(dt) {
        // Smooth continuous rotation speed (radians per second)
        angleY += dt * 1.65;
        const cosY = Math.cos(angleY);
        const sinY = Math.sin(angleY);

        const size = WIDTH * HEIGHT;
        const zBuffer = new Float32Array(size);
        const output = new Array(size).fill(' ');

        // 1) Coiled soft-serve swirl body
        const T_STEPS = 240;     // Along the ascending spiral
        const PHI_STEPS = 32;    // Around the tube cross-section
        const TOTAL_TURNS = 2.65;

        for (let i = 0; i < T_STEPS; i++) {
          const t = i / (T_STEPS - 1);

          // Spiral centerline tapers from wide bottom base to pointed top tip
          const theta = t * Math.PI * 2 * TOTAL_TURNS;
          const baseRadius = 1.42 * Math.pow(1 - t, 0.92);

          // Subtle curve of the very top tip to give the iconic silhouette
          const tipBendX = t > 0.78 ? Math.pow((t - 0.78) / 0.22, 2) * 0.42 : 0;

          // Center of the coil tube
          const cx = baseRadius * Math.cos(theta) + tipBendX;
          const cy = -1.65 + t * 3.55;
          const cz = baseRadius * Math.sin(theta);

          // Radius of the tube itself (plump base, tapering tip)
          const tubeR = 0.72 * Math.pow(1 - t, 0.65) + 0.09;

          // Radial outward unit vector from vertical axis
          const rx = Math.cos(theta);
          const rz = Math.sin(theta);

          for (let j = 0; j < PHI_STEPS; j++) {
            const phi = (j / PHI_STEPS) * Math.PI * 2;
            const cosP = Math.cos(phi);
            const sinP = Math.sin(phi);

            // Surface normal in local object space
            const nx0 = cosP * rx;
            const ny0 = sinP;
            const nz0 = cosP * rz;

            // Surface point in local object space
            const px0 = cx + tubeR * nx0;
            const py0 = cy + tubeR * ny0;
            const pz0 = cz + tubeR * nz0;

            // Rotate point around Y axis
            const px1 = px0 * cosY + pz0 * sinY;
            const pz1 = -px0 * sinY + pz0 * cosY;
            const py1 = py0;

            // Tilt around X axis for better 3D perspective
            const py2 = py1 * cosX - pz1 * sinX;
            const pz2 = py1 * sinX + pz1 * cosX;

            // Rotate normal with the same transforms
            const nx1 = nx0 * cosY + nz0 * sinY;
            const nz1 = -nx0 * sinY + nz0 * cosY;
            const ny1 = ny0;

            const ny2 = ny1 * cosX - nz1 * sinX;
            const nz2 = ny1 * sinX + nz1 * cosX;

            // Perspective projection
            const camDist = 6.8;
            const ooz = 1 / (pz2 + camDist);
            const xp = Math.floor(WIDTH / 2 + px1 * 18.5 * ooz * 1.9);
            const yp = Math.floor(HEIGHT / 2 - py2 * 18.5 * ooz * 1.0);

            if (xp < 0 || xp >= WIDTH || yp < 0 || yp >= HEIGHT) continue;

            const idx = xp + yp * WIDTH;
            if (ooz > zBuffer[idx]) {
              zBuffer[idx] = ooz;

              // Lambertian diffuse shading + soft ambient floor
              const dot = nx1 * LX + ny2 * LY + nz2 * LZ;
              let lum = Math.max(0.08, Math.min(1, (dot + 0.55) / 1.45));

              // Slight rim boost so silhouette stays crisp while spinning
              const rim = 1 - Math.abs(nz2);
              lum = Math.min(1, lum + rim * 0.14);

              const shadeIdx = Math.min(
                SHADE.length - 1,
                Math.max(1, Math.floor(lum * (SHADE.length - 1)))
              );
              output[idx] = SHADE[shadeIdx];
            }
          }
        }

        // 2) Cute minimal eyes & smile embedded on the front face
        const facePoints = [
          // Left eye
          { x: -0.46, y: -0.52, z: 1.56, ch: '●' },
          // Right eye
          { x: 0.46, y: -0.52, z: 1.56, ch: '●' },
          // Tiny curved smile
          { x: -0.26, y: -0.92, z: 1.54, ch: '\\' },
          { x: 0.0, y: -0.98, z: 1.58, ch: '_' },
          { x: 0.26, y: -0.92, z: 1.54, ch: '/' }
        ];

        for (let k = 0; k < facePoints.length; k++) {
          const fp = facePoints[k];
          const px1 = fp.x * cosY + fp.z * sinY;
          const pz1 = -fp.x * sinY + fp.z * cosY;
          const py1 = fp.y;

          const py2 = py1 * cosX - pz1 * sinX;
          const pz2 = py1 * sinX + pz1 * cosX;

          const camDist = 6.8;
          const ooz = 1 / (pz2 + camDist);
          const xp = Math.floor(WIDTH / 2 + px1 * 18.5 * ooz * 1.9);
          const yp = Math.floor(HEIGHT / 2 - py2 * 18.5 * ooz * 1.0);

          if (xp < 0 || xp >= WIDTH || yp < 0 || yp >= HEIGHT) continue;
          const idx = xp + yp * WIDTH;

          // Only draw face features when facing towards the viewer
          if (pz2 > -0.15 && ooz >= zBuffer[idx] - 0.025) {
            zBuffer[idx] = ooz + 0.01;
            output[idx] = fp.ch;
          }
        }

        // Convert character buffer into lines
        let frame = '';
        for (let y = 0; y < HEIGHT; y++) {
          frame += output.slice(y * WIDTH, (y + 1) * WIDTH).join('') + '\n';
        }
        asciiEl.textContent = frame;
      }

      function loop(now) {
        const dt = Math.min(0.05, (now - lastTime) / 1000);
        lastTime = now;
        renderFrame(dt);
        requestAnimationFrame(loop);
      }

      // Start smoothly on load
      renderFrame(0);
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
