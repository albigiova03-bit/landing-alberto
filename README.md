# landing-alberto
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Entrata automatica settimanale</title>
  <meta name="description" content="Crea la tua entrata automatica settimanale e avvia il tuo business in soli 30 giorni.">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --blue:#007BFF;
      --blue-dark:#0062CC;
      --text:#0b1220;
      --muted:#5f6b7a;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:Poppins,system-ui,-apple-system,Segoe UI,Roboto,Arial;
      color:var(--text);
      background:#fff;
    }
    .wrap{max-width:980px;margin:0 auto;padding:28px 20px 64px}
    .topbar{
      width:100%;
      text-align:center;
      font-size:13px;
      padding:8px 10px;
      background:#eef4ff;
      color:#2b4cff;
    }
    h1{font-size:clamp(26px,4.5vw,40px);line-height:1.15;margin:10px 0 12px;text-align:center}
    h1 .accent{color:var(--blue)}
    .sub{max-width:780px;margin:0 auto 18px;text-align:center;color:var(--muted);font-size:14px}
    .sub b{color:#000}
    /* responsive video wrapper */
    .video-wrap{position:relative;width:100%;max-width:960px;margin:18px auto;border-radius:14px;overflow:hidden;box-shadow:0 18px 50px rgba(0,0,0,.15)}
    .video-wrap::before{content:"";display:block;padding-top:56.25%} /* 16:9 */
    .video-wrap iframe{position:absolute;inset:0;width:100%;height:100%;border:0}
    /* CTA + timer */
    .note{text-align:center;margin-top:18px;color:var(--muted);font-size:14px}
    .count{font-weight:700;letter-spacing:.5px;color:#111}
    .cta{
      margin:18px auto 0;
      width:min(560px,92%);
      text-align:center;
      opacity:0;transform:translateY(8px);
      pointer-events:none;
      transition:.35s ease;
    }
    .cta.show{opacity:1;transform:none;pointer-events:auto}
    .btn{
      display:inline-block;
      width:100%;
      border-radius:999px;
      padding:18px 26px;
      color:#fff;
      background:var(--blue);
      text-decoration:none;
      font-weight:700;
      box-shadow:0 10px 24px rgba(0,123,255,.35);
      transition:transform .15s ease, box-shadow .2s ease, background .2s ease
    }
    .btn:hover{background:var(--blue-dark);transform:translateY(-1px);box-shadow:0 14px 28px rgba(0,98,204,.4)}
    .btn-sub{display:block;margin-top:8px;font-size:12px;color:#fff;opacity:.65}
    .btn-wrap{position:relative;isolation:isolate}
    .shine{
      position:absolute;inset:0;top:-40%;height:70%;
      background:linear-gradient(to bottom,rgba(255,255,255,.22),rgba(255,255,255,0));
      border-radius:inherit;pointer-events:none
    }
    footer{margin-top:40px;text-align:center;color:#9aa3af;font-size:12px}
  </style>
</head>
<body>
  <div class="topbar">🎧 ATTIVA L’AUDIO DEL VIDEO</div>
  <div class="wrap">
    <p class="sub" style="margin-bottom:6px;color:#2b4cff;font-weight:600">Se non vuoi passare la vita ad aspettare lo stipendio</p>
    <h1>Crea la tua <span class="accent">entrata automatica</span> settimanale e avvia il tuo business in <span class="accent">soli 30 giorni</span></h1>
    <p class="sub">Guarda il video e scopri il Sistema che già <b>9.000 persone</b> stanno usando per cambiare la propria vita.</p>

    <!-- VIDEO -->
    <div class="video-wrap">
      <!-- YouTube embed “pulito” -->
      <iframe
        src="https://www.youtube.com/embed/k6vvn5PhMt0?rel=0&amp;modestbranding=1&amp;controls=1&amp;showinfo=0&amp;iv_load_policy=3&amp;fs=1"
        title="Video"
        allow="autoplay; encrypted-media"
        allowfullscreen></iframe>
    </div>

    <!-- Timer + CTA -->
    <p class="note">Il pulsante sarà visibile tra <span id="count" class="count">02:00</span>.</p>

    <div id="cta" class="cta" aria-hidden="true">
      <div class="btn-wrap">
        <a class="btn" href="https://wa.me/39XXXXXXXXXX?text=Ciao%20Alberto%2C%20voglio%20sbloccare%20la%20chiamata%20privata" target="_blank" rel="noopener">
          PRENOTA LA CHIAMATA CON ALBERTO
          <span class="btn-sub">PROCESSO SU SELEZIONE</span>
        </a>
        <div class="shine"></div>
      </div>
    </div>

    <footer>© 2025 – Alberto Giovannini</footer>
  </div>

  <script>
    // Countdown (120s) + reveal CTA
    const secondsTotal = 120; // <-- cambia qui
    const countEl = document.getElementById('count');
    const ctaEl = document.getElementById('cta');
    let s = secondsTotal;

    function fmt(n){
      const m = Math.floor(n/60);
      const r = n%60;
      return `${String(m).padStart(2,'0')}:${String(r).padStart(2,'0')}`;
    }
    countEl.textContent = fmt(s);

    const t = setInterval(()=>{
      s--;
      if(s <= 0){
        clearInterval(t);
        countEl.textContent = '00:00';
        ctaEl.classList.add('show');
        ctaEl.setAttribute('aria-hidden','false');
      }else{
        countEl.textContent = fmt(s);
      }
    },1000);
  </script>
</body>
</html>
