uee-track span{ margin:0 22px; opacity:0.9; }
  .marquee-track span.star{ color:var(--yolk); }
  @keyframes scroll-left{ from{transform:translateX(0);} to{transform:translateX(-50%);} }

  /* ---------- SECTION HEADERS ---------- */
  section{ padding:72px 0; border-bottom:3px solid var(--ink); }
  section:last-of-type{ border-bottom:none; }
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end; margin-bottom:34px; gap:20px; flex-wrap:wrap;
  }
  .section-head h2{ font-size:clamp(28px,3.4vw,40px); }
  .section-tag{
    font-size:12px; text-transform:uppercase; letter-spacing:1.5px; color:var(--pencil); font-family:'Space Mono',monospace;
  }
  .section-desc{ max-width:60ch; color:#4a463f; font-size:15px; line-height:1.6; margin-top:8px; }

  /* ---------- FILTER TABS ---------- */
  .tabs{ display:flex; gap:10px; flex-wrap:wrap; margin-bottom:30px; }
  .tab{
    font-family:'Baloo 2',cursive; font-weight:600; font-size:14px;
    padding:9px 18px; border:2px solid var(--ink); border-radius:999px;
    background:var(--paper); cursor:pointer;
  }
  .tab[aria-pressed="true"]{ background:var(--ink); color:var(--paper); }
  .tab:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }

  /* ---------- VIDEO GRID ---------- */
  .grid{
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    gap:28px;
  }
  .card{
    background:var(--paper);
    border:2.5px solid var(--ink);
    border-radius:16px;
    overflow:hidden;
    cursor:pointer;
    transform:rotate(var(--rot,0deg));
    transition:transform .2s ease, box-shadow .2s ease;
    box-shadow:5px 5px 0 var(--ink);
    padding:0;
    text-align:left;
    display:block;
    width:100%;
  }
  .card:nth-child(3n+1){ --rot:-1.1deg; }
  .card:nth-child(3n+2){ --rot:0.6deg; }
  .card:nth-child(3n+3){ --rot:-0.4deg; }
  .card:hover, .card:focus-visible{
    transform:rotate(0deg) translateY(-4px);
    box-shadow:8px 8px 0 var(--ink);
  }
  .card:focus-visible{ outline:2px solid var(--coral); outline-offset:3px; }
  .thumb{
    position:relative;
    aspect-ratio:16/10;
    display:flex; align-items:center; justify-content:center;
    border-bottom:2.5px solid var(--ink);
    overflow:hidden;
  }
  .thumb svg{ width:100%; height:100%; }
  .runtime{
    position:absolute; bottom:8px; right:8px;
    background:var(--ink); color:var(--paper);
    font-size:11px; padding:3px 7px; border-radius:6px;
    font-family:'Space Mono',monospace;
  }
  .play-badge{
    position:absolute; inset:0;
    display:flex; align-items:center; justify-content:center;
    background:rgba(28,27,25,0.0);
    transition:background .2s ease;
  }
  .card:hover .play-badge, .card:focus-visible .play-badge{ background:rgba(28,27,25,0.18); }
  .play-badge .circ{
    width:52px; height:52px; border-radius:50%;
    background:var(--paper); border:2.5px solid var(--ink);
    display:flex; align-items:center; justify-content:center;
    opacity:0; transform:scale(0.7);
    transition:opacity .2s ease, transform .2s ease;
  }
  .card:hover .circ, .card:focus-visible .circ{ opacity:1; transform:scale(1); }
  .card-body{ padding:16px 16px 18px; }
  .card-body h3{ font-size:18px; margin-bottom:6px; line-height:1.2; }
  .card-meta{ font-size:12px; color:var(--pencil); display:flex; gap:8px; align-items:center; text-transform:uppercase; letter-spacing:0.5px; }
  .dot{ width:4px; height:4px; border-radius:50%; background:var(--pencil); }

  /* ---------- ABOUT / SIGNATURE STRIP ---------- */
  .about{ background:var(--ink); color:var(--paper); }
  .about .wrap{ display:grid; grid-template-columns:1fr 1fr; gap:50px; align-items:center; }
  .about h2{ color:var(--paper); font-size:clamp(28px,3.6vw,42px); margin-bottom:18px; }
  .about p{ font-size:15px; line-height:1.7; color:#DCD6C6; max-width:52ch; }
  .flip-strip{
    display:flex; gap:10px; overflow:hidden; padding:6px 0;
  }
  .flip-cel{
    flex-shrink:0; width:90px; aspect-ratio:1/1;
    background:var(--paper); border:2px solid var(--paper);
    border-radius:10px; display:flex; align-items:center; justify-content:center;
    animation:cel-bounce 2.4s ease-in-out infinite;
  }
  .flip-cel:nth-child(odd){ animation-delay:0.15s; }
  .flip-cel:nth-child(3n){ animation-delay:0.3s; }
  @keyframes cel-bounce{ 0%,100%{ transform:translateY(0);} 50%{ transform:translateY(-6px);} }
  .flip-cel svg{ width:60%; height:60%; }

  /* ---------- NEWSLETTER ---------- */
  .newsletter{ text-align:center; }
  .newsletter h2{ font-size:clamp(30px,4vw,48px); margin-bottom:14px; }
  .newsletter p{ color:#4a463f; margin-bottom:30px; font-size:15px; }
  .nform{ display:flex; gap:12px; justify-content:center; flex-wrap:wrap; }
  .nform input{
    font-family:'Space Mono',monospace; font-size:14px;
    padding:14px 18px; border:2.5px solid var(--ink); border-radius:12px;
    width:280px; max-width:70vw; background:var(--paper);
  }
  .nform input:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }
  .form-note{ margin-top:14px; font-size:12px; color:var(--pencil); min-height:16px; }

  /* ---------- FOOTER ---------- */
  footer{ padding:36px 0; }
  footer .wrap{ display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:14px; font-size:12px; color:var(--pencil); text-transform:uppercase; letter-spacing:1px; }

  /* ---------- MODAL ---------- */
  .modal-overlay{
    position:fixed; inset:0; background:rgba(28,27,25,0.78);
    display:none; align-items:center; justify-content:center;
    z-index:1000; padding:24px;
  }
  .modal-overlay.open{ display:flex; }
  .modal{
    background:var(--paper); border:3px solid var(--ink); border-radius:18px;
    max-width:760px; width:100%; overflow:hidden;
    box-shadow:10px 10px 0 rgba(0,0,0,0.35);
  }
  .modal-player{ position:relative; aspect-ratio:16/9; background:#000; }
  .modal-player video{ width:100%; height:100%; display:block; }
  .modal-body{ padding:22px 26px 26px; }
  .modal-body h3{ font-size:24px; margin-bottom:8px; }
  .modal-body p{ font-size:14px; line-height:1.6; color:#4a463f; margin-bottom:0; }
  .modal-close{
    position:absolute; top:14px; right:14px; z-index:5;
    width:36px; height:36px; border-radius:50%;
    background:var(--paper); border:2.5px solid var(--ink);
    display:flex; align-items:center; justify-content:center; cursor:pointer;
  }
  .modal-close:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:920px){
    .hero .wrap{ grid-template-columns:1fr; }
    .flipbook{ max-width:340px; margin:0 auto; }
    .about .wrap{ grid-template-columns:1fr; }
    .grid{ grid-template-columns:repeat(2,1fr); }
    .navlinks{ display:none; }
  }
  @media (max-width:600px){
    .grid{ grid-template-columns:1fr; }
    .hero{ padding:52px 0 60px; }
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="logo">
      <svg viewBox="0 0 40 40" fill="none"><circle cx="20" cy="20" r="18" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2.5"/><path d="M13 22c1.5 4 5 6 7 6s5.5-2 7-6" stroke="#1C1B19" stroke-width="2.5" stroke-linecap="round" fill="none"/><circle cx="15" cy="16" r="2.2" fill="#1C1B19"/><circle cx="25" cy="16" r="2.2" fill="#1C1B19"/></svg>
      Noodle Toons
    </div>
    <div class="navlinks">
      <a href="#shorts">Watch</a>
      <a href="#about">Studio</a>
      <a href="#newsletter">Get Toons</a>
    </div>
    <button class="btn secondary" style="padding:10px 18px; font-size:14px;" onclick="document.getElementById('shorts').scrollIntoView()">▶ Watch now</button>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div>
      <span class="eyebrow">✦ New short drops every Friday</span>
      <h1>Cartoons that<br>look <span class="wob">hand-wobbled</span><br>on purpose.</h1>
      <p class="sub">Noodle Toons is a two-person studio making short, slightly unhinged animation out of a garage in Ohio. No storyboards survive contact with the pencil. Come watch what happened this week.</p>
      <div class="hero-ctas">
        <a href="#shorts" class="btn">▶ Watch the latest short</a>
        <a href="#about" class="btn secondary">How we make them</a>
      </div>
    </div>
    <div class="flipbook" aria-hidden="true">
      <div class="flip-card">
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><circle cx="40" cy="45" r="4" fill="#1C1B19"/><circle cx="60" cy="45" r="4" fill="#1C1B19"/><path d="M38 62c4 6 20 6 24 0" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="52" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><circle cx="40" cy="47" r="4" fill="#1C1B19"/><circle cx="60" cy="47" r="4" fill="#1C1B19"/><path d="M36 63c5 4 23 4 28 0" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="52" cy="48" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><ellipse cx="42" cy="44" rx="3" ry="5" fill="#1C1B19"/><ellipse cx="62" cy="44" rx="3" ry="5" fill="#1C1B19"/><circle cx="52" cy="60" r="6" fill="#1C1B19"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="31" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><path d="M38 44l6 4-6 4" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/><path d="M62 44l-6 4 6 4" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/><path d="M40 63h20" stroke="#1C1B19" stroke-width="3" stroke-linecap="round"/></svg></div>
        <div class="flip-caption">
          <span>Frame 1 of 4</span>
          <span style="display:flex; align-items:center; gap:6px;"><span class="rec-dot"></span>Looping</span>
        </div>
      </div>
    </div>
  </div>
</header>

<div class="marquee" aria-hidden="true">
  <div class="marquee-track">
    <span class="star">★</span><span>NEW: "Soup Doubts" out now</span>
    <span class="star">★</span><span>117 shorts and counting</span>
    <span class="star">★</span><span>Every episode drawn by hand</span>
    <span class="star">★</span><span>Made in a garage in Ohio</span>
    <span class="star">★</span><span>NEW: "Soup Doubts" out now</span>
    <span class="star">★</span><span>117 shorts and counting</span>
    <span class="star">★</span><span>Every episode drawn by hand</span>
    <span class="star">★</span><span>Made in a garage in Ohio</span>
  </div>
</div>

<section id="shorts">
  <div class="wrap">
    <div class="section-head">
      <div>
        <span class="section-tag">Watch</span>
        <h2>Pick a short</h2>
        <p class="section-desc">Every episode runs under five minutes. Tap a thumbnail to play it right here — no account, no autoplay-into-the-next-thing.</p>
      </div>
    </div>
    <div class="tabs" role="tablist" aria-label="Filter shorts by series">
      <button class="tab" aria-pressed="true" data-filter="all">All shorts</button>
      <button class="tab" aria-pressed="false" data-filter="soup">Soup Doubts</button>
      <button class="tab" aria-pressed="false" data-filter="lint">Lint & Larry</button>
      <button class="tab" aria-pressed="false" data-filter="orbit">Orbit Chores</button>
    </div>
    <div class="grid" id="videoGrid"></div>
  </div>
</section>

<section class="about" id="about">
  <div class="wrap">
    <div>
      <span class="section-tag" style="color:#a89f8a;">The studio</span>
      <h2>Two people, one garage, twelve drawings a second.</h2>
      <p>We're June and Marcus. We draw every frame by hand, scan it on a flatbed from 2004, and color it in an evening. Nothing here is generated — the wobble you see is just two tired artists with a deadline. We post a new short every Friday whether it's ready or not.</p>
    </div>
    <div class="flip-strip" aria-hidden="true">
      <div class="flip-cel"><svg viewBox="0 0 60 60"><rect x="8" y="8" width="44" height="44" rx="8" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><circle cx="30" cy="30" r="22" fill="#3AA6A0" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><polygon points="30,8 52,50 8,50" fill="#FFC93C" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><rect x="8" y="8" width="44" height="44" rx="22" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><circle cx="30" cy="30" r="22" fill="#FFC93C" stroke="#1C1B19" stroke-width="2"/></svg></div>
    </div>
  </div>
</section>

<section class="newsletter" id="newsletter">
  <div class="wrap">
    <h2>Get the next short in your inbox.</h2>
    <p>One email a week, sent the moment we finish coloring. No spam, no ads, just cartoons.</p>
    <form class="nform" id="nform">
      <input type="email" required placeholder="you@example.com" aria-label="Email address" id="nemail">
      <button type="submit" class="btn">Sign me up</button>
    </form>
    <div class="form-note" id="nnote"></div>
  </div>
</section>

<footer>
  <div class="wrap">
    <span>© 2026 Noodle Toons — drawn, not generated</span>
    <span>Ohio, USA</span>
  </div>
</footer>

<div class="modal-overlay" id="modalOverlay">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-player">
      <button class="modal-close" id="modalClose" aria-label="Close video">✕</button>
      <video id="modalVideo" controls playsinline></video>
    </div>
    <div class="modal-body">
      <h3 id="modalTitle"></h3>
      <p id="modalDesc"></p>
    </div>
  </div>
</div>

<script>
// ---- Shorts data (sample playback uses public-domain demo clips) ----
const shorts = [
  {id:1, series:'soup', title:'Soup Doubts', runtime:'3:41', desc:'A bowl of tomato soup begins to suspect it might actually be a smoothie.', color:'#FF5A5F', shape:'blob'},
  {id:2, series:'lint', title:'Lint & Larry: Sock Drawer', runtime:'4:12', desc:'Larry loses a sock and questions everything about the drawer he calls home.', color:'#3AA6A0', shape:'square'},
  {id:3, series:'orbit', title:'Orbit Chores, Ep. 6', runtime:'2:58', desc:'A tiny astronaut tries to vacuum a space station with no gravity.', color:'#FFC93C', shape:'triangle'},
  {id:4, series:'soup', title:'Soup Doubts: The Sequel Nobody Asked For', runtime:'3:05', desc:'The soup confronts a bisque at a dinner party. Things escalate.', color:'#FF5A5F', shape:'blob'},
  {id:5, series:'lint', title:'Lint & Larry: The Dryer Incident', runtime:'4:47', desc:'Larry survives a full cycle and comes out philosophically changed.', color:'#3AA6A0', shape:'square'},
  {id:6, series:'orbit', title:'Orbit Chores, Ep. 7', runtime:'3:22', desc:'Laundry day in zero-g does not go the way anyone hoped.', color:'#FFC93C', shape:'triangle'},
  {id:7, series:'soup', title:'Soup Doubts: Stock Options', runtime:'2:40', desc:'The soup considers a career change into being a broth instead.', color:'#FF5A5F', shape:'blob'},
  {id:8, series:'lint', title:'Lint & Larry: New Roommate', runtime:'3:58', desc:'A stray button moves into the drawer and nobody voted on it.', color:'#3AA6A0', shape:'square'},
  {id:9, series:'orbit', title:'Orbit Chores, Ep. 8', runtime:'4:03', desc:'Watering a houseplant in space turns out to be a genuine crisis.', color:'#FFC93C', shape:'triangle'},
];

const demoClips = [
  'https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.webm',
  'https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4',
];

function shapeSVG(shape, color){
  if(shape==='blob'){
    return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><ellipse cx="100" cy="65" rx="46" ry="40" fill="#1C1B19" opacity="0.08"/><circle cx="82" cy="55" r="7" fill="#1C1B19"/><circle cx="118" cy="55" r="7" fill="#1C1B19"/><path d="M75 78c8 12 42 12 50 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
  }
  if(shape==='square'){
    return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><rect x="66" y="30" width="68" height="68" rx="10" fill="#1C1B19" opacity="0.08"/><circle cx="86" cy="58" r="6" fill="#1C1B19"/><circle cx="114" cy="58" r="6" fill="#1C1B19"/><path d="M82 78c6 8 30 8 36 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
  }
  return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><polygon points="100,28 138,92 62,92" fill="#1C1B19" opacity="0.08"/><circle cx="88" cy="66" r="6" fill="#1C1B19"/><circle cx="112" cy="66" r="6" fill="#1C1B19"/><path d="M88 80c5 6 19 6 24 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
}

const seriesNames = {soup:'Soup Doubts', lint:'Lint & Larry', orbit:'Orbit Chores'};

function renderGrid(filter){
  const grid = document.getElementById('videoGrid');
  grid.innerHTML = '';
  shorts.filter(s => filter==='all' || s.series===filter).forEach(s => {
    const card = document.createElement('button');
    card.className = 'card';
    card.setAttribute('aria-label', `Play ${s.title}`);
    card.innerHTML = `
      <div class="thumb">
        ${shapeSVG(s.shape, s.color)}
        <span class="runtime">${s.runtime}</span>
        <div class="play-badge"><div class="circ">▶</div></div>
      </div>
      <div class="card-body">
        <h3>${s.title}</h3>
        <div class="card-meta"><span>${seriesNames[s.series]}</span><span class="dot"></span><span>${s.runtime}</span></div>
      </div>
    `;
    card.addEventListener('click', () => openModal(s));
    grid.appendChild(card);
  });
}
renderGrid('all');

document.querySelectorAll('.tab').forEach(tab => {
  tab.addEventListener('click', () => {
    document.querySelectorAll('.tab').forEach(t => t.setAttribute('aria-pressed','false'));
    tab.setAttribute('aria-pressed','true');
    renderGrid(tab.dataset.filter);
  });
});

const overlay = document.getElementById('modalOverlay');
const modalVideo = document.getElementById('modalVideo');
const modalTitle = document.getElementById('modalTitle');
const modalDesc = document.getElementById('modalDesc');

function openModal(s){
  modalTitle.textContent = s.title;
  modalDesc.textContent = s.desc + ' (Demo playback below uses a sample clip — swap in your real episode file.)';
  modalVideo.src = demoClips[s.id % demoClips.length];
  overlay.classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeModal(){
  overlay.classList.remove('open');
  modalVideo.pause();
  modalVideo.removeAttribute('src');
  modalVideo.load();
  document.body.style.overflow = '';
}
document.getElementById('modalClose').addEventListener('click', closeModal);
overlay.addEventListener('click', e => { if(e.target === overlay) closeModal(); });
document.addEventListener('keydown', e => { if(e.key === 'Escape') closeModal(); });

document.getElementById('nform').addEventListener('submit', e => {
  e.preventDefault();
  document.getElementById('nnote').textContent = "You're on the list — first short lands Friday.";
  document.getElementById('nemail').value = '';
});
</script>

</body>
</html>uee-track span{ margin:0 22px; opacity:0.9; }
  .marquee-track span.star{ color:var(--yolk); }
  @keyframes scroll-left{ from{transform:translateX(0);} to{transform:translateX(-50%);} }

  /* ---------- SECTION HEADERS ---------- */
  section{ padding:72px 0; border-bottom:3px solid var(--ink); }
  section:last-of-type{ border-bottom:none; }
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end; margin-bottom:34px; gap:20px; flex-wrap:wrap;
  }
  .section-head h2{ font-size:clamp(28px,3.4vw,40px); }
  .section-tag{
    font-size:12px; text-transform:uppercase; letter-spacing:1.5px; color:var(--pencil); font-family:'Space Mono',monospace;
  }
  .section-desc{ max-width:60ch; color:#4a463f; font-size:15px; line-height:1.6; margin-top:8px; }

  /* ---------- FILTER TABS ---------- */
  .tabs{ display:flex; gap:10px; flex-wrap:wrap; margin-bottom:30px; }
  .tab{
    font-family:'Baloo 2',cursive; font-weight:600; font-size:14px;
    padding:9px 18px; border:2px solid var(--ink); border-radius:999px;
    background:var(--paper); cursor:pointer;
  }
  .tab[aria-pressed="true"]{ background:var(--ink); color:var(--paper); }
  .tab:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }

  /* ---------- VIDEO GRID ---------- */
  .grid{
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    gap:28px;
  }
  .card{
    background:var(--paper);
    border:2.5px solid var(--ink);
    border-radius:16px;
    overflow:hidden;
    cursor:pointer;
    transform:rotate(var(--rot,0deg));
    transition:transform .2s ease, box-shadow .2s ease;
    box-shadow:5px 5px 0 var(--ink);
    padding:0;
    text-align:left;
    display:block;
    width:100%;
  }
  .card:nth-child(3n+1){ --rot:-1.1deg; }
  .card:nth-child(3n+2){ --rot:0.6deg; }
  .card:nth-child(3n+3){ --rot:-0.4deg; }
  .card:hover, .card:focus-visible{
    transform:rotate(0deg) translateY(-4px);
    box-shadow:8px 8px 0 var(--ink);
  }
  .card:focus-visible{ outline:2px solid var(--coral); outline-offset:3px; }
  .thumb{
    position:relative;
    aspect-ratio:16/10;
    display:flex; align-items:center; justify-content:center;
    border-bottom:2.5px solid var(--ink);
    overflow:hidden;
  }
  .thumb svg{ width:100%; height:100%; }
  .runtime{
    position:absolute; bottom:8px; right:8px;
    background:var(--ink); color:var(--paper);
    font-size:11px; padding:3px 7px; border-radius:6px;
    font-family:'Space Mono',monospace;
  }
  .play-badge{
    position:absolute; inset:0;
    display:flex; align-items:center; justify-content:center;
    background:rgba(28,27,25,0.0);
    transition:background .2s ease;
  }
  .card:hover .play-badge, .card:focus-visible .play-badge{ background:rgba(28,27,25,0.18); }
  .play-badge .circ{
    width:52px; height:52px; border-radius:50%;
    background:var(--paper); border:2.5px solid var(--ink);
    display:flex; align-items:center; justify-content:center;
    opacity:0; transform:scale(0.7);
    transition:opacity .2s ease, transform .2s ease;
  }
  .card:hover .circ, .card:focus-visible .circ{ opacity:1; transform:scale(1); }
  .card-body{ padding:16px 16px 18px; }
  .card-body h3{ font-size:18px; margin-bottom:6px; line-height:1.2; }
  .card-meta{ font-size:12px; color:var(--pencil); display:flex; gap:8px; align-items:center; text-transform:uppercase; letter-spacing:0.5px; }
  .dot{ width:4px; height:4px; border-radius:50%; background:var(--pencil); }

  /* ---------- ABOUT / SIGNATURE STRIP ---------- */
  .about{ background:var(--ink); color:var(--paper); }
  .about .wrap{ display:grid; grid-template-columns:1fr 1fr; gap:50px; align-items:center; }
  .about h2{ color:var(--paper); font-size:clamp(28px,3.6vw,42px); margin-bottom:18px; }
  .about p{ font-size:15px; line-height:1.7; color:#DCD6C6; max-width:52ch; }
  .flip-strip{
    display:flex; gap:10px; overflow:hidden; padding:6px 0;
  }
  .flip-cel{
    flex-shrink:0; width:90px; aspect-ratio:1/1;
    background:var(--paper); border:2px solid var(--paper);
    border-radius:10px; display:flex; align-items:center; justify-content:center;
    animation:cel-bounce 2.4s ease-in-out infinite;
  }
  .flip-cel:nth-child(odd){ animation-delay:0.15s; }
  .flip-cel:nth-child(3n){ animation-delay:0.3s; }
  @keyframes cel-bounce{ 0%,100%{ transform:translateY(0);} 50%{ transform:translateY(-6px);} }
  .flip-cel svg{ width:60%; height:60%; }

  /* ---------- NEWSLETTER ---------- */
  .newsletter{ text-align:center; }
  .newsletter h2{ font-size:clamp(30px,4vw,48px); margin-bottom:14px; }
  .newsletter p{ color:#4a463f; margin-bottom:30px; font-size:15px; }
  .nform{ display:flex; gap:12px; justify-content:center; flex-wrap:wrap; }
  .nform input{
    font-family:'Space Mono',monospace; font-size:14px;
    padding:14px 18px; border:2.5px solid var(--ink); border-radius:12px;
    width:280px; max-width:70vw; background:var(--paper);
  }
  .nform input:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }
  .form-note{ margin-top:14px; font-size:12px; color:var(--pencil); min-height:16px; }

  /* ---------- FOOTER ---------- */
  footer{ padding:36px 0; }
  footer .wrap{ display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:14px; font-size:12px; color:var(--pencil); text-transform:uppercase; letter-spacing:1px; }

  /* ---------- MODAL ---------- */
  .modal-overlay{
    position:fixed; inset:0; background:rgba(28,27,25,0.78);
    display:none; align-items:center; justify-content:center;
    z-index:1000; padding:24px;
  }
  .modal-overlay.open{ display:flex; }
  .modal{
    background:var(--paper); border:3px solid var(--ink); border-radius:18px;
    max-width:760px; width:100%; overflow:hidden;
    box-shadow:10px 10px 0 rgba(0,0,0,0.35);
  }
  .modal-player{ position:relative; aspect-ratio:16/9; background:#000; }
  .modal-player video{ width:100%; height:100%; display:block; }
  .modal-body{ padding:22px 26px 26px; }
  .modal-body h3{ font-size:24px; margin-bottom:8px; }
  .modal-body p{ font-size:14px; line-height:1.6; color:#4a463f; margin-bottom:0; }
  .modal-close{
    position:absolute; top:14px; right:14px; z-index:5;
    width:36px; height:36px; border-radius:50%;
    background:var(--paper); border:2.5px solid var(--ink);
    display:flex; align-items:center; justify-content:center; cursor:pointer;
  }
  .modal-close:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:920px){
    .hero .wrap{ grid-template-columns:1fr; }
    .flipbook{ max-width:340px; margin:0 auto; }
    .about .wrap{ grid-template-columns:1fr; }
    .grid{ grid-template-columns:repeat(2,1fr); }
    .navlinks{ display:none; }
  }
  @media (max-width:600px){
    .grid{ grid-template-columns:1fr; }
    .hero{ padding:52px 0 60px; }
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="logo">
      <svg viewBox="0 0 40 40" fill="none"><circle cx="20" cy="20" r="18" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2.5"/><path d="M13 22c1.5 4 5 6 7 6s5.5-2 7-6" stroke="#1C1B19" stroke-width="2.5" stroke-linecap="round" fill="none"/><circle cx="15" cy="16" r="2.2" fill="#1C1B19"/><circle cx="25" cy="16" r="2.2" fill="#1C1B19"/></svg>
      Noodle Toons
    </div>
    <div class="navlinks">
      <a href="#shorts">Watch</a>
      <a href="#about">Studio</a>
      <a href="#newsletter">Get Toons</a>
    </div>
    <button class="btn secondary" style="padding:10px 18px; font-size:14px;" onclick="document.getElementById('shorts').scrollIntoView()">▶ Watch now</button>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div>
      <span class="eyebrow">✦ New short drops every Friday</span>
      <h1>Cartoons that<br>look <span class="wob">hand-wobbled</span><br>on purpose.</h1>
      <p class="sub">Noodle Toons is a two-person studio making short, slightly unhinged animation out of a garage in Ohio. No storyboards survive contact with the pencil. Come watch what happened this week.</p>
      <div class="hero-ctas">
        <a href="#shorts" class="btn">▶ Watch the latest short</a>
        <a href="#about" class="btn secondary">How we make them</a>
      </div>
    </div>
    <div class="flipbook" aria-hidden="true">
      <div class="flip-card">
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><circle cx="40" cy="45" r="4" fill="#1C1B19"/><circle cx="60" cy="45" r="4" fill="#1C1B19"/><path d="M38 62c4 6 20 6 24 0" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="52" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><circle cx="40" cy="47" r="4" fill="#1C1B19"/><circle cx="60" cy="47" r="4" fill="#1C1B19"/><path d="M36 63c5 4 23 4 28 0" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="52" cy="48" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><ellipse cx="42" cy="44" rx="3" ry="5" fill="#1C1B19"/><ellipse cx="62" cy="44" rx="3" ry="5" fill="#1C1B19"/><circle cx="52" cy="60" r="6" fill="#1C1B19"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="31" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><path d="M38 44l6 4-6 4" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/><path d="M62 44l-6 4 6 4" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/><path d="M40 63h20" stroke="#1C1B19" stroke-width="3" stroke-linecap="round"/></svg></div>
        <div class="flip-caption">
          <span>Frame 1 of 4</span>
          <span style="display:flex; align-items:center; gap:6px;"><span class="rec-dot"></span>Looping</span>
        </div>
      </div>
    </div>
  </div>
</header>

<div class="marquee" aria-hidden="true">
  <div class="marquee-track">
    <span class="star">★</span><span>NEW: "Soup Doubts" out now</span>
    <span class="star">★</span><span>117 shorts and counting</span>
    <span class="star">★</span><span>Every episode drawn by hand</span>
    <span class="star">★</span><span>Made in a garage in Ohio</span>
    <span class="star">★</span><span>NEW: "Soup Doubts" out now</span>
    <span class="star">★</span><span>117 shorts and counting</span>
    <span class="star">★</span><span>Every episode drawn by hand</span>
    <span class="star">★</span><span>Made in a garage in Ohio</span>
  </div>
</div>

<section id="shorts">
  <div class="wrap">
    <div class="section-head">
      <div>
        <span class="section-tag">Watch</span>
        <h2>Pick a short</h2>
        <p class="section-desc">Every episode runs under five minutes. Tap a thumbnail to play it right here — no account, no autoplay-into-the-next-thing.</p>
      </div>
    </div>
    <div class="tabs" role="tablist" aria-label="Filter shorts by series">
      <button class="tab" aria-pressed="true" data-filter="all">All shorts</button>
      <button class="tab" aria-pressed="false" data-filter="soup">Soup Doubts</button>
      <button class="tab" aria-pressed="false" data-filter="lint">Lint & Larry</button>
      <button class="tab" aria-pressed="false" data-filter="orbit">Orbit Chores</button>
    </div>
    <div class="grid" id="videoGrid"></div>
  </div>
</section>

<section class="about" id="about">
  <div class="wrap">
    <div>
      <span class="section-tag" style="color:#a89f8a;">The studio</span>
      <h2>Two people, one garage, twelve drawings a second.</h2>
      <p>We're June and Marcus. We draw every frame by hand, scan it on a flatbed from 2004, and color it in an evening. Nothing here is generated — the wobble you see is just two tired artists with a deadline. We post a new short every Friday whether it's ready or not.</p>
    </div>
    <div class="flip-strip" aria-hidden="true">
      <div class="flip-cel"><svg viewBox="0 0 60 60"><rect x="8" y="8" width="44" height="44" rx="8" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><circle cx="30" cy="30" r="22" fill="#3AA6A0" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><polygon points="30,8 52,50 8,50" fill="#FFC93C" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><rect x="8" y="8" width="44" height="44" rx="22" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><circle cx="30" cy="30" r="22" fill="#FFC93C" stroke="#1C1B19" stroke-width="2"/></svg></div>
    </div>
  </div>
</section>

<section class="newsletter" id="newsletter">
  <div class="wrap">
    <h2>Get the next short in your inbox.</h2>
    <p>One email a week, sent the moment we finish coloring. No spam, no ads, just cartoons.</p>
    <form class="nform" id="nform">
      <input type="email" required placeholder="you@example.com" aria-label="Email address" id="nemail">
      <button type="submit" class="btn">Sign me up</button>
    </form>
    <div class="form-note" id="nnote"></div>
  </div>
</section>

<footer>
  <div class="wrap">
    <span>© 2026 Noodle Toons — drawn, not generated</span>
    <span>Ohio, USA</span>
  </div>
</footer>

<div class="modal-overlay" id="modalOverlay">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-player">
      <button class="modal-close" id="modalClose" aria-label="Close video">✕</button>
      <video id="modalVideo" controls playsinline></video>
    </div>
    <div class="modal-body">
      <h3 id="modalTitle"></h3>
      <p id="modalDesc"></p>
    </div>
  </div>
</div>

<script>
// ---- Shorts data (sample playback uses public-domain demo clips) ----
const shorts = [
  {id:1, series:'soup', title:'Soup Doubts', runtime:'3:41', desc:'A bowl of tomato soup begins to suspect it might actually be a smoothie.', color:'#FF5A5F', shape:'blob'},
  {id:2, series:'lint', title:'Lint & Larry: Sock Drawer', runtime:'4:12', desc:'Larry loses a sock and questions everything about the drawer he calls home.', color:'#3AA6A0', shape:'square'},
  {id:3, series:'orbit', title:'Orbit Chores, Ep. 6', runtime:'2:58', desc:'A tiny astronaut tries to vacuum a space station with no gravity.', color:'#FFC93C', shape:'triangle'},
  {id:4, series:'soup', title:'Soup Doubts: The Sequel Nobody Asked For', runtime:'3:05', desc:'The soup confronts a bisque at a dinner party. Things escalate.', color:'#FF5A5F', shape:'blob'},
  {id:5, series:'lint', title:'Lint & Larry: The Dryer Incident', runtime:'4:47', desc:'Larry survives a full cycle and comes out philosophically changed.', color:'#3AA6A0', shape:'square'},
  {id:6, series:'orbit', title:'Orbit Chores, Ep. 7', runtime:'3:22', desc:'Laundry day in zero-g does not go the way anyone hoped.', color:'#FFC93C', shape:'triangle'},
  {id:7, series:'soup', title:'Soup Doubts: Stock Options', runtime:'2:40', desc:'The soup considers a career change into being a broth instead.', color:'#FF5A5F', shape:'blob'},
  {id:8, series:'lint', title:'Lint & Larry: New Roommate', runtime:'3:58', desc:'A stray button moves into the drawer and nobody voted on it.', color:'#3AA6A0', shape:'square'},
  {id:9, series:'orbit', title:'Orbit Chores, Ep. 8', runtime:'4:03', desc:'Watering a houseplant in space turns out to be a genuine crisis.', color:'#FFC93C', shape:'triangle'},
];

const demoClips = [
  'https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.webm',
  'https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4',
];

function shapeSVG(shape, color){
  if(shape==='blob'){
    return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><ellipse cx="100" cy="65" rx="46" ry="40" fill="#1C1B19" opacity="0.08"/><circle cx="82" cy="55" r="7" fill="#1C1B19"/><circle cx="118" cy="55" r="7" fill="#1C1B19"/><path d="M75 78c8 12 42 12 50 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
  }
  if(shape==='square'){
    return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><rect x="66" y="30" width="68" height="68" rx="10" fill="#1C1B19" opacity="0.08"/><circle cx="86" cy="58" r="6" fill="#1C1B19"/><circle cx="114" cy="58" r="6" fill="#1C1B19"/><path d="M82 78c6 8 30 8 36 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
  }
  return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><polygon points="100,28 138,92 62,92" fill="#1C1B19" opacity="0.08"/><circle cx="88" cy="66" r="6" fill="#1C1B19"/><circle cx="112" cy="66" r="6" fill="#1C1B19"/><path d="M88 80c5 6 19 6 24 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
}

const seriesNames = {soup:'Soup Doubts', lint:'Lint & Larry', orbit:'Orbit Chores'};

function renderGrid(filter){
  const grid = document.getElementById('videoGrid');
  grid.innerHTML = '';
  shorts.filter(s => filter==='all' || s.series===filter).forEach(s => {
    const card = document.createElement('button');
    card.className = 'card';
    card.setAttribute('aria-label', `Play ${s.title}`);
    card.innerHTML = `
      <div class="thumb">
        ${shapeSVG(s.shape, s.color)}
        <span class="runtime">${s.runtime}</span>
        <div class="play-badge"><div class="circ">▶</div></div>
      </div>
      <div class="card-body">
        <h3>${s.title}</h3>
        <div class="card-meta"><span>${seriesNames[s.series]}</span><span class="dot"></span><span>${s.runtime}</span></div>
      </div>
    `;
    card.addEventListener('click', () => openModal(s));
    grid.appendChild(card);
  });
}
renderGrid('all');

document.querySelectorAll('.tab').forEach(tab => {
  tab.addEventListener('click', () => {
    document.querySelectorAll('.tab').forEach(t => t.setAttribute('aria-pressed','false'));
    tab.setAttribute('aria-pressed','true');
    renderGrid(tab.dataset.filter);
  });
});

const overlay = document.getElementById('modalOverlay');
const modalVideo = document.getElementById('modalVideo');
const modalTitle = document.getElementById('modalTitle');
const modalDesc = document.getElementById('modalDesc');

function openModal(s){
  modalTitle.textContent = s.title;
  modalDesc.textContent = s.desc + ' (Demo playback below uses a sample clip — swap in your real episode file.)';
  modalVideo.src = demoClips[s.id % demoClips.length];
  overlay.classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeModal(){
  overlay.classList.remove('open');
  modalVideo.pause();
  modalVideo.removeAttribute('src');
  modalVideo.load();
  document.body.style.overflow = '';
}
document.getElementById('modalClose').addEventListener('click', closeModal);
overlay.addEventListener('click', e => { if(e.target === overlay) closeModal(); });
document.addEventListener('keydown', e => { if(e.key === 'Escape') closeModal(); });

document.getElementById('nform').addEventListener('submit', e => {
  e.preventDefault();
  document.getElementById('nnote').textContent = "You're on the list — first short lands Friday.";
  document.getElementById('nemail').value = '';
});
</script>

</body>
</html>uee-track span{ margin:0 22px; opacity:0.9; }
  .marquee-track span.star{ color:var(--yolk); }
  @keyframes scroll-left{ from{transform:translateX(0);} to{transform:translateX(-50%);} }

  /* ---------- SECTION HEADERS ---------- */
  section{ padding:72px 0; border-bottom:3px solid var(--ink); }
  section:last-of-type{ border-bottom:none; }
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end; margin-bottom:34px; gap:20px; flex-wrap:wrap;
  }
  .section-head h2{ font-size:clamp(28px,3.4vw,40px); }
  .section-tag{
    font-size:12px; text-transform:uppercase; letter-spacing:1.5px; color:var(--pencil); font-family:'Space Mono',monospace;
  }
  .section-desc{ max-width:60ch; color:#4a463f; font-size:15px; line-height:1.6; margin-top:8px; }

  /* ---------- FILTER TABS ---------- */
  .tabs{ display:flex; gap:10px; flex-wrap:wrap; margin-bottom:30px; }
  .tab{
    font-family:'Baloo 2',cursive; font-weight:600; font-size:14px;
    padding:9px 18px; border:2px solid var(--ink); border-radius:999px;
    background:var(--paper); cursor:pointer;
  }
  .tab[aria-pressed="true"]{ background:var(--ink); color:var(--paper); }
  .tab:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }

  /* ---------- VIDEO GRID ---------- */
  .grid{
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    gap:28px;
  }
  .card{
    background:var(--paper);
    border:2.5px solid var(--ink);
    border-radius:16px;
    overflow:hidden;
    cursor:pointer;
    transform:rotate(var(--rot,0deg));
    transition:transform .2s ease, box-shadow .2s ease;
    box-shadow:5px 5px 0 var(--ink);
    padding:0;
    text-align:left;
    display:block;
    width:100%;
  }
  .card:nth-child(3n+1){ --rot:-1.1deg; }
  .card:nth-child(3n+2){ --rot:0.6deg; }
  .card:nth-child(3n+3){ --rot:-0.4deg; }
  .card:hover, .card:focus-visible{
    transform:rotate(0deg) translateY(-4px);
    box-shadow:8px 8px 0 var(--ink);
  }
  .card:focus-visible{ outline:2px solid var(--coral); outline-offset:3px; }
  .thumb{
    position:relative;
    aspect-ratio:16/10;
    display:flex; align-items:center; justify-content:center;
    border-bottom:2.5px solid var(--ink);
    overflow:hidden;
  }
  .thumb svg{ width:100%; height:100%; }
  .runtime{
    position:absolute; bottom:8px; right:8px;
    background:var(--ink); color:var(--paper);
    font-size:11px; padding:3px 7px; border-radius:6px;
    font-family:'Space Mono',monospace;
  }
  .play-badge{
    position:absolute; inset:0;
    display:flex; align-items:center; justify-content:center;
    background:rgba(28,27,25,0.0);
    transition:background .2s ease;
  }
  .card:hover .play-badge, .card:focus-visible .play-badge{ background:rgba(28,27,25,0.18); }
  .play-badge .circ{
    width:52px; height:52px; border-radius:50%;
    background:var(--paper); border:2.5px solid var(--ink);
    display:flex; align-items:center; justify-content:center;
    opacity:0; transform:scale(0.7);
    transition:opacity .2s ease, transform .2s ease;
  }
  .card:hover .circ, .card:focus-visible .circ{ opacity:1; transform:scale(1); }
  .card-body{ padding:16px 16px 18px; }
  .card-body h3{ font-size:18px; margin-bottom:6px; line-height:1.2; }
  .card-meta{ font-size:12px; color:var(--pencil); display:flex; gap:8px; align-items:center; text-transform:uppercase; letter-spacing:0.5px; }
  .dot{ width:4px; height:4px; border-radius:50%; background:var(--pencil); }

  /* ---------- ABOUT / SIGNATURE STRIP ---------- */
  .about{ background:var(--ink); color:var(--paper); }
  .about .wrap{ display:grid; grid-template-columns:1fr 1fr; gap:50px; align-items:center; }
  .about h2{ color:var(--paper); font-size:clamp(28px,3.6vw,42px); margin-bottom:18px; }
  .about p{ font-size:15px; line-height:1.7; color:#DCD6C6; max-width:52ch; }
  .flip-strip{
    display:flex; gap:10px; overflow:hidden; padding:6px 0;
  }
  .flip-cel{
    flex-shrink:0; width:90px; aspect-ratio:1/1;
    background:var(--paper); border:2px solid var(--paper);
    border-radius:10px; display:flex; align-items:center; justify-content:center;
    animation:cel-bounce 2.4s ease-in-out infinite;
  }
  .flip-cel:nth-child(odd){ animation-delay:0.15s; }
  .flip-cel:nth-child(3n){ animation-delay:0.3s; }
  @keyframes cel-bounce{ 0%,100%{ transform:translateY(0);} 50%{ transform:translateY(-6px);} }
  .flip-cel svg{ width:60%; height:60%; }

  /* ---------- NEWSLETTER ---------- */
  .newsletter{ text-align:center; }
  .newsletter h2{ font-size:clamp(30px,4vw,48px); margin-bottom:14px; }
  .newsletter p{ color:#4a463f; margin-bottom:30px; font-size:15px; }
  .nform{ display:flex; gap:12px; justify-content:center; flex-wrap:wrap; }
  .nform input{
    font-family:'Space Mono',monospace; font-size:14px;
    padding:14px 18px; border:2.5px solid var(--ink); border-radius:12px;
    width:280px; max-width:70vw; background:var(--paper);
  }
  .nform input:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }
  .form-note{ margin-top:14px; font-size:12px; color:var(--pencil); min-height:16px; }

  /* ---------- FOOTER ---------- */
  footer{ padding:36px 0; }
  footer .wrap{ display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:14px; font-size:12px; color:var(--pencil); text-transform:uppercase; letter-spacing:1px; }

  /* ---------- MODAL ---------- */
  .modal-overlay{
    position:fixed; inset:0; background:rgba(28,27,25,0.78);
    display:none; align-items:center; justify-content:center;
    z-index:1000; padding:24px;
  }
  .modal-overlay.open{ display:flex; }
  .modal{
    background:var(--paper); border:3px solid var(--ink); border-radius:18px;
    max-width:760px; width:100%; overflow:hidden;
    box-shadow:10px 10px 0 rgba(0,0,0,0.35);
  }
  .modal-player{ position:relative; aspect-ratio:16/9; background:#000; }
  .modal-player video{ width:100%; height:100%; display:block; }
  .modal-body{ padding:22px 26px 26px; }
  .modal-body h3{ font-size:24px; margin-bottom:8px; }
  .modal-body p{ font-size:14px; line-height:1.6; color:#4a463f; margin-bottom:0; }
  .modal-close{
    position:absolute; top:14px; right:14px; z-index:5;
    width:36px; height:36px; border-radius:50%;
    background:var(--paper); border:2.5px solid var(--ink);
    display:flex; align-items:center; justify-content:center; cursor:pointer;
  }
  .modal-close:focus-visible{ outline:2px solid var(--coral); outline-offset:2px; }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:920px){
    .hero .wrap{ grid-template-columns:1fr; }
    .flipbook{ max-width:340px; margin:0 auto; }
    .about .wrap{ grid-template-columns:1fr; }
    .grid{ grid-template-columns:repeat(2,1fr); }
    .navlinks{ display:none; }
  }
  @media (max-width:600px){
    .grid{ grid-template-columns:1fr; }
    .hero{ padding:52px 0 60px; }
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="logo">
      <svg viewBox="0 0 40 40" fill="none"><circle cx="20" cy="20" r="18" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2.5"/><path d="M13 22c1.5 4 5 6 7 6s5.5-2 7-6" stroke="#1C1B19" stroke-width="2.5" stroke-linecap="round" fill="none"/><circle cx="15" cy="16" r="2.2" fill="#1C1B19"/><circle cx="25" cy="16" r="2.2" fill="#1C1B19"/></svg>
      Noodle Toons
    </div>
    <div class="navlinks">
      <a href="#shorts">Watch</a>
      <a href="#about">Studio</a>
      <a href="#newsletter">Get Toons</a>
    </div>
    <button class="btn secondary" style="padding:10px 18px; font-size:14px;" onclick="document.getElementById('shorts').scrollIntoView()">▶ Watch now</button>
  </div>
</nav>

<header class="hero">
  <div class="wrap">
    <div>
      <span class="eyebrow">✦ New short drops every Friday</span>
      <h1>Cartoons that<br>look <span class="wob">hand-wobbled</span><br>on purpose.</h1>
      <p class="sub">Noodle Toons is a two-person studio making short, slightly unhinged animation out of a garage in Ohio. No storyboards survive contact with the pencil. Come watch what happened this week.</p>
      <div class="hero-ctas">
        <a href="#shorts" class="btn">▶ Watch the latest short</a>
        <a href="#about" class="btn secondary">How we make them</a>
      </div>
    </div>
    <div class="flipbook" aria-hidden="true">
      <div class="flip-card">
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><circle cx="40" cy="45" r="4" fill="#1C1B19"/><circle cx="60" cy="45" r="4" fill="#1C1B19"/><path d="M38 62c4 6 20 6 24 0" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="52" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><circle cx="40" cy="47" r="4" fill="#1C1B19"/><circle cx="60" cy="47" r="4" fill="#1C1B19"/><path d="M36 63c5 4 23 4 28 0" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="52" cy="48" r="30" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><ellipse cx="42" cy="44" rx="3" ry="5" fill="#1C1B19"/><ellipse cx="62" cy="44" rx="3" ry="5" fill="#1C1B19"/><circle cx="52" cy="60" r="6" fill="#1C1B19"/></svg></div>
        <div class="flip-frame"><svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="31" fill="#FFC93C" stroke="#1C1B19" stroke-width="3"/><path d="M38 44l6 4-6 4" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/><path d="M62 44l-6 4 6 4" stroke="#1C1B19" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/><path d="M40 63h20" stroke="#1C1B19" stroke-width="3" stroke-linecap="round"/></svg></div>
        <div class="flip-caption">
          <span>Frame 1 of 4</span>
          <span style="display:flex; align-items:center; gap:6px;"><span class="rec-dot"></span>Looping</span>
        </div>
      </div>
    </div>
  </div>
</header>

<div class="marquee" aria-hidden="true">
  <div class="marquee-track">
    <span class="star">★</span><span>NEW: "Soup Doubts" out now</span>
    <span class="star">★</span><span>117 shorts and counting</span>
    <span class="star">★</span><span>Every episode drawn by hand</span>
    <span class="star">★</span><span>Made in a garage in Ohio</span>
    <span class="star">★</span><span>NEW: "Soup Doubts" out now</span>
    <span class="star">★</span><span>117 shorts and counting</span>
    <span class="star">★</span><span>Every episode drawn by hand</span>
    <span class="star">★</span><span>Made in a garage in Ohio</span>
  </div>
</div>

<section id="shorts">
  <div class="wrap">
    <div class="section-head">
      <div>
        <span class="section-tag">Watch</span>
        <h2>Pick a short</h2>
        <p class="section-desc">Every episode runs under five minutes. Tap a thumbnail to play it right here — no account, no autoplay-into-the-next-thing.</p>
      </div>
    </div>
    <div class="tabs" role="tablist" aria-label="Filter shorts by series">
      <button class="tab" aria-pressed="true" data-filter="all">All shorts</button>
      <button class="tab" aria-pressed="false" data-filter="soup">Soup Doubts</button>
      <button class="tab" aria-pressed="false" data-filter="lint">Lint & Larry</button>
      <button class="tab" aria-pressed="false" data-filter="orbit">Orbit Chores</button>
    </div>
    <div class="grid" id="videoGrid"></div>
  </div>
</section>

<section class="about" id="about">
  <div class="wrap">
    <div>
      <span class="section-tag" style="color:#a89f8a;">The studio</span>
      <h2>Two people, one garage, twelve drawings a second.</h2>
      <p>We're June and Marcus. We draw every frame by hand, scan it on a flatbed from 2004, and color it in an evening. Nothing here is generated — the wobble you see is just two tired artists with a deadline. We post a new short every Friday whether it's ready or not.</p>
    </div>
    <div class="flip-strip" aria-hidden="true">
      <div class="flip-cel"><svg viewBox="0 0 60 60"><rect x="8" y="8" width="44" height="44" rx="8" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><circle cx="30" cy="30" r="22" fill="#3AA6A0" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><polygon points="30,8 52,50 8,50" fill="#FFC93C" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><rect x="8" y="8" width="44" height="44" rx="22" fill="#FF5A5F" stroke="#1C1B19" stroke-width="2"/></svg></div>
      <div class="flip-cel"><svg viewBox="0 0 60 60"><circle cx="30" cy="30" r="22" fill="#FFC93C" stroke="#1C1B19" stroke-width="2"/></svg></div>
    </div>
  </div>
</section>

<section class="newsletter" id="newsletter">
  <div class="wrap">
    <h2>Get the next short in your inbox.</h2>
    <p>One email a week, sent the moment we finish coloring. No spam, no ads, just cartoons.</p>
    <form class="nform" id="nform">
      <input type="email" required placeholder="you@example.com" aria-label="Email address" id="nemail">
      <button type="submit" class="btn">Sign me up</button>
    </form>
    <div class="form-note" id="nnote"></div>
  </div>
</section>

<footer>
  <div class="wrap">
    <span>© 2026 Noodle Toons — drawn, not generated</span>
    <span>Ohio, USA</span>
  </div>
</footer>

<div class="modal-overlay" id="modalOverlay">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-player">
      <button class="modal-close" id="modalClose" aria-label="Close video">✕</button>
      <video id="modalVideo" controls playsinline></video>
    </div>
    <div class="modal-body">
      <h3 id="modalTitle"></h3>
      <p id="modalDesc"></p>
    </div>
  </div>
</div>

<script>
// ---- Shorts data (sample playback uses public-domain demo clips) ----
const shorts = [
  {id:1, series:'soup', title:'Soup Doubts', runtime:'3:41', desc:'A bowl of tomato soup begins to suspect it might actually be a smoothie.', color:'#FF5A5F', shape:'blob'},
  {id:2, series:'lint', title:'Lint & Larry: Sock Drawer', runtime:'4:12', desc:'Larry loses a sock and questions everything about the drawer he calls home.', color:'#3AA6A0', shape:'square'},
  {id:3, series:'orbit', title:'Orbit Chores, Ep. 6', runtime:'2:58', desc:'A tiny astronaut tries to vacuum a space station with no gravity.', color:'#FFC93C', shape:'triangle'},
  {id:4, series:'soup', title:'Soup Doubts: The Sequel Nobody Asked For', runtime:'3:05', desc:'The soup confronts a bisque at a dinner party. Things escalate.', color:'#FF5A5F', shape:'blob'},
  {id:5, series:'lint', title:'Lint & Larry: The Dryer Incident', runtime:'4:47', desc:'Larry survives a full cycle and comes out philosophically changed.', color:'#3AA6A0', shape:'square'},
  {id:6, series:'orbit', title:'Orbit Chores, Ep. 7', runtime:'3:22', desc:'Laundry day in zero-g does not go the way anyone hoped.', color:'#FFC93C', shape:'triangle'},
  {id:7, series:'soup', title:'Soup Doubts: Stock Options', runtime:'2:40', desc:'The soup considers a career change into being a broth instead.', color:'#FF5A5F', shape:'blob'},
  {id:8, series:'lint', title:'Lint & Larry: New Roommate', runtime:'3:58', desc:'A stray button moves into the drawer and nobody voted on it.', color:'#3AA6A0', shape:'square'},
  {id:9, series:'orbit', title:'Orbit Chores, Ep. 8', runtime:'4:03', desc:'Watering a houseplant in space turns out to be a genuine crisis.', color:'#FFC93C', shape:'triangle'},
];

const demoClips = [
  'https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.webm',
  'https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4',
];

function shapeSVG(shape, color){
  if(shape==='blob'){
    return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><ellipse cx="100" cy="65" rx="46" ry="40" fill="#1C1B19" opacity="0.08"/><circle cx="82" cy="55" r="7" fill="#1C1B19"/><circle cx="118" cy="55" r="7" fill="#1C1B19"/><path d="M75 78c8 12 42 12 50 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
  }
  if(shape==='square'){
    return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><rect x="66" y="30" width="68" height="68" rx="10" fill="#1C1B19" opacity="0.08"/><circle cx="86" cy="58" r="6" fill="#1C1B19"/><circle cx="114" cy="58" r="6" fill="#1C1B19"/><path d="M82 78c6 8 30 8 36 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
  }
  return `<svg viewBox="0 0 200 125" preserveAspectRatio="xMidYMid slice"><rect width="200" height="125" fill="${color}"/><polygon points="100,28 138,92 62,92" fill="#1C1B19" opacity="0.08"/><circle cx="88" cy="66" r="6" fill="#1C1B19"/><circle cx="112" cy="66" r="6" fill="#1C1B19"/><path d="M88 80c5 6 19 6 24 0" stroke="#1C1B19" stroke-width="5" fill="none" stroke-linecap="round"/></svg>`;
}

const seriesNames = {soup:'Soup Doubts', lint:'Lint & Larry', orbit:'Orbit Chores'};

function renderGrid(filter){
  const grid = document.getElementById('videoGrid');
  grid.innerHTML = '';
  shorts.filter(s => filter==='all' || s.series===filter).forEach(s => {
    const card = document.createElement('button');
    card.className = 'card';
    card.setAttribute('aria-label', `Play ${s.title}`);
    card.innerHTML = `
      <div class="thumb">
        ${shapeSVG(s.shape, s.color)}
        <span class="runtime">${s.runtime}</span>
        <div class="play-badge"><div class="circ">▶</div></div>
      </div>
      <div class="card-body">
        <h3>${s.title}</h3>
        <div class="card-meta"><span>${seriesNames[s.series]}</span><span class="dot"></span><span>${s.runtime}</span></div>
      </div>
    `;
    card.addEventListener('click', () => openModal(s));
    grid.appendChild(card);
  });
}
renderGrid('all');

document.querySelectorAll('.tab').forEach(tab => {
  tab.addEventListener('click', () => {
    document.querySelectorAll('.tab').forEach(t => t.setAttribute('aria-pressed','false'));
    tab.setAttribute('aria-pressed','true');
    renderGrid(tab.dataset.filter);
  });
});

const overlay = document.getElementById('modalOverlay');
const modalVideo = document.getElementById('modalVideo');
const modalTitle = document.getElementById('modalTitle');
const modalDesc = document.getElementById('modalDesc');

function openModal(s){
  modalTitle.textContent = s.title;
  modalDesc.textContent = s.desc + ' (Demo playback below uses a sample clip — swap in your real episode file.)';
  modalVideo.src = demoClips[s.id % demoClips.length];
  overlay.classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeModal(){
  overlay.classList.remove('open');
  modalVideo.pause();
  modalVideo.removeAttribute('src');
  modalVideo.load();
  document.body.style.overflow = '';
}
document.getElementById('modalClose').addEventListener('click', closeModal);
overlay.addEventListener('click', e => { if(e.target === overlay) closeModal(); });
document.addEventListener('keydown', e => { if(e.key === 'Escape') closeModal(); });

document.getElementById('nform').addEventListener('submit', e => {
  e.preventDefault();
  document.getElementById('nnote').textContent = "You're on the list — first short lands Friday.";
  document.getElementById('nemail').value = '';
});
</script>

</body>
</html>
