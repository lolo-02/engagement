<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Qays &amp; Linda — 26.9.2026</title>

<!-- Favicon: gold Q & L monogram on ivory -->
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%23FBF5EC'/%3E%3Ccircle cx='32' cy='32' r='26' fill='none' stroke='%23C6A45F' stroke-width='1.5'/%3E%3Ctext x='32' y='41' font-family='Georgia, serif' font-size='24' text-anchor='middle' fill='%234A3F35'%3EQ%26L%3C/text%3E%3C/svg%3E">

<!-- Social share preview -->
<meta property="og:title" content="Qays &amp; Linda — 26.9.2026">
<meta property="og:description" content="You are invited to the wedding celebration of Qays &amp; Linda.">
<meta property="og:type" content="website">
<meta name="twitter:card" content="summary">
<meta name="twitter:title" content="Qays &amp; Linda — 26.9.2026">
<meta name="twitter:description" content="You are invited to the wedding celebration of Qays &amp; Linda.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Tangerine:wght@400;700&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,400&family=EB+Garamond:ital@0;1&family=Aref+Ruqaa:wght@400;700&family=Lateef&family=Reem+Kufi:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --ivory:#FBF5EC;
    --beige:#F1E4D2;
    --gold:#C6A45F;
    --gold-soft:#D9BE8E;
    --lavender:#E7E0F0;
    --lavender-deep:#C9BEDD;
    --mauve:#AD8F92;
    --orchid:#C9A0C4;
    --ink:#4A3F35;
    --ink-soft:#7A6A5C;
  }

  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--ivory);
    color:var(--ink);
    overflow-x:hidden;
    -webkit-font-smoothing:antialiased;
  }

  .scroller{
    scroll-snap-type:y proximity;
    position:relative;
  }

  .scroller > section{
    position:relative;
    z-index:1;
  }

  section{
    scroll-snap-align:start;
    min-height:100svh;
    width:100%;
    position:relative;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:6vh 6vw;
    overflow:hidden;
  }

  /* -------- reveal animation -------- */
  .reveal{
    opacity:0;
    transform:translateY(18px);
    transition:opacity .6s ease, transform .6s ease;
  }
  .reveal.in{
    opacity:1;
    transform:translateY(0);
  }
  .reveal-delay-1{transition-delay:.06s;}
  .reveal-delay-2{transition-delay:.14s;}
  .reveal-delay-3{transition-delay:.22s;}
  .reveal-delay-4{transition-delay:.3s;}

  /* -------- typography -------- */
  .script{
    font-family:'Tangerine','Brush Script MT',cursive;
    font-weight:700;
    color:var(--ink);
    line-height:1;
  }
  .serif{
    font-family:'Cormorant Garamond','EB Garamond',serif;
  }
  .arabic-display{
    font-family:'Aref Ruqaa', serif;
  }
  .arabic-body{
    font-family:'Lateef', serif;
  }
  .arabic-label{
    font-family:'Reem Kufi', sans-serif;
  }

  .eyebrow{
    font-family:'EB Garamond',serif;
    font-style:italic;
    letter-spacing:.35em;
    text-transform:uppercase;
    font-size:.65rem;
    color:var(--ink-soft);
  }

  /* -------- ornaments -------- */
  .flourish{
    height:1px;
    background:linear-gradient(90deg, transparent, var(--gold) 20%, var(--gold) 80%, transparent);
  }
  .flourish-dot{
    width:6px;height:6px;border-radius:50%;
    background:var(--gold-soft);
    box-shadow:0 0 0 4px rgba(198,164,95,0.12);
  }

  .float-slow{
    animation:floaty 7s ease-in-out infinite;
  }
  .float-slow.d2{animation-delay:1.4s;}
  .float-slow.d3{animation-delay:2.6s;}
  @keyframes floaty{
    0%,100%{transform:translateY(0px);}
    50%{transform:translateY(-10px);}
  }

  /* soft ambient wash */
  .wash-lavender{
    background:
      radial-gradient(60% 50% at 50% 0%, var(--lavender) 0%, transparent 70%),
      radial-gradient(40% 32% at 82% 78%, rgba(201,160,196,0.16) 0%, transparent 70%);
  }
  .wash-beige{
    background-color:var(--beige);
    background-image:
      radial-gradient(50% 40% at 10% 10%, rgba(198,164,95,0.10) 0%, transparent 60%),
      radial-gradient(50% 40% at 90% 90%, rgba(173,143,146,0.10) 0%, transparent 60%),
      radial-gradient(38% 30% at 85% 15%, rgba(201,160,196,0.14) 0%, transparent 65%);
  }

  /* corner frame */
  .corner{
    position:absolute;
    width:34px;height:34px;
    border:1px solid var(--gold);
    opacity:.55;
  }
  .corner.tl{top:5vh;left:5vw;border-right:none;border-bottom:none;}
  .corner.tr{top:5vh;right:5vw;border-left:none;border-bottom:none;}
  .corner.bl{bottom:5vh;left:5vw;border-right:none;border-top:none;}
  .corner.br{bottom:5vh;right:5vw;border-left:none;border-top:none;}

  /* scroll cue */
  .scroll-cue{
    position:absolute;
    bottom:5vh;
    left:50%;
    transform:translateX(-50%);
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:8px;
  }
  .scroll-line{
    width:1px;
    height:34px;
    background:linear-gradient(to bottom, var(--gold), transparent);
    animation:pulse-line 2.4s ease-in-out infinite;
  }
  @keyframes pulse-line{
    0%,100%{opacity:.25; transform:scaleY(.7);}
    50%{opacity:1; transform:scaleY(1);}
  }

  /* monogram ring */
  .monogram{
    width:92px;height:92px;
    border-radius:50%;
    border:1px solid var(--gold);
    display:flex;align-items:center;justify-content:center;
    position:relative;
  }
  .monogram::before{
    content:'';
    position:absolute;
    inset:6px;
    border:1px solid rgba(198,164,95,0.35);
    border-radius:50%;
  }

  /* icon circle */
  .icon-ring{
    width:52px;height:52px;
    border-radius:50%;
    border:1px solid var(--gold);
    display:flex;align-items:center;justify-content:center;
    background:rgba(255,255,255,0.4);
  }

  .btn-gold{
    font-family:'EB Garamond',serif;
    letter-spacing:.18em;
    text-transform:uppercase;
    font-size:.8rem;
    color:var(--ink);
    background:linear-gradient(180deg, #F3E6C9, var(--gold-soft));
    border:1px solid var(--gold);
    padding:16px 42px;
    border-radius:999px;
    text-decoration:none;
    display:inline-block;
    transition:transform .5s ease, box-shadow .5s ease;
    box-shadow:0 6px 18px rgba(198,164,95,0.18);
  }
  .btn-gold:hover{
    transform:translateY(-2px);
    box-shadow:0 10px 26px rgba(198,164,95,0.28);
  }

  @media (min-width:768px){
    .stage{max-width:560px;}
  }
</style>
</head>
<body>

<div class="scroller">

  <!-- SECTION 1 — COVER -->
  <section class="wash-lavender">
    <div class="corner tl"></div><div class="corner tr"></div>
    <div class="corner bl"></div><div class="corner br"></div>

    <div class="stage reveal in" style="text-align:center; max-width:520px;">
      <p class="eyebrow reveal in reveal-delay-1" style="margin-bottom:22px;">Together with their families</p>

      <div class="flourish reveal in reveal-delay-1" style="width:80px;margin:0 auto 22px;"></div>

      <h1 class="script reveal in reveal-delay-2" style="font-size:clamp(4.2rem, 16vw, 7.5rem); margin:0; white-space:nowrap;">
        Qays &amp; Linda
      </h1>

      <div class="reveal in reveal-delay-3" style="margin-top:26px; display:flex; align-items:center; justify-content:center; gap:14px;">
        <span class="flourish-dot"></span>
        <p class="serif" style="font-size:1.05rem; letter-spacing:.25em; margin:0; color:var(--ink-soft);">26 &nbsp;·&nbsp; 09 &nbsp;·&nbsp; 2026</p>
        <span class="flourish-dot"></span>
      </div>

      <div class="flourish reveal in reveal-delay-3" style="width:80px;margin:26px auto 0;"></div>
    </div>

  </section>

  <!-- SECTION 2 — ARABIC INVITATION -->
  <section class="wash-beige" dir="rtl">
    <div class="stage reveal" style="text-align:center; max-width:600px;">

      <p class="arabic-display reveal reveal-delay-1" style="font-size:clamp(2rem,6.5vw,2.6rem); color:var(--gold); margin:0 0 26px;">
        بسم الله الرحمن الرحيم
      </p>

      <div class="flourish reveal reveal-delay-1" style="width:70px;margin:0 auto 26px;"></div>

      <p class="arabic-body reveal reveal-delay-2" style="font-size:clamp(1.6rem,5.2vw,2.1rem); line-height:2; margin:0 0 32px; color:var(--ink);">
        الحمد لله الذي بنعمته تتم الصالحات
      </p>

      <p class="arabic-label reveal reveal-delay-2" style="font-size:1.2rem; letter-spacing:.05em; margin:0 0 16px; color:var(--ink-soft);">
        يتشرف
      </p>

      <p class="arabic-body reveal reveal-delay-3" style="font-size:clamp(1.4rem,4.4vw,1.85rem); margin:0 0 24px; color:var(--ink); font-weight:600;">
        السيد عادل محمد و السيد مصطفى ظاظا
      </p>

      <p class="arabic-label reveal reveal-delay-3" style="font-size:1.25rem; letter-spacing:.03em; margin:0 0 32px; color:var(--ink-soft);">
        لحضور حفل عقد قران ولديهما
      </p>

      <div class="flourish reveal reveal-delay-3" style="width:70px;margin:0 auto 26px;"></div>

      <p class="serif reveal reveal-delay-4" style="font-size:1.1rem; letter-spacing:.15em; margin:0 0 12px; color:var(--mauve); direction:rtl;">
        المهندس &nbsp;&nbsp;&nbsp; المهندسة
      </p>

      <h2 class="arabic-display reveal reveal-delay-4" style="font-size:clamp(3.4rem,12.5vw,4.8rem); color:var(--ink); margin:0;">
        قيس &nbsp;و&nbsp; لندا
      </h2>

    </div>
  </section>

  <!-- SECTION 3 — EVENT DETAILS -->
  <section class="wash-lavender">
    <div class="stage reveal" style="text-align:center; max-width:420px; width:100%;">

      <p class="eyebrow reveal reveal-delay-1" style="margin-bottom:8px;">The Celebration</p>
      <div class="flourish reveal reveal-delay-1" style="width:60px;margin:0 auto 46px;"></div>

      <!-- Location -->
      <div class="reveal reveal-delay-1" style="display:flex; flex-direction:column; align-items:center; margin-bottom:44px;">
        <div class="icon-ring float-slow">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#C6A45F" stroke-width="1.3">
            <path d="M12 21s-7-6.2-7-11.5A7 7 0 0 1 12 2a7 7 0 0 1 7 7.5C19 14.8 12 21 12 21z"/>
            <circle cx="12" cy="9.5" r="2.4"/>
          </svg>
        </div>
        <p class="serif" style="font-size:1.35rem; font-weight:600; margin:16px 0 0; letter-spacing:.03em;">Rose Gold Hall</p>
      </div>

      <!-- Date -->
      <div class="reveal reveal-delay-2" style="display:flex; flex-direction:column; align-items:center; margin-bottom:44px;">
        <div class="icon-ring float-slow d2">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#C6A45F" stroke-width="1.3">
            <rect x="3.5" y="5" width="17" height="16" rx="2"/>
            <path d="M8 3v4M16 3v4M3.5 10h17"/>
          </svg>
        </div>
        <p class="serif" style="font-size:1.35rem; font-weight:600; margin:16px 0 0; letter-spacing:.03em;">26 — 09 — 2026</p>
      </div>

      <!-- Time -->
      <div class="reveal reveal-delay-3" style="display:flex; flex-direction:column; align-items:center;">
        <div class="icon-ring float-slow d3">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#C6A45F" stroke-width="1.3">
            <circle cx="12" cy="12" r="8.5"/>
            <path d="M12 7.5V12l3 2"/>
          </svg>
        </div>
        <p class="serif" style="font-size:1.35rem; font-weight:600; margin:16px 0 0; letter-spacing:.03em;">4:00 — 7:00 PM</p>
      </div>

    </div>
  </section>

  <!-- SECTION 4 — LOCATION -->
  <section class="wash-beige">
    <div class="corner tl"></div><div class="corner br"></div>
    <div class="stage reveal" style="text-align:center; max-width:420px;">

      <div class="monogram reveal reveal-delay-1" style="margin:0 auto 30px;">
        <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#C6A45F" stroke-width="1.3">
          <path d="M12 21s-7-6.2-7-11.5A7 7 0 0 1 12 2a7 7 0 0 1 7 7.5C19 14.8 12 21 12 21z"/>
          <circle cx="12" cy="9.5" r="2.4"/>
        </svg>
      </div>

      <p class="eyebrow reveal reveal-delay-1" style="margin-bottom:10px;">Please join us at</p>
      <h3 class="serif reveal reveal-delay-2" style="font-size:2.1rem; font-weight:400; margin:0 0 34px; letter-spacing:.02em;">Rose Gold Hall</h3>

      <a href="https://maps.app.goo.gl/cLZYX5nJQnGxSfAV8?g_st=ic" target="_blank" rel="noopener noreferrer" class="btn-gold reveal reveal-delay-3">
        View Location
      </a>

      <div class="flourish reveal reveal-delay-4" style="width:70px;margin:40px auto 0;"></div>
      <p class="script reveal reveal-delay-4" style="font-size:2.2rem; margin:14px 0 0; color:var(--mauve);">Qays &amp; Linda</p>
    </div>
  </section>

</div>

<script>
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){ e.target.classList.add('in'); }
    });
  }, { threshold: 0.2 });
  revealEls.forEach(el => io.observe(el));
</script>

</body>
</html>
