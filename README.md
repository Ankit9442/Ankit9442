<title>Ankit Rawat</title>
<style>
  :root{
    --bg:#0A0E14;
    --bg-2:#101620;
    --bg-3:#151C27;
    --ink:#F2F6F4;
    --ink-dim:#8FA0A6;
    --line:#212B36;
    --accent:#2BE6C4;
    --accent-ink:#04211B;
    --beacon:#FFB84D;
    --glow:rgba(43,230,196,.35);
    --shadow:0 20px 60px -20px rgba(0,0,0,.6);
    --radius:14px;
    --maxw:1120px;
    --ease:cubic-bezier(.16,1,.3,1);
  }
  :root[data-theme="light"]{
    --bg:#F3F6F4;
    --bg-2:#FFFFFF;
    --bg-3:#EAEFEC;
    --ink:#0E1417;
    --ink-dim:#57676C;
    --line:#DCE3DF;
    --accent:#0E8C77;
    --accent-ink:#FFFFFF;
    --beacon:#B8720A;
    --glow:rgba(14,140,119,.22);
    --shadow:0 20px 50px -24px rgba(20,40,35,.25);
  }

  *{box-sizing:border-box;}
  body{
    background:var(--bg);
    color:var(--ink);
    font-family:"Manrope", ui-sans-serif, system-ui, sans-serif;
    font-size:16px;
    line-height:1.6;
    padding-inline:20px;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
    cursor:auto;
  }
  h1,h2,h3{
    font-family:"Bricolage Grotesque", ui-sans-serif, system-ui, sans-serif;
    font-weight:700;
    letter-spacing:-0.02em;
    text-wrap:balance;
    margin:0;
    color:var(--ink);
  }
  a{color:inherit;}
  .mono{font-family:"JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;}
  .wrap{max-width:var(--maxw); margin-inline:auto; position:relative;}
  section{padding-block:clamp(56px,9vw,120px); border-bottom:1px solid var(--line); position:relative;}
  section:last-of-type{border-bottom:none;}

  .eyebrow{
    font-family:"JetBrains Mono", monospace;
    font-size:.72rem; letter-spacing:.16em; text-transform:uppercase;
    color:var(--accent);
    display:flex; align-items:center; gap:10px; margin-bottom:16px;
  }
  .eyebrow::before{content:attr(data-n); color:var(--ink-dim);}

  /* scroll progress */
  #progress{
    position:fixed; top:0; left:0; height:2px; width:0%;
    background:linear-gradient(90deg, var(--accent), var(--beacon));
    z-index:100; transition:width .1s linear;
  }

  /* cursor glow */
  #cursorDot{
    position:fixed; top:0; left:0; width:26px; height:26px; border-radius:50%;
    border:1px solid var(--accent); pointer-events:none; z-index:90;
    transform:translate(-50%,-50%); transition:width .2s var(--ease), height .2s var(--ease), opacity .2s;
    opacity:0; mix-blend-mode:difference;
  }

  /* nav */
  header.top{
    position:sticky; top:env(safe-area-inset-top,0px); z-index:40;
    background:color-mix(in srgb, var(--bg) 78%, transparent);
    backdrop-filter: blur(14px) saturate(1.4);
    border-bottom:1px solid var(--line);
    margin-inline:-20px; padding-inline:20px;
  }
  .navrow{
    max-width:var(--maxw); margin-inline:auto;
    display:flex; align-items:center; justify-content:space-between;
    height:60px; gap:16px;
  }
  .mark{font-family:"JetBrains Mono", monospace; font-weight:600; font-size:.92rem; display:flex; align-items:center; gap:9px;}
  .mark .dot{width:7px;height:7px;border-radius:50%;background:var(--beacon); box-shadow:0 0 0 0 var(--beacon); animation:ping-dot 2.4s ease-out infinite;}
  @keyframes ping-dot{
    0%{box-shadow:0 0 0 0 rgba(255,184,77,.55);}
    70%{box-shadow:0 0 0 8px rgba(255,184,77,0);}
    100%{box-shadow:0 0 0 0 rgba(255,184,77,0);}
  }
  nav.links{display:flex; gap:6px; font-size:.86rem;}
  nav.links a{
    text-decoration:none; color:var(--ink-dim); white-space:nowrap;
    padding:8px 12px; border-radius:8px; position:relative; transition:color .2s;
  }
  nav.links a.active, nav.links a:hover, nav.links a:focus-visible{color:var(--ink);}
  nav.links a.active::after{
    content:""; position:absolute; left:12px; right:12px; bottom:3px; height:2px;
    background:var(--accent); border-radius:2px;
  }
  #menuBtn{display:none; background:none; border:1px solid var(--line); border-radius:8px; padding:7px 12px; color:var(--ink); font:inherit; cursor:pointer;}
  @media (max-width:720px){
    nav.links{
      position:absolute; top:60px; left:0; right:0;
      background:var(--bg-2); border-bottom:1px solid var(--line);
      flex-direction:column; gap:0; padding:6px 20px 14px; box-shadow:var(--shadow);
    }
    nav.links a{padding:12px 4px; border-bottom:1px solid var(--line); border-radius:0;}
    nav.links a::after{display:none;}
    nav.links a:last-child{border-bottom:none;}
    nav.links[hidden]{display:none;}
    #menuBtn{display:inline-flex;}
  }

  /* hero */
  .hero{
    padding-block:clamp(64px,10vw,120px) clamp(48px,7vw,80px);
    position:relative; overflow:hidden;
  }
  .radar{
    position:absolute; inset:-10% -10% auto -10%; height:120%;
    z-index:0; opacity:.55; pointer-events:none;
  }
  :root[data-theme="light"] .radar{opacity:.35;}
  .radar svg{width:100%; height:100%;}
  .sweep{
    transform-origin:600px 400px;
    animation:sweep 7s linear infinite;
  }
  @keyframes sweep{ to{ transform:rotate(360deg); } }
  .ping{ animation:pingscale 3.2s var(--ease) infinite; }
  .ping.d2{ animation-delay:1s; }
  .ping.d3{ animation-delay:2s; }
  @keyframes pingscale{
    0%{ r:2; opacity:.9; }
    70%{ r:16; opacity:0; }
    100%{ r:16; opacity:0; }
  }

  .heroinner{position:relative; z-index:1; display:grid; grid-template-columns:1fr; gap:clamp(28px,5vw,56px); align-items:end;}
  @media (max-width:840px){ .heroinner{grid-template-columns:1fr;} }
  .kicker{font-family:"JetBrains Mono",monospace; font-size:.8rem; color:var(--ink-dim); letter-spacing:.08em; margin-bottom:14px; display:flex; gap:10px; align-items:center;}
  .kicker .lit{color:var(--beacon);}
  h1.name{font-size:clamp(2.6rem,7.5vw,5.2rem); line-height:.98; display:flex; flex-wrap:wrap; gap:.28em;}
  h1.name .word{display:inline-block; overflow:hidden;}
  h1.name .word span{display:inline-block; transform:translateY(110%); transition:transform .8s var(--ease);}
  h1.name.play .word span{transform:translateY(0);}
  .role{font-size:clamp(1.05rem,2.2vw,1.35rem); color:var(--ink-dim); margin-top:16px; font-weight:600; opacity:0; transition:opacity .6s var(--ease) .5s;}
  h1.name.play + .role, .role.in{opacity:1;}
  .lede{margin-top:20px; max-width:48ch; color:var(--ink-dim); font-size:1.02rem;}
  .chiprow{display:flex; flex-wrap:wrap; gap:12px; margin-top:30px;}
  .chip{
    display:inline-flex; align-items:center; gap:8px;
    border:1px solid var(--line); border-radius:999px; padding:10px 18px;
    font-size:.85rem; text-decoration:none; color:var(--ink);
    background:var(--bg-2); transition:transform .25s var(--ease), border-color .25s, background .25s;
    will-change:transform;
  }
  .chip:hover, .chip:focus-visible{border-color:var(--accent);}
  .chip.primary{background:var(--accent); color:var(--accent-ink); border-color:var(--accent); font-weight:700;}
  .chip.primary:hover{box-shadow:0 0 0 6px var(--glow);}

  .console{
    background:var(--bg-2); border:1px solid var(--line); border-radius:var(--radius);
    box-shadow:var(--shadow); overflow:hidden; position:relative;
  }
  .console .barrow{display:flex; align-items:center; gap:8px; padding:12px 16px; border-bottom:1px solid var(--line); background:var(--bg-3);}
  .console .barrow span{width:9px;height:9px;border-radius:50%; background:var(--line);}
  .console .barrow .lbl{margin-left:auto; font-family:"JetBrains Mono",monospace; font-size:.7rem; color:var(--ink-dim);}
  .console pre{margin:0; padding:20px 18px 22px; font-family:"JetBrains Mono",monospace; font-size:.82rem; line-height:1.8; color:var(--ink-dim); white-space:pre-wrap;}
  .console .p{color:var(--accent);}
  .console .k{color:var(--ink); font-weight:600;}
  .console .live{color:var(--beacon);}

  /* stat strip */
  .stats{display:grid; grid-template-columns:repeat(4,1fr); gap:1px; background:var(--line); border:1px solid var(--line); border-radius:var(--radius); overflow:hidden;}
  .stat{background:var(--bg-2); padding:24px 18px; text-align:left;}
  .stat .num{font-family:"JetBrains Mono",monospace; font-size:clamp(1.5rem,3vw,2rem); font-weight:700; color:var(--accent); font-variant-numeric:tabular-nums;}
  .stat .lbl{font-size:.78rem; color:var(--ink-dim); margin-top:6px;}
  @media (max-width:680px){ .stats{grid-template-columns:repeat(2,1fr);} }

  /* marquee */
  .marquee{overflow:hidden; margin-top:14px; -webkit-mask-image:linear-gradient(90deg,transparent,#000 6%,#000 94%,transparent); mask-image:linear-gradient(90deg,transparent,#000 6%,#000 94%,transparent);}
  .marquee-track{display:flex; gap:10px; width:max-content; animation:scroll-x 26s linear infinite;}
  .marquee:hover .marquee-track{animation-play-state:paused;}
  @keyframes scroll-x{ from{transform:translateX(0);} to{transform:translateX(-50%);} }

  /* reveal */
  [data-reveal]{ }
  @media (prefers-reduced-motion: no-preference){
    [data-reveal]{opacity:0; transform:translateY(22px); transition:opacity .7s var(--ease), transform .7s var(--ease); transition-delay:calc(var(--i,0) * 80ms);}
    [data-reveal].in{opacity:1; transform:none;}
  }

  /* about */
  .about{display:grid; grid-template-columns:220px 1fr; gap:40px;}
  @media (max-width:680px){ .about{grid-template-columns:1fr; gap:16px;} }
  .about p{color:var(--ink-dim); max-width:64ch;}
  .about p + p{margin-top:14px;}

  /* experience */
  .timeline{position:relative; padding-left:28px; margin-top:36px;}
  .timeline::before{content:""; position:absolute; left:5px; top:6px; bottom:6px; width:2px; background:var(--line);}
  .timeline::after{
    content:""; position:absolute; left:5px; top:6px; width:2px; background:linear-gradient(var(--accent),var(--beacon));
    height:var(--fill,0%); transition:height 1.4s var(--ease);
  }
  .job{position:relative; padding-bottom:44px;}
  .job:last-child{padding-bottom:0;}
  .job .node{position:absolute; left:-28px; top:6px; width:12px; height:12px; border-radius:50%; background:var(--bg); border:2px solid var(--accent);}
  .job .when{font-family:"JetBrains Mono",monospace; font-size:.78rem; color:var(--ink-dim); margin-bottom:6px; display:flex; gap:10px; flex-wrap:wrap;}
  .job .when .loc{color:var(--ink-dim); opacity:.75;}
  .job h3{font-size:1.2rem;}
  .job .company{color:var(--accent); font-weight:700; font-size:.95rem; margin-top:3px;}
  .job ul{margin:16px 0 0; padding-left:1.15em; color:var(--ink-dim);}
  .job li{margin-bottom:8px;}
  .stackrow{display:flex; flex-wrap:wrap; gap:7px; margin-top:16px;}
  .tag{font-family:"JetBrains Mono",monospace; font-size:.72rem; color:var(--ink-dim); background:var(--bg-3); border:1px solid var(--line); border-radius:6px; padding:5px 10px;}

  /* projects - spotlight cards */
  .cards{display:grid; grid-template-columns:1fr; gap:18px;}
  .card{
    background:var(--bg-2); border:1px solid var(--line); border-radius:var(--radius);
    padding:26px clamp(20px,4vw,32px); box-shadow:var(--shadow); position:relative; overflow:hidden;
    transition:border-color .3s, transform .3s var(--ease);
  }
  .card::before{
    content:""; position:absolute; inset:0; opacity:0; transition:opacity .35s;
    background:radial-gradient(320px circle at var(--mx,50%) var(--my,50%), var(--glow), transparent 60%);
    pointer-events:none;
  }
  .card:hover::before{opacity:1;}
  .card:hover{border-color:var(--line); transform:translateY(-3px);}
  .card h3{font-size:1.22rem; margin-bottom:5px; position:relative; z-index:1;}
  .card .sub{color:var(--ink-dim); font-family:"JetBrains Mono",monospace; font-size:.78rem; margin-bottom:15px; position:relative; z-index:1;}
  .card p{color:var(--ink-dim); max-width:70ch; position:relative; z-index:1;}
  .card .stackrow{position:relative; z-index:1;}

  /* skills */
  .skillgrid{display:grid; grid-template-columns:repeat(2,1fr); gap:24px; margin-top:8px;}
  @media (max-width:680px){ .skillgrid{grid-template-columns:1fr;} }
  .skillgroup h3{font-size:.8rem; font-family:"JetBrains Mono",monospace; text-transform:uppercase; letter-spacing:.1em; color:var(--ink-dim); font-weight:500; margin-bottom:12px;}
  .taglist{display:flex; flex-wrap:wrap; gap:8px;}
  .taglist .tag{font-size:.8rem; padding:7px 12px; transition:border-color .2s, color .2s;}
  .taglist .tag:hover{border-color:var(--accent); color:var(--ink);}

  /* education */
  .edugrid{display:grid; grid-template-columns:1fr 1fr; gap:32px;}
  @media (max-width:680px){ .edugrid{grid-template-columns:1fr; gap:24px;} }
  .edugrid h3{font-size:.8rem; font-family:"JetBrains Mono",monospace; text-transform:uppercase; letter-spacing:.1em; color:var(--ink-dim); font-weight:500; margin-bottom:14px;}
  .degree{font-weight:700; font-size:1.04rem;}
  .school{color:var(--accent); font-weight:700; font-size:.92rem; margin-top:3px;}
  .meta{color:var(--ink-dim); font-size:.88rem; margin-top:5px;}
  ul.certs{list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:14px;}
  ul.certs li{color:var(--ink-dim); font-size:.92rem; padding-left:20px; position:relative;}
  ul.certs li::before{content:"›"; position:absolute; left:0; color:var(--accent); font-weight:700;}
  ul.certs b{color:var(--ink);}

  /* contact / footer */
  footer{padding-block:clamp(50px,9vw,100px);}
  .contactgrid{display:flex; flex-wrap:wrap; justify-content:space-between; gap:30px; align-items:end;}
  footer h2{font-size:clamp(2rem,4.5vw,3rem); max-width:18ch;}
  .contactlinks{display:flex; flex-direction:column; gap:11px; font-family:"JetBrains Mono",monospace; font-size:.92rem;}
  .contactlinks a{text-decoration:none; border-bottom:1px solid var(--line); padding-bottom:2px; transition:border-color .2s, color .2s;}
  .contactlinks a:hover, .contactlinks a:focus-visible{border-color:var(--accent); color:var(--accent);}
  .fineprint{margin-top:44px; padding-top:22px; border-top:1px solid var(--line); font-size:.8rem; color:var(--ink-dim); display:flex; justify-content:space-between; flex-wrap:wrap; gap:8px;}
  #copyBtn{background:none; border:1px solid var(--line); border-radius:6px; padding:2px 9px; font:inherit; font-size:.72rem; color:var(--ink-dim); cursor:pointer; margin-left:9px; transition:border-color .2s, color .2s;}
  #copyBtn:hover{border-color:var(--accent); color:var(--accent);}

  a:focus-visible, button:focus-visible{outline:2px solid var(--accent); outline-offset:2px;}
  html{scroll-behavior:smooth;}
  @media (prefers-reduced-motion: reduce){
    html{scroll-behavior:auto;}
    .sweep, .ping, .mark .dot, .marquee-track{animation:none !important;}
  }
</style>

<div id="progress"></div>
<div id="cursorDot" aria-hidden="true"></div>

<header class="top">
  <div class="navrow">
    <div class="mark"><span class="dot" aria-hidden="true"></span>AR — JAVA FULL-STACK DEVELOPER</div>
    <button id="menuBtn" aria-expanded="false" aria-controls="navLinks">Menu</button>
    <nav class="links" id="navLinks">
      <a href="#experience" data-nav>Experience</a>
      <a href="#projects" data-nav>Projects</a>
      <a href="#skills" data-nav>Skills</a>
      <a href="#education" data-nav>Education</a>
      <a href="#contact" data-nav>Contact</a>
    </nav>
  </div>
</header>

<main class="wrap">

  <section class="hero" id="top">
    <div class="radar" aria-hidden="true">
      <svg viewBox="0 0 1200 800" preserveAspectRatio="xMidYMid slice">
        <defs>
          <radialGradient id="fade" cx="50%" cy="50%" r="55%">
            <stop offset="0%" stop-color="var(--accent)" stop-opacity=".18"/>
            <stop offset="100%" stop-color="var(--accent)" stop-opacity="0"/>
          </radialGradient>
        </defs>
        <circle cx="600" cy="400" r="380" fill="url(#fade)"/>
        <circle cx="600" cy="400" r="120" fill="none" stroke="var(--line)" stroke-width="1"/>
        <circle cx="600" cy="400" r="220" fill="none" stroke="var(--line)" stroke-width="1"/>
        <circle cx="600" cy="400" r="320" fill="none" stroke="var(--line)" stroke-width="1"/>
        <g class="sweep">
          <path d="M600 400 L600 20 A380 380 0 0 1 890 205 Z" fill="var(--accent)" opacity=".08"/>
          <line x1="600" y1="400" x2="600" y2="20" stroke="var(--accent)" stroke-width="1.5" opacity=".5"/>
        </g>
        <circle class="ping" cx="430" cy="260" r="2" fill="var(--beacon)"/>
        <circle class="ping d2" cx="760" cy="500" r="2" fill="var(--accent)"/>
        <circle class="ping d3" cx="540" cy="560" r="2" fill="var(--beacon)"/>
        <circle cx="430" cy="260" r="3" fill="var(--beacon)"/>
        <circle cx="760" cy="500" r="3" fill="var(--accent)"/>
        <circle cx="540" cy="560" r="3" fill="var(--beacon)"/>
      </svg>
    </div>

    <div class="heroinner">
      <div>
        <div class="kicker"><span class="lit">●</span> DEHRADUN, INDIA · OPEN TO REMOTE &amp; RELOCATION</div>
        <h1 class="name" id="heroName">
          <span class="word"><span>Ankit</span></span>
          <span class="word"><span>Rawat</span></span>
        </h1>
        <p class="role" id="heroRole">Java Full-Stack Developer — Spring Boot · Angular</p>
        <p class="lede" data-reveal>2+ years building enterprise web apps, REST APIs and geospatial systems with Java, Spring Boot, Angular and PostgreSQL.</p>
        <div class="chiprow" data-reveal>
          <a class="chip primary" href="mailto:theankit.rawat20@gmail.com">Email me</a>
          <a class="chip" href="https://linkedin.com/in/ankit-rawat01" target="_blank" rel="noopener">LinkedIn ↗</a>
          <a class="chip" href="tel:+917668942630">+91 76689 42630</a>
        </div>
      </div>
      </div>
  </section>

  <section id="experience">
    <div class="eyebrow" data-n="02">Experience</div>
    <h2 data-reveal>Where I've worked</h2>
    <div class="timeline" id="timeline">

      <article class="job" data-reveal>
        <div class="node"></div>
        <div class="when"><span class="range">Feb 2025 — Present</span><span class="loc">· Dehradun, Uttarakhand</span></div>
        <h3>Software Programmer</h3>
        <div class="company">Integrated Geo-Informatics Solutions Pvt. Ltd.</div>
        <ul>
          <li>Java/Spring Boot/PostgreSQL APIs for government apps: <strong>M-STrIPES</strong> tiger monitoring (multi-state) and <strong>UKIFLMS</strong> forest land management, with Leaflet.js maps.</li>
        </ul>
      </article>

      <article class="job" data-reveal>
        <div class="node"></div>
        <div class="when"><span class="range">Dec 2023 — Jan 2025</span><span class="loc">· Dehradun, Uttarakhand</span></div>
        <h3>Software Engineer Intern</h3>
        <div class="company">Arohar Technologies Pvt. Ltd.</div>
        <ul>
          <li>Spring Boot APIs and Angular features for <strong>FRE8</strong>, an enterprise Transportation Management System.</li>
        </ul>
      </article>

    </div>
  </section>

  <section id="projects">
    <div class="eyebrow" data-n="03">Projects</div>
    <h2 style="margin-bottom:22px;" data-reveal>Projects</h2>
    <div class="cards">
      <div class="card" data-reveal data-spotlight>
        <h3>Plug-and-Play Spring Boot API Gateway</h3>
        <div class="sub">Microservices Architecture</div>
        <p>Spring Boot API Gateway with dynamic routing, rate limiting and usage analytics.</p>
      </div>
    </div>
  </section>

  <section id="skills">
    <div class="eyebrow" data-n="04">Skills</div>
    <h2 data-reveal>Technical toolkit</h2>
    <div class="taglist" data-reveal style="margin-top:16px"><span class="tag">Java</span><span class="tag">Spring Boot</span><span class="tag">Spring Security</span><span class="tag">Angular</span><span class="tag">PostgreSQL</span><span class="tag">PostGIS</span><span class="tag">Kafka</span><span class="tag">Redis</span><span class="tag">Leaflet.js</span><span class="tag">Git</span><span class="tag">Maven</span></div>
  </section>

  <section id="education">
    <div class="eyebrow" data-n="05">Education</div>
    <div class="edugrid" style="grid-template-columns:1fr;">
      <div data-reveal>
        <h3>Education</h3>
        <div class="degree">Bachelor of Technology — Computer Science and Engineering</div>
        <div class="school">Graphic Era Hill University</div>
        <div class="meta">2020 – 2024 · Dehradun, Uttarakhand · CGPA 8.41</div>
      </div>
    </div>
  </section>

</main>

<footer id="contact">
  <div class="wrap">
    <div class="contactgrid">
      <h2 data-reveal>Let's talk about what you're building.</h2>
      <div class="contactlinks" data-reveal>
        <a href="mailto:theankit.rawat20@gmail.com">theankit.rawat20@gmail.com<button id="copyBtn" type="button">copy</button></a>
        <a href="tel:+917668942630">+91 76689 42630</a>
        <a href="https://linkedin.com/in/ankit-rawat01" target="_blank" rel="noopener">linkedin.com/in/ankit-rawat01 ↗</a>
        <span>Dehradun, Uttarakhand, India</span>
      </div>
    </div>
    <div class="fineprint">
      <span>Ankit Rawat — Java Full-Stack Developer</span>
      <span id="year"></span>
    </div>
  </div>
</footer>

<script>
(function(){
  var reduce = false;
  try{ reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches; }catch(e){}

  /* mobile nav */
  try{
    var btn = document.getElementById('menuBtn');
    var links = document.getElementById('navLinks');
    if (window.matchMedia('(max-width:720px)').matches) links.hidden = true;
    btn && btn.addEventListener('click', function(){
      var isHidden = links.hidden;
      links.hidden = !isHidden;
      btn.setAttribute('aria-expanded', String(isHidden));
    });
    links && links.addEventListener('click', function(e){
      if (e.target.tagName === 'A' && window.matchMedia('(max-width:720px)').matches){
        links.hidden = true; btn.setAttribute('aria-expanded','false');
      }
    });
  }catch(e){}

  try{ var yearEl = document.getElementById('year'); if (yearEl) yearEl.textContent = new Date().getFullYear(); }catch(e){}

  /* copy email */
  try{
    var copyBtn = document.getElementById('copyBtn');
    copyBtn && copyBtn.addEventListener('click', function(e){
      e.preventDefault();
      var email = 'theankit.rawat20@gmail.com';
      function done(){ copyBtn.textContent = 'copied'; setTimeout(function(){ copyBtn.textContent = 'copy'; }, 1600); }
      if (navigator.clipboard && navigator.clipboard.writeText){
        navigator.clipboard.writeText(email).then(done).catch(function(){ copyBtn.textContent = 'try manually'; });
      } else { done(); }
    });
  }catch(e){}

  /* hero kinetic reveal */
  try{
    var heroName = document.getElementById('heroName');
    var heroRole = document.getElementById('heroRole');
    requestAnimationFrame(function(){
      setTimeout(function(){
        heroName && heroName.classList.add('play');
        heroRole && heroRole.classList.add('in');
      }, 80);
    });
  }catch(e){}

  /* scroll reveal */
  try{
    var items = document.querySelectorAll('[data-reveal]');
    items.forEach(function(el, i){ el.style.setProperty('--i', i % 6); });
    if (!reduce && 'IntersectionObserver' in window){
      var io = new IntersectionObserver(function(entries){
        entries.forEach(function(entry){
          if (entry.isIntersecting){ entry.target.classList.add('in'); io.unobserve(entry.target); }
        });
      }, { threshold:.12 });
      items.forEach(function(el){ io.observe(el); });
    } else {
      items.forEach(function(el){ el.classList.add('in'); });
    }
  }catch(e){}

  /* animated counters */
  try{
    var counters = document.querySelectorAll('[data-count]');
    function animateCount(el){
      var target = parseFloat(el.getAttribute('data-count')) || 0;
      var divide = parseFloat(el.getAttribute('data-divide')) || 1;
      var decimals = parseInt(el.getAttribute('data-decimals') || '0', 10);
      var suffix = el.getAttribute('data-suffix') || '';
      var final = target / divide;
      if (reduce){ el.textContent = final.toFixed(decimals) + suffix; return; }
      var start = null, duration = 1400;
      function step(ts){
        if (!start) start = ts;
        var p = Math.min((ts - start) / duration, 1);
        var eased = 1 - Math.pow(1 - p, 3);
        el.textContent = (final * eased).toFixed(decimals) + suffix;
        if (p < 1) requestAnimationFrame(step);
      }
      requestAnimationFrame(step);
    }
    if ('IntersectionObserver' in window){
      var cio = new IntersectionObserver(function(entries){
        entries.forEach(function(entry){
          if (entry.isIntersecting){ animateCount(entry.target); cio.unobserve(entry.target); }
        });
      }, { threshold:.4 });
      counters.forEach(function(el){ cio.observe(el); });
    } else {
      counters.forEach(animateCount);
    }
  }catch(e){}

  /* scroll progress + nav active state + timeline fill */
  try{
    var progress = document.getElementById('progress');
    var navLinks = document.querySelectorAll('nav.links a[data-nav]');
    var sectionIds = ['experience','projects','skills','education','contact'];
    var timeline = document.getElementById('timeline');
    function onScroll(){
      var h = document.documentElement;
      var scrolled = (h.scrollTop) / ((h.scrollHeight - h.clientHeight) || 1) * 100;
      if (progress) progress.style.width = scrolled + '%';

      var current = null;
      sectionIds.forEach(function(id){
        var sec = document.getElementById(id);
        if (sec && sec.getBoundingClientRect().top <= 140) current = id;
      });
      navLinks.forEach(function(a){
        a.classList.toggle('active', a.getAttribute('href') === '#' + current);
      });

      if (timeline){
        var rect = timeline.getBoundingClientRect();
        var vh = window.innerHeight;
        var visible = Math.min(Math.max(vh * .7 - rect.top, 0), rect.height);
        var pct = rect.height ? (visible / rect.height * 100) : 0;
        timeline.style.setProperty('--fill', Math.min(pct,100) + '%');
      }
    }
    document.addEventListener('scroll', onScroll, { passive:true });
    onScroll();
  }catch(e){}

  /* spotlight cards */
  try{
    if (!reduce){
      document.querySelectorAll('[data-spotlight]').forEach(function(card){
        card.addEventListener('mousemove', function(e){
          var r = card.getBoundingClientRect();
          card.style.setProperty('--mx', (e.clientX - r.left) + 'px');
          card.style.setProperty('--my', (e.clientY - r.top) + 'px');
        });
      });
    }
  }catch(e){}

  /* magnetic buttons */
  try{
    if (!reduce && window.matchMedia('(pointer:fine)').matches){
      document.querySelectorAll('.chip').forEach(function(chip){
        chip.addEventListener('mousemove', function(e){
          var r = chip.getBoundingClientRect();
          var x = (e.clientX - r.left - r.width/2) * .25;
          var y = (e.clientY - r.top - r.height/2) * .4;
          chip.style.transform = 'translate(' + x + 'px,' + y + 'px)';
        });
        chip.addEventListener('mouseleave', function(){ chip.style.transform = 'translate(0,0)'; });
      });
    }
  }catch(e){}

  /* custom cursor dot */
  try{
    var dot = document.getElementById('cursorDot');
    if (!reduce && dot && window.matchMedia('(pointer:fine)').matches){
      window.addEventListener('mousemove', function(e){
        dot.style.opacity = '1';
        dot.style.left = e.clientX + 'px';
        dot.style.top = e.clientY + 'px';
      });
      document.querySelectorAll('a,button').forEach(function(el){
        el.addEventListener('mouseenter', function(){ dot.style.width='44px'; dot.style.height='44px'; });
        el.addEventListener('mouseleave', function(){ dot.style.width='26px'; dot.style.height='26px'; });
      });
    } else if (dot){ dot.style.display = 'none'; }
  }catch(e){}
})();
</script>
