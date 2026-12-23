<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="All songs in one web. Upload your own MP3 and WAV files, create playlists, add YouTube links, and enjoy a live audio visualizer.">
<title>All Songs in One Web · Your Music. Your Mood. Your World.</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;600&family=Manrope:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #05060a;
    --panel: #0b0d13;
    --line: #1b1f2b;
    --text: #e8ecf5;
    --muted: #6f7890;
    --cyan: #3ef0ff;
    --magenta: #ff3d9a;
    --violet: #8b5cff;
    --bass: 0;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  button, input, select { font: inherit; color: inherit; }
  button { background: none; border: 0; cursor: pointer; }
  :focus-visible { outline: 2px solid var(--cyan); outline-offset: 2px; }
  body {
    background: var(--bg);
    color: var(--text);
    font: 15px/1.5 "Manrope", system-ui, sans-serif;
    min-height: 100vh;
    padding-bottom: 112px;
  }

  /* Layout */
  .app { display: grid; grid-template-columns: minmax(0, 1fr) 340px; min-height: 100vh; }
  .main { display: flex; flex-direction: column; min-width: 0; }

  /* Stage + visualizer */
  .stage {
    position: relative;
    height: 52vh;
    min-height: 300px;
    overflow: hidden;
    isolation: isolate;
    border-bottom: 1px solid var(--line);
  }
  .stage::before {
    content: "";
    position: absolute;
    inset: -30%;
    z-index: -1;
    background: radial-gradient(closest-side, rgba(139, 92, 255, .45), transparent);
    opacity: calc(.2 + var(--bass) * 1.4);
    transform: scale(calc(1 + var(--bass) * .3));
    pointer-events: none;
  }
  .stage.drag { outline: 1px dashed var(--cyan); outline-offset: -12px; }
  #viz { position: absolute; inset: 0; width: 100%; height: 100%; }
  .now {
    position: absolute; left: 0; right: 0; bottom: 0;
    padding: 32px; max-width: 760px; z-index: 1;
  }
  .title {
    font: 600 clamp(1.4rem, 3.2vw, 2.6rem)/1.15 "Unbounded", sans-serif;
    letter-spacing: -.01em;
    overflow-wrap: anywhere;
    text-shadow: 0 0 calc(6px + var(--bass) * 36px) rgba(62, 240, 255, .55);
  }
  .sub { color: var(--muted); margin-top: 8px; }

  /* YouTube embed */
  .yt { display: none; padding: 20px 32px 0; }
  .yt iframe {
    display: block; width: 100%; max-width: 880px; aspect-ratio: 16 / 9;
    border: 0; border-radius: 12px; background: #000;
  }

  /* Intake */
  .intake { display: flex; flex-wrap: wrap; gap: 12px; padding: 20px 32px; align-items: center; }
  .btn {
    padding: 10px 16px; border: 1px solid var(--line); border-radius: 10px;
    background: var(--panel); transition: border-color .2s, color .2s;
  }
  .btn:hover { border-color: var(--cyan); color: var(--cyan); }
  .yt-form { display: flex; gap: 8px; flex: 1; min-width: 260px; flex-wrap: wrap; }
  .yt-form input {
    flex: 1; min-width: 0; background: var(--panel); border: 1px solid var(--line);
    border-radius: 10px; padding: 10px 14px;
  }
  .yt-form input:focus { outline: none; border-color: var(--magenta); }
  .msg { color: var(--magenta); font-size: .9em; width: 100%; min-height: 1.2em; }

  /* Playlist sidebar */
  .side {
    border-left: 1px solid var(--line); background: var(--panel);
    display: flex; flex-direction: column; min-height: 0;
  }
  .side-head { display: flex; gap: 8px; padding: 16px; border-bottom: 1px solid var(--line); }
  .side select {
    flex: 1; min-width: 0; background: var(--bg); border: 1px solid var(--line);
    border-radius: 8px; padding: 8px 10px;
  }
  .side .btn { padding: 8px 12px; }
  .tracks { list-style: none; overflow: auto; flex: 1; padding: 8px; }
  .track { display: flex; align-items: center; border-radius: 10px; }
  .track:hover { background: rgba(255, 255, 255, .03); }
  .t-play {
    flex: 1; min-width: 0; display: flex; align-items: center; gap: 12px;
    padding: 10px; text-align: left;
  }
  .idx { width: 22px; color: var(--muted); text-align: center; font-variant-numeric: tabular-nums; }
  .t-name { flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .track.on .t-name { color: var(--cyan); }
  .track.on .idx { color: var(--magenta); }
  .badge { font-size: .72rem; color: var(--muted); border: 1px solid var(--line); border-radius: 999px; padding: 1px 8px; }
  .t-del { color: var(--muted); font-size: 1.2rem; padding: 6px 10px; border-radius: 8px; }
  .t-del:hover { color: var(--magenta); }
  .empty { display: none; color: var(--muted); padding: 28px 24px; line-height: 1.6; overflow: auto; }
  .empty h2 { font: 600 1.05rem/1.3 "Unbounded", sans-serif; color: var(--text); margin-bottom: 10px; }
  .empty p + p { margin-top: 12px; }
  .empty ul { list-style: none; margin: 16px 0; display: grid; gap: 8px; }
  .empty li { color: var(--text); }
  .empty li::before {
    content: ""; display: inline-block; width: 6px; height: 6px; margin-right: 10px;
    border-radius: 50%; background: var(--cyan); box-shadow: 0 0 8px var(--cyan); vertical-align: middle;
  }
  .empty .tagline { color: var(--magenta); }

  /* Player bar */
  .player {
    position: fixed; left: 0; right: 0; bottom: 0; z-index: 10;
    display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 2fr) minmax(0, 1fr);
    gap: 24px; align-items: center; padding: 14px 24px;
    background: rgba(11, 13, 19, .9); backdrop-filter: blur(14px);
    border-top: 1px solid var(--line);
  }
  .np { min-width: 0; }
  .np-title { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .np-sub { color: var(--muted); font-size: .85rem; }
  .ctrls { display: flex; flex-direction: column; align-items: center; gap: 8px; width: 100%; }
  .btns { display: flex; align-items: center; gap: 10px; }
  .icon {
    width: 40px; height: 40px; display: grid; place-items: center;
    border-radius: 50%; color: var(--text); transition: color .2s;
  }
  .icon:hover { color: var(--cyan); }
  .icon.toggle { width: auto; padding: 0 8px; font-size: .8rem; color: var(--muted); }
  .icon.toggle.on { color: var(--cyan); }
  .play {
    width: 52px; height: 52px; color: #fff;
    background: linear-gradient(135deg, var(--magenta), var(--violet));
    box-shadow: 0 0 24px rgba(255, 61, 154, .45);
    transition: box-shadow .25s, transform .15s;
  }
  .play:hover { color: #fff; box-shadow: 0 0 34px rgba(255, 61, 154, .7); }
  .play:active { transform: scale(.96); }
  .seek {
    display: flex; align-items: center; gap: 10px; width: 100%;
    font-size: .8rem; color: var(--muted); font-variant-numeric: tabular-nums;
  }
  input[type="range"] {
    -webkit-appearance: none; appearance: none; flex: 1; min-width: 0;
    height: 4px; border-radius: 4px; background: var(--line); cursor: pointer;
  }
  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none; width: 12px; height: 12px; border-radius: 50%;
    background: var(--cyan); box-shadow: 0 0 10px var(--cyan);
  }
  input[type="range"]::-moz-range-thumb {
    width: 12px; height: 12px; border: 0; border-radius: 50%;
    background: var(--cyan); box-shadow: 0 0 10px var(--cyan);
  }
  input[type="range"]:disabled { opacity: .35; cursor: default; }
  .vol { justify-self: end; width: 100%; max-width: 200px; }

  .side-tools { display: flex; gap: 8px; padding: 12px 16px; border-bottom: 1px solid var(--line); }
  .side-tools input {
    flex: 1; min-width: 0; background: var(--bg); border: 1px solid var(--line);
    border-radius: 8px; padding: 8px 10px;
  }
  .side-tools input:focus { outline: none; border-color: var(--cyan); }
  .side-tools .btn { padding: 8px 12px; white-space: nowrap; }
  .side-tools .btn.on { border-color: var(--magenta); color: var(--magenta); }
  .t-meta { flex: 1; min-width: 0; display: flex; flex-direction: column; }
  .t-meta .t-name { flex: none; }
  .t-artist { color: var(--muted); font-size: .82rem; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .fav { color: var(--muted); font-size: 1rem; padding: 6px 8px; border-radius: 8px; }
  .fav:hover { color: var(--magenta); }
  .fav.on { color: var(--magenta); }
  .nomatch { color: var(--muted); padding: 16px; list-style: none; }

  /* Responsive */
  @media (max-width: 820px) {
    .app { grid-template-columns: 1fr; }
    .side { border-left: 0; border-top: 1px solid var(--line); }
    .stage { height: 40vh; min-height: 260px; }
    .now, .intake, .yt { padding-left: 20px; padding-right: 20px; }
    .player { grid-template-columns: 1fr; gap: 12px; padding: 12px 16px; }
    .vol { display: none; }
    body { padding-bottom: 170px; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before { transition: none !important; }
  }
</style>
</head>
<body>
<div class="app">
  <main class="main">
    <section class="stage" id="stage">
      <canvas id="viz" aria-hidden="true"></canvas>
      <div class="now">
        <h1 class="title" id="title">Your Music. Your Mood. Your World.</h1>
        <p class="sub" id="sub">Press Play and Feel the Music!</p>
      </div>
    </section>

    <div class="yt" id="ytWrap">
      <iframe id="ytFrame" allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen title="YouTube player"></iframe>
    </div>

    <section class="intake">
      <label class="btn" for="fileInput">Add audio files</label>
      <input type="file" id="fileInput" accept=".mp3,.wav,audio/mpeg,audio/wav" multiple hidden>
      <form class="yt-form" id="ytForm">
        <input id="ytUrl" type="text" inputmode="url" placeholder="Paste a YouTube link" aria-label="YouTube link">
        <button class="btn" type="submit">Add link</button>
        <p class="msg" id="msg" role="status"></p>
      </form>
    </section>
  </main>

  <aside class="side">
    <div class="side-head">
      <select id="listSelect" aria-label="Playlist"></select>
      <button class="btn" id="newList" type="button">New</button>
      <button class="btn" id="delList" type="button">Delete</button>
    </div>
    <div class="side-tools">
      <input type="search" id="search" placeholder="Search songs" aria-label="Search songs">
      <button class="btn" id="favFilter" type="button">♥ Favorites</button>
    </div>
    <ol class="tracks" id="tracks"></ol>
    <div class="empty" id="empty">
      <h2>All songs in one web</h2>
      <p>Enjoy all your favorite music in one place. Upload your MP3 and WAV files, create playlists, organize your songs, and enjoy a beautiful music experience.</p>
      <ul>
        <li>Play all your favorite songs</li>
        <li>Upload MP3 and WAV files</li>
        <li>Create your own playlists</li>
        <li>Control volume and playback</li>
        <li>Enjoy a live audio visualizer</li>
        <li>Modern minimalist dark-mode design</li>
        <li>Add YouTube music links</li>
      </ul>
      <p>Add audio files above, or drop them anywhere on the page.</p>
      <p class="tagline">One website. All your music. Endless vibes.</p>
    </div>
  </aside>
</div>

<footer class="player">
  <div class="np">
    <div class="np-title" id="npTitle">Nothing playing</div>
    <div class="np-sub" id="npSub">Select a track to start</div>
  </div>

  <div class="ctrls">
    <div class="btns">
      <button class="icon toggle" id="shuffleBtn" type="button" aria-pressed="false">Shuffle</button>
      <button class="icon" id="prevBtn" type="button" aria-label="Previous track">
        <svg viewBox="0 0 24 24" width="22" height="22"><path d="M6 6h2v12H6zM9.5 12L18 6v12z" fill="currentColor"/></svg>
      </button>
      <button class="icon play" id="playBtn" type="button" aria-label="Play">
        <svg viewBox="0 0 24 24" width="24" height="24"><path d="M8 5v14l11-7z" fill="currentColor"/></svg>
      </button>
      <button class="icon" id="nextBtn" type="button" aria-label="Next track">
        <svg viewBox="0 0 24 24" width="22" height="22"><path d="M16 6h2v12h-2zM6 6l8.5 6L6 18z" fill="currentColor"/></svg>
      </button>
      <button class="icon toggle" id="repeatBtn" type="button" aria-pressed="false">Repeat</button>
    </div>
    <div class="seek">
      <span id="cur">0:00</span>
      <input type="range" id="seek" min="0" max="1000" value="0" aria-label="Seek" disabled>
      <span id="dur">0:00</span>
    </div>
  </div>

  <div class="vol">
    <input type="range" id="vol" min="0" max="1" step="0.01" value="0.8" aria-label="Volume">
  </div>
</footer>

<script>
(() => {
  const $ = (s) => document.querySelector(s);
  const uid = () => Math.random().toString(36).slice(2, 9);
  const esc = (s) => s.replace(/[&<>"']/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
  const fmt = (s) => (isFinite(s) ? `${Math.floor(s / 60)}:${String(Math.floor(s % 60)).padStart(2, "0")}` : "0:00");
  const ICON_PLAY = '<svg viewBox="0 0 24 24" width="24" height="24"><path d="M8 5v14l11-7z" fill="currentColor"/></svg>';
  const ICON_PAUSE = '<svg viewBox="0 0 24 24" width="24" height="24"><path d="M6 5h4v14H6zM14 5h4v14h-4z" fill="currentColor"/></svg>';

  // ---------- State ----------
  const state = {
    lists: [{ id: uid(), name: "Library", tracks: [] }],
    activeId: null,
    play: { listId: null, index: -1 },
    playing: false,
    mode: "local",          // "local" (audio element) or "yt" (embed)
    shuffle: false,
    repeat: false,
    query: "",
    onlyFavs: false,
  };
  state.activeId = state.lists[0].id;

  const activeList = () => state.lists.find((l) => l.id === state.activeId);
  const playList = () => state.lists.find((l) => l.id === state.play.listId);
  const nowTrack = () => (playList() && playList().tracks[state.play.index]) || null;

  // ---------- Audio + Web Audio graph ----------
  const audio = new Audio();
  audio.preload = "auto";
  audio.volume = 0.8;

  let actx = null, analyser = null, freqData = null, timeData = null;

  // Created on the first user gesture, because browsers require one to start audio.
  function ensureGraph() {
    if (actx) {
      if (actx.state === "suspended") actx.resume();
      return;
    }
    actx = new (window.AudioContext || window.webkitAudioContext)();
    const source = actx.createMediaElementSource(audio);
    analyser = actx.createAnalyser();
    analyser.fftSize = 2048;
    analyser.smoothingTimeConstant = 0.8;
    source.connect(analyser);
    analyser.connect(actx.destination);
    freqData = new Uint8Array(analyser.frequencyBinCount);
    timeData = new Uint8Array(analyser.fftSize);
  }

  audio.addEventListener("play", () => { if (state.mode === "local") { state.playing = true; render(); } });
  audio.addEventListener("pause", () => { if (state.mode === "local") { state.playing = false; render(); } });
  audio.addEventListener("ended", () => step(1));
  audio.addEventListener("loadedmetadata", () => { $("#dur").textContent = fmt(audio.duration); });
  audio.addEventListener("timeupdate", () => {
    if (state.mode !== "local") return;
    $("#cur").textContent = fmt(audio.currentTime);
    if (!seekDragging && audio.duration) $("#seek").value = (audio.currentTime / audio.duration) * 1000;
  });

  // ---------- YouTube embed control (postMessage API) ----------
  function ytCmd(func) {
    $("#ytFrame").contentWindow?.postMessage(JSON.stringify({ event: "command", func, args: [] }), "*");
  }

  // ---------- Playback ----------
  function setMode(mode) {
    state.mode = mode;
    const isYt = mode === "yt";
    $("#ytWrap").style.display = isYt ? "block" : "none";
    $("#seek").disabled = isYt;
    if (!isYt) $("#ytFrame").src = "about:blank";
  }

  function stopAll() {
    audio.pause();
    setMode("local");
    $("#ytFrame").src = "about:blank";
    state.play = { listId: null, index: -1 };
    state.playing = false;
    $("#cur").textContent = "0:00";
    $("#dur").textContent = "0:00";
    $("#seek").value = 0;
  }

  async function playAt(listId, index) {
    const list = state.lists.find((l) => l.id === listId);
    const t = list && list.tracks[index];
    if (!t) return;
    state.play = { listId, index };
    ensureGraph();

    if (t.type === "yt") {
      audio.pause();                       // set mode first so the async pause event is ignored
      setMode("yt");
      $("#ytFrame").src = `https://www.youtube.com/embed/${t.ytId}?enablejsapi=1&autoplay=1&rel=0`;
      state.playing = true;
    } else {
      setMode("local");
      audio.src = t.url;
      try {
        await audio.play();
      } catch (err) {
        state.playing = false;
        showMsg("The browser blocked playback. Press Play again.");
        console.error(err);
      }
    }
    render();
  }

  function togglePlay() {
    const t = nowTrack();
    if (!t) {
      const l = activeList();
      if (l.tracks.length) playAt(l.id, 0);
      return;
    }
    if (state.mode === "yt") {
      ytCmd(state.playing ? "pauseVideo" : "playVideo");
      state.playing = !state.playing;
      render();
    } else if (audio.paused) {
      ensureGraph();
      audio.play();
    } else {
      audio.pause();
    }
  }

  function step(dir) {
    const l = playList();
    if (!l || !l.tracks.length) return;
    let i;
    if (state.shuffle && l.tracks.length > 1) {
      do { i = Math.floor(Math.random() * l.tracks.length); } while (i === state.play.index);
    } else {
      i = state.play.index + dir;
      if (i >= l.tracks.length) {
        if (!state.repeat) { audio.pause(); state.playing = false; render(); return; }
        i = 0;
      }
      if (i < 0) i = l.tracks.length - 1;
    }
    playAt(l.id, i);
  }

  // ---------- Adding media ----------
  function addFiles(files) {
    const list = activeList();
    let added = 0;
    for (const f of files) {
      if (!/^audio\//.test(f.type) && !/\.(mp3|wav)$/i.test(f.name)) continue;
      list.tracks.push({
        id: uid(), type: "local",
        title: f.name.replace(/\.[^.]+$/, ""),
        url: URL.createObjectURL(f),
      });
      added++;
    }
    if (added) render();
    else showMsg("Only MP3 and WAV files are supported.");
  }

  function addYouTube(url) {
    const m = url.match(/(?:youtube\.com\/(?:watch\?(?:.*&)?v=|embed\/|shorts\/|live\/)|youtu\.be\/)([\w-]{11})/);
    if (!m) { showMsg("That doesn't look like a YouTube link."); return false; }
    activeList().tracks.push({ id: uid(), type: "yt", title: `YouTube video · ${m[1]}`, ytId: m[1] });
    render();
    return true;
  }

  function showMsg(text) {
    $("#msg").textContent = text;
    clearTimeout(showMsg.t);
    showMsg.t = setTimeout(() => { $("#msg").textContent = ""; }, 3500);
  }

  // ---------- Removing and playlists ----------
  function removeTrack(i) {
    const l = activeList();
    const t = l.tracks[i];
    if (state.play.listId === l.id) {
      if (state.play.index === i) stopAll();
      else if (state.play.index > i) state.play.index--;
    }
    if (t.type === "local") URL.revokeObjectURL(t.url);
    l.tracks.splice(i, 1);
    render();
  }

  function newPlaylist() {
    const name = (window.prompt("Playlist name", `Playlist ${state.lists.length + 1}`) || "").trim();
    if (!name) return;
    const list = { id: uid(), name, tracks: [] };
    state.lists.push(list);
    state.activeId = list.id;
    render();
  }

  function deletePlaylist() {
    const l = activeList();
    if (state.lists.length < 2) return;
    if (!window.confirm(`Delete "${l.name}"?`)) return;
    if (state.play.listId === l.id) stopAll();
    l.tracks.forEach((t) => { if (t.type === "local") URL.revokeObjectURL(t.url); });
    state.lists = state.lists.filter((x) => x.id !== l.id);
    state.activeId = state.lists[0].id;
    render();
  }

  // ---------- Rendering ----------
  function render() {
    const sel = $("#listSelect");
    sel.innerHTML = state.lists
      .map((l) => `<option value="${l.id}">${esc(l.name)} (${l.tracks.length})</option>`).join("");
    sel.value = state.activeId;

    const l = activeList();
    $("#delList").disabled = state.lists.length < 2;
    $("#empty").style.display = l.tracks.length ? "none" : "block";

    const q = state.query.trim().toLowerCase();
    const rows = l.tracks
      .map((t, i) => ({ t, i }))
      .filter(({ t }) => (!state.onlyFavs || t.fav) &&
        (!q || `${t.title} ${t.artist || ""} ${t.tag || ""}`.toLowerCase().includes(q)));
    $("#tracks").innerHTML = rows.length ? rows.map(({ t, i }) => {
      const on = state.play.listId === l.id && state.play.index === i;
      const badge = t.tag || (t.type === "yt" ? "YouTube" : "File");
      return `
        <li class="track ${on ? "on" : ""}">
          <button class="t-play" type="button" data-play="${i}">
            <span class="idx">${on && state.playing ? "♪" : i + 1}</span>
            <span class="t-meta">
              <span class="t-name">${esc(t.title)}</span>
              ${t.artist ? `<span class="t-artist">${esc(t.artist)}</span>` : ""}
            </span>
            <span class="badge">${esc(badge)}</span>
          </button>
          <button class="fav ${t.fav ? "on" : ""}" type="button" data-fav="${i}" aria-pressed="${!!t.fav}" aria-label="Favorite ${esc(t.title)}">♥</button>
          <button class="t-del" type="button" data-del="${i}" aria-label="Remove ${esc(t.title)}">×</button>
        </li>`;
    }).join("") : (l.tracks.length ? '<li class="nomatch">No songs match.</li>' : "");
    $("#favFilter").classList.toggle("on", state.onlyFavs);

    const t = nowTrack();
    $("#title").textContent = t ? t.title : "Your Music. Your Mood. Your World.";
    $("#sub").textContent = t
      ? (t.type === "yt" ? "Playing from YouTube · the visualizer reacts to local files only" : (t.artist || "Local file"))
      : "Press Play and Feel the Music!";
    $("#npTitle").textContent = t ? t.title : "Nothing playing";
    $("#npSub").textContent = t ? l.name : "Select a track to start";
    $("#playBtn").innerHTML = state.playing ? ICON_PAUSE : ICON_PLAY;
    $("#playBtn").setAttribute("aria-label", state.playing ? "Pause" : "Play");
    for (const [id, on] of [["#shuffleBtn", state.shuffle], ["#repeatBtn", state.repeat]]) {
      $(id).classList.toggle("on", on);
      $(id).setAttribute("aria-pressed", String(on));
    }
  }

  // ---------- Visualizer ----------
  const cv = $("#viz");
  const g = cv.getContext("2d");
  const BARS = 64;
  const bars = new Float32Array(BARS);
  let W = 0, H = 0, bass = 0;

  function resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    const r = cv.getBoundingClientRect();
    W = r.width; H = r.height;
    cv.width = W * dpr; cv.height = H * dpr;
    g.setTransform(dpr, 0, 0, dpr, 0, 0);
  }

  function frame() {
    requestAnimationFrame(frame);
    g.clearRect(0, 0, W, H);

    const live = analyser && state.mode === "local" && state.playing && !audio.paused;
    let targetBass = 0;

    if (live) {
      analyser.getByteFrequencyData(freqData);
      analyser.getByteTimeDomainData(timeData);
      const bins = freqData.length;
      for (let i = 0; i < BARS; i++) {
        // Logarithmic-style mapping so bass and treble get comparable space
        const idx = Math.min(bins - 1, 1 + Math.floor(Math.pow(i / BARS, 2) * bins * 0.6));
        const target = freqData[idx] / 255;
        bars[i] += (target - bars[i]) * (target > bars[i] ? 0.55 : 0.12);
      }
      for (let i = 1; i <= 6; i++) targetBass += freqData[i];
      targetBass /= 6 * 255;
    } else {
      for (let i = 0; i < BARS; i++) bars[i] *= 0.92;
    }

    bass += (targetBass - bass) * 0.3;
    document.documentElement.style.setProperty("--bass", bass.toFixed(3));

    // Frequency bars rising from the bottom edge
    const gap = 2;
    const bw = Math.max(1, (W - gap * (BARS - 1)) / BARS);
    const grad = g.createLinearGradient(0, H, 0, H * 0.2);
    grad.addColorStop(0, "#ff3d9a");
    grad.addColorStop(0.6, "#8b5cff");
    grad.addColorStop(1, "#3ef0ff");
    g.fillStyle = grad;
    for (let i = 0; i < BARS; i++) {
      const h = Math.max(2, bars[i] * H * 0.62);
      g.fillRect(i * (bw + gap), H - h, bw, h);
    }

    // Live waveform line
    g.lineWidth = 2;
    g.strokeStyle = live ? "#3ef0ff" : "rgba(111, 120, 144, .35)";
    g.shadowColor = "#3ef0ff";
    g.shadowBlur = live ? 14 : 0;
    g.beginPath();
    if (live) {
      const n = timeData.length;
      for (let i = 0; i < n; i += 2) {
        const x = (i / n) * W;
        const y = H * 0.42 + ((timeData[i] - 128) / 128) * H * 0.18;
        if (i === 0) g.moveTo(x, y); else g.lineTo(x, y);
      }
    } else {
      g.moveTo(0, H * 0.42);
      g.lineTo(W, H * 0.42);
    }
    g.stroke();
    g.shadowBlur = 0;
  }

  // ---------- Seek / volume ----------
  let seekDragging = false;
  const seek = $("#seek");
  seek.addEventListener("pointerdown", () => { seekDragging = true; });
  window.addEventListener("pointerup", () => { seekDragging = false; });
  seek.addEventListener("input", () => {
    if (state.mode === "local" && isFinite(audio.duration)) {
      audio.currentTime = (seek.value / 1000) * audio.duration;
      $("#cur").textContent = fmt(audio.currentTime);
    }
  });
  $("#vol").addEventListener("input", (e) => { audio.volume = e.target.valueAsNumber; });

  // ---------- Events ----------
  $("#playBtn").addEventListener("click", togglePlay);
  $("#nextBtn").addEventListener("click", () => step(1));
  $("#prevBtn").addEventListener("click", () => {
    if (state.mode === "local" && audio.currentTime > 3) audio.currentTime = 0;
    else step(-1);
  });
  $("#shuffleBtn").addEventListener("click", () => { state.shuffle = !state.shuffle; render(); });
  $("#repeatBtn").addEventListener("click", () => { state.repeat = !state.repeat; render(); });

  $("#fileInput").addEventListener("change", (e) => { addFiles(e.target.files); e.target.value = ""; });

  $("#ytForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const input = $("#ytUrl");
    if (addYouTube(input.value.trim())) input.value = "";
  });

  $("#listSelect").addEventListener("change", (e) => { state.activeId = e.target.value; render(); });
  $("#newList").addEventListener("click", newPlaylist);
  $("#delList").addEventListener("click", deletePlaylist);

  $("#tracks").addEventListener("click", (e) => {
    const p = e.target.closest("[data-play]");
    const d = e.target.closest("[data-del]");
    const f = e.target.closest("[data-fav]");
    if (d) removeTrack(Number(d.dataset.del));
    else if (f) {
      const t = activeList().tracks[Number(f.dataset.fav)];
      t.fav = !t.fav;
      render();
    } else if (p) playAt(state.activeId, Number(p.dataset.play));
  });
  $("#search").addEventListener("input", (e) => { state.query = e.target.value; render(); });
  $("#favFilter").addEventListener("click", () => { state.onlyFavs = !state.onlyFavs; render(); });

  // Drag and drop files anywhere on the page
  const stage = $("#stage");
  window.addEventListener("dragover", (e) => { e.preventDefault(); stage.classList.add("drag"); });
  window.addEventListener("dragleave", (e) => { if (!e.relatedTarget) stage.classList.remove("drag"); });
  window.addEventListener("drop", (e) => {
    e.preventDefault();
    stage.classList.remove("drag");
    if (e.dataTransfer?.files?.length) addFiles(e.dataTransfer.files);
  });

  // Space toggles playback unless the user is typing or on a control
  document.addEventListener("keydown", (e) => {
    if (e.code !== "Space" || e.target.closest("input, textarea, select, button")) return;
    e.preventDefault();
    togglePlay();
  });

  window.addEventListener("resize", resize);

  // ---------- Starter tracks (original, synthesized in the browser) ----------
  // Public-domain melodies (short excerpts, approximated) rendered as synthesized arrangements.
  // Original tracks are newly composed here. Melody format: "NoteOctave:beats", "R:beats" for rests.
  const LIBRARY = [
    { title: "Moonlight Sonata", artist: "Beethoven · synthesized", tag: "Public domain", bpm: 66, mode: "piano", bars: 8,
      chords: [[277.2, 329.6, 415.3], [220, 277.2, 329.6], [185, 220, 277.2], [164.8, 207.7, 246.9]],
      bass: [69.3, 55, 92.5, 82.4],
      melody: "E4:1 G#4:1 C#5:1 E4:1 G#4:1 C#5:1 E5:2 C#5:.5 A4:.5 G#4:1" },
    { title: "Für Elise", artist: "Beethoven · synthesized", tag: "Public domain", bpm: 110, mode: "piano", bars: 8,
      chords: [[220, 261.6, 329.6], [164.8, 207.7, 246.9], [220, 261.6, 329.6], [164.8, 207.7, 246.9]],
      bass: [55, 41.2, 55, 41.2],
      melody: "E5:.5 D#5:.5 E5:.5 D#5:.5 E5:.5 B4:.5 D5:.5 C5:.5 A4:1 C4:.5 E4:.5 A4:.5 B4:1 E4:.5 G#4:.5 B4:.5 C5:1" },
    { title: "Canon in D", artist: "Pachelbel · synthesized", tag: "Public domain", bpm: 72, mode: "piano", bars: 8,
      chords: [[146.8, 185, 220], [110, 138.6, 164.8], [123.5, 146.8, 185], [196, 246.9, 293.7]],
      bass: [73.4, 55, 61.7, 98],
      melody: "F#5:2 E5:2 D5:2 C#5:2 B4:2 A4:2 B4:2 C#5:2" },
    { title: "Clair de Lune", artist: "Debussy · synthesized", tag: "Public domain", bpm: 60, mode: "piano", bars: 8,
      chords: [[277.2, 349.2, 415.3], [207.7, 261.6, 311.1], [185, 233.1, 277.2], [233.1, 277.2, 349.2]],
      bass: [138.6, 103.8, 92.5, 116.5],
      melody: "Db5:2 Ab4:1 Db5:1 F5:2 Eb5:1 Db5:1 Ab4:2 Db5:2" },
    { title: "Greensleeves", artist: "Traditional · synthesized", tag: "Public domain", bpm: 90, mode: "piano", bars: 8,
      chords: [[220, 261.6, 329.6], [196, 246.9, 293.7], [174.6, 220, 261.6], [164.8, 207.7, 246.9]],
      bass: [55, 49, 43.65, 41.2],
      melody: "A4:1.5 C5:.5 D5:1 E5:.5 F5:1 E5:.5 D5:1 B4:1.5 G4:.5 A4:1 B4:1 C5:1 A4:1 A4:1" },
    { title: "Neon Dreams", artist: "Electronic", tag: "Original", bpm: 124, mode: "beat", bars: 8,
      chords: [[146.8, 174.6, 220], [233.1, 293.7, 349.2], [174.6, 220, 261.6], [130.8, 164.8, 196]],
      bass: [73.4, 58.27, 87.3, 65.4],
      melody: "D5:1 F5:1 A5:2 G5:1 F5:1 D5:2" },
    { title: "Midnight Journey", artist: "Chill", tag: "Original", bpm: 90, mode: "piano", bars: 8,
      chords: [[261.6, 329.6, 392], [220, 261.6, 329.6], [174.6, 220, 261.6], [196, 246.9, 293.7]],
      bass: [65.4, 55, 43.65, 49],
      melody: "E5:1 D5:1 C5:2 B4:2 A4:2" },
    { title: "Lost in the Stars", artist: "Ambient", tag: "Original", bpm: 70, mode: "ambient", bars: 8,
      chords: [[174.6, 220, 261.6], [146.8, 174.6, 220], [233.1, 293.7, 349.2], [130.8, 164.8, 196]],
      bass: [87.3, 73.4, 58.27, 65.4] },
    { title: "Digital Heart", artist: "Synthwave", tag: "Original", bpm: 102, mode: "beat", bars: 8,
      chords: [[164.8, 196, 246.9], [130.8, 164.8, 196], [146.8, 185, 220], [123.5, 146.8, 185]],
      bass: [41.2, 65.4, 73.4, 61.7],
      melody: "E5:1 G5:1 B5:2 A5:1 G5:1 E5:2" },
    { title: "Endless Sky", artist: "Piano", tag: "Original", bpm: 84, mode: "piano", bars: 8,
      chords: [[261.6, 329.6, 392], [196, 246.9, 293.7], [220, 261.6, 329.6], [174.6, 220, 261.6]],
      bass: [65.4, 49, 55, 43.65],
      melody: "G5:2 E5:1 C5:1 D5:2 E5:1 G5:1 A5:2 G5:2" },
    { title: "Yalla Dance", artist: "Uzbek folk style · original", tag: "Folk style", bpm: 120, mode: "beat", bars: 8,
      chords: [[146.8, 174.6, 220], [130.8, 164.8, 196], [233.1, 293.7, 349.2], [220, 277.2, 329.6]],
      bass: [73.4, 65.4, 58.27, 55],
      melody: "D5:.5 E5:.5 F5:1 A5:.5 G5:.5 F5:.5 E5:.5 D5:1 C5:1 D5:.5 F5:.5 E5:1 D5:1 R:1" },
    { title: "Dutar Evening", artist: "Uzbek folk style · original", tag: "Folk style", bpm: 76, mode: "piano", bars: 8,
      chords: [[220, 261.6, 329.6], [146.8, 174.6, 220], [164.8, 207.7, 246.9], [220, 261.6, 329.6]],
      bass: [55, 73.4, 41.2, 55],
      melody: "A4:1 C5:.5 D5:.5 E5:1 F5:.5 E5:.5 D5:1 C5:1 A4:2 G#4:1 A4:1" },
    { title: "Spring Lazgi", artist: "Uzbek folk style · original", tag: "Folk style", bpm: 132, mode: "beat", bars: 8,
      chords: [[196, 246.9, 293.7], [164.8, 196, 246.9], [130.8, 164.8, 196], [146.8, 185, 220]],
      bass: [49, 41.2, 65.4, 73.4],
      melody: "G5:.5 A5:.5 B5:1 D5:.5 E5:.5 G5:1 A5:.5 B5:.5 D6:1 B5:1 G5:1" },
  ];

  const NOTE_SEMI = { C: 0, D: 2, E: 4, F: 5, G: 7, A: 9, B: 11 };
  function parseMelody(s) {
    let beat = 0;
    const notes = [];
    for (const tok of s.split(" ")) {
      const [name, d] = tok.split(":");
      const dur = parseFloat(d);
      if (name !== "R") {
        const m = name.match(/^([A-G])([#b]?)(\d)$/);
        if (!m) throw new Error(`Bad note: ${name}`);
        const alter = m[2] === "#" ? 1 : m[2] === "b" ? -1 : 0;
        const midi = (Number(m[3]) + 1) * 12 + NOTE_SEMI[m[1]] + alter;
        notes.push({ f: 440 * Math.pow(2, (midi - 69) / 12), b: beat, d: dur });
      }
      beat += dur;
    }
    return { notes, span: beat };
  }

  async function renderStarter(t) {
    const sr = 44100, beat = 60 / t.bpm, bars = t.bars || 8;
    const ctx = new OfflineAudioContext(2, Math.ceil(sr * beat * 4 * bars), sr);
    const master = ctx.createGain();
    master.gain.value = 0.7;
    master.connect(ctx.destination);

    const noise = ctx.createBuffer(1, sr, sr);
    const nd = noise.getChannelData(0);
    for (let i = 0; i < nd.length; i++) nd[i] = Math.random() * 2 - 1;

    // Shape a node with a decaying envelope, then send it to the master bus
    const env = (node, t0, peak, dur) => {
      const g = ctx.createGain();
      g.gain.setValueAtTime(peak, t0);
      g.gain.exponentialRampToValueAtTime(0.0001, t0 + dur);
      node.connect(g);
      g.connect(master);
    };
    const tone = (type, freq, t0, dur, peak, cutoff) => {
      const o = ctx.createOscillator();
      o.type = type;
      o.frequency.value = freq;
      const f = ctx.createBiquadFilter();
      f.type = "lowpass";
      f.frequency.value = cutoff;
      o.connect(f);
      env(f, t0, peak, dur);
      o.start(t0);
      o.stop(t0 + dur + 0.05);
    };
    const kick = (t0) => {
      const o = ctx.createOscillator();
      o.frequency.setValueAtTime(140, t0);
      o.frequency.exponentialRampToValueAtTime(42, t0 + 0.15);
      env(o, t0, 0.9, 0.45);
      o.start(t0);
      o.stop(t0 + 0.5);
    };
    const noiseHit = (t0, type, freq, peak, dur) => {
      const s = ctx.createBufferSource();
      s.buffer = noise;
      const f = ctx.createBiquadFilter();
      f.type = type;
      f.frequency.value = freq;
      s.connect(f);
      env(f, t0, peak, dur);
      s.start(t0, Math.random() * 0.5);
      s.stop(t0 + dur + 0.05);
    };

    for (let b = 0; b < bars; b++) {
      const bar = b * 4 * beat, ci = b % 4;
      const chord = t.chords[ci], bassF = t.bass[ci];
      chord.forEach((f) => tone("triangle", f, bar, beat * 4, 0.05, 1800));             // pad
      if (t.mode === "beat") {
        for (let e = 0; e < 8; e++) tone("sawtooth", bassF, bar + e * beat / 2, beat / 2, 0.18, 500);
        for (let s = 0; s < 16; s++) tone("square", chord[s % 3] * 2, bar + s * beat / 4, beat / 4, 0.03, 2500);
        for (let k = 0; k < 4; k++) {
          const t0 = bar + k * beat;
          kick(t0);
          if (k === 1 || k === 3) noiseHit(t0, "bandpass", 1800, 0.35, 0.18);
        }
        for (let h = 0; h < 8; h++) noiseHit(bar + h * beat / 2, "highpass", 7000, 0.08, 0.05);
      } else if (t.mode === "piano") {
        for (let k = 0; k < 4; k++) {
          const t0 = bar + k * beat;
          chord.forEach((f, j) => tone("triangle", f, t0 + j * 0.03, beat * 1.8, 0.1, 4000));
          if (k % 2 === 0) tone("sine", bassF, t0, beat * 1.5, 0.22, 400);
        }
      }
    }
    if (t.melody) {
      const { notes, span } = parseMelody(t.melody);
      for (let off = 0; off < bars * 4; off += span) {
        notes.forEach((n) => {
          const s = off + n.b;
          if (s < bars * 4) tone("triangle", n.f, s * beat, n.d * beat * 0.9, 0.14, 3500);
        });
      }
    }
    return ctx.startRendering();
  }

  // Encode an AudioBuffer as a 16-bit PCM WAV blob so it plays through the normal file path
  function toWav(buf) {
    const ch = buf.numberOfChannels, len = buf.length, sr = buf.sampleRate, bytes = len * ch * 2;
    const view = new DataView(new ArrayBuffer(44 + bytes));
    const str = (o, s) => { for (let i = 0; i < s.length; i++) view.setUint8(o + i, s.charCodeAt(i)); };
    str(0, "RIFF"); view.setUint32(4, 36 + bytes, true); str(8, "WAVE"); str(12, "fmt ");
    view.setUint32(16, 16, true); view.setUint16(20, 1, true); view.setUint16(22, ch, true);
    view.setUint32(24, sr, true); view.setUint32(28, sr * ch * 2, true);
    view.setUint16(32, ch * 2, true); view.setUint16(34, 16, true);
    str(36, "data"); view.setUint32(40, bytes, true);
    const chans = [...Array(ch)].map((_, c) => buf.getChannelData(c));
    let o = 44;
    for (let i = 0; i < len; i++) {
      for (let c = 0; c < ch; c++) {
        const s = Math.max(-1, Math.min(1, chans[c][i]));
        view.setInt16(o, s < 0 ? s * 0x8000 : s * 0x7fff, true);
        o += 2;
      }
    }
    return new Blob([view], { type: "audio/wav" });
  }

  async function addStarterTracks() {
    const list = state.lists[0];
    let failed = 0;
    for (const t of LIBRARY) {
      showMsg(`Preparing ${t.title}…`);
      try {
        const buf = await renderStarter(t);
        list.tracks.push({
          id: uid(), type: "local", title: t.title, artist: t.artist, tag: t.tag, fav: false,
          url: URL.createObjectURL(toWav(buf)),
        });q              
      } catch (err) {
        failed++;
        console.error(`Could not prepare ${t.title}:`, err);
      }
      render();          
    }
    showMsg(failed ? `${failed} track(s) could not be prepared. Check the console.` : "Library is ready. Press Play!");
  }

  // ---------- Init ----------
  resize();
  render();
  requestAnimationFrame(frame);
  addStarterTracks();
})();
</script>
</body>
</html>
