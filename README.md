<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Unit Based Council · NICU</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #faf7f2;
    --warm-white: #fff9f4;
    --deep-navy: #1a2744;
    --slate: #2e3f5c;
    --dusty-blue: #6b89a8;
    --blush: #e8c4b0;
    --soft-gold: #c9a96e;
    --warm-tan: #d4b896;
    --muted-sage: #8aaa94;
    --soft-coral: #d4806a;
    --light-lavender: #c5cde0;
    --text-main: #2a2a2a;
    --text-muted: #6b6b6b;
    --border: #ede8e0;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text-main);
    overflow-x: hidden;
  }

  /* ── HERO ── */
  .hero {
    position: relative;
    min-height: 320px;
    background: var(--deep-navy);
    display: flex;
    align-items: center;
    overflow: hidden;
    padding: 52px 64px;
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    pointer-events: none;
  }
  .hero-bg span {
    position: absolute;
    border-radius: 50%;
    opacity: 0.06;
    animation: drift 20s ease-in-out infinite;
  }
  .hero-bg span:nth-child(1) { width: 420px; height: 420px; top: -100px; right: -80px; background: var(--blush); }
  .hero-bg span:nth-child(2) { width: 250px; height: 250px; bottom: -60px; right: 260px; background: var(--soft-gold); animation-delay: -7s; }
  .hero-bg span:nth-child(3) { width: 160px; height: 160px; top: 30px; right: 380px; background: var(--light-lavender); animation-delay: -14s; opacity: 0.07; }

  @keyframes drift {
    0%,100% { transform: translate(0,0) scale(1); }
    33% { transform: translate(-15px,12px) scale(1.03); }
    66% { transform: translate(8px,-8px) scale(0.97); }
  }

  .hero-content {
    position: relative;
    z-index: 2;
    animation: fadeUp 0.8s ease both;
  }

  @keyframes fadeUp {
    from { opacity:0; transform:translateY(24px); }
    to   { opacity:1; transform:translateY(0); }
  }

  .hero-eyebrow {
    font-size: 10.5px;
    font-weight: 300;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: var(--blush);
    margin-bottom: 16px;
    opacity: 0.85;
  }

  .hero-title {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-weight: 300;
    font-size: clamp(1.8rem, 3vw, 2.5rem);
    color: white;
    margin-bottom: 16px;
    line-height: 1.2;
  }

  .hero-title em {
    font-style: normal;
    color: var(--blush);
  }

  .hero-sub {
    font-size: 13px;
    font-weight: 300;
    color: var(--light-lavender);
    opacity: 0.85;
    letter-spacing: 0.03em;
    line-height: 1.7;
    max-width: 480px;
    border-left: 2px solid var(--soft-gold);
    padding-left: 14px;
  }

  /* next meeting badge */
  .next-meeting-badge {
    position: absolute;
    right: 64px;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 14px;
    padding: 20px 28px;
    text-align: center;
    backdrop-filter: blur(8px);
    animation: fadeUp 0.9s 0.2s ease both;
  }
  .next-meeting-badge .badge-label {
    font-size: 9.5px;
    font-weight: 500;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--soft-gold);
    margin-bottom: 8px;
  }
  .next-meeting-badge .badge-date {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 300;
    color: white;
    line-height: 1.1;
    margin-bottom: 4px;
  }
  .next-meeting-badge .badge-time {
    font-size: 11px;
    font-weight: 300;
    color: var(--light-lavender);
    opacity: 0.75;
  }

  @media (max-width: 700px) {
    .next-meeting-badge { display: none; }
  }

  /* ── LATEST SPOTLIGHT ── */
  .main-content {
    padding: 44px 64px 80px;
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-label {
    font-size: 10.5px;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--dusty-blue);
    margin-bottom: 18px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, #ddd8d0, transparent);
    max-width: 180px;
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.55rem;
    font-weight: 400;
    color: var(--deep-navy);
    margin-bottom: 24px;
  }

  /* LATEST CARD */
  .latest-card {
    background: white;
    border: 1.5px solid var(--border);
    border-radius: 14px;
    padding: 32px 36px;
    display: flex;
    gap: 32px;
    align-items: flex-start;
    margin-bottom: 48px;
    position: relative;
    overflow: hidden;
    animation: fadeUp 0.6s 0.1s ease both;
    cursor: pointer;
    transition: box-shadow 0.25s, border-color 0.25s;
  }
  .latest-card:hover {
    box-shadow: 0 16px 48px rgba(26,39,68,0.1);
    border-color: var(--dusty-blue);
  }
  .latest-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 4px;
    height: 100%;
    background: linear-gradient(to bottom, var(--soft-gold), var(--blush));
  }

  .latest-icon-wrap {
    width: 64px; height: 64px;
    border-radius: 14px;
    background: linear-gradient(135deg, #f0f5f9, #e8eef4);
    display: flex; align-items: center; justify-content: center;
    font-size: 30px;
    flex-shrink: 0;
  }

  .latest-meta { flex: 1; }

  .latest-tag {
    display: inline-block;
    font-size: 9.5px;
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--soft-gold);
    background: #fdf3e3;
    padding: 3px 10px;
    border-radius: 20px;
    margin-bottom: 10px;
  }

  .latest-meta h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.4rem;
    font-weight: 400;
    color: var(--deep-navy);
    margin-bottom: 6px;
    line-height: 1.25;
  }

  .latest-meta .date {
    font-size: 12px;
    color: var(--text-muted);
    font-weight: 300;
    margin-bottom: 12px;
  }

  .latest-meta p {
    font-size: 13px;
    color: var(--text-muted);
    font-weight: 300;
    line-height: 1.65;
    max-width: 520px;
  }

  .latest-actions {
    display: flex;
    gap: 10px;
    margin-top: 18px;
    flex-wrap: wrap;
  }

  .btn-primary {
    display: flex; align-items: center; gap: 7px;
    padding: 9px 18px;
    background: var(--deep-navy);
    color: white;
    border: none;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 12.5px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s;
  }
  .btn-primary:hover {
    background: var(--slate);
    transform: translateY(-1px);
    box-shadow: 0 6px 16px rgba(26,39,68,0.2);
  }

  .btn-ghost {
    display: flex; align-items: center; gap: 7px;
    padding: 9px 18px;
    background: white;
    color: var(--slate);
    border: 1.5px solid var(--border);
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 12.5px;
    font-weight: 400;
    cursor: pointer;
    transition: all 0.2s;
  }
  .btn-ghost:hover {
    border-color: var(--dusty-blue);
    transform: translateY(-1px);
  }

  /* ── YEAR FILTER ── */
  .year-filter {
    display: flex;
    gap: 8px;
    margin-bottom: 24px;
    flex-wrap: wrap;
  }

  .year-pill {
    padding: 6px 16px;
    border-radius: 100px;
    font-size: 12px;
    font-weight: 500;
    border: 1.5px solid var(--border);
    background: white;
    color: var(--text-muted);
    cursor: pointer;
    transition: all 0.18s;
  }
  .year-pill:hover {
    border-color: var(--dusty-blue);
    color: var(--deep-navy);
  }
  .year-pill.active {
    background: var(--deep-navy);
    border-color: var(--deep-navy);
    color: white;
  }

  /* ── ARCHIVE GRID ── */
  .archive-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 14px;
    margin-bottom: 56px;
  }

  .meeting-card {
    background: white;
    border: 1.5px solid var(--border);
    border-radius: 12px;
    padding: 20px 22px;
    cursor: pointer;
    transition: all 0.22s;
    animation: fadeUp 0.55s ease both;
    display: flex;
    gap: 16px;
    align-items: flex-start;
  }
  .meeting-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 28px rgba(26,39,68,0.09);
    border-color: var(--dusty-blue);
  }

  .meeting-date-block {
    width: 44px;
    flex-shrink: 0;
    text-align: center;
    background: #f0f4f8;
    border-radius: 8px;
    padding: 6px 4px;
  }
  .meeting-date-block .month {
    font-size: 9px;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--dusty-blue);
  }
  .meeting-date-block .day {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.4rem;
    font-weight: 400;
    color: var(--deep-navy);
    line-height: 1;
    margin: 2px 0;
  }
  .meeting-date-block .year-sm {
    font-size: 9px;
    font-weight: 300;
    color: var(--text-muted);
  }

  .meeting-info { flex: 1; }

  .meeting-info h3 {
    font-size: 13px;
    font-weight: 500;
    color: var(--deep-navy);
    margin-bottom: 4px;
    line-height: 1.3;
  }

  .meeting-info p {
    font-size: 11.5px;
    color: var(--text-muted);
    font-weight: 300;
    line-height: 1.5;
    margin-bottom: 10px;
  }

  .doc-chips {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
  }

  .doc-chip {
    display: flex; align-items: center; gap: 4px;
    font-size: 10px;
    font-weight: 500;
    padding: 3px 8px;
    border-radius: 20px;
    transition: all 0.15s;
  }
  .chip-ppt {
    background: #fff0eb;
    color: #c0561e;
  }
  .chip-pdf {
    background: #fff5eb;
    color: #b87a20;
  }
  .chip-ppt:hover { background: #c0561e; color: white; }
  .chip-pdf:hover { background: #b87a20; color: white; }

  /* ── DIVIDER ── */
  .divider {
    height: 1px;
    background: linear-gradient(to right, #ddd8d0, transparent);
    margin: 8px 0 40px;
  }

  /* ── MODAL ── */
  .modal-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(26,39,68,0.4);
    z-index: 100;
    align-items: center;
    justify-content: center;
    backdrop-filter: blur(4px);
  }
  .modal-overlay.open { display: flex; }

  .modal {
    background: var(--warm-white);
    border-radius: 16px;
    padding: 36px 40px;
    max-width: 480px;
    width: 90%;
    box-shadow: 0 32px 80px rgba(0,0,0,0.18);
    position: relative;
    animation: scaleIn 0.22s ease;
  }
  @keyframes scaleIn {
    from { transform: scale(0.94); opacity: 0; }
    to   { transform: scale(1); opacity: 1; }
  }

  .modal-close {
    position: absolute;
    top: 14px; right: 18px;
    background: none; border: none;
    font-size: 22px; cursor: pointer;
    color: var(--text-muted);
    transition: color 0.2s;
  }
  .modal-close:hover { color: var(--deep-navy); }

  .modal-eyebrow {
    font-size: 10px; font-weight: 500;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--dusty-blue);
    margin-bottom: 6px;
  }

  .modal h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 400;
    color: var(--deep-navy);
    margin-bottom: 6px;
  }

  .modal .modal-date {
    font-size: 12px;
    color: var(--text-muted);
    font-weight: 300;
    margin-bottom: 20px;
  }

  .modal-doc-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
  .modal-doc-list li {
    display: flex; align-items: center; gap: 12px;
    padding: 12px 14px;
    background: white;
    border: 1.5px solid var(--border);
    border-radius: 8px;
    font-size: 13px;
    color: var(--slate);
    cursor: pointer;
    transition: all 0.18s;
  }
  .modal-doc-list li:hover {
    border-color: var(--dusty-blue);
    background: #f0f5f9;
    transform: translateX(4px);
  }
  .modal-doc-list li .file-icon { font-size: 18px; }

  /* ── FOOTER ── */
  .footer-strip {
    background: var(--deep-navy);
    padding: 22px 64px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .footer-strip p { font-size: 11px; color: var(--light-lavender); font-weight: 300; opacity: 0.7; }
  .footer-strip .badge { font-size: 10px; font-weight: 500; letter-spacing: 0.12em; text-transform: uppercase; color: var(--blush); opacity: 0.8; }

  /* animation delays */
  .meeting-card:nth-child(1) { animation-delay: 0.04s; }
  .meeting-card:nth-child(2) { animation-delay: 0.08s; }
  .meeting-card:nth-child(3) { animation-delay: 0.12s; }
  .meeting-card:nth-child(4) { animation-delay: 0.16s; }
  .meeting-card:nth-child(5) { animation-delay: 0.20s; }
  .meeting-card:nth-child(6) { animation-delay: 0.24s; }
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg"><span></span><span></span><span></span></div>
  <div class="hero-content">
    <div class="hero-eyebrow">Texas Health Resources · NICU · Unit Based Council</div>
    <div class="hero-title">Your voice shapes<br>this <em>unit.</em></div>
    <p class="hero-sub">Meeting minutes, presentations, and action items — everything in one place so no one misses what matters. Meetings held bimonthly beginning January 2026.</p>
  </div>
  <div class="next-meeting-badge">
    <div class="badge-label">Next Meeting</div>
    <div class="badge-date">July<br>2026</div>
    <div class="badge-time">0700 · Bimonthly Schedule</div>
  </div>
</section>

<!-- MAIN -->
<div class="main-content">

  <!-- LATEST -->
  <div class="section-label">Most Recent</div>
  <div class="latest-card" onclick="openModal('may26')">
    <div class="latest-icon-wrap">📋</div>
    <div class="latest-meta">
      <span class="latest-tag">Latest Meeting</span>
      <h2>May 2026 UBC Meeting</h2>
      <div class="date">Thursday, May 7, 2026 · 0700</div>
      <p>Agenda included staffing updates, skin care protocol progress, developmental care initiative review, and open floor discussion. Next meeting: July 2026.</p>
      <div class="latest-actions">
        <button class="btn-primary">📊 View Presentation</button>
        <button class="btn-ghost">📄 Meeting Minutes</button>
      </div>
    </div>
  </div>

  <div class="divider"></div>

  <!-- ARCHIVE -->
  <div class="section-label">Archive</div>
  <div class="section-title">Past Meetings</div>

  <div class="year-filter">
    <div class="year-pill active" onclick="filterYear('all', this)">All</div>
    <div class="year-pill" onclick="filterYear('2026', this)">2026</div>
    <div class="year-pill" onclick="filterYear('2025', this)">2025</div>
    <div class="year-pill" onclick="filterYear('2024', this)">2024</div>
    <div class="year-pill" onclick="filterYear('2023', this)">2023</div>
  </div>

  <div class="archive-grid" id="archiveGrid">

    <!-- 2026 bimonthly -->
    <div class="meeting-card" data-year="2026" onclick="openModal('mar26')">
      <div class="meeting-date-block">
        <div class="month">Mar</div>
        <div class="day">5</div>
        <div class="year-sm">2026</div>
      </div>
      <div class="meeting-info">
        <h3>March 2026 UBC Meeting</h3>
        <p>Q1 review, charge nurse workflow updates, education hub launch</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <div class="meeting-card" data-year="2026" onclick="openModal('jan26')">
      <div class="meeting-date-block">
        <div class="month">Jan</div>
        <div class="day">8</div>
        <div class="year-sm">2026</div>
      </div>
      <div class="meeting-info">
        <h3>January 2026 UBC Meeting</h3>
        <p>First bimonthly meeting, 2026 goals, schedule change announcement</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <!-- 2025 monthly -->
    <div class="meeting-card" data-year="2025" onclick="openModal('nov25')">
      <div class="meeting-date-block">
        <div class="month">Nov</div>
        <div class="day">6</div>
        <div class="year-sm">2025</div>
      </div>
      <div class="meeting-info">
        <h3>November 2025 UBC Meeting</h3>
        <p>Holiday coverage planning, CLABSI Q4 data review</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <div class="meeting-card" data-year="2025" onclick="openModal('sep25')">
      <div class="meeting-date-block">
        <div class="month">Sep</div>
        <div class="day">4</div>
        <div class="year-sm">2025</div>
      </div>
      <div class="meeting-info">
        <h3>September 2025 UBC Meeting</h3>
        <p>Fall competency planning, ROP screening process update</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <div class="meeting-card" data-year="2025" onclick="openModal('jul25')">
      <div class="meeting-date-block">
        <div class="month">Jul</div>
        <div class="day">3</div>
        <div class="year-sm">2025</div>
      </div>
      <div class="meeting-info">
        <h3>July 2025 UBC Meeting</h3>
        <p>Mid-year goals check-in, developmental care initiative update</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <div class="meeting-card" data-year="2025" onclick="openModal('may25')">
      <div class="meeting-date-block">
        <div class="month">May</div>
        <div class="day">1</div>
        <div class="year-sm">2025</div>
      </div>
      <div class="meeting-info">
        <h3>May 2025 UBC Meeting</h3>
        <p>Vent bundle audit results, family-centered care updates</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <div class="meeting-card" data-year="2025" onclick="openModal('mar25')">
      <div class="meeting-date-block">
        <div class="month">Mar</div>
        <div class="day">6</div>
        <div class="year-sm">2025</div>
      </div>
      <div class="meeting-info">
        <h3>March 2025 UBC Meeting</h3>
        <p>Shared governance updates, skin integrity initiative launch</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <div class="meeting-card" data-year="2025" onclick="openModal('jan25')">
      <div class="meeting-date-block">
        <div class="month">Jan</div>
        <div class="day">2</div>
        <div class="year-sm">2025</div>
      </div>
      <div class="meeting-info">
        <h3>January 2025 UBC Meeting</h3>
        <p>Annual competency planning, new grad orientation feedback</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <!-- 2024 -->
    <div class="meeting-card" data-year="2024" onclick="openModal('dec24')">
      <div class="meeting-date-block">
        <div class="month">Dec</div>
        <div class="day">5</div>
        <div class="year-sm">2024</div>
      </div>
      <div class="meeting-info">
        <h3>December 2024 UBC Meeting</h3>
        <p>Year-end review, 2025 goals, recognition awards</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

    <div class="meeting-card" data-year="2024" onclick="openModal('oct24')">
      <div class="meeting-date-block">
        <div class="month">Oct</div>
        <div class="day">3</div>
        <div class="year-sm">2024</div>
      </div>
      <div class="meeting-info">
        <h3>October 2024 UBC Meeting</h3>
        <p>NEC protocol update, bedside rounding structure</p>
        <div class="doc-chips">
          <span class="doc-chip chip-ppt">📊 PPT</span>
          <span class="doc-chip chip-pdf">📄 Minutes</span>
        </div>
      </div>
    </div>

  </div>

</div>

<!-- FOOTER -->
<div class="footer-strip">
  <p>Texas Health Resources · NICU Unit Based Council · For internal staff use only</p>
  <div class="badge">THR NICU ✦ Shared Governance</div>
</div>

<!-- MODAL -->
<div class="modal-overlay" id="modalOverlay" onclick="closeOutside(event)">
  <div class="modal">
    <button class="modal-close" onclick="closeModal()">×</button>
    <div class="modal-eyebrow" id="modalEyebrow">UBC Meeting</div>
    <h2 id="modalTitle"></h2>
    <div class="modal-date" id="modalDate"></div>
    <ul class="modal-doc-list" id="modalDocs"></ul>
  </div>
</div>

<script>
const meetings = {
  may26: {
    eyebrow: 'May 2026 · Most Recent',
    title: 'May 2026 UBC Meeting',
    date: 'Thursday, May 7, 2026 · 0700',
    docs: [
      { icon: '📊', label: 'May 2026 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'May 2026 — Meeting Minutes.pdf', url: '#' },
      { icon: '✅', label: 'May 2026 — Action Items.pdf', url: '#' },
    ]
  },
  mar26: {
    eyebrow: 'March 2026',
    title: 'March 2026 UBC Meeting',
    date: 'Thursday, March 5, 2026 · 0700',
    docs: [
      { icon: '📊', label: 'March 2026 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'March 2026 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  jan26: {
    eyebrow: 'January 2026 · First Bimonthly',
    title: 'January 2026 UBC Meeting',
    date: 'Thursday, January 8, 2026 · 0700',
    docs: [
      { icon: '📊', label: 'January 2026 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'January 2026 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  nov25: {
    eyebrow: 'November 2025',
    title: 'November 2025 UBC Meeting',
    date: 'Thursday, November 6, 2025 · 0700',
    docs: [
      { icon: '📊', label: 'November 2025 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'November 2025 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  sep25: {
    eyebrow: 'September 2025',
    title: 'September 2025 UBC Meeting',
    date: 'Thursday, September 4, 2025 · 0700',
    docs: [
      { icon: '📊', label: 'September 2025 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'September 2025 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  jul25: {
    eyebrow: 'July 2025',
    title: 'July 2025 UBC Meeting',
    date: 'Thursday, July 3, 2025 · 0700',
    docs: [
      { icon: '📊', label: 'July 2025 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'July 2025 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  may25: {
    eyebrow: 'May 2025',
    title: 'May 2025 UBC Meeting',
    date: 'Thursday, May 1, 2025 · 0700',
    docs: [
      { icon: '📊', label: 'May 2025 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'May 2025 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  mar25: {
    eyebrow: 'March 2025',
    title: 'March 2025 UBC Meeting',
    date: 'Thursday, March 6, 2025 · 0700',
    docs: [
      { icon: '📊', label: 'March 2025 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'March 2025 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  jan25: {
    eyebrow: 'January 2025',
    title: 'January 2025 UBC Meeting',
    date: 'Thursday, January 2, 2025 · 0700',
    docs: [
      { icon: '📊', label: 'January 2025 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'January 2025 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  dec24: {
    eyebrow: 'December 2024',
    title: 'December 2024 UBC Meeting',
    date: 'Thursday, December 5, 2024 · 0700',
    docs: [
      { icon: '📊', label: 'December 2024 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'December 2024 — Meeting Minutes.pdf', url: '#' },
    ]
  },
  oct24: {
    eyebrow: 'October 2024',
    title: 'October 2024 UBC Meeting',
    date: 'Thursday, October 3, 2024 · 0700',
    docs: [
      { icon: '📊', label: 'October 2024 — Meeting Presentation.pptx', url: '#' },
      { icon: '📄', label: 'October 2024 — Meeting Minutes.pdf', url: '#' },
    ]
  },
};

function openModal(key) {
  const d = meetings[key];
  if (!d) return;
  document.getElementById('modalEyebrow').textContent = d.eyebrow;
  document.getElementById('modalTitle').textContent = d.title;
  document.getElementById('modalDate').textContent = d.date;
  document.getElementById('modalDocs').innerHTML = d.docs.map(doc =>
    `<li onclick="window.open('${doc.url}','_blank')">
      <span class="file-icon">${doc.icon}</span>${doc.label}
    </li>`
  ).join('');
  document.getElementById('modalOverlay').classList.add('open');
}

function closeModal() {
  document.getElementById('modalOverlay').classList.remove('open');
}

function closeOutside(e) {
  if (e.target === document.getElementById('modalOverlay')) closeModal();
}

function filterYear(year, el) {
  document.querySelectorAll('.year-pill').forEach(p => p.classList.remove('active'));
  el.classList.add('active');
  document.querySelectorAll('.meeting-card').forEach(card => {
    const show = year === 'all' || card.dataset.year === year;
    card.style.display = show ? 'flex' : 'none';
  });
}

document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModal(); });
</script>
</body>
</html>
