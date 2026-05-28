# Ntsam7o<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aji Ntssam7o 💕</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Dancing+Script:wght@600&family=Raleway:wght@300;400&display=swap" rel="stylesheet">
<style>
  :root {
    --rose: #e8547a;
    --deep: #1a0a1e;
    --lavender: #c084fc;
    --blush: #fda4af;
    --gold: #f59e0b;
    --cream: #fff1f2;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--deep);
    font-family: 'Raleway', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
    color: white;
  }

  /* Animated starfield background */
  .stars {
    position: fixed;
    inset: 0;
    z-index: 0;
    pointer-events: none;
  }
  .star {
    position: absolute;
    width: 2px; height: 2px;
    background: white;
    border-radius: 50%;
    animation: twinkle var(--dur) ease-in-out infinite;
    opacity: 0;
  }
  @keyframes twinkle {
    0%, 100% { opacity: 0; }
    50% { opacity: var(--op); }
  }

  /* Floating petals */
  .petal {
    position: fixed;
    font-size: 1.2rem;
    pointer-events: none;
    z-index: 1;
    animation: fall linear infinite;
    opacity: 0.7;
  }
  @keyframes fall {
    0% { transform: translateY(-10vh) rotate(0deg); opacity: 0.7; }
    100% { transform: translateY(110vh) rotate(720deg); opacity: 0; }
  }

  /* Main container */
  .container {
    position: relative;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    padding: 2rem 1.5rem;
  }

  /* Header */
  .header {
    text-align: center;
    margin-bottom: 2.5rem;
    animation: fadeUp 1.2s ease both;
  }
  .header .emoji-row {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.1); }
  }
  .header h1 {
    font-family: 'Dancing Script', cursive;
    font-size: clamp(2rem, 8vw, 3.5rem);
    background: linear-gradient(135deg, var(--blush), var(--lavender), var(--rose));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    line-height: 1.2;
    text-shadow: none;
  }
  .header .subtitle {
    font-family: 'Raleway', sans-serif;
    font-weight: 300;
    font-size: 0.95rem;
    color: rgba(255,255,255,0.5);
    margin-top: 0.5rem;
    letter-spacing: 3px;
    text-transform: uppercase;
  }

  /* Card */
  .card {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(232, 84, 122, 0.25);
    border-radius: 24px;
    padding: 2rem 1.5rem;
    max-width: 480px;
    width: 100%;
    backdrop-filter: blur(20px);
    box-shadow: 0 8px 60px rgba(232,84,122,0.15), 0 0 0 1px rgba(255,255,255,0.05) inset;
    animation: fadeUp 1.4s ease both;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(40px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Music player */
  .player-section {
    text-align: center;
    margin-bottom: 1.8rem;
  }
  .album-art {
    width: 120px; height: 120px;
    border-radius: 50%;
    background: linear-gradient(135deg, #e8547a, #c084fc, #1a0a1e);
    margin: 0 auto 1rem;
    display: flex; align-items: center; justify-content: center;
    font-size: 3rem;
    box-shadow: 0 0 40px rgba(232,84,122,0.4);
    position: relative;
    overflow: hidden;
  }
  .album-art.spinning {
    animation: spin 8s linear infinite;
  }
  @keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
  .album-art::after {
    content: '';
    position: absolute;
    width: 30px; height: 30px;
    background: var(--deep);
    border-radius: 50%;
    border: 2px solid rgba(255,255,255,0.2);
  }

  .song-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.1rem;
    color: var(--blush);
    margin-bottom: 0.2rem;
  }
  .song-artist {
    font-size: 0.8rem;
    color: rgba(255,255,255,0.4);
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  /* Play button */
  .play-btn {
    margin: 1.2rem auto 0;
    display: flex; align-items: center; justify-content: center; gap: 0.6rem;
    background: linear-gradient(135deg, var(--rose), var(--lavender));
    border: none; border-radius: 50px;
    padding: 0.75rem 2rem;
    color: white;
    font-family: 'Raleway', sans-serif;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
    letter-spacing: 1px;
    box-shadow: 0 4px 20px rgba(232,84,122,0.4);
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .play-btn:hover { transform: scale(1.05); box-shadow: 0 6px 30px rgba(232,84,122,0.6); }
  .play-btn:active { transform: scale(0.97); }

  /* Progress bar */
  .progress-wrap {
    margin-top: 1rem;
    display: none;
  }
  .progress-wrap.visible { display: block; }
  .progress-bar-bg {
    width: 100%; height: 4px;
    background: rgba(255,255,255,0.1);
    border-radius: 2px;
    overflow: hidden;
  }
  .progress-bar-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, var(--rose), var(--lavender));
    border-radius: 2px;
    transition: width 0.5s linear;
  }
  .time-labels {
    display: flex; justify-content: space-between;
    font-size: 0.7rem; color: rgba(255,255,255,0.3);
    margin-top: 0.3rem;
  }

  /* Divider */
  .divider {
    display: flex; align-items: center; gap: 1rem;
    margin: 1.5rem 0;
    color: rgba(255,255,255,0.15);
    font-size: 0.7rem; letter-spacing: 3px; text-transform: uppercase;
  }
  .divider::before, .divider::after {
    content: ''; flex: 1; height: 1px;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.15), transparent);
  }

  /* Lyrics */
  .lyrics-section { text-align: center; }
  .lyrics-title {
    font-size: 0.7rem; letter-spacing: 3px; text-transform: uppercase;
    color: rgba(255,255,255,0.3); margin-bottom: 1rem;
  }

  .lyric-line {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1rem, 4vw, 1.25rem);
    line-height: 1.8;
    color: rgba(255,255,255,0.35);
    transition: all 0.5s ease;
    padding: 0.15rem 0;
  }
  .lyric-line.active {
    color: white;
    font-size: clamp(1.1rem, 4.5vw, 1.4rem);
    text-shadow: 0 0 20px rgba(232,84,122,0.8), 0 0 40px rgba(192,132,252,0.4);
  }
  .lyric-line.passed { color: rgba(255,255,255,0.2); }

  /* Message */
  .message-box {
    margin-top: 2rem;
    padding: 1.2rem 1.5rem;
    background: rgba(232,84,122,0.08);
    border: 1px solid rgba(232,84,122,0.2);
    border-radius: 16px;
    text-align: center;
    animation: fadeUp 1.8s ease both;
  }
  .message-box p {
    font-family: 'Dancing Script', cursive;
    font-size: 1.3rem;
    color: var(--blush);
    line-height: 1.6;
  }
  .hearts-row {
    margin-top: 0.5rem;
    font-size: 1.3rem;
    animation: pulse 1.5s ease-in-out infinite;
  }

  /* Hidden YouTube iframe */
  #yt-player { display: none; }

  /* Floating hearts on play */
  .floating-heart {
    position: fixed;
    pointer-events: none;
    font-size: 1.5rem;
    z-index: 100;
    animation: floatUp 2s ease-out forwards;
  }
  @keyframes floatUp {
    0% { opacity: 1; transform: translateY(0) scale(1); }
    100% { opacity: 0; transform: translateY(-150px) scale(0.5); }
  }
</style>
</head>
<body>

<!-- Stars -->
<div class="stars" id="stars"></div>

<!-- Petals -->
<div id="petals"></div>

<!-- Hidden YT iframe -->
<div id="yt-player"></div>

<div class="container">
  <div class="header">
    <div class="emoji-row">💕✨</div>
    <h1>Aji Ntssam7o</h1>
    <p class="subtitle">7it kan9ders 3lik</p>
  </div>

  <div class="card">
    <!-- Player -->
    <div class="player-section">
      <div class="album-art" id="albumArt">🎵</div>
      <div class="song-title">Menek Majani Noum</div>
      <div class="song-artist">aji 3ndi ntssamho 🥺</div>

      <button class="play-btn" id="playBtn" onclick="startMusic()">
        <span>▶</span> <span>Sme3 lmusic</span>
      </button>

      <div class="progress-wrap" id="progressWrap">
        <div class="progress-bar-bg">
          <div class="progress-bar-fill" id="progressFill"></div>
        </div>
        <div class="time-labels">
          <span id="curTime">0:56</span>
          <span>1:15</span>
        </div>
      </div>
    </div>

    <div class="divider">كلمات</div>

    <!-- Lyrics -->
    <div class="lyrics-section">
      <div class="lyrics-title">Lyrics 🎶</div>
      <div id="lyrics-container">
        <div class="lyric-line" data-time="0">♪ Menek majani noum ♪</div>
        <div class="lyric-line" data-time="3">Waynma mchit kayn souwek</div>
        <div class="lyric-line" data-time="6">F koll 7aja bghit nchufek</div>
        <div class="lyric-line" data-time="9">Aji 3ndi ntssamho 🥺</div>
        <div class="lyric-line" data-time="12">Ghir nta li 3raft tsam7ni</div>
        <div class="lyric-line" data-time="15">Ma bghitch nbqa be3dak</div>
        <div class="lyric-line" data-time="18">♪ Aji ntssam7o ♪</div>
      </div>
    </div>
  </div>

  <!-- Message -->
  <div class="message-box">
    <p>"Ana machi kamla bla ntiya... 🌸<br>Aji nsalho had lberd binna"</p>
    <div class="hearts-row">💕 🌹 💕</div>
  </div>
</div>

<script>
  // Stars
  const starsEl = document.getElementById('stars');
  for (let i = 0; i < 120; i++) {
    const s = document.createElement('div');
    s.className = 'star';
    s.style.cssText = `left:${Math.random()*100}%;top:${Math.random()*100}%;--dur:${2+Math.random()*4}s;--op:${0.3+Math.random()*0.7};animation-delay:${Math.random()*4}s`;
    starsEl.appendChild(s);
  }

  // Petals
  const petalsEl = document.getElementById('petals');
  const petalEmojis = ['🌸', '🌹', '💕', '✨', '🌺'];
  for (let i = 0; i < 12; i++) {
    const p = document.createElement('div');
    p.className = 'petal';
    p.textContent = petalEmojis[Math.floor(Math.random() * petalEmojis.length)];
    p.style.cssText = `left:${Math.random()*100}%;animation-duration:${6+Math.random()*8}s;animation-delay:${Math.random()*8}s;font-size:${0.8+Math.random()*1}rem`;
    petalsEl.appendChild(p);
  }

  // YT Player via iframe API
  let player;
  let musicStarted = false;
  let progressInterval;
  const START_SEC = 56;
  const END_SEC = 75;
  const DURATION = END_SEC - START_SEC;

  // Load YouTube IFrame API
  const tag = document.createElement('script');
  tag.src = 'https://www.youtube.com/iframe_api';
  document.head.appendChild(tag);

  window.onYouTubeIframeAPIReady = function() {
    const div = document.getElementById('yt-player');
    div.innerHTML = '<div id="yt-iframe"></div>';
    player = new YT.Player('yt-iframe', {
      height: '1', width: '1',
      videoId: 'iaa4aN3jSLA',
      playerVars: { autoplay: 0, controls: 0, start: START_SEC },
      events: { onReady: onPlayerReady, onStateChange: onPlayerState }
    });
  };

  function onPlayerReady(e) { /* ready */ }

  function onPlayerState(e) {
    if (e.data === YT.PlayerState.PLAYING) {
      startLyrics();
      document.getElementById('albumArt').classList.add('spinning');
      document.getElementById('progressWrap').classList.add('visible');
      startProgress();
    }
    if (e.data === YT.PlayerState.ENDED || e.data === YT.PlayerState.PAUSED) {
      document.getElementById('albumArt').classList.remove('spinning');
    }
  }

  function startMusic() {
    if (!player || typeof player.playVideo !== 'function') {
      // Fallback: open YouTube link
      window.open('https://youtu.be/iaa4aN3jSLA?si=fhXOFN5TFT9Be12Z&t=56', '_blank');
      return;
    }
    player.seekTo(START_SEC);
    player.playVideo();
    document.getElementById('playBtn').innerHTML = '<span>⏸</span> <span>Ka7da...</span>';
    musicStarted = true;

    // Floating hearts
    for (let i = 0; i < 5; i++) {
      setTimeout(() => spawnHeart(), i * 300);
    }

    // Stop at END_SEC
    setTimeout(() => {
      if (player && player.pauseVideo) player.pauseVideo();
      document.getElementById('playBtn').innerHTML = '<span>▶</span> <span>3awad</span>';
      clearInterval(progressInterval);
      document.getElementById('progressFill').style.width = '100%';
    }, DURATION * 1000);
  }

  function startProgress() {
    clearInterval(progressInterval);
    const fill = document.getElementById('progressFill');
    const cur = document.getElementById('curTime');
    const t0 = Date.now();
    progressInterval = setInterval(() => {
      const elapsed = (Date.now() - t0) / 1000;
      const pct = Math.min((elapsed / DURATION) * 100, 100);
      fill.style.width = pct + '%';
      const sec = Math.floor(START_SEC + elapsed);
      const m = Math.floor(sec / 60);
      const s = String(sec % 60).padStart(2, '0');
      cur.textContent = `${m}:${s}`;
      if (elapsed >= DURATION) clearInterval(progressInterval);
    }, 200);
  }

  // Lyrics timing (relative to START_SEC)
  function startLyrics() {
    const lines = document.querySelectorAll('.lyric-line');
    lines.forEach(l => l.classList.remove('active', 'passed'));

    const t0 = Date.now();
    const interval = setInterval(() => {
      const elapsed = (Date.now() - t0) / 1000;
      lines.forEach(line => {
        const t = parseFloat(line.dataset.time);
        const next = parseFloat(line.nextElementSibling?.dataset.time ?? '99');
        if (elapsed >= t && elapsed < next) {
          line.classList.add('active');
          line.classList.remove('passed');
          line.scrollIntoView({ behavior: 'smooth', block: 'center' });
        } else if (elapsed >= next) {
          line.classList.remove('active');
          line.classList.add('passed');
        } else {
          line.classList.remove('active', 'passed');
        }
      });
      if (elapsed >= DURATION) clearInterval(interval);
    }, 200);
  }

  function spawnHeart() {
    const h = document.createElement('div');
    h.className = 'floating-heart';
    h.textContent = ['💕','💗','💖','🌹','✨'][Math.floor(Math.random()*5)];
    h.style.cssText = `left:${20+Math.random()*60}%;bottom:${10+Math.random()*20}%`;
    document.body.appendChild(h);
    setTimeout(() => h.remove(), 2100);
  }
</script>
</body>
</html>
