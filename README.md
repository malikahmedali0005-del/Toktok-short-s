<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>ReelVibe</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;600&display=swap');

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #050505;
    --surface: #111;
    --accent: #ff2d55;
    --accent2: #ff9500;
    --text: #f5f5f5;
    --muted: #888;
    --sidebar: 72px;
  }

  html, body {
    width: 100%; height: 100%;
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    overflow: hidden;
    touch-action: pan-y;
  }

  /* ── Layout ── */
  #app {
    display: flex;
    width: 100%; height: 100vh;
  }

  /* ── Left Nav ── */
  #nav {
    width: var(--sidebar);
    height: 100%;
    background: #0a0a0a;
    border-right: 1px solid #1a1a1a;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 20px 0;
    gap: 8px;
    z-index: 10;
    flex-shrink: 0;
  }

  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 22px;
    color: var(--accent);
    letter-spacing: 1px;
    margin-bottom: 16px;
    writing-mode: vertical-lr;
    text-orientation: mixed;
    transform: rotate(180deg);
  }

  .nav-btn {
    width: 48px; height: 48px;
    border-radius: 14px;
    border: none;
    background: transparent;
    color: var(--muted);
    font-size: 22px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: background .2s, color .2s, transform .15s;
    position: relative;
  }
  .nav-btn:hover { background: #1c1c1c; color: var(--text); transform: scale(1.08); }
  .nav-btn.active { background: #1c1c1c; color: var(--accent); }
  .nav-btn.active::before {
    content: '';
    position: absolute; left: -1px; top: 50%; transform: translateY(-50%);
    width: 3px; height: 24px;
    background: var(--accent);
    border-radius: 0 3px 3px 0;
  }

  /* ── Feed ── */
  #feed {
    flex: 1;
    height: 100%;
    overflow-y: scroll;
    scroll-snap-type: y mandatory;
    scrollbar-width: none;
    position: relative;
  }
  #feed::-webkit-scrollbar { display: none; }

  /* ── Video Slide ── */
  .slide {
    width: 100%; height: 100vh;
    scroll-snap-align: start;
    scroll-snap-stop: always;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    background: #000;
  }

  .slide video {
    width: 100%; height: 100%;
    object-fit: cover;
    position: absolute;
    inset: 0;
  }

  /* Gradient overlays */
  .slide::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(0,0,0,.85) 0%, transparent 50%);
    z-index: 1;
    pointer-events: none;
  }
  .slide::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(to bottom, rgba(0,0,0,.3) 0%, transparent 30%);
    z-index: 1;
    pointer-events: none;
  }

  /* Play/pause tap zone */
  .tap-zone {
    position: absolute;
    inset: 0;
    z-index: 2;
    cursor: pointer;
  }

  /* ── Play Indicator ── */
  .play-indicator {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%,-50%) scale(0);
    z-index: 5;
    width: 70px; height: 70px;
    background: rgba(255,255,255,.15);
    backdrop-filter: blur(10px);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 28px;
    transition: transform .15s cubic-bezier(.34,1.56,.64,1), opacity .3s;
    opacity: 0;
    pointer-events: none;
  }
  .play-indicator.show {
    transform: translate(-50%,-50%) scale(1);
    opacity: 1;
    animation: fadeOut .6s .2s forwards;
  }
  @keyframes fadeOut { to { opacity: 0; transform: translate(-50%,-50%) scale(.8); } }

  /* ── Video Info ── */
  .info {
    position: absolute;
    bottom: 28px; left: 20px;
    right: 80px;
    z-index: 3;
  }

  .info-tag {
    display: inline-block;
    background: var(--accent);
    color: #fff;
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    padding: 3px 10px;
    border-radius: 20px;
    margin-bottom: 10px;
  }

  .info-username {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 26px;
    letter-spacing: .5px;
    line-height: 1;
    margin-bottom: 6px;
    text-shadow: 0 2px 8px rgba(0,0,0,.6);
  }

  .info-desc {
    font-size: 13px;
    color: rgba(255,255,255,.85);
    line-height: 1.45;
    margin-bottom: 10px;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  .info-tags {
    display: flex; gap: 8px; flex-wrap: wrap;
  }
  .info-tags span {
    font-size: 12px;
    color: var(--accent2);
    font-weight: 500;
  }

  /* ── Progress Bar ── */
  .progress-bar {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 3px;
    background: rgba(255,255,255,.2);
    z-index: 4;
  }
  .progress-fill {
    height: 100%;
    background: var(--accent);
    width: 0%;
    transition: width .2s linear;
    border-radius: 0 2px 2px 0;
  }

  /* ── Side Actions ── */
  .actions {
    position: absolute;
    right: 16px; bottom: 60px;
    z-index: 3;
    display: flex; flex-direction: column;
    align-items: center; gap: 20px;
  }

  .action-btn {
    display: flex; flex-direction: column;
    align-items: center; gap: 5px;
    cursor: pointer;
    transition: transform .2s;
  }
  .action-btn:hover { transform: scale(1.12); }
  .action-btn:active { transform: scale(.92); }

  .action-icon {
    width: 46px; height: 46px;
    border-radius: 50%;
    background: rgba(255,255,255,.12);
    backdrop-filter: blur(8px);
    display: flex; align-items: center; justify-content: center;
    font-size: 20px;
    border: 1px solid rgba(255,255,255,.1);
    transition: background .2s, border-color .2s;
  }
  .action-btn:hover .action-icon { background: rgba(255,255,255,.22); }
  .action-btn.liked .action-icon { background: rgba(255,45,85,.25); border-color: var(--accent); }
  .action-btn.liked .action-icon { color: var(--accent); }

  .action-count {
    font-size: 11px;
    font-weight: 600;
    color: rgba(255,255,255,.8);
    letter-spacing: .5px;
  }

  /* Avatar in actions */
  .avatar-wrap {
    position: relative;
    width: 46px;
  }
  .avatar {
    width: 46px; height: 46px;
    border-radius: 50%;
    border: 2px solid #fff;
    object-fit: cover;
    display: block;
  }
  .avatar-plus {
    position: absolute;
    bottom: -5px; left: 50%; transform: translateX(-50%);
    width: 18px; height: 18px;
    background: var(--accent);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; line-height: 1;
    font-weight: 700;
    color: #fff;
    border: 2px solid #050505;
  }

  /* ── Top Bar ── */
  #topbar {
    position: fixed;
    top: 0; left: var(--sidebar); right: 0;
    height: 52px;
    z-index: 20;
    display: flex; align-items: center; justify-content: center;
    gap: 28px;
    background: linear-gradient(to bottom, rgba(5,5,5,.8), transparent);
    pointer-events: none;
  }
  .tab {
    font-size: 15px; font-weight: 500;
    color: var(--muted);
    pointer-events: all;
    cursor: pointer;
    padding: 6px 4px;
    border-bottom: 2px solid transparent;
    transition: color .2s, border-color .2s;
  }
  .tab.active { color: var(--text); border-bottom-color: var(--text); }

  /* ── Mute button ── */
  #mute-btn {
    position: fixed;
    top: 14px; right: 16px;
    z-index: 21;
    width: 36px; height: 36px;
    border-radius: 50%;
    background: rgba(255,255,255,.1);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(255,255,255,.15);
    color: #fff;
    font-size: 16px;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
    transition: background .2s;
  }
  #mute-btn:hover { background: rgba(255,255,255,.2); }

  /* ── Slide-in loader ── */
  @keyframes slideUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .slide .info, .slide .actions {
    animation: slideUp .5s .1s both;
  }

  /* Responsive */
  @media (max-width: 500px) {
    :root { --sidebar: 0px; }
    #nav { display: none; }
    #topbar { left: 0; }
  }
</style>
</head>
<body>
<div id="app">

  <!-- Left Nav -->
  <nav id="nav">
    <div class="nav-logo">RV</div>
    <button class="nav-btn active" title="Home">🏠</button>
    <button class="nav-btn" title="Discover">🔍</button>
    <button class="nav-btn" title="Notifications">🔔</button>
    <button class="nav-btn" title="Profile">👤</button>
    <button class="nav-btn" style="margin-top:auto" title="Settings">⚙️</button>
  </nav>

  <!-- Top Tabs -->
  <div id="topbar">
    <span class="tab">Following</span>
    <span class="tab active">For You</span>
    <span class="tab">Live</span>
  </div>

  <!-- Mute toggle -->
  <button id="mute-btn" title="Toggle mute">🔊</button>

  <!-- Feed -->
  <div id="feed"></div>
</div>

<script>
// ── Video data (curated public domain / royalty-free) ──
const videos = [
  {
    src: 'https://www.w3schools.com/html/mov_bbb.mp4',
    poster: '',
    user: '@nature_vibes',
    category: 'Nature',
    desc: 'Big Buck Bunny — a classic short everyone should watch at least once 🐰',
    tags: ['#nature', '#bunny', '#classic'],
    likes: '142.3K', comments: '8.1K', shares: '22K',
    avatar: 'https://api.dicebear.com/7.x/thumbs/svg?seed=nature'
  },
  {
    src: 'https://www.w3schools.com/html/movie.mp4',
    poster: '',
    user: '@techwave',
    category: 'Tech',
    desc: 'Every frame counts when you\'re building something great. Keep coding 💻',
    tags: ['#tech', '#code', '#dev'],
    likes: '89.4K', comments: '4.2K', shares: '15K',
    avatar: 'https://api.dicebear.com/7.x/thumbs/svg?seed=tech'
  },
  {
    src: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ElephantsDream.mp4',
    poster: '',
    user: '@dream_studio',
    category: 'Art',
    desc: 'Elephants Dream — a surreal trip through an open-source animated world 🎨',
    tags: ['#art', '#animation', '#3d'],
    likes: '211K', comments: '16K', shares: '44K',
    avatar: 'https://api.dicebear.com/7.x/thumbs/svg?seed=dream'
  },
  {
    src: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerBlazes.mp4',
    poster: '',
    user: '@flame.rider',
    category: 'Action',
    desc: 'Big blazes, bigger thrills. Some days you just need full throttle 🔥',
    tags: ['#action', '#fire', '#adrenaline'],
    likes: '375K', comments: '21K', shares: '67K',
    avatar: 'https://api.dicebear.com/7.x/thumbs/svg?seed=fire'
  },
  {
    src: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerEscapes.mp4',
    poster: '',
    user: '@adventure.log',
    category: 'Travel',
    desc: 'The road less traveled is always worth it. Pack light, go far ✈️🌍',
    tags: ['#travel', '#escape', '#explore'],
    likes: '496K', comments: '33K', shares: '88K',
    avatar: 'https://api.dicebear.com/7.x/thumbs/svg?seed=adventure'
  },
  {
    src: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/SubaruOutbackOnStreetAndDirt.mp4',
    poster: '',
    user: '@drift_life',
    category: 'Cars',
    desc: 'Street or dirt — the Outback doesn\'t care. Just pure raw driving. 🚗💨',
    tags: ['#cars', '#offroad', '#subaru'],
    likes: '610K', comments: '41K', shares: '102K',
    avatar: 'https://api.dicebear.com/7.x/thumbs/svg?seed=cars'
  },
];

// ── State ──
let currentIdx = 0;
let muted = false;
const feed = document.getElementById('feed');
const muteBtn = document.getElementById('mute-btn');

// ── Build slides ──
videos.forEach((v, i) => {
  const slide = document.createElement('div');
  slide.className = 'slide';
  slide.dataset.index = i;

  slide.innerHTML = `
    <video
      src="${v.src}"
      ${v.poster ? `poster="${v.poster}"` : ''}
      loop playsinline preload="metadata"
      muted
    ></video>

    <div class="tap-zone" data-index="${i}"></div>
    <div class="play-indicator">⏸</div>

    <div class="progress-bar"><div class="progress-fill"></div></div>

    <div class="info">
      <span class="info-tag">${v.category}</span>
      <div class="info-username">${v.user}</div>
      <div class="info-desc">${v.desc}</div>
      <div class="info-tags">${v.tags.map(t=>`<span>${t}</span>`).join('')}</div>
    </div>

    <div class="actions">
      <div class="avatar-wrap">
        <img class="avatar" src="${v.avatar}" alt="${v.user}">
        <div class="avatar-plus">+</div>
      </div>
      <div class="action-btn like-btn" data-index="${i}">
        <div class="action-icon">❤️</div>
        <span class="action-count like-count">${v.likes}</span>
      </div>
      <div class="action-btn">
        <div class="action-icon">💬</div>
        <span class="action-count">${v.comments}</span>
      </div>
      <div class="action-btn">
        <div class="action-icon">↗️</div>
        <span class="action-count">${v.shares}</span>
      </div>
      <div class="action-btn">
        <div class="action-icon">⋯</div>
        <span class="action-count">More</span>
      </div>
    </div>
  `;

  feed.appendChild(slide);
});

// ── Helpers ──
function getSlide(i) { return feed.querySelectorAll('.slide')[i]; }
function getVideo(i) { return getSlide(i)?.querySelector('video'); }
function getIndicator(i) { return getSlide(i)?.querySelector('.play-indicator'); }
function getProgress(i) { return getSlide(i)?.querySelector('.progress-fill'); }

function syncMute() {
  document.querySelectorAll('video').forEach(v => v.muted = muted);
  muteBtn.textContent = muted ? '🔇' : '🔊';
}

function playVideo(i) {
  const vid = getVideo(i);
  if (!vid) return;
  vid.muted = muted;
  vid.play().catch(() => { vid.muted = true; vid.play(); });
}

function pauseVideo(i) {
  getVideo(i)?.pause();
}

// ── Progress update ──
feed.addEventListener('timeupdate', e => {
  if (e.target.tagName !== 'VIDEO') return;
  const slide = e.target.closest('.slide');
  const fill = slide?.querySelector('.progress-fill');
  if (!fill || !e.target.duration) return;
  fill.style.width = (e.target.currentTime / e.target.duration * 100) + '%';
}, true);

// ── Intersection Observer — auto play/pause ──
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    const i = parseInt(entry.target.dataset.index);
    if (entry.isIntersecting && entry.intersectionRatio > .7) {
      currentIdx = i;
      playVideo(i);
    } else {
      pauseVideo(i);
    }
  });
}, { threshold: 0.7 });

feed.querySelectorAll('.slide').forEach(s => observer.observe(s));

// ── Tap to play/pause ──
feed.addEventListener('click', e => {
  const tap = e.target.closest('.tap-zone');
  if (!tap) return;
  const i = parseInt(tap.dataset.index);
  const vid = getVideo(i);
  const ind = getIndicator(i);
  if (!vid || !ind) return;

  if (vid.paused) {
    vid.play();
    ind.textContent = '▶️';
  } else {
    vid.pause();
    ind.textContent = '⏸';
  }
  ind.classList.remove('show');
  void ind.offsetWidth; // reflow
  ind.classList.add('show');
});

// ── Like toggle ──
feed.addEventListener('click', e => {
  const btn = e.target.closest('.like-btn');
  if (!btn) return;
  btn.classList.toggle('liked');
  const icon = btn.querySelector('.action-icon');
  icon.style.transform = 'scale(1.35)';
  setTimeout(() => icon.style.transform = '', 250);
});

// ── Mute toggle ──
muteBtn.addEventListener('click', () => {
  muted = !muted;
  syncMute();
});

// ── Tab clicks (cosmetic) ──
document.querySelectorAll('.tab').forEach(t => {
  t.addEventListener('click', () => {
    document.querySelectorAll('.tab').forEach(x => x.classList.remove('active'));
    t.classList.add('active');
  });
});

// ── Nav buttons (cosmetic) ──
document.querySelectorAll('.nav-btn').forEach(b => {
  b.addEventListener('click', () => {
    document.querySelectorAll('.nav-btn').forEach(x => x.classList.remove('active'));
    b.classList.add('active');
  });
});

// ── Init ──
playVideo(0);
</script>
</body>
</html>
