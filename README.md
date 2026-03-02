[Untitled-1.html](https://github.com/user-attachments/files/25694480/Untitled-1.html)
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>MENTAHAN WEB</title>
<link rel="preconnect" href="https://fonts.Mentahan-WEb.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --black:#080808; --black2:#0f0f0f; --black3:#161616; --black4:#1c1c1c;
  --gold:#c9a84c; --gold2:#e8c96e; --gold3:#f5e0a0;
  --goldDim:rgba(201,168,76,0.15); --goldBdr:rgba(201,168,76,0.25);
  --white:#f5f0e8; --muted:#6a6560; --muted2:#8a8278;
}
html { scroll-behavior: smooth; }
body { background:var(--black); color:var(--white); font-family:'Inter',sans-serif; overflow-x:hidden; cursor:none; }

/* CURSOR */
.cursor { position:fixed; top:0; left:0; z-index:9999; pointer-events:none; }
.cursor-dot { width:8px; height:8px; background:var(--gold); border-radius:50%; position:absolute; transform:translate(-50%,-50%); }
.cursor-ring { width:36px; height:36px; border:1px solid rgba(201,168,76,0.5); border-radius:50%; position:absolute; transform:translate(-50%,-50%); transition:all 0.15s ease; }

/* NAV */
nav { position:fixed; top:0; left:0; right:0; z-index:100; padding:28px 60px; display:flex; align-items:center; justify-content:space-between; transition:all 0.4s; }
nav.scrolled { padding:18px 60px; background:rgba(8,8,8,0.92); backdrop-filter:blur(20px); border-bottom:1px solid var(--goldBdr); }
.nav-logo { font-family:'Cormorant Garamond',serif; font-size:1.7rem; font-weight:700; letter-spacing:4px; color:var(--gold2); text-decoration:none; }
.nav-links { display:flex; gap:40px; list-style:none; }
.nav-links a { font-size:0.72rem; letter-spacing:2.5px; text-transform:uppercase; color:var(--muted2); text-decoration:none; transition:color 0.3s; position:relative; }
.nav-links a::after { content:''; position:absolute; bottom:-4px; left:0; width:0; height:1px; background:var(--gold); transition:width 0.3s; }
.nav-links a:hover { color:var(--gold3); }
.nav-links a:hover::after { width:100%; }
.nav-cta { font-size:0.72rem; letter-spacing:2px; text-transform:uppercase; color:var(--black); background:var(--gold); padding:10px 26px; border:none; cursor:none; transition:background 0.3s,transform 0.2s; font-family:'Inter',sans-serif; font-weight:600; }
.nav-cta:hover { background:var(--gold2); transform:translateY(-1px); }

/* HERO */
.hero { min-height:100vh; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center; padding:0 24px; position:relative; overflow:hidden; }
.hero-blob { position:absolute; border-radius:50%; filter:blur(120px); pointer-events:none; }
.blob1 { width:600px; height:600px; top:-200px; left:-200px; background:rgba(201,168,76,0.06); }
.blob2 { width:500px; height:500px; bottom:-150px; right:-150px; background:rgba(201,168,76,0.05); }
.blob3 { width:300px; height:300px; top:40%; left:50%; transform:translateX(-50%); background:rgba(201,168,76,0.04); }
.hero-inner { position:relative; z-index:1; max-width:900px; }
.hero-eyebrow { display:inline-flex; align-items:center; gap:12px; font-size:0.68rem; letter-spacing:4px; text-transform:uppercase; color:var(--gold); margin-bottom:40px; }
.hero-eyebrow-line { width:40px; height:1px; background:var(--gold); }
.hero-title { font-family:'Cormorant Garamond',serif; font-size:clamp(3.5rem,9vw,8rem); font-weight:300; line-height:1; letter-spacing:-1px; margin-bottom:10px; }
.hero-title em { font-style:italic; color:var(--gold2); display:block; }
.hero-sub { font-size:0.9rem; color:var(--muted2); letter-spacing:0.5px; max-width:480px; margin:32px auto 56px; line-height:1.9; }
.hero-actions { display:flex; align-items:center; justify-content:center; gap:24px; flex-wrap:wrap; }
.btn-primary { background:var(--gold); color:var(--black); padding:16px 44px; font-size:0.72rem; letter-spacing:2.5px; text-transform:uppercase; font-weight:600; border:none; cursor:none; font-family:'Inter',sans-serif; transition:background 0.3s,transform 0.2s,box-shadow 0.3s; }
.btn-primary:hover { background:var(--gold2); transform:translateY(-2px); box-shadow:0 12px 40px rgba(201,168,76,0.25); }
.btn-ghost { background:transparent; color:var(--gold); padding:15px 44px; font-size:0.72rem; letter-spacing:2.5px; text-transform:uppercase; font-weight:500; cursor:none; font-family:'Inter',sans-serif; border:1px solid var(--goldBdr); text-decoration:none; display:inline-block; transition:border-color 0.3s,color 0.3s,transform 0.2s; }
.btn-ghost:hover { border-color:var(--gold); color:var(--gold2); transform:translateY(-2px); }
.hero-scroll { position:absolute; bottom:40px; left:50%; transform:translateX(-50%); display:flex; flex-direction:column; align-items:center; gap:10px; z-index:1; }
.scroll-text { font-size:0.62rem; letter-spacing:3px; text-transform:uppercase; color:var(--muted); }
.scroll-line { width:1px; height:60px; background:linear-gradient(to bottom,var(--gold),transparent); animation:scrollPulse 2s infinite; }
@keyframes scrollPulse { 0%,100%{opacity:1;transform:scaleY(1)} 50%{opacity:0.4;transform:scaleY(0.5)} }
.hero-stats { position:absolute; bottom:40px; right:60px; display:flex; gap:40px; z-index:1; }
.hstat { text-align:right; }
.hstat-num { font-family:'Cormorant Garamond',serif; font-size:2.2rem; font-weight:600; color:var(--gold2); line-height:1; }
.hstat-label { font-size:0.65rem; letter-spacing:2px; text-transform:uppercase; color:var(--muted); margin-top:4px; }

/* MARQUEE */
.marquee-wrap { overflow:hidden; border-top:1px solid var(--goldBdr); border-bottom:1px solid var(--goldBdr); padding:20px 0; margin:80px 0; }
.marquee-track { display:flex; gap:60px; width:max-content; animation:marquee 22s linear infinite; }
.marquee-item { font-family:'Cormorant Garamond',serif; font-size:1rem; font-style:italic; letter-spacing:3px; color:var(--gold); white-space:nowrap; opacity:0.7; }
.marquee-dot { color:var(--muted); }
@keyframes marquee { from{transform:translateX(0)} to{transform:translateX(-50%)} }

/* SECTION */
.section { padding:120px 60px; max-width:1200px; margin:0 auto; }
.section-full { padding:120px 0; }
.sec-label { display:flex; align-items:center; gap:16px; font-size:0.65rem; letter-spacing:4px; text-transform:uppercase; color:var(--gold); margin-bottom:24px; }
.sec-label-line { width:30px; height:1px; background:var(--gold); }
h2.sec-title { font-family:'Cormorant Garamond',serif; font-size:clamp(2.2rem,5vw,4rem); font-weight:300; line-height:1.1; letter-spacing:-0.5px; }
h2.sec-title em { font-style:italic; color:var(--gold2); }

/* SERVICES */
.services-header { display:grid; grid-template-columns:1fr 1fr; gap:60px; align-items:end; margin-bottom:80px; }
.services-desc { color:var(--muted2); line-height:1.9; font-size:0.88rem; max-width:400px; margin-left:auto; }
.services-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:1px; background:var(--goldBdr); }
.service-card { background:var(--black2); padding:48px 40px; position:relative; overflow:hidden; transition:background 0.4s; }
.service-card:hover { background:var(--black3); }
.service-card::before { content:''; position:absolute; inset:0; background:linear-gradient(135deg,rgba(201,168,76,0.05),transparent); opacity:0; transition:opacity 0.4s; }
.service-card:hover::before { opacity:1; }
.service-num { font-family:'Cormorant Garamond',serif; font-size:4rem; font-weight:300; color:var(--goldBdr); line-height:1; margin-bottom:32px; transition:color 0.4s; }
.service-card:hover .service-num { color:rgba(201,168,76,0.35); }
.service-icon { font-size:1.8rem; margin-bottom:20px; }
.service-title { font-family:'Cormorant Garamond',serif; font-size:1.5rem; font-weight:600; margin-bottom:14px; }
.service-desc { color:var(--muted2); font-size:0.85rem; line-height:1.8; margin-bottom:28px; }
.service-link { font-size:0.68rem; letter-spacing:2.5px; text-transform:uppercase; color:var(--gold); text-decoration:none; display:flex; align-items:center; gap:10px; transition:gap 0.3s; }
.service-link:hover { gap:16px; }

/* PORTFOLIO */
.portfolio-section { background:var(--black2); }
.portfolio-inner { padding:120px 60px; max-width:1200px; margin:0 auto; }
.portfolio-header { display:flex; align-items:flex-end; justify-content:space-between; margin-bottom:70px; flex-wrap:wrap; gap:24px; }
.portfolio-filters { display:flex; gap:8px; }
.filter-btn { font-size:0.68rem; letter-spacing:2px; text-transform:uppercase; padding:8px 20px; background:transparent; border:1px solid var(--goldBdr); color:var(--muted2); cursor:none; font-family:'Inter',sans-serif; transition:all 0.3s; }
.filter-btn:hover, .filter-btn.active { background:var(--gold); border-color:var(--gold); color:var(--black); }
.portfolio-grid { display:grid; grid-template-columns:1fr 1fr; gap:24px; }
.portfolio-item { position:relative; overflow:hidden; background:var(--black3); aspect-ratio:4/3; cursor:none; }
.portfolio-item.tall { aspect-ratio:3/4; }
.portfolio-item.wide { grid-column:span 2; aspect-ratio:16/7; }
.portfolio-thumb { width:100%; height:100%; display:flex; align-items:center; justify-content:center; font-size:4rem; transition:transform 0.6s cubic-bezier(0.4,0,0.2,1); }
.portfolio-item:hover .portfolio-thumb { transform:scale(1.06); }
.pi1 { background:linear-gradient(135deg,#1a1408,#2c1f05,#0a0a0a); }
.pi2 { background:linear-gradient(135deg,#080d1a,#0d1a2c,#080808); }
.pi3 { background:linear-gradient(135deg,#0d0d0d,#1a1005,#0d0d0d); }
.pi4 { background:linear-gradient(135deg,#100808,#1a0d0d,#0a0808); }
.pi5 { background:linear-gradient(135deg,#080a10,#0d1218,#080808); }
.portfolio-overlay { position:absolute; inset:0; background:linear-gradient(to top,rgba(8,8,8,0.95) 0%,transparent 60%); opacity:0; transition:opacity 0.4s; display:flex; flex-direction:column; justify-content:flex-end; padding:36px; }
.portfolio-item:hover .portfolio-overlay { opacity:1; }
.po-cat { font-size:0.65rem; letter-spacing:3px; text-transform:uppercase; color:var(--gold); margin-bottom:8px; }
.po-title { font-family:'Cormorant Garamond',serif; font-size:1.6rem; font-weight:600; }
.po-arrow { position:absolute; top:24px; right:24px; width:44px; height:44px; background:var(--gold); display:flex; align-items:center; justify-content:center; font-size:1rem; color:var(--black); transform:rotate(45deg) scale(0); transition:transform 0.3s; }
.portfolio-item:hover .po-arrow { transform:rotate(0) scale(1); }

/* PROCESS */
.process-grid { display:grid; grid-template-columns:repeat(4,1fr); gap:1px; background:var(--goldBdr); margin-top:80px; }
.process-step { background:var(--black); padding:48px 36px; }
.ps-num { font-family:'Cormorant Garamond',serif; font-size:5rem; font-weight:300; color:var(--goldBdr); line-height:1; margin-bottom:24px; }
.ps-title { font-size:1rem; font-weight:600; letter-spacing:0.5px; margin-bottom:14px; }
.ps-desc { color:var(--muted2); font-size:0.82rem; line-height:1.85; }

/* TESTIMONIALS */
.testi-section { background:var(--black2); }
.testi-inner { padding:120px 60px; max-width:1200px; margin:0 auto; }
.testi-header { text-align:center; margin-bottom:80px; }
.testi-header .sec-label { justify-content:center; }
.testi-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:24px; }
.testi-card { background:var(--black3); border:1px solid var(--goldBdr); padding:44px 36px; position:relative; transition:border-color 0.3s,transform 0.3s; }
.testi-card:hover { border-color:var(--gold); transform:translateY(-4px); }
.testi-card.featured { background:var(--gold); border-color:var(--gold); }
.testi-quote { font-family:'Cormorant Garamond',serif; font-size:4rem; line-height:0.5; color:var(--gold); margin-bottom:24px; display:block; }
.testi-card.featured .testi-quote { color:var(--black); }
.testi-text { font-size:0.9rem; line-height:1.9; color:var(--muted2); margin-bottom:36px; font-style:italic; }
.testi-card.featured .testi-text { color:rgba(8,8,8,0.75); }
.testi-author { display:flex; align-items:center; gap:14px; }
.testi-avatar { width:48px; height:48px; border-radius:50%; background:var(--goldBdr); display:flex; align-items:center; justify-content:center; font-size:1.2rem; border:1px solid var(--goldBdr); }
.testi-card.featured .testi-avatar { background:rgba(8,8,8,0.2); border-color:rgba(8,8,8,0.2); }
.testi-name { font-size:0.85rem; font-weight:600; margin-bottom:3px; }
.testi-card.featured .testi-name { color:var(--black); }
.testi-role { font-size:0.72rem; color:var(--muted); letter-spacing:1px; }
.testi-card.featured .testi-role { color:rgba(8,8,8,0.6); }
.testi-stars { color:var(--gold); font-size:0.7rem; letter-spacing:2px; margin-bottom:20px; }
.testi-card.featured .testi-stars { color:var(--black); }

/* CTA */
.cta-section { text-align:center; padding:160px 24px; position:relative; overflow:hidden; }
.cta-section::before { content:''; position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); width:700px; height:700px; border-radius:50%; background:radial-gradient(circle,rgba(201,168,76,0.08) 0%,transparent 70%); pointer-events:none; }
.cta-section::after { content:'Mentahan WEB'; position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); font-family:'Cormorant Garamond',serif; font-size:clamp(8rem,22vw,20rem); font-weight:700; color:transparent; -webkit-text-stroke:1px rgba(201,168,76,0.06); white-space:nowrap; pointer-events:none; z-index:0; letter-spacing:10px; }
.cta-inner { position:relative; z-index:1; }
.cta-pre { font-size:0.68rem; letter-spacing:4px; text-transform:uppercase; color:var(--gold); margin-bottom:32px; }
.cta-title { font-family:'Cormorant Garamond',serif; font-size:clamp(3rem,7vw,6.5rem); font-weight:300; line-height:1.05; margin-bottom:36px; letter-spacing:-1px; }
.cta-title em { font-style:italic; color:var(--gold2); display:block; }
.cta-sub { color:var(--muted2); font-size:0.88rem; max-width:420px; margin:0 auto 56px; line-height:1.9; }
.cta-divider { width:1px; height:40px; background:var(--goldBdr); margin:40px auto; }
.cta-email { display:inline-flex; align-items:center; gap:8px; color:var(--gold); font-size:0.72rem; letter-spacing:3px; text-transform:uppercase; text-decoration:none; transition:gap 0.3s; }
.cta-email:hover { gap:14px; }

/* FOOTER */
footer { background:var(--black2); border-top:1px solid var(--goldBdr); padding:60px 60px 40px; }
.footer-top { display:grid; grid-template-columns:2fr 1fr 1fr 1fr; gap:60px; margin-bottom:60px; }
.footer-brand .f-logo { font-family:'Cormorant Garamond',serif; font-size:2rem; font-weight:700; letter-spacing:4px; color:var(--gold2); display:block; margin-bottom:20px; text-decoration:none; }
.footer-brand p { color:var(--muted); font-size:0.82rem; line-height:1.9; max-width:280px; }
.footer-col h4 { font-size:0.65rem; letter-spacing:3px; text-transform:uppercase; color:var(--gold); margin-bottom:24px; }
.footer-col ul { list-style:none; display:flex; flex-direction:column; gap:12px; }
.footer-col ul a { color:var(--muted2); text-decoration:none; font-size:0.82rem; transition:color 0.3s; }
.footer-col ul a:hover { color:var(--gold3); }
.footer-bottom { display:flex; align-items:center; justify-content:space-between; padding-top:30px; border-top:1px solid var(--goldBdr); flex-wrap:wrap; gap:16px; }
.footer-bottom p { font-size:0.72rem; color:var(--muted); letter-spacing:1px; }
.footer-social { display:flex; gap:20px; }
.footer-social a { font-size:0.68rem; letter-spacing:2px; text-transform:uppercase; color:var(--muted2); text-decoration:none; transition:color 0.3s; }
.footer-social a:hover { color:var(--gold); }

/* REVEAL */
.fade-up { opacity:0; transform:translateY(40px); transition:opacity 0.8s cubic-bezier(0.4,0,0.2,1),transform 0.8s cubic-bezier(0.4,0,0.2,1); }
.fade-up.visible { opacity:1; transform:none; }
.fd1 { transition-delay:0.1s; } .fd2 { transition-delay:0.2s; } .fd3 { transition-delay:0.3s; } .fd4 { transition-delay:0.4s; }

/* RESPONSIVE */
@media(max-width:1024px) {
  nav,.section,.portfolio-inner,.testi-inner,footer { padding-left:32px; padding-right:32px; }
  .services-grid { grid-template-columns:1fr 1fr; }
  .process-grid { grid-template-columns:1fr 1fr; }
  .footer-top { grid-template-columns:1fr 1fr; gap:40px; }
  .testi-grid { grid-template-columns:1fr; max-width:560px; margin:0 auto; }
}
@media(max-width:768px) {
  nav { padding:20px 24px; }
  nav.scrolled { padding:14px 24px; }
  .nav-links { display:none; }
  .hero-stats { display:none; }
  .services-header { grid-template-columns:1fr; gap:24px; }
  .services-grid { grid-template-columns:1fr; }
  .portfolio-grid { grid-template-columns:1fr; }
  .portfolio-item.wide { grid-column:span 1; aspect-ratio:4/3; }
  .portfolio-item.tall { aspect-ratio:4/3; }
  .process-grid { grid-template-columns:1fr; }
  .footer-top { grid-template-columns:1fr; }
  .footer-bottom { flex-direction:column; text-align:center; }
  body { cursor:auto; }
  .cursor { display:none; }
}
</style>
</head>
<body>

<!-- CURSOR -->
<div class="cursor" id="cursor">
  <div class="cursor-dot" id="cursorDot"></div>
  <div class="cursor-ring" id="cursorRing"></div>
</div>

<!-- NAV -->
<nav id="mainNav">
  <a href="#" class="nav-logo">Judul</a>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#portfolio">Work</a></li>
    <li><a href="#process">Process</a></li>
    <li><a href="#testimonials">Clients</a></li>
  </ul>
  <button class="nav-cta" onclick="document.getElementById('cta').scrollIntoView({behavior:'smooth'})">Get In Touch</button>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-blob blob1"></div>
  <div class="hero-blob blob2"></div>
  <div class="hero-blob blob3"></div>
  <div class="hero-inner">
    <div class="hero-eyebrow fade-up">
      <span class="hero-eyebrow-line"></span>Contoh: Creative Agency — Est. 2026<span class="hero-eyebrow-line"></span>
    </div>
    <h1 class="hero-title fade-up fd1">Mentahan<br><em>Web</em>Brands</h1>
    <p class="hero-sub fade-up fd2">Contoh: Kami mengubah visi bisnis Anda menjadi identitas visual yang berkesan, strategis, dan berdampak nyata di pasar.</p>
    <div class="hero-actions fade-up fd3">
      <button class="btn-primary" onclick="document.getElementById('portfolio').scrollIntoView({behavior:'smooth'})">Lihat Portofolio</button>
      <a href="#services" class="btn-ghost">Layanan Kami</a>
    </div>
  </div>
  <div class="hero-scroll">
    <span class="scroll-text">Scroll</span>
    <div class="scroll-line"></div>
  </div>
  <div class="hero-stats fade-up fd4">
    <div class="hstat"><div class="hstat-num">150+</div><div class="hstat-label">Proyek Selesai</div></div>
    <div class="hstat"><div class="hstat-num">12</div><div class="hstat-label">Penghargaan</div></div>
    <div class="hstat"><div class="hstat-num">98%</div><div class="hstat-label">Klien Puas</div></div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-wrap">
  <div class="marquee-track">
    <span class="marquee-item">Brand Identity</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">UI/UX Design</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Web Development</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Digital Strategy</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Motion Graphics</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Photography</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Social Media</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Brand Identity</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">UI/UX Design</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Web Development</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Digital Strategy</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Motion Graphics</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Photography</span><span class="marquee-dot"> ◆ </span>
    <span class="marquee-item">Social Media</span><span class="marquee-dot"> ◆ </span>
  </div>
</div>

<!-- SERVICES -->
<section class="section" id="services">
  <div class="services-header">
    <div>
      <div class="sec-label fade-up"><span class="sec-label-line"></span>Layanan Kami</div>
      <h2 class="sec-title fade-up fd1">Brand</TEXTarea><br>& <em>Conten</em></h2>
    </div>
    <p class="services-desc fade-up fd2">Deskripsi.</p>
  </div>
  <div class="services-grid">
    <div class="service-card fade-up">
      <div class="service-num">01</div>
      <div class="service-icon">◈</div>
      <div class="service-title">Brand Identity</div>
      <p class="service-desc">Membangun identitas merek yang kuat, konsisten, dan mudah diingat — dari logo, tipografi, warna, hingga panduan visual lengkap.</p>
      <a href="#" class="service-link">Pelajari →</a>
    </div>
    <div class="service-card fade-up fd1">
      <div class="service-num">02</div>
      <div class="service-icon">◉</div>
      <div class="service-title">UI/UX Design</div>
      <p class="service-desc">Antarmuka yang intuitif dan estetis untuk website, aplikasi mobile, dan platform digital yang meningkatkan konversi pengguna.</p>
      <a href="#" class="service-link">Pelajari →</a>
    </div>
    <div class="service-card fade-up fd2">
      <div class="service-num">03</div>
      <div class="service-icon">◇</div>
      <div class="service-title">Web Development</div>
      <p class="service-desc">Website profesional berperforma tinggi, responsif, dan dioptimalkan untuk SEO menggunakan teknologi terkini.</p>
      <a href="#" class="service-link">Pelajari →</a>
    </div>
    <div class="service-card fade-up fd1">
      <div class="service-num">04</div>
      <div class="service-icon">◎</div>
      <div class="service-title">Digital Marketing</div>
      <p class="service-desc">Strategi pemasaran digital menyeluruh — dari content marketing, iklan berbayar, hingga manajemen media sosial yang terintegrasi.</p>
      <a href="#" class="service-link">Pelajari →</a>
    </div>
    <div class="service-card fade-up fd2">
      <div class="service-num">05</div>
      <div class="service-icon">◐</div>
      <div class="service-title">Motion & Video</div>
      <p class="service-desc">Konten video dan animasi berkualitas tinggi — dari brand film, explainer video, hingga motion graphic untuk kebutuhan digital.</p>
      <a href="#" class="service-link">Pelajari →</a>
    </div>
    <div class="service-card fade-up fd3">
      <div class="service-num">06</div>
      <div class="service-icon">◑</div>
      <div class="service-title">Brand Strategy</div>
      <p class="service-desc">Konsultasi strategis mendalam untuk positioning merek, analisis kompetitor, dan roadmap pertumbuhan bisnis jangka panjang.</p>
      <a href="#" class="service-link">Pelajari →</a>
    </div>
  </div>
</section>

<!-- PORTFOLIO -->
<div class="portfolio-section section-full" id="portfolio">
  <div class="portfolio-inner">
    <div class="portfolio-header">
      <div>
        <div class="sec-label fade-up"><span class="sec-label-line"></span>Portofolio</div>
        <h2 class="sec-title fade-up fd1">Karya <em>Terpilih</em></h2>
      </div>
      <div class="portfolio-filters fade-up">
        <button class="filter-btn active">Semua</button>
        <button class="filter-btn">Branding</button>
        <button class="filter-btn">Web</button>
        <button class="filter-btn">Campaign</button>
      </div>
    </div>
    <div class="portfolio-grid">
      <div class="portfolio-item pi1 fade-up">
        <div class="portfolio-thumb">🏛️</div>
        <div class="portfolio-overlay">
          <div class="po-cat">Brand Identity</div>
          <div class="po-title">Luxe Hospitality Rebrand</div>
        </div>
        <div class="po-arrow">↗</div>
      </div>
      <div class="portfolio-item pi2 tall fade-up fd1">
        <div class="portfolio-thumb">📱</div>
        <div class="portfolio-overlay">
          <div class="po-cat">UI/UX Design</div>
          <div class="po-title">FinTech Mobile App</div>
        </div>
        <div class="po-arrow">↗</div>
      </div>
      <div class="portfolio-item pi3 wide fade-up fd2">
        <div class="portfolio-thumb">🎯</div>
        <div class="portfolio-overlay">
          <div class="po-cat">Campaign</div>
          <div class="po-title">National Launch Campaign — Reach 2M+</div>
        </div>
        <div class="po-arrow">↗</div>
      </div>
      <div class="portfolio-item pi4 fade-up">
        <div class="portfolio-thumb">🌐</div>
        <div class="portfolio-overlay">
          <div class="po-cat">Web Development</div>
          <div class="po-title">Corporate Portal Redesign</div>
        </div>
        <div class="po-arrow">↗</div>
      </div>
      <div class="portfolio-item pi5 fade-up fd1">
        <div class="portfolio-thumb">✦</div>
        <div class="portfolio-overlay">
          <div class="po-cat">Brand Identity</div>
          <div class="po-title">Luxury Fashion Identity</div>
        </div>
        <div class="po-arrow">↗</div>
      </div>
    </div>
  </div>
</div>

<!-- PROCESS -->
<section class="section" id="process">
  <div class="sec-label fade-up"><span class="sec-label-line"></span>Cara Kami Bekerja</div>
  <h2 class="sec-title fade-up fd1">Proses yang <em>Terstruktur</em></h2>
  <div class="process-grid">
    <div class="process-step fade-up">
      <div class="ps-num">01</div>
      <div class="ps-title">Discovery</div>
      <p class="ps-desc">Menggali kebutuhan, tujuan, dan target audiens bisnis Anda melalui sesi konsultasi mendalam dan riset pasar komprehensif.</p>
    </div>
    <div class="process-step fade-up fd1">
      <div class="ps-num">02</div>
      <div class="ps-title">Strategy</div>
      <p class="ps-desc">Merancang strategi kreatif dan brand positioning yang tepat sasaran berdasarkan data dan insight yang diperoleh.</p>
    </div>
    <div class="process-step fade-up fd2">
      <div class="ps-num">03</div>
      <div class="ps-title">Creation</div>
      <p class="ps-desc">Tim kreatif mengeksekusi desain dan konten dengan standar kualitas premium dan revisi hingga sempurna.</p>
    </div>
    <div class="process-step fade-up fd3">
      <div class="ps-num">04</div>
      <div class="ps-title">Launch & Grow</div>
      <p class="ps-desc">Peluncuran terencana dengan dukungan penuh, monitoring performa, dan optimasi berkelanjutan untuk hasil terbaik.</p>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<div class="testi-section section-full" id="testimonials">
  <div class="testi-inner">
    <div class="testi-header">
      <div class="sec-label fade-up"><span class="sec-label-line"></span>Testimoni Klien</div>
      <h2 class="sec-title fade-up fd1">Apa Kata <em>Mereka</em></h2>
    </div>
    <div class="testi-grid">
      <div class="testi-card fade-up">
        <span class="testi-quote">"</span>
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Deskripsi</p>
        <div class="testi-author">
          <div class="testi-avatar">👤</div>
          <div><div class="testi-name">Nama</div><div class="testi-role">CEO — Brand/Pt</div></div>
        </div>
      </div>
      <div class="testi-card featured fade-up fd1">
        <span class="testi-quote">"</span>
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Deskripsi</p>
        <div class="testi-author">
          <div class="testi-avatar">👤</div>
          <div><div class="testi-name">Nama</div><div class="testi-role">Founder - Brand/pt</div></div>
        </div>
      </div>
      <div class="testi-card fade-up fd2">
        <span class="testi-quote">"</span>
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Contoh: Kolaborasi yang sangat menyenangkan. Mereka tidak hanya deliver desain bagus, tapi juga memberi solusi strategis yang kami butuhkan.</p>
        <div class="testi-author">
          <div class="testi-avatar">👤</div>
          <div><div class="testi-name">Nama</div><div class="testi-role">Marketing Dir — Brand/Pt</div></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- CTA -->
<section class="cta-section" id="cta">
  <div class="cta-inner fade-up">
    <p class="cta-pre">Mulai Perjalanan Anda</p>
    <h2 class="cta-title">Siap Wujudkan<em>Visi Anda?</em></h2>
    <p class="cta-sub">Mari diskusikan bagaimana kami bisa membantu bisnis Anda tampil lebih berkesan dan berkembang lebih cepat.</p>
    <button class="btn-primary" style="font-size:0.8rem;padding:18px 56px;letter-spacing:3px">Konsultasi Gratis</button>
    <div class="cta-divider"></div>
    <a href="EMAIL" class="cta-email">Link Web ini →</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <a href="#" class="f-logo">Judul</a>
      <p>Agency kreatif premium yang berdedikasi membangun brand-brand terbaik di Indonesia dengan standar kelas dunia.</p>
    </div>
    <div class="footer-col">
      <h4>Layanan</h4>
      <ul>
        <li><a href="#">Brand Identity</a></li>
        <li><a href="#">UI/UX Design</a></li>
        <li><a href="#">Web Development</a></li>
        <li><a href="#">Digital Marketing</a></li>
        <li><a href="#">Motion & Video</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Perusahaan</h4>
      <ul>
        <li><a href="#">Tentang Kami</a></li>
        <li><a href="#">Tim Kreatif</a></li>
        <li><a href="#">Karir</a></li>
        <li><a href="#">Blog</a></li>
        <li><a href="#">Kontak</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Kontak</h4>
      <ul>
        <li><a href="#">Link web ini</a></li>
        <li><a href="#">No HP</a></li>
        <li><a href="#">Jakarta, Indonesia</a></li>
        <li><a href="#">Instagram</a></li>
        <li><a href="#">LinkedIn</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2026 MENTAHAN WEB.</p>
    <div class="footer-social">
      <a href="#">Instagram</a>
      <a href="#">LinkedIn</a>
      <a href="#">Behance</a>
      <a href="#">Dribbble</a>
    </div>
    <p>Privacy Policy · Terms</p>
  </div>
</footer>

<script>
// Custom cursor
const dot = document.getElementById('cursorDot');
const ring = document.getElementById('cursorRing');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{
  mx=e.clientX; my=e.clientY;
  dot.style.left=mx+'px'; dot.style.top=my+'px';
});
(function animRing(){
  rx+=(mx-rx)*0.12; ry+=(my-ry)*0.12;
  ring.style.left=rx+'px'; ring.style.top=ry+'px';
  requestAnimationFrame(animRing);
})();

// Nav scroll
window.addEventListener('scroll',()=>{
  document.getElementById('mainNav').classList.toggle('scrolled',scrollY>60);
});

// Scroll reveal
const obs=new IntersectionObserver(entries=>{
  entries.forEach(e=>{
    if(e.isIntersecting){ e.target.classList.add('visible'); obs.unobserve(e.target); }
  });
},{threshold:0.1,rootMargin:'0px 0px -60px 0px'});
document.querySelectorAll('.fade-up').forEach(el=>obs.observe(el));

// Hero immediate reveal
document.querySelectorAll('.hero .fade-up').forEach((el,i)=>{
  setTimeout(()=>el.classList.add('visible'),200+i*150);
});

// Filter buttons
document.querySelectorAll('.filter-btn').forEach(btn=>{
  btn.addEventListener('click',function(){
    document.querySelectorAll('.filter-btn').forEach(b=>b.classList.remove('active'));
    this.classList.add('active');
  });
});
</script>
</body>
</html>
