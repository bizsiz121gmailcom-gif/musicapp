<!DOCTYPE html>
<html lang="uz" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aura — Ambient Sound & Focus Studio</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;1,500&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #09090b;
      color: #f4f4f5;
      overflow-x: hidden;
    }

    .font-serif-title {
      font-family: 'Playfair Display', serif;
    }

    /* Yumshoq orqa fon animatsiyasi */
    .ambient-bg {
      position: fixed;
      inset: 0;
      z-index: -1;
      background:
        radial-gradient(circle at 15% 20%, rgba(16, 185, 129, 0.12), transparent 40%),
        radial-gradient(circle at 85% 30%, rgba(56, 189, 248, 0.12), transparent 45%),
        radial-gradient(circle at 50% 85%, rgba(139, 92, 246, 0.10), transparent 50%),
        #09090b;
      transition: background 1s ease;
    }

    .glass-panel {
      background: rgba(24, 24, 27, 0.55);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.08);
      box-shadow: 0 20px 50px -15px rgba(0, 0, 0, 0.7);
    }

    /* Custom Range Slider */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }

    input[type="range"]::-webkit-slider-runnable-track {
      height: 6px;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.12);
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      margin-top: -5px;
      background-color: #f4f4f5;
      height: 16px;
      width: 16px;
      border-radius: 9999px;
      box-shadow: 0 0 12px rgba(255, 255, 255, 0.5);
      transition: transform 0.15s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.2);
    }

    /* Nafas olish animatsiyasi */
    @keyframes breathe {
      0%, 100% { transform: scale(1); opacity: 0.45; }
      50% { transform: scale(1.18); opacity: 0.85; }
    }

    .breathing-ring {
      animation: breathe 8s ease-in-out infinite;
    }

    .card-active {
      border-color: rgba(52, 211, 153, 0.55) !important;
      background: rgba(16, 185, 129, 0.10) !important;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-emerald-500/30 selection:text-emerald-200">

  <!-- Orqa fon -->
  <div class="ambient-bg" id="ambientBg"></div>

  <!-- Yuqori qism (Header) -->
  <header class="w-full max-w-6xl mx-auto px-4 sm:px-6 pt-6 pb-4 flex items-center justify-between">
    <div class="flex items-center gap-3">
      <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-emerald-400 to-sky-400 flex items-center justify-center shadow-lg shadow-emerald-500/20">
        <svg class="w-5 h-5 text-zinc-950" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v18m-6-9v6m12-10v10M9 7v10m6-8v6"/>
        </svg>
      </div>
      <div>
        <h1 class="font-serif-title text-2xl tracking-wide text-white leading-none">Aura</h1>
        <p class="text-[11px] uppercase tracking-[0.2em] text-zinc-400 mt-1">Sound & Focus Studio</p>
      </div>
    </div>

    <div class="flex items-center gap-2 sm:gap-3">
      <button id="presetRelaxBtn" class="px-3.5 py-2 rounded-full text-xs font-medium bg-zinc-900/80 hover:bg-zinc-800 border border-white/10 text-zinc-300 transition">
        Dam olish
      </button>
      <button id="presetFocusBtn" class="px-3.5 py-2 rounded-full text-xs font-medium bg-zinc-900/80 hover:bg-zinc-800 border border-white/10 text-zinc-300 transition">
        Chuqur ish
      </button>
      <button id="masterMuteBtn" class="p-2.5 rounded-full bg-zinc-900/80 hover:bg-zinc-800 border border-white/10 text-zinc-200 transition" title="Barcha tovushlarni o'chirish/yoqish">
        <svg id="masterIconOn" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM15.54 8.46a5 5 0 010 7.07M19.07 4.93a10 10 0 010 14.14"/>
        </svg>
        <svg id="masterIconOff" class="w-4 h-4 hidden text-rose-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM23 9l-6 6M17 9l6 6"/>
        </svg>
      </button>
    </div>
  </header>

  <!-- Asosiy kontent -->
  <main class="flex-1 w-full max-w-6xl mx-auto px-4 sm:px-6 py-6 flex flex-col items-center">

    <!-- Sarlavha va Nafas mashqi indikatori -->
    <div class="text-center max-w-xl mx-auto mb-10 relative">
      <div class="absolute inset-0 -top-8 flex items-center justify-center pointer-events-none">
        <div class="w-48 h-48 rounded-full border border-emerald-400/20 breathing-ring"></div>
      </div>
      <p id="breathGuide" class="text-xs uppercase tracking-[0.25em] text-emerald-400 font-semibold mb-3">
        Tovushlarni birlashtiring va tinchlaning
      </p>
      <h2 class="font-serif-title text-3xl sm:text-5xl text-white leading-tight">
        O'zingizning ideal <span class="italic text-emerald-300">muhitingizni</span> yarating
      </h2>
      <p class="text-sm text-zinc-400 mt-3">
        Barcha tovushlar brauzeringizning o'zida real vaqtda sintez qilinadi — hech qanday internet yoki yuklab olish shart emas.
      </p>
    </div>

    <!-- Tovush kartochkalari (Sound Mixer Grid) -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5 w-full mb-10">

      <!-- 1. Yomg'ir -->
      <div class="glass-panel rounded-3xl p-6 flex flex-col justify-between transition duration-300 sound-card" data-sound="rain">
        <div class="flex items-center justify-between mb-6">
          <div class="w-12 h-12 rounded-2xl bg-sky-500/15 text-sky-300 flex items-center justify-center text-2xl">
            🌧️
          </div>
          <button class="toggle-sound px-3 py-1 rounded-full text-xs font-semibold bg-white/5 hover:bg-white/10 text-zinc-300 transition">
            Yoqish
          </button>
        </div>
        <div>
          <h3 class="text-lg font-semibold text-white">Yomg'ir</h3>
          <p class="text-xs text-zinc-400 mb-4">Derazaga urilayotgan mayin yomg'ir</p>
          <input type="range" min="0" max="1" step="0.01" value="0.5" class="w-full volume-slider" />
        </div>
      </div>

      <!-- 2. Gulxan -->
      <div class="glass-panel rounded-3xl p-6 flex flex-col justify-between transition duration-300 sound-card" data-sound="fire">
        <div class="flex items-center justify-between mb-6">
          <div class="w-12 h-12 rounded-2xl bg-amber-500/15 text-amber-300 flex items-center justify-center text-2xl">
            🔥
          </div>
          <button class="toggle-sound px-3 py-1 rounded-full text-xs font-semibold bg-white/5 hover:bg-white/10 text-zinc-300 transition">
            Yoqish
          </button>
        </div>
        <div>
          <h3 class="text-lg font-semibold text-white">Issiq gulxan</h3>
          <p class="text-xs text-zinc-400 mb-4">Tinchlantiruvchi o'tin qarsillashi</p>
          <input type="range" min="0" max="1" step="0.01" value="0.45" class="w-full volume-slider" />
        </div>
      </div>

      <!-- 3. Shamol -->
      <div class="glass-panel rounded-3xl p-6 flex flex-col justify-between transition duration-300 sound-card" data-sound="wind">
        <div class="flex items-center justify-between mb-6">
          <div class="w-12 h-12 rounded-2xl bg-emerald-500/15 text-emerald-300 flex items-center justify-center text-2xl">
            🍃
          </div>
          <button class="toggle-sound px-3 py-1 rounded-full text-xs font-semibold bg-white/5 hover:bg-white/10 text-zinc-300 transition">
            Yoqish
          </button>
        </div>
        <div>
          <h3 class="text-lg font-semibold text-white">Tog' shamoli</h3>
          <p class="text-xs text-zinc-400 mb-4">O'rmon bo'ylab esayotgan shabada</p>
          <input type="range" min="0" max="1" step="0.01" value="0.4" class="w-full volume-slider" />
        </div>
      </div>

      <!-- 4. Chuqur Fazo (Cosmic Drone) -->
      <div class="glass-panel rounded-3xl p-6 flex flex-col justify-between transition duration-300 sound-card" data-sound="space">
        <div class="flex items-center justify-between mb-6">
          <div class="w-12 h-12 rounded-2xl bg-violet-500/15 text-violet-300 flex items-center justify-center text-2xl">
            🌌
          </div>
          <button class="toggle-sound px-3 py-1 rounded-full text-xs font-semibold bg-white/5 hover:bg-white/10 text-zinc-300 transition">
            Yoqish
          </button>
        </div>
        <div>
          <h3 class="text-lg font-semibold text-white">Chuqur fazo</h3>
          <p class="text-xs text-zinc-400 mb-4">Meditatsiya va diqqat uchun dron tovush</p>
          <input type="range" min="0" max="1" step="0.01" value="0.35" class="w-full volume-slider" />
        </div>
      </div>
    </div>

    <!-- Kutish taymeri (Sleep Timer) va Status -->
    <div class="glass-panel rounded-full px-5 py-3 flex flex-wrap items-center justify-center gap-4 text-xs">
      <span class="text-zinc-400 font-medium flex items-center gap-2">
        <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
        </svg>
        Uyqu taymeri:
      </span>
      <div class="flex items-center gap-1.5">
        <button data-timer="15" class="sleep-btn px-3 py-1 rounded-full bg-white/5 hover:bg-white/15 text-zinc-300 transition">15 daq</button>
        <button data-timer="30" class="sleep-btn px-3 py-1 rounded-full bg-white/5 hover:bg-white/15 text-zinc-300 transition">30 daq</button>
        <button data-timer="60" class="sleep-btn px-3 py-1 rounded-full bg-white/5 hover:bg-white/15 text-zinc-300 transition">60 daq</button>
        <button data-timer="0" class="sleep-btn px-3 py-1 rounded-full bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 transition hidden" id="cancelTimerBtn">Bekor qilish</button>
      </div>
      <span id="timerStatus" class="font-mono text-emerald-400 font-semibold hidden">00:00</span>
    </div>

  </main>

  <!-- Pastki qism (Footer) -->
  <footer class="w-full max-w-6xl mx-auto px-4 sm:px-6 py-5 text-center text-xs text-zinc-500">
    Aura Studio • Web Audio API yordamida yaratilgan real-vaqt ovoz sintezatori
  </footer>

  <script>
    // Web Audio API konteksti
    let audioCtx = null;
    let masterGain = null;
    let isMasterMuted = false;

    const activeNodes = {};

    function initAudio() {
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AudioContext();
        masterGain = audioCtx.createGain();
        masterGain.gain.value = 1;
        masterGain.connect(audioCtx.destination);
      }
      if (audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
    }

    // Oq/Pushti/Jigarrang shovqin buferi yaratish
    function createNoiseBuffer(type = 'pink') {
      const bufferSize = audioCtx.sampleRate * 3;
      const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
      const output = buffer.getChannelData(0);

      if (type === 'white') {
        for (let i = 0; i < bufferSize; i++) {
          output[i] = Math.random() * 2 - 1;
        }
      } else if (type === 'pink') {
        let b0 = 0, b1 = 0, b2 = 0, b3 = 0, b4 = 0, b5 = 0, b6 = 0;
        for (let i = 0; i < bufferSize; i++) {
          const white = Math.random() * 2 - 1;
          b0 = 0.99886 * b0 + white * 0.0555179;
          b1 = 0.99332 * b1 + white * 0.0750759;
          b2 = 0.96900 * b2 + white * 0.1538520;
          b3 = 0.86650 * b3 + white * 0.3104856;
          b4 = 0.55000 * b4 + white * 0.5329522;
          b5 = -0.7616 * b5 - white * 0.0168980;
          output[i] = (b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362) * 0.05;
          b6 = white * 0.115926;
        }
      } else if (type === 'brown') {
        let lastOut = 0.0;
        for (let i = 0; i < bufferSize; i++) {
          const white = Math.random() * 2 - 1;
          output[i] = (lastOut + (0.02 * white)) / 1.02;
          lastOut = output[i];
          output[i] *= 0.25;
        }
      }
      return buffer;
    }

    // Tovushlarni yoqish mantiqi
    function startSound(type, initialVolume) {
      initAudio();
      if (activeNodes[type]) return;

      const gainNode = audioCtx.createGain();
      gainNode.gain.setValueAtTime(0.001, audioCtx.currentTime);
      gainNode.gain.exponentialRampToValueAtTime(Math.max(0.001, initialVolume), audioCtx.currentTime + 0.6);
      gainNode.connect(masterGain);

      let sourceNodes = [];

      if (type === 'rain') {
        const src = audioCtx.createBufferSource();
        src.buffer = createNoiseBuffer('pink');
        src.loop = true;
        const filter = audioCtx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.value = 1200;
        src.connect(filter);
        filter.connect(gainNode);
        src.start();
        sourceNodes.push(src);
      } else if (type === 'wind') {
        const src = audioCtx.createBufferSource();
        src.buffer = createNoiseBuffer('brown');
        src.loop = true;
        const filter = audioCtx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.value = 320;
        filter.Q.value = 1.5;

        // Shamol esish effekti uchun LFO
        const lfo = audioCtx.createOscillator();
        const lfoGain = audioCtx.createGain();
        lfo.frequency.value = 0.12;
        lfoGain.gain.value = 180;
        lfo.connect(lfoGain);
        lfoGain.connect(filter.frequency);

        src.connect(filter);
        filter.connect(gainNode);
        src.start();
        lfo.start();
        sourceNodes.push(src, lfo);
      } else if (type === 'fire') {
        const src = audioCtx.createBufferSource();
        src.buffer = createNoiseBuffer('brown');
        src.loop = true;
        const filter = audioCtx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.value = 500;
        src.connect(filter);
        filter.connect(gainNode);
        src.start();
        sourceNodes.push(src);
      } else if (type === 'space') {
        // Chuqur fazo garmonik dron tovushi
        const freqs = [65.41, 98.00, 130.81]; // C2, G2, C3
        freqs.forEach(f => {
          const osc = audioCtx.createOscillator();
          osc.type = 'sine';
          osc.frequency.value = f;
          const oscGain = audioCtx.createGain();
          oscGain.gain.value = 0.18;
          osc.connect(oscGain);
          oscGain.connect(gainNode);
          osc.start();
          sourceNodes.push(osc);
        });
      }

      activeNodes[type] = { gainNode, sourceNodes };
    }

    function stopSound(type) {
      const node = activeNodes[type];
      if (!node || !audioCtx) return;

      const now = audioCtx.currentTime;
      node.gainNode.gain.cancelScheduledValues(now);
      node.gainNode.gain.setValueAtTime(node.gainNode.gain.value, now);
      node.gainNode.gain.exponentialRampToValueAtTime(0.0001, now + 0.4);

      setTimeout(() => {
        node.sourceNodes.forEach(s => {
          try { s.stop(); } catch (e) {}
        });
        node.gainNode.disconnect();
      }, 450);

      delete activeNodes[type];
    }

    function updateCardUI(card, isActive) {
      const btn = card.querySelector('.toggle-sound');
      if (isActive) {
        card.classList.add('card-active');
        btn.textContent = 'O‘chirish';
        btn.classList.add('bg-emerald-500/20', 'text-emerald-300');
      } else {
        card.classList.remove('card-active');
        btn.textContent = 'Yoqish';
        btn.classList.remove('bg-emerald-500/20', 'text-emerald-300');
      }
    }

    // Kartochka hodisalari
    document.querySelectorAll('.sound-card').forEach(card => {
      const type = card.dataset.sound;
      const btn = card.querySelector('.toggle-sound');
      const slider = card.querySelector('.volume-slider');

      btn.addEventListener('click', () => {
        if (activeNodes[type]) {
          stopSound(type);
          updateCardUI(card, false);
        } else {
          startSound(type, parseFloat(slider.value));
          updateCardUI(card, true);
        }
      });

      slider.addEventListener('input', () => {
        const val = parseFloat(slider.value);
        if (activeNodes[type] && audioCtx) {
          activeNodes[type].gainNode.gain.setTargetAtTime(val, audioCtx.currentTime, 0.08);
        }
      });
    });

    // Preset tugmalari
    function applyPreset(settings) {
      document.querySelectorAll('.sound-card').forEach(card => {
        const type = card.dataset.sound;
        const slider = card.querySelector('.volume-slider');
        if (settings[type] !== undefined) {
          slider.value = settings[type];
          if (!activeNodes[type]) {
            startSound(type, settings[type]);
          } else {
            activeNodes[type].gainNode.gain.setTargetAtTime(settings[type], audioCtx.currentTime, 0.15);
          }
          updateCardUI(card, true);
        } else {
          stopSound(type);
          updateCardUI(card, false);
        }
      });
    }

    document.getElementById('presetRelaxBtn').addEventListener('click', () => {
      applyPreset({ rain: 0.5, fire: 0.45 });
    });

    document.getElementById('presetFocusBtn').addEventListener('click', () => {
      applyPreset({ rain: 0.35, wind: 0.25, space: 0.3 });
    });

    // Master Mute
    document.getElementById('masterMuteBtn').addEventListener('click', () => {
      initAudio();
      isMasterMuted = !isMasterMuted;
      masterGain.gain.setTargetAtTime(isMasterMuted ? 0 : 1, audioCtx.currentTime, 0.1);
      document.getElementById('masterIconOn').classList.toggle('hidden', isMasterMuted);
      document.getElementById('masterIconOff').classList.toggle('hidden', !isMasterMuted);
    });

    // Uyqu taymeri
    let sleepInterval = null;
    let sleepRemaining = 0;
    const timerStatus = document.getElementById('timerStatus');
    const cancelTimerBtn = document.getElementById('cancelTimerBtn');

    function stopAllSounds() {
      document.querySelectorAll('.sound-card').forEach(card => {
        stopSound(card.dataset.sound);
        updateCardUI(card, false);
      });
    }

    document.querySelectorAll('.sleep-btn[data-timer]').forEach(btn => {
      const mins = parseInt(btn.dataset.timer, 10);
      if (mins === 0) {
        btn.addEventListener('click', () => {
          clearInterval(sleepInterval);
          timerStatus.classList.add('hidden');
          cancelTimerBtn.classList.add('hidden');
        });
        return;
      }

      btn.addEventListener('click', () => {
        clearInterval(sleepInterval);
        sleepRemaining = mins * 60;
        timerStatus.classList.remove('hidden');
        cancelTimerBtn.classList.remove('hidden');

        const updateDisplay = () => {
          const m = String(Math.floor(sleepRemaining / 60)).padStart(2, '0');
          const s = String(sleepRemaining % 60).padStart(2, '0');
          timerStatus.textContent = `${m}:${s}`;
        };

        updateDisplay();
        sleepInterval = setInterval(() => {
          sleepRemaining--;
          if (sleepRemaining <= 0) {
            clearInterval(sleepInterval);
            stopAllSounds();
            timerStatus.textContent = 'To‘xtatildi';
            cancelTimerBtn.classList.add('hidden');
          } else {
            updateDisplay();
          }
        }, 1000);
      });
    });
  </script>
</body>
</html>
