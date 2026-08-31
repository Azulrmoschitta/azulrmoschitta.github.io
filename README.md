# azulrmoschitta.github.io
Aprende la teoría del color de forma dinamica
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luz &amp; Tinta — RGB y CMYK</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');

  :root{
    --void:#0B0E14;
    --void-2:#12161f;
    --paper:#EFEDE3;
    --paper-2:#e6e3d5;
    --ink:#171512;
    --r:#FF3355;
    --g:#2BFF88;
    --b:#2E7CFF;
    --c:#00A8CC;
    --m:#E4007C;
    --y:#F4D000;
    --line-dark: rgba(255,255,255,0.14);
    --line-light: rgba(0,0,0,0.14);
  }

  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'IBM Plex Sans', sans-serif;
    background:var(--void);
    color:#EDEBE3;
    line-height:1.55;
  }
  h1,h2,h3, .display{
    font-family:'Space Grotesk', sans-serif;
    font-weight:600;
    letter-spacing:-0.01em;
  }
  .mono{ font-family:'IBM Plex Mono', monospace; }
  a{ color:inherit; }
  img{max-width:100%;}

  /* ---------- HERO ---------- */
  .hero{
    position:relative;
    display:grid;
    grid-template-columns:1fr 1fr;
    min-height:100vh;
    overflow:hidden;
  }
  .hero-half{
    position:relative;
    display:flex;
    align-items:center;
    justify-content:center;
    overflow:hidden;
  }
  .hero-half.light{ background:var(--void); }
  .hero-half.ink{ background:var(--paper); }

  .orb{
    position:absolute;
    width:38vmin; height:38vmin;
    border-radius:50%;
    filter:blur(1px);
    animation: drift 14s ease-in-out infinite;
  }
  .light .orb{ mix-blend-mode:screen; }
  .ink .orb{ mix-blend-mode:multiply; }

  .light .orb.r{ background:var(--r); left:26%; top:30%; animation-delay:0s;}
  .light .orb.g{ background:var(--g); left:46%; top:52%; animation-delay:-4.6s;}
  .light .orb.b{ background:var(--b); left:36%; top:20%; animation-delay:-9.2s;}

  .ink .orb.c{ background:var(--c); left:26%; top:30%; animation-delay:0s;}
  .ink .orb.m{ background:var(--m); left:46%; top:52%; animation-delay:-4.6s;}
  .ink .orb.y{ background:var(--y); left:36%; top:20%; animation-delay:-9.2s;}

  @keyframes drift{
    0%,100%{ transform:translate(0,0) scale(1); }
    33%{ transform:translate(6%,-4%) scale(1.05); }
    66%{ transform:translate(-5%,5%) scale(0.96); }
  }

  .hero-label{
    position:relative; z-index:2;
    text-align:center;
    padding:0 6vw;
  }
  .hero-label .eyebrow{
    font-family:'IBM Plex Mono', monospace;
    font-size:0.72rem;
    letter-spacing:0.18em;
    text-transform:uppercase;
    opacity:0.65;
    display:block;
    margin-bottom:0.9rem;
  }
  .hero-label h1{
    font-size:clamp(2.2rem, 6vw, 4.4rem);
    line-height:0.95;
  }
  .light .hero-label{ color:#F4F2EA; }
  .ink .hero-label{ color:var(--ink); }
  .hero-label p{
    margin-top:1rem;
    font-size:0.95rem;
    max-width:26ch;
    margin-left:auto; margin-right:auto;
    opacity:0.78;
  }

  .hero-divider{
    position:absolute; left:50%; top:0; bottom:0;
    width:1px; background:rgba(128,128,128,0.35);
    z-index:3;
  }

  .scroll-cue{
    position:absolute; bottom:2.2rem; left:50%; transform:translateX(-50%);
    z-index:4; font-family:'IBM Plex Mono', monospace; font-size:0.7rem;
    letter-spacing:0.15em; text-transform:uppercase; opacity:0.5;
    color:#EDEBE3; text-align:center;
  }
  .scroll-cue span{ display:block; width:1px; height:22px; background:#EDEBE3; margin:0.5rem auto 0; opacity:0.6; }

  /* ---------- NAV ---------- */
  nav{
    position:sticky; top:0; z-index:20;
    display:flex; justify-content:center; gap:0;
    background:rgba(11,14,20,0.9);
    backdrop-filter:blur(8px);
    border-bottom:1px solid var(--line-dark);
  }
  nav a{
    font-family:'IBM Plex Mono', monospace;
    font-size:0.72rem; letter-spacing:0.1em; text-transform:uppercase;
    text-decoration:none; color:#c9c7bd;
    padding:0.9rem 1.3rem;
    border-right:1px solid var(--line-dark);
    transition:color .2s, background .2s;
  }
  nav a:last-child{ border-right:none; }
  nav a:hover{ color:#fff; background:rgba(255,255,255,0.04); }

  /* ---------- SECTIONS ---------- */
  section{ padding:7rem 6vw; }
  .section-intro{ max-width:640px; margin-bottom:3.5rem; }
  .section-intro .eyebrow{
    font-family:'IBM Plex Mono', monospace;
    font-size:0.72rem; letter-spacing:0.16em; text-transform:uppercase;
    opacity:0.6; display:block; margin-bottom:0.8rem;
  }
  .section-intro h2{ font-size:clamp(1.8rem,3.4vw,2.6rem); margin-bottom:1rem; }
  .section-intro p{ opacity:0.82; font-size:1.02rem; max-width:56ch; }

  #rgb{ background:var(--void); }
  #cmyk{ background:var(--paper); color:var(--ink); }
  #cmyk .section-intro p{ color:var(--ink); opacity:0.72; }
  #compare{ background:var(--void-2); }
  #convert{ background:var(--paper-2); color:var(--ink); }

  /* mixer layout */
  .mixer{
    display:grid;
    grid-template-columns: 1fr 1fr;
    gap:3.5rem;
    align-items:center;
  }
  @media (max-width:820px){ .mixer{ grid-template-columns:1fr; } }

  .swatch-stage{
    position:relative;
    aspect-ratio:1/1;
    border-radius:18px;
    overflow:hidden;
    border:1px solid var(--line-dark);
  }
  #cmyk .swatch-stage{ border:1px solid var(--line-light); background:#fff; }
  #rgb .swatch-stage{ background:#000; }

  .swatch-orb{
    position:absolute; width:58%; height:58%; border-radius:50%;
  }
  #rgb .swatch-orb{ mix-blend-mode:screen; }
  #cmyk .swatch-orb{ mix-blend-mode:multiply; }
  .swatch-orb.o1{ left:8%; top:16%; }
  .swatch-orb.o2{ left:34%; top:34%; }
  .swatch-orb.o3{ left:14%; top:38%; }
  .swatch-orb.o4{ left:30%; top:14%; width:40%; height:40%; }

  .readout{
    position:absolute; bottom:0.9rem; left:0.9rem;
    font-family:'IBM Plex Mono', monospace;
    font-size:0.85rem;
    padding:0.4rem 0.7rem;
    border-radius:6px;
    background:rgba(0,0,0,0.55);
    color:#fff;
  }
  #cmyk .readout{ background:rgba(255,255,255,0.85); color:var(--ink); }

  .controls .row{
    margin-bottom:1.3rem;
  }
  .controls label{
    display:flex; justify-content:space-between;
    font-family:'IBM Plex Mono', monospace;
    font-size:0.78rem; letter-spacing:0.04em;
    margin-bottom:0.4rem;
    text-transform:uppercase;
  }
  input[type=range]{
    width:100%; -webkit-appearance:none; appearance:none;
    height:6px; border-radius:4px; outline:none;
    background:rgba(255,255,255,0.15);
  }
  #cmyk input[type=range]{ background:rgba(0,0,0,0.15); }
  input[type=range]::-webkit-slider-thumb{
    -webkit-appearance:none; appearance:none;
    width:18px; height:18px; border-radius:50%;
    background:#fff; border:2px solid rgba(0,0,0,0.3);
    cursor:pointer; margin-top:-6px;
  }
  input#r::-webkit-slider-thumb{ background:var(--r); }
  input#g::-webkit-slider-thumb{ background:var(--g); }
  input#b::-webkit-slider-thumb{ background:var(--b); }
  input#c::-webkit-slider-thumb{ background:var(--c); }
  input#m::-webkit-slider-thumb{ background:var(--m); }
  input#y::-webkit-slider-thumb{ background:var(--y); }
  input#k::-webkit-slider-thumb{ background:#333; }

  .fact-strip{
    margin-top:2.5rem;
    display:grid; grid-template-columns:repeat(3,1fr);
    gap:1.5rem;
  }
  @media (max-width:820px){ .fact-strip{ grid-template-columns:1fr; } }
  .fact{
    border-top:1px solid var(--line-dark);
    padding-top:0.8rem;
  }
  #cmyk .fact{ border-top:1px solid var(--line-light); }
  .fact .num{ font-family:'IBM Plex Mono', monospace; font-size:0.75rem; opacity:0.55; }
  .fact p{ font-size:0.92rem; margin-top:0.4rem; opacity:0.85; }

  /* comparison table */
  table{
    width:100%; border-collapse:collapse;
    font-size:0.95rem;
  }
  th,td{
    text-align:left; padding:1rem 1.2rem;
    border-bottom:1px solid var(--line-dark);
  }
  th{
    font-family:'IBM Plex Mono', monospace;
    font-size:0.72rem; letter-spacing:0.1em; text-transform:uppercase;
    opacity:0.6; font-weight:400;
  }
  td.label{ font-family:'Space Grotesk', sans-serif; font-weight:600; opacity:0.9; }
  .tag{
    display:inline-block; padding:0.2rem 0.55rem; border-radius:4px;
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem;
  }
  .tag.additive{ background:rgba(43,255,136,0.15); color:#7CFFB3; }
  .tag.subtractive{ background:rgba(228,0,124,0.15); color:#FF7FBF; }

  /* converter */
  .convert-box{
    display:grid; grid-template-columns:1fr auto 1fr;
    align-items:center; gap:2rem;
    max-width:820px;
  }
  @media (max-width:700px){ .convert-box{ grid-template-columns:1fr; } .convert-arrow{ transform:rotate(90deg); } }
  .convert-card{
    background:#fff; border:1px solid var(--line-light);
    border-radius:14px; padding:1.6rem;
  }
  .convert-card h3{ font-size:1rem; margin-bottom:1rem; }
  .convert-swatch{
    width:100%; height:64px; border-radius:8px; margin-bottom:1rem;
    border:1px solid var(--line-light);
  }
  .convert-vals{ font-family:'IBM Plex Mono', monospace; font-size:0.85rem; opacity:0.75; }
  .convert-arrow{ font-family:'IBM Plex Mono', monospace; font-size:1.4rem; opacity:0.5; }

  footer{
    padding:3rem 6vw;
    background:var(--void);
    border-top:1px solid var(--line-dark);
    font-family:'IBM Plex Mono', monospace;
    font-size:0.75rem;
    opacity:0.5;
    text-align:center;
  }

  /* ---------- WHEEL SECTION ---------- */
  #wheel{ background:var(--void); }
  .wheel-layout{
    display:grid; grid-template-columns:auto 1fr; gap:4rem; align-items:start;
  }
  @media (max-width:900px){ .wheel-layout{ grid-template-columns:1fr; justify-items:center; } }

  .wheel-wrap{
    position:relative; width:min(360px,80vw); aspect-ratio:1/1;
    border-radius:50%; flex-shrink:0;
    background:conic-gradient(from 0deg,
      hsl(0,90%,55%), hsl(60,90%,55%), hsl(120,90%,55%),
      hsl(180,90%,55%), hsl(240,90%,55%), hsl(300,90%,55%), hsl(360,90%,55%));
    box-shadow: inset 0 0 0 1px rgba(255,255,255,0.15);
    cursor:pointer;
  }
  .wheel-hole{
    position:absolute; left:50%; top:50%; transform:translate(-50%,-50%);
    width:46%; height:46%; border-radius:50%;
    background:var(--void);
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center; padding:0.5rem;
  }
  .wheel-hole .hex{ font-family:'IBM Plex Mono', monospace; font-size:0.85rem; opacity:0.85; }
  .wheel-hole .hname{ font-family:'IBM Plex Mono', monospace; font-size:0.62rem; letter-spacing:0.1em; text-transform:uppercase; opacity:0.5; margin-top:0.3rem; }

  .wheel-marker{
    position:absolute; width:20px; height:20px; border-radius:50%;
    transform:translate(-50%,-50%);
    border:3px solid #fff; box-shadow:0 0 0 1px rgba(0,0,0,0.4);
    pointer-events:none;
  }
  .wheel-marker.base{ width:24px; height:24px; border-width:3px; z-index:5; }

  .relation-btns{ display:flex; flex-wrap:wrap; gap:0.6rem; margin-bottom:1.6rem; }
  .relation-btns button{
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem; letter-spacing:0.05em; text-transform:uppercase;
    padding:0.55rem 0.9rem; border-radius:20px;
    border:1px solid var(--line-dark); background:transparent; color:#EDEBE3;
    cursor:pointer; transition:background .2s, color .2s;
  }
  .relation-btns button.active{ background:#EDEBE3; color:var(--void); }

  .swatch-chips{ display:flex; flex-wrap:wrap; gap:0.8rem; margin-top:1.4rem; }
  .chip{
    display:flex; align-items:center; gap:0.6rem;
    border:1px solid var(--line-dark); border-radius:10px; padding:0.5rem 0.8rem;
  }
  .chip .dot{ width:18px; height:18px; border-radius:50%; border:1px solid rgba(255,255,255,0.3); flex-shrink:0; }
  .chip .chip-text{ display:flex; flex-direction:column; }
  .chip .chip-label{ font-family:'IBM Plex Mono', monospace; font-size:0.65rem; text-transform:uppercase; opacity:0.55; }
  .chip .chip-hex{ font-family:'IBM Plex Mono', monospace; font-size:0.8rem; }

  .relation-note{ margin-top:1.6rem; font-size:0.92rem; opacity:0.78; max-width:52ch; }

  /* ---------- HSL SECTION ---------- */
  #hsl{ background:var(--void-2); }
  .hsl-demo{ display:grid; grid-template-columns:1fr 1fr 1fr; gap:2rem; }
  @media (max-width:900px){ .hsl-demo{ grid-template-columns:1fr; } }
  .hsl-card{
    border:1px solid var(--line-dark); border-radius:14px; padding:1.6rem;
  }
  .hsl-card h3{ font-size:1rem; margin-bottom:0.3rem; }
  .hsl-card .sub{ font-size:0.82rem; opacity:0.65; margin-bottom:1.2rem; }
  .hsl-swatch{ width:100%; height:80px; border-radius:10px; margin-bottom:1rem; border:1px solid var(--line-dark); }
  .hsl-card .readout{ position:static; display:inline-block; margin-bottom:1rem; background:rgba(255,255,255,0.06); color:#EDEBE3; }
  .hsl-card input[type=range]{ height:14px; border-radius:7px; }
  .hsl-card input[type=range]::-webkit-slider-thumb{ margin-top:-3px; }

  /* ---------- MIXES SECTION ---------- */
  #mixes{ background:var(--paper); color:var(--ink); }
  #mixes .section-intro p{ color:var(--ink); opacity:0.72; }
  .mix-bars{ display:flex; flex-direction:column; gap:1.6rem; max-width:640px; }
  .mix-bar-row label{
    display:flex; justify-content:space-between; align-items:baseline;
    font-family:'IBM Plex Mono', monospace; font-size:0.75rem; text-transform:uppercase; letter-spacing:0.06em;
    margin-bottom:0.5rem; opacity:0.7;
  }
  .mix-bar{
    height:44px; border-radius:8px; border:1px solid var(--line-light);
    position:relative;
  }
  .mix-marker{
    position:absolute; top:-6px; width:3px; height:56px; background:var(--ink);
    transform:translateX(-50%);
  }
  .mix-def{ font-size:0.9rem; opacity:0.75; margin-top:0.3rem; max-width:56ch; }

  /* ---------- RYB SECTION ---------- */
  #ryb{ background:var(--void); }
  .primary-systems{
    display:grid; grid-template-columns:repeat(3,1fr); gap:1.4rem;
    margin-bottom:3rem;
  }
  @media (max-width:820px){ .primary-systems{ grid-template-columns:1fr; } }
  .system-card{
    border:1px solid var(--line-dark); border-radius:14px; padding:1.4rem;
  }
  .system-card h4{
    font-family:'IBM Plex Mono', monospace; font-size:0.72rem; letter-spacing:0.1em;
    text-transform:uppercase; opacity:0.6; margin-bottom:0.9rem;
  }
  .system-dots{ display:flex; gap:0.6rem; margin-bottom:0.8rem; }
  .system-dots span{ width:32px; height:32px; border-radius:50%; border:1px solid rgba(255,255,255,0.25); }
  .system-card p{ font-size:0.85rem; opacity:0.75; }

  #rybReadout{ position:absolute; }

  /* ---------- WARM / COOL ---------- */
  #warmcool{ background:var(--void-2); }
  .wc-layout{ display:grid; grid-template-columns:auto 1fr; gap:4rem; align-items:center; }
  @media (max-width:900px){ .wc-layout{ grid-template-columns:1fr; justify-items:center; } }
  .wc-wheel{
    position:relative; width:min(280px,70vw); aspect-ratio:1/1; border-radius:50%;
    background:conic-gradient(from 0deg,
      #E4572E 0deg, #E4572E 75deg,
      #2E7CFF 75deg, #2E7CFF 255deg,
      #E4572E 255deg, #E4572E 360deg);
    box-shadow: inset 0 0 0 1px rgba(255,255,255,0.15);
  }
  .wc-marker{
    position:absolute; width:22px; height:22px; border-radius:50%;
    transform:translate(-50%,-50%); border:3px solid #fff;
    box-shadow:0 0 0 1px rgba(0,0,0,0.4);
  }
  .wc-label{
    position:absolute; left:50%; top:50%; transform:translate(-50%,-50%);
    background:var(--void-2); border-radius:50%; width:44%; height:44%;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center;
  }
  .wc-label .tag-word{ font-family:'Space Grotesk',sans-serif; font-weight:700; font-size:1.1rem; }
  .wc-label .hex{ font-family:'IBM Plex Mono', monospace; font-size:0.75rem; opacity:0.7; margin-top:0.3rem; }
  .wc-note{ margin-top:1.6rem; font-size:0.92rem; opacity:0.78; max-width:52ch; }
</style>
</head>
<body>

<div class="hero">
  <div class="hero-divider"></div>
  <div class="hero-half light">
    <div class="orb r"></div><div class="orb g"></div><div class="orb b"></div>
    <div class="hero-label">
      <span class="eyebrow">Modelo aditivo</span>
      <h1>LUZ</h1>
      <p>La pantalla suma fotones de rojo, verde y azul hasta llegar al blanco.</p>
    </div>
  </div>
  <div class="hero-half ink">
    <div class="orb c"></div><div class="orb m"></div><div class="orb y"></div>
    <div class="hero-label">
      <span class="eyebrow">Modelo sustractivo</span>
      <h1>TINTA</h1>
      <p>El papel resta luz con pigmento hasta llegar al negro.</p>
    </div>
  </div>
  <div class="scroll-cue">Desplazate<span></span></div>
</div>

<nav>
  <a href="#rgb">RGB</a>
  <a href="#cmyk">CMYK</a>
  <a href="#compare">Comparación</a>
  <a href="#convert">Conversión</a>
  <a href="#wheel">Círculo</a>
  <a href="#hsl">Matiz·Sat·Lum</a>
  <a href="#mixes">Tinte·Tono·Sombra</a>
  <a href="#ryb">RYB</a>
  <a href="#warmcool">Cálidos·Fríos</a>
</nav>

<section id="rgb">
  <div class="section-intro">
    <span class="eyebrow">01 — Luz / pantallas</span>
    <h2>RGB: mezcla aditiva</h2>
    <p>Los píxeles de una pantalla no contienen pintura: emiten luz. Cada píxel es en realidad tres subpíxeles diminutos —rojo, verde y azul— tan juntos que el ojo los funde en un solo color. Mezclar significa <em>sumar</em> longitudes de onda: a más luz de los tres canales, más cerca del blanco. Sin ningún canal encendido, el resultado es negro absoluto: ausencia total de luz.</p>
  </div>

  <div class="mixer">
    <div class="swatch-stage" id="rgbStage">
      <div class="swatch-orb o1" id="orbR"></div>
      <div class="swatch-orb o2" id="orbG"></div>
      <div class="swatch-orb o3" id="orbB"></div>
      <div class="readout mono" id="rgbReadout">#000000</div>
    </div>
    <div class="controls">
      <div class="row">
        <label><span>Rojo — R</span><span id="rVal">0</span></label>
        <input type="range" id="r" min="0" max="255" value="0">
      </div>
      <div class="row">
        <label><span>Verde — G</span><span id="gVal">0</span></label>
        <input type="range" id="g" min="0" max="255" value="0">
      </div>
      <div class="row">
        <label><span>Azul — B</span><span id="bVal">0</span></label>
        <input type="range" id="b" min="0" max="255" value="0">
      </div>
    </div>
  </div>

  <div class="fact-strip">
    <div class="fact"><span class="num">Primarios</span><p>Rojo, verde y azul: las tres longitudes de onda que los conos del ojo humano detectan mejor.</p></div>
    <div class="fact"><span class="num">Uso</span><p>Monitores, televisores, celulares, cámaras y cualquier dispositivo que emita luz directamente al ojo.</p></div>
    <div class="fact"><span class="num">Todo al máximo</span><p>R255 G255 B255 da blanco. Es la suma de toda la luz visible que el dispositivo puede emitir.</p></div>
  </div>
</section>

<section id="cmyk">
  <div class="section-intro">
    <span class="eyebrow">02 — Tinta / impresión</span>
    <h2>CMYK: mezcla sustractiva</h2>
    <p>El papel no emite luz propia: refleja la luz ambiente, y la tinta actúa como un filtro que absorbe parte de esa luz antes de que llegue al ojo. Cada tinta —cian, magenta, amarilla— resta un tercio del espectro. Superponer las tres debería dar negro, pero las tintas reales son impuras y producen un marrón sucio; por eso se agrega una cuarta tinta, la <strong>K</strong> (key, o negro puro), que además abarata la impresión de texto.</p>
  </div>

  <div class="mixer">
    <div class="swatch-stage" id="cmykStage">
      <div class="swatch-orb o1" id="orbC"></div>
      <div class="swatch-orb o2" id="orbM"></div>
      <div class="swatch-orb o3" id="orbY"></div>
      <div class="swatch-orb o4" id="orbK"></div>
      <div class="readout mono" id="cmykReadout">C0 M0 Y0 K0</div>
    </div>
    <div class="controls">
      <div class="row">
        <label><span>Cian — C</span><span id="cVal">0%</span></label>
        <input type="range" id="c" min="0" max="100" value="0">
      </div>
      <div class="row">
        <label><span>Magenta — M</span><span id="mVal">0%</span></label>
        <input type="range" id="m" min="0" max="100" value="0">
      </div>
      <div class="row">
        <label><span>Amarillo — Y</span><span id="yVal">0%</span></label>
        <input type="range" id="y" min="0" max="100" value="0">
      </div>
      <div class="row">
        <label><span>Negro — K</span><span id="kVal">0%</span></label>
        <input type="range" id="k" min="0" max="100" value="0">
      </div>
    </div>
  </div>

  <div class="fact-strip">
    <div class="fact"><span class="num">Primarios</span><p>Cian, magenta y amarillo: los pigmentos que mejor absorben rojo, verde y azul respectivamente.</p></div>
    <div class="fact"><span class="num">Uso</span><p>Imprentas, cartuchos de inyección de tinta, tóner láser: cualquier superficie que refleja luz en vez de emitirla.</p></div>
    <div class="fact"><span class="num">Todo al máximo</span><p>C100 M100 Y100 sin K da un marrón casi negro, nunca un negro puro. Por eso existe la K.</p></div>
  </div>
</section>

<section id="compare">
  <div class="section-intro">
    <span class="eyebrow">03 — Cara a cara</span>
    <h2>Dos formas de pensar el color</h2>
    <p>La diferencia no es solo técnica: define para qué sirve cada modelo y por qué un mismo diseño se ve distinto en la pantalla que en la hoja impresa.</p>
  </div>
  <table>
    <thead>
      <tr><th>Propiedad</th><th>RGB</th><th>CMYK</th></tr>
    </thead>
    <tbody>
      <tr><td class="label">Naturaleza</td><td><span class="tag additive">Aditiva</span> — suma luz</td><td><span class="tag subtractive">Sustractiva</span> — resta luz</td></tr>
      <tr><td class="label">Primarios</td><td>Rojo, verde, azul</td><td>Cian, magenta, amarillo, negro</td></tr>
      <tr><td class="label">Punto de partida</td><td>Negro (oscuridad)</td><td>Blanco (papel)</td></tr>
      <tr><td class="label">Suma total</td><td>Blanco</td><td>Marrón casi negro</td></tr>
      <tr><td class="label">Medio</td><td>Pantallas, luz emitida</td><td>Papel, tinta reflejada</td></tr>
      <tr><td class="label">Gama de color</td><td>Más amplia, sobre todo en verdes y azules brillantes</td><td>Más acotada; algunos colores de pantalla no se pueden imprimir fielmente</td></tr>
      <tr><td class="label">Cuándo usarlo</td><td>Diseño digital: web, apps, video</td><td>Diseño para imprenta: papelería, packaging, revistas</td></tr>
    </tbody>
  </table>
</section>

<section id="convert">
  <div class="section-intro">
    <span class="eyebrow">04 — De pantalla a papel</span>
    <h2>Una conversión aproximada</h2>
    <p>No existe una fórmula exacta —depende de la tinta, el papel y la impresora— pero esta aproximación matemática muestra la idea: cada canal de tinta es, más o menos, el complemento del canal de luz correspondiente.</p>
  </div>

  <div class="convert-box">
    <div class="convert-card">
      <h3>RGB (pantalla)</h3>
      <div class="convert-swatch" id="convRGBSwatch" style="background:#2E7CFF;"></div>
      <div class="convert-vals" id="convRGBVals">R46 G124 B255</div>
    </div>
    <div class="convert-arrow">→</div>
    <div class="convert-card">
      <h3>CMYK estimado (impresión)</h3>
      <div class="convert-swatch" id="convCMYKSwatch" style="background:#2E7CFF;"></div>
      <div class="convert-vals" id="convCMYKVals">C82 M51 Y0 K0</div>
    </div>
  </div>
  <div class="controls" style="margin-top:2rem; max-width:420px;">
    <div class="row">
      <label><span>Probá con tu propio color</span><span></span></label>
      <input type="color" id="convPicker" value="#2E7CFF" style="width:100%; height:44px; border:none; border-radius:8px; cursor:pointer;">
    </div>
  </div>
</section>

<section id="wheel">
  <div class="section-intro">
    <span class="eyebrow">05 — El círculo cromático</span>
    <h2>Relaciones sobre la rueda</h2>
    <p>Todo el círculo se construye a partir de los colores subyacentes: tres primarios, sus tres mezclas secundarias y seis terciarios entre medio. Una vez trazado, cada relación armónica es simplemente una figura geométrica girando sobre ese círculo. Elegí un matiz de base y una relación para ver dónde caen los demás.</p>
  </div>

  <div class="wheel-layout">
    <div class="wheel-wrap" id="wheelEl">
      <div class="wheel-hole">
        <span class="hex" id="wheelHex">#FF0000</span>
        <span class="hname">Base · 0°</span>
      </div>
    </div>

    <div>
      <div class="controls" style="max-width:420px; margin-bottom:1.6rem;">
        <div class="row">
          <label><span>Matiz de base</span><span id="wheelHueVal">0°</span></label>
          <input type="range" id="wheelHue" min="0" max="359" value="0">
        </div>
      </div>

      <div class="relation-btns" id="relationBtns">
        <button data-rel="complement" class="active">Complementarios</button>
        <button data-rel="analog">Análogos</button>
        <button data-rel="triad">Triádicos</button>
        <button data-rel="split">Divididos (quebrados)</button>
      </div>

      <p class="relation-note" id="relationNote"></p>
      <div class="swatch-chips" id="chips"></div>
    </div>
  </div>
</section>

<section id="hsl">
  <div class="section-intro">
    <span class="eyebrow">06 — Matiz, saturación, luminosidad</span>
    <h2>Las tres dimensiones de un color</h2>
    <p>Cualquier color puede describirse con tres números: qué familia de color es (<strong>matiz</strong>), qué tan intenso o apagado está (<strong>saturación</strong>) y qué tan claro u oscuro es (<strong>luminosidad</strong>). Moví cada control por separado para aislar lo que cambia.</p>
  </div>

  <div class="hsl-demo">
    <div class="hsl-card">
      <h3>Matiz — H</h3>
      <p class="sub">La familia de color. Da la vuelta completa al círculo cromático.</p>
      <div class="hsl-swatch" id="hueSwatch"></div>
      <span class="readout mono" id="hueReadout">hsl(0, 70%, 50%)</span>
      <input type="range" id="hueSlider" min="0" max="359" value="0">
    </div>
    <div class="hsl-card">
      <h3>Saturación — S</h3>
      <p class="sub">Qué tan puro o gris está el color, con el mismo matiz y luminosidad.</p>
      <div class="hsl-swatch" id="satSwatch"></div>
      <span class="readout mono" id="satReadout">hsl(220, 0%, 50%)</span>
      <input type="range" id="satSlider" min="0" max="100" value="0">
    </div>
    <div class="hsl-card">
      <h3>Luminosidad — L</h3>
      <p class="sub">Qué tan cerca está del negro o del blanco, sin tocar el matiz.</p>
      <div class="hsl-swatch" id="lumSwatch"></div>
      <span class="readout mono" id="lumReadout">hsl(220, 70%, 0%)</span>
      <input type="range" id="lumSlider" min="0" max="100" value="0">
    </div>
  </div>
</section>

<section id="mixes">
  <div class="section-intro">
    <span class="eyebrow">07 — Tinte, tono y sombra</span>
    <h2>Lo que pasa al mezclar con blanco, gris o negro</h2>
    <p>Partiendo de un mismo matiz saturado, agregarle blanco, gris o negro produce tres familias distintas. Es la lógica detrás de cualquier paleta con variantes claras y oscuras de un mismo color.</p>
  </div>

  <div class="controls" style="max-width:420px; margin-bottom:2.2rem;">
    <div class="row">
      <label><span>Matiz de base</span><span id="mixHueVal">220°</span></label>
      <input type="range" id="mixHue" min="0" max="359" value="220">
    </div>
  </div>

  <div class="mix-bars">
    <div class="mix-bar-row">
      <label><span>Tinte — matiz + blanco</span><span id="tintVal">50%</span></label>
      <div class="mix-bar" id="tintBar"><div class="mix-marker" id="tintMarker"></div></div>
      <input type="range" id="tintSlider" min="0" max="100" value="50">
      <p class="mix-def">El tinte aclara sin apagar: sigue siendo un color vivo, solo más pálido. Es lo que en pintura se llama "aclarar".</p>
    </div>
    <div class="mix-bar-row">
      <label><span>Tono / quebrado — matiz + gris</span><span id="toneVal">50%</span></label>
      <div class="mix-bar" id="toneBar"><div class="mix-marker" id="toneMarker"></div></div>
      <input type="range" id="toneSlider" min="0" max="100" value="50">
      <p class="mix-def">El tono resta pureza sin mover la luminosidad: nace un color "quebrado" o roto, apagado y terroso. En la práctica también se logra mezclando un color con su complementario en proporciones desiguales.</p>
    </div>
    <div class="mix-bar-row">
      <label><span>Sombra — matiz + negro</span><span id="shadeVal">50%</span></label>
      <div class="mix-bar" id="shadeBar"><div class="mix-marker" id="shadeMarker"></div></div>
      <input type="range" id="shadeSlider" min="0" max="100" value="50">
      <p class="mix-def">La sombra oscurece sin blanquear: es el color "entrando en la noche", cada vez más cerca del negro.</p>
    </div>
  </div>
</section>

<section id="ryb">
  <div class="section-intro">
    <span class="eyebrow">08 — El círculo del pintor</span>
    <h2>RYB: rojo, amarillo y azul</h2>
    <p>Antes de que existieran pantallas o imprentas industriales, ya había pintores mezclando pigmentos en una paleta. Esa tradición —la que se enseña en la primaria como "los tres colores primarios"— no usa cian y magenta sino <b>rojo, amarillo y azul</b>. No es un modelo óptico como RGB ni un estándar de imprenta como CMYK: es un modelo pedagógico, heredado de siglos de práctica pictórica, y no tiene una fórmula física exacta detrás. Por eso el mezclador de abajo es una <em>aproximación</em> —basada en cómo se comportan los pigmentos reales— y no una conversión matemática precisa como las anteriores.</p>
  </div>

  <div class="primary-systems">
    <div class="system-card">
      <h4>RGB · luz</h4>
      <div class="system-dots">
        <span style="background:var(--r)"></span>
        <span style="background:var(--g)"></span>
        <span style="background:var(--b)"></span>
      </div>
      <p>Rojo, verde, azul. Primarios ópticos: la luz que el ojo humano detecta mejor.</p>
    </div>
    <div class="system-card">
      <h4>CMY(K) · tinta industrial</h4>
      <div class="system-dots">
        <span style="background:var(--c)"></span>
        <span style="background:var(--m)"></span>
        <span style="background:var(--y)"></span>
      </div>
      <p>Cian, magenta, amarillo. Primarios de imprenta: absorben con precisión un tercio del espectro cada uno.</p>
    </div>
    <div class="system-card">
      <h4>RYB · pigmento tradicional</h4>
      <div class="system-dots">
        <span style="background:#E8342A"></span>
        <span style="background:#F2D027"></span>
        <span style="background:#2A4FA8"></span>
      </div>
      <p>Rojo, amarillo, azul. Primarios de taller: los que se enseñan en arte, sin base óptica exacta.</p>
    </div>
  </div>

  <div class="mixer">
    <div class="swatch-stage" id="rybStage" style="background:#fff;">
      <div class="readout mono" id="rybReadout">#FFFFFF</div>
    </div>
    <div class="controls">
      <div class="row">
        <label><span>Rojo</span><span id="ry_rVal">0%</span></label>
        <input type="range" id="ry_r" min="0" max="100" value="0">
      </div>
      <div class="row">
        <label><span>Amarillo</span><span id="ry_yVal">0%</span></label>
        <input type="range" id="ry_y" min="0" max="100" value="0">
      </div>
      <div class="row">
        <label><span>Azul</span><span id="ry_bVal">0%</span></label>
        <input type="range" id="ry_b" min="0" max="100" value="0">
      </div>
    </div>
  </div>

  <div class="fact-strip">
    <div class="fact"><span class="num">Secundarios</span><p>Rojo + amarillo = naranja. Amarillo + azul = verde. Azul + rojo = violeta.</p></div>
    <div class="fact"><span class="num">Por qué persiste</span><p>Es intuitivo y fácil de enseñar con pintura real, aunque el cian y el magenta mezclen colores de forma más pura y predecible.</p></div>
    <div class="fact"><span class="num">Los tres juntos</span><p>Como en cualquier mezcla sustractiva de pigmentos, rojo + amarillo + azul en partes iguales tiende a un marrón oscuro, no a un negro puro.</p></div>
  </div>
</section>

<section id="warmcool">
  <div class="section-intro">
    <span class="eyebrow">09 — Temperatura del color</span>
    <h2>Cálidos y fríos</h2>
    <p>Además de matiz, saturación y luminosidad, cada color tiene una temperatura percibida. La rueda se divide, aproximadamente, por el eje que va del amarillo-verde al rojo-violeta: de un lado los colores que evocan fuego y luz solar; del otro, los que evocan agua, sombra y cielo. Los bordes —verdes y violetas— son los más ambiguos: su temperatura depende del matiz exacto hacia el que se inclinen.</p>
  </div>

  <div class="wc-layout">
    <div class="wc-wheel" id="wcWheel">
      <div class="wc-marker" id="wcMarker"></div>
      <div class="wc-label">
        <span class="tag-word" id="wcTag">Cálido</span>
        <span class="hex" id="wcHex">#FF3355</span>
      </div>
    </div>
    <div>
      <div class="controls" style="max-width:420px;">
        <div class="row">
          <label><span>Matiz</span><span id="wcHueVal">0°</span></label>
          <input type="range" id="wcHue" min="0" max="359" value="0">
        </div>
      </div>
      <p class="wc-note">Los cálidos tienden a "avanzar" — se sienten más cerca del ojo y dan sensación de energía. Los fríos tienden a "retroceder" — dan sensación de calma y profundidad. Es un recurso constante en pintura y diseño para crear jerarquía visual sin cambiar el tamaño de nada.</p>
    </div>
  </div>
</section>

<footer>Teoría del color — RGB (luz aditiva) &amp; CMYK (tinta sustractiva) &amp; HSL (matiz, saturación, luminosidad) &amp; RYB (pigmento tradicional)</footer>

<script>
  // ---- RGB mixer ----
  const r = document.getElementById('r'), g = document.getElementById('g'), b = document.getElementById('b');
  const rVal = document.getElementById('rVal'), gVal = document.getElementById('gVal'), bVal = document.getElementById('bVal');
  const orbR = document.getElementById('orbR'), orbG = document.getElementById('orbG'), orbB = document.getElementById('orbB');
  const rgbReadout = document.getElementById('rgbReadout');

  function toHex(n){ return n.toString(16).padStart(2,'0'); }

  function updateRGB(){
    const rv = +r.value, gv = +g.value, bv = +b.value;
    rVal.textContent = rv; gVal.textContent = gv; bVal.textContent = bv;
    orbR.style.background = `rgb(${rv},0,0)`;
    orbG.style.background = `rgb(0,${gv},0)`;
    orbB.style.background = `rgb(0,0,${bv})`;
    const hex = '#' + toHex(rv) + toHex(gv) + toHex(bv);
    rgbReadout.textContent = hex.toUpperCase();
  }
  [r,g,b].forEach(el => el.addEventListener('input', updateRGB));
  updateRGB();

  // ---- CMYK mixer ----
  const c = document.getElementById('c'), m = document.getElementById('m'), y = document.getElementById('y'), k = document.getElementById('k');
  const cVal = document.getElementById('cVal'), mVal = document.getElementById('mVal'), yVal = document.getElementById('yVal'), kVal = document.getElementById('kVal');
  const orbC = document.getElementById('orbC'), orbM = document.getElementById('orbM'), orbY = document.getElementById('orbY'), orbK = document.getElementById('orbK');
  const cmykReadout = document.getElementById('cmykReadout');

  function cmykColor(ch, otherA, otherB){
    // simple ink tint: full-strength pigment blended toward white by inverse of value
    return ch;
  }

  function updateCMYK(){
    const cv = +c.value, mv = +m.value, yv = +y.value, kv = +k.value;
    cVal.textContent = cv+'%'; mVal.textContent = mv+'%'; yVal.textContent = yv+'%'; kVal.textContent = kv+'%';

    orbC.style.background = `rgba(0,168,204,${cv/100})`;
    orbM.style.background = `rgba(228,0,124,${mv/100})`;
    orbY.style.background = `rgba(244,208,0,${yv/100})`;
    orbK.style.background = `rgba(20,18,16,${kv/100})`;

    cmykReadout.textContent = `C${cv} M${mv} Y${yv} K${kv}`;
  }
  [c,m,y,k].forEach(el => el.addEventListener('input', updateCMYK));
  updateCMYK();

  // ---- Converter ----
  const picker = document.getElementById('convPicker');
  const convRGBSwatch = document.getElementById('convRGBSwatch');
  const convCMYKSwatch = document.getElementById('convCMYKSwatch');
  const convRGBVals = document.getElementById('convRGBVals');
  const convCMYKVals = document.getElementById('convCMYKVals');

  function hexToRgb(hex){
    const n = parseInt(hex.slice(1),16);
    return [(n>>16)&255, (n>>8)&255, n&255];
  }

  function rgbToCmyk(rv,gv,bv){
    const rf=rv/255, gf=gv/255, bf=bv/255;
    const kf = 1 - Math.max(rf,gf,bf);
    if(kf === 1) return [0,0,0,100];
    const cf = (1-rf-kf)/(1-kf);
    const mf = (1-gf-kf)/(1-kf);
    const yf = (1-bf-kf)/(1-kf);
    return [Math.round(cf*100), Math.round(mf*100), Math.round(yf*100), Math.round(kf*100)];
  }

  function updateConverter(){
    const hex = picker.value;
    const [rv,gv,bv] = hexToRgb(hex);
    const [cf,mf,yf,kf] = rgbToCmyk(rv,gv,bv);
    convRGBSwatch.style.background = hex;
    convCMYKSwatch.style.background = hex;
    convRGBVals.textContent = `R${rv} G${gv} B${bv}`;
    convCMYKVals.textContent = `C${cf} M${mf} Y${yf} K${kf}`;
  }
  picker.addEventListener('input', updateConverter);
  updateConverter();

  // ---- helpers ----
  function hslToHex(h,s,l){
    h = ((h%360)+360)%360; s/=100; l/=100;
    const k = n => (n + h/30) % 12;
    const a = s * Math.min(l, 1-l);
    const f = n => l - a*Math.max(-1, Math.min(k(n)-3, Math.min(9-k(n),1)));
    const toH = x => Math.round(x*255).toString(16).padStart(2,'0');
    return '#' + toH(f(0)) + toH(f(8)) + toH(f(4));
  }
  const norm = h => ((h%360)+360)%360;

  // ---- WHEEL ----
  const wheelEl = document.getElementById('wheelEl');
  const wheelHue = document.getElementById('wheelHue');
  const wheelHueVal = document.getElementById('wheelHueVal');
  const wheelHex = document.getElementById('wheelHex');
  const relationBtns = document.querySelectorAll('#relationBtns button');
  const relationNote = document.getElementById('relationNote');
  const chips = document.getElementById('chips');

  let currentRel = 'complement';
  const relDefs = {
    complement: { offsets:[0,180], labels:['Base','Complementario'],
      note:'Opuestos directos en el círculo (180°). El contraste más fuerte posible entre dos matices.' },
    analog: { offsets:[-30,0,30], labels:['Análogo -30°','Base','Análogo +30°'],
      note:'Vecinos cercanos (±30°). Combinan sin fricción porque comparten pigmento subyacente.' },
    triad: { offsets:[0,120,240], labels:['Base','Triádico +120°','Triádico +240°'],
      note:'Tres matices a 120° exactos, formando un triángulo equilátero: contraste alto pero equilibrado.' },
    split: { offsets:[0,150,210], labels:['Base','Dividido +150°','Dividido +210°'],
      note:'La base más los dos vecinos de su complementario. Casi tanto contraste como el complementario puro, pero más suave — la raíz de los llamados colores "quebrados".' },
  };

  function drawWheelMarkers(baseHue){
    wheelEl.querySelectorAll('.wheel-marker').forEach(m => m.remove());
    chips.innerHTML = '';
    const def = relDefs[currentRel];
    const radiusPct = 39; // percent of wheel-wrap size
    def.offsets.forEach((off, i) => {
      const hue = norm(baseHue + off);
      const rad = hue * Math.PI/180;
      const x = 50 + radiusPct*Math.sin(rad);
      const y = 50 - radiusPct*Math.cos(rad);
      const hex = hslToHex(hue, 85, 55);
      const marker = document.createElement('div');
      marker.className = 'wheel-marker' + (i===0 ? ' base' : '');
      marker.style.left = x+'%';
      marker.style.top = y+'%';
      marker.style.background = hex;
      wheelEl.appendChild(marker);

      const chip = document.createElement('div');
      chip.className = 'chip';
      chip.innerHTML = `<span class="dot" style="background:${hex}"></span>
        <span class="chip-text"><span class="chip-label">${def.labels[i]}</span><span class="chip-hex">${hex.toUpperCase()} · ${Math.round(hue)}°</span></span>`;
      chips.appendChild(chip);
    });
    relationNote.textContent = def.note;
    const baseHex = hslToHex(baseHue,85,55);
    wheelHex.textContent = baseHex.toUpperCase();
  }

  wheelHue.addEventListener('input', () => {
    wheelHueVal.textContent = wheelHue.value + '°';
    drawWheelMarkers(+wheelHue.value);
  });

  relationBtns.forEach(btn => {
    btn.addEventListener('click', () => {
      relationBtns.forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      currentRel = btn.dataset.rel;
      drawWheelMarkers(+wheelHue.value);
    });
  });

  wheelEl.addEventListener('click', (e) => {
    const rect = wheelEl.getBoundingClientRect();
    const cx = rect.left + rect.width/2, cy = rect.top + rect.height/2;
    const dx = e.clientX - cx, dy = e.clientY - cy;
    let angle = Math.atan2(dx, -dy) * 180/Math.PI;
    angle = norm(angle);
    wheelHue.value = Math.round(angle);
    wheelHueVal.textContent = wheelHue.value + '°';
    drawWheelMarkers(+wheelHue.value);
  });

  drawWheelMarkers(0);

  // ---- HSL explorer ----
  const hueSlider = document.getElementById('hueSlider');
  const hueSwatch = document.getElementById('hueSwatch');
  const hueReadout = document.getElementById('hueReadout');
  function updateHueDemo(){
    const h = +hueSlider.value;
    hueSwatch.style.background = hslToHex(h,70,50);
    hueReadout.textContent = `hsl(${h}, 70%, 50%)`;
  }
  hueSlider.addEventListener('input', updateHueDemo);
  updateHueDemo();

  const satSlider = document.getElementById('satSlider');
  const satSwatch = document.getElementById('satSwatch');
  const satReadout = document.getElementById('satReadout');
  function updateSatDemo(){
    const s = +satSlider.value;
    satSwatch.style.background = hslToHex(220,s,50);
    satReadout.textContent = `hsl(220, ${s}%, 50%)`;
  }
  satSlider.addEventListener('input', updateSatDemo);
  satSlider.value = 70;
  updateSatDemo();

  const lumSlider = document.getElementById('lumSlider');
  const lumSwatch = document.getElementById('lumSwatch');
  const lumReadout = document.getElementById('lumReadout');
  function updateLumDemo(){
    const l = +lumSlider.value;
    lumSwatch.style.background = hslToHex(220,70,l);
    lumReadout.textContent = `hsl(220, 70%, ${l}%)`;
  }
  lumSlider.addEventListener('input', updateLumDemo);
  lumSlider.value = 50;
  updateLumDemo();

  // ---- Tint / tone / shade ----
  const mixHue = document.getElementById('mixHue');
  const mixHueVal = document.getElementById('mixHueVal');
  const tintSlider = document.getElementById('tintSlider');
  const toneSlider = document.getElementById('toneSlider');
  const shadeSlider = document.getElementById('shadeSlider');
  const tintBar = document.getElementById('tintBar');
  const toneBar = document.getElementById('toneBar');
  const shadeBar = document.getElementById('shadeBar');
  const tintMarker = document.getElementById('tintMarker');
  const toneMarker = document.getElementById('toneMarker');
  const shadeMarker = document.getElementById('shadeMarker');
  const tintVal = document.getElementById('tintVal');
  const toneVal = document.getElementById('toneVal');
  const shadeVal = document.getElementById('shadeVal');

  function updateMixes(){
    const h = +mixHue.value;
    mixHueVal.textContent = h + '°';
    const base = hslToHex(h,85,50);

    tintBar.style.background = `linear-gradient(90deg, ${base}, #ffffff)`;
    toneBar.style.background = `linear-gradient(90deg, ${base}, #808080)`;
    shadeBar.style.background = `linear-gradient(90deg, ${base}, #000000)`;

    tintMarker.style.left = tintSlider.value + '%';
    toneMarker.style.left = toneSlider.value + '%';
    shadeMarker.style.left = shadeSlider.value + '%';

    tintVal.textContent = tintSlider.value + '%';
    toneVal.textContent = toneSlider.value + '%';
    shadeVal.textContent = shadeSlider.value + '%';
  }
  [mixHue, tintSlider, toneSlider, shadeSlider].forEach(el => el.addEventListener('input', updateMixes));
  updateMixes();

  // ---- RYB paint mixer (Gossett & Chen cubic approximation) ----
  function cubicInt(t, A, B){ const w = t*t*(3-2*t); return A + w*(B-A); }

  function rybToRgb(iR, iY, iB){
    // red channel
    let x0 = cubicInt(iB, 1.0, 0.163);
    let x1 = cubicInt(iB, 1.0, 0.0);
    let x2 = cubicInt(iB, 1.0, 0.5);
    let x3 = cubicInt(iB, 1.0, 0.2);
    let y0 = cubicInt(iY, x0, x1);
    let y1 = cubicInt(iY, x2, x3);
    const r = cubicInt(iR, y0, y1);

    // green channel
    x0 = cubicInt(iB, 1.0, 0.373);
    x1 = cubicInt(iB, 1.0, 0.66);
    x2 = cubicInt(iB, 0.0, 0.0);
    x3 = cubicInt(iB, 0.5, 0.094);
    y0 = cubicInt(iY, x0, x1);
    y1 = cubicInt(iY, x2, x3);
    const g = cubicInt(iR, y0, y1);

    // blue channel
    x0 = cubicInt(iB, 1.0, 0.6);
    x1 = cubicInt(iB, 0.0, 0.2);
    x2 = cubicInt(iB, 0.0, 0.5);
    x3 = cubicInt(iB, 0.0, 0.0);
    y0 = cubicInt(iY, x0, x1);
    y1 = cubicInt(iY, x2, x3);
    const b = cubicInt(iR, y0, y1);

    return [Math.round(r*255), Math.round(g*255), Math.round(b*255)];
  }

  const ry_r = document.getElementById('ry_r'), ry_y = document.getElementById('ry_y'), ry_b = document.getElementById('ry_b');
  const ry_rVal = document.getElementById('ry_rVal'), ry_yVal = document.getElementById('ry_yVal'), ry_bVal = document.getElementById('ry_bVal');
  const rybStage = document.getElementById('rybStage');
  const rybReadout = document.getElementById('rybReadout');

  function updateRYB(){
    const rv = +ry_r.value, yv = +ry_y.value, bv = +ry_b.value;
    ry_rVal.textContent = rv+'%'; ry_yVal.textContent = yv+'%'; ry_bVal.textContent = bv+'%';
    const [R,G,B] = rybToRgb(rv/100, yv/100, bv/100);
    const hex = '#' + [R,G,B].map(n => n.toString(16).padStart(2,'0')).join('');
    rybStage.style.background = hex;
    rybReadout.textContent = hex.toUpperCase();
    rybReadout.style.background = 'rgba(0,0,0,0.55)';
    rybReadout.style.color = '#fff';
  }
  [ry_r, ry_y, ry_b].forEach(el => el.addEventListener('input', updateRYB));
  updateRYB();

  // ---- Warm / cool ----
  const wcHue = document.getElementById('wcHue');
  const wcHueVal = document.getElementById('wcHueVal');
  const wcWheel = document.getElementById('wcWheel');
  const wcMarker = document.getElementById('wcMarker');
  const wcTag = document.getElementById('wcTag');
  const wcHex = document.getElementById('wcHex');

  function isWarm(hue){
    const h = norm(hue);
    return !(h >= 75 && h <= 255);
  }

  function updateWarmCool(){
    const h = +wcHue.value;
    wcHueVal.textContent = h + '°';
    const rad = h * Math.PI/180;
    const radiusPct = 39;
    const x = 50 + radiusPct*Math.sin(rad);
    const y = 50 - radiusPct*Math.cos(rad);
    wcMarker.style.left = x+'%';
    wcMarker.style.top = y+'%';
    const hex = hslToHex(h, 85, 55);
    wcMarker.style.background = hex;
    wcHex.textContent = hex.toUpperCase();
    wcTag.textContent = isWarm(h) ? 'Cálido' : 'Frío';
  }
  wcHue.addEventListener('input', updateWarmCool);
  updateWarmCool();
</script>

</body>
</html>
