<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#17123f" />
  <title>Julvip Dent | Reto en vivo</title>
  <style>
    :root {
      --navy: #17123f;
      --purple: #5b22ba;
      --purple-light: #7d3cf2;
      --pink: #ec3c94;
      --blue: #1788d5;
      --yellow: #f4ae17;
      --green: #26a875;
      --ink: #17152b;
      --muted: #77748a;
      --card: #fff;
      --line: #e6e4f0;
      --shadow: 0 22px 48px rgba(14, 9, 45, .24);
    }

    * { box-sizing: border-box; }
    body {
      min-width: 320px;
      min-height: 100vh;
      margin: 0;
      color: var(--ink);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: var(--navy);
      background-image:
        radial-gradient(circle at 8% 15%, rgba(125, 60, 242, .67), transparent 27%),
        radial-gradient(circle at 91% 10%, rgba(236, 60, 148, .35), transparent 28%),
        linear-gradient(150deg, #17123f 0%, #201050 55%, #18133a 100%);
    }

    button, input { font: inherit; }
    button { -webkit-tap-highlight-color: transparent; }
    .hidden { display: none !important; }
    .app { width: min(100% - 28px, 980px); margin: 0 auto; padding: 26px 0 42px; }

    /* Marca */
    .masthead { display: flex; justify-content: space-between; align-items: center; min-height: 44px; margin-bottom: 22px; color: #fff; }
    .mini-brand { display: flex; align-items: center; gap: 9px; font-size: .92rem; font-weight: 800; letter-spacing: -.2px; }
    .mini-brand .mini-tooth { display: grid; place-items: center; width: 31px; height: 31px; color: var(--navy); background: #fff; border-radius: 9px; }
    .mini-tooth svg { width: 20px; height: 20px; }
    .admin-trigger { border: 1px solid rgba(255,255,255,.36); border-radius: 10px; padding: 8px 11px; color: #fff; background: rgba(255,255,255,.08); cursor: pointer; font-weight: 750; font-size: .8rem; }
    .admin-trigger:hover { background: rgba(255,255,255,.17); }

    /* Inicio: logo grande, sin introducción extensa */
    .join-screen { min-height: calc(100vh - 134px); display: grid; align-content: center; justify-items: center; padding: 20px 0 42px; }
    .hero-logo { display: grid; justify-items: center; gap: 15px; margin-bottom: 35px; color: #fff; }
    .tooth-box { display: grid; place-items: center; width: clamp(112px, 23vw, 154px); height: clamp(112px, 23vw, 154px); border-radius: 33px; color: #fff; background: linear-gradient(145deg, #8c50ff 0%, #5b22ba 56%, #42188d 100%); box-shadow: 0 19px 0 rgba(0,0,0,.13), 0 28px 46px rgba(0,0,0,.29); }
    .tooth-box svg { width: 70%; height: 70%; filter: drop-shadow(0 3px 1px rgba(0,0,0,.13)); }
    .hero-logo b { font-size: clamp(1.75rem, 5.5vw, 2.65rem); letter-spacing: -.85px; }
    .hero-logo span { font-size: .9rem; font-weight: 750; color: rgba(255,255,255,.75); letter-spacing: .09em; text-transform: uppercase; }

    .join-card { width: min(100%, 440px); padding: 26px; background: var(--card); border-radius: 22px; box-shadow: var(--shadow); }
    .join-card label { display: block; margin: 0 0 9px; font-size: .91rem; font-weight: 850; }
    .join-card input { width: 100%; height: 55px; padding: 0 15px; border: 2px solid #d9d6ea; border-radius: 12px; outline: none; color: var(--ink); font-size: 1.04rem; transition: .16s ease; }
    .join-card input:focus { border-color: var(--purple-light); box-shadow: 0 0 0 4px rgba(125,60,242,.16); }
    .rules { display: flex; justify-content: center; flex-wrap: wrap; gap: 8px 13px; margin: 17px 0 20px; color: #625e78; font-size: .76rem; font-weight: 700; }
    .rules span::before { content: "•"; margin-right: 5px; color: var(--purple-light); }
    .start { width: 100%; min-height: 55px; border: 0; border-radius: 12px; color: #fff; background: linear-gradient(135deg, #7b36f0, #5520b0); box-shadow: 0 7px 0 #3c157f, 0 12px 20px rgba(62,20,133,.25); cursor: pointer; font-weight: 900; font-size: 1rem; transition: transform .15s ease, box-shadow .15s ease; }
    .start:hover { transform: translateY(-2px); box-shadow: 0 9px 0 #3c157f, 0 15px 24px rgba(62,20,133,.3); }
    .start:active { transform: translateY(5px); box-shadow: 0 2px 0 #3c157f; }
    .local-note { margin: 20px 0 0; color: rgba(255,255,255,.63); text-align: center; line-height: 1.45; font-size: .73rem; }

    /* Ronda de preguntas */
    .game-screen { display: grid; gap: 16px; }
    .game-status { display: grid; grid-template-columns: 1fr auto 1fr; gap: 14px; align-items: center; color: #fff; }
    .question-count { font-size: .87rem; font-weight: 850; }
    .timer { display: flex; align-items: center; gap: 9px; color: var(--navy); background: #fff; border-radius: 999px; padding: 7px 13px 7px 9px; box-shadow: 0 5px 0 rgba(0,0,0,.13); font-weight: 900; }
    .timer-icon { display: grid; place-items: center; width: 25px; height: 25px; border-radius: 50%; color: #fff; background: var(--purple); font-size: .78rem; }
    .points { justify-self: end; padding: 9px 13px; border: 1px solid rgba(255,255,255,.3); border-radius: 999px; background: rgba(255,255,255,.12); font-size: .84rem; font-weight: 850; white-space: nowrap; }
    .time-track { height: 9px; border-radius: 30px; overflow: hidden; background: rgba(255,255,255,.23); }
    .time-fill { height: 100%; width: 100%; border-radius: 30px; background: linear-gradient(90deg, #fece36, #fff06c); box-shadow: 0 0 14px rgba(255,240,108,.65); transition: width 1s linear, background .2s ease; }
    .question-card { display: grid; place-items: center; min-height: clamp(138px, 23vw, 205px); padding: 28px 36px; border-radius: 20px; color: var(--ink); background: #fff; box-shadow: var(--shadow); text-align: center; }
    .question-card h1 { max-width: 800px; margin: 0; letter-spacing: -.6px; line-height: 1.18; font-size: clamp(1.4rem, 3vw, 2.1rem); }
    .answer-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 13px; }
    .answer {
      min-height: 108px; display: flex; align-items: center; gap: 17px; padding: 16px 20px; border: 0; border-radius: 15px; color: #fff; text-align: left; cursor: pointer; box-shadow: 0 7px 0 rgba(0,0,0,.22), 0 12px 18px rgba(0,0,0,.15); transition: transform .13s ease, filter .13s ease, box-shadow .13s ease;
    }
    .answer:hover:not(:disabled) { transform: translateY(-3px); filter: brightness(1.08); box-shadow: 0 10px 0 rgba(0,0,0,.2), 0 16px 22px rgba(0,0,0,.18); }
    .answer:active:not(:disabled) { transform: translateY(5px); box-shadow: 0 2px 0 rgba(0,0,0,.2); }
    .answer:disabled { cursor: default; }
    .answer:nth-child(1) { background: linear-gradient(145deg, #e94783, #c82868); }
    .answer:nth-child(2) { background: linear-gradient(145deg, #388ce4, #1671c8); }
    .answer:nth-child(3) { background: linear-gradient(145deg, #ecbb31, #d59413); }
    .answer:nth-child(4) { background: linear-gradient(145deg, #35b986, #178a63); }
    .answer.selected { outline: 5px solid #fff; outline-offset: -8px; }
    .answer.correct { filter: brightness(1.08); outline: 5px solid #fff; outline-offset: -8px; }
    .answer.wrong { opacity: .42; filter: grayscale(.35); }
    .shape { flex: 0 0 36px; width: 36px; height: 36px; display: grid; place-items: center; color: rgba(255,255,255,.96); line-height: 1; text-align: center; }
    .shape svg { width: 34px; height: 34px; display: block; filter: drop-shadow(0 2px 0 rgba(0,0,0,.12)); }
    .answer-text { font-size: clamp(.88rem, 1.65vw, 1.04rem); font-weight: 800; line-height: 1.28; }
    .round-message { min-height: 50px; display: flex; justify-content: center; align-items: center; gap: 12px; color: #fff; font-weight: 800; text-align: center; }
    .round-message .good { color: #93ffd0; }
    .round-message .bad { color: #ffc3cf; }
    .next { display: none; min-height: 44px; padding: 0 18px; margin-left: auto; border: 0; border-radius: 10px; color: var(--navy); background: #fff; cursor: pointer; font-weight: 900; }
    .next:hover { background: #f0eaff; }

    /* Resultado */
    .final-screen { min-height: calc(100vh - 132px); display: grid; place-items: center; }
    .final-card { width: min(100%, 570px); padding: 36px 28px; border-radius: 24px; background: #fff; box-shadow: var(--shadow); text-align: center; }
    .trophy { display: grid; place-items: center; width: 74px; height: 74px; margin: -70px auto 15px; border-radius: 20px; color: #fff; background: linear-gradient(145deg, #f7c53c, #d99809); box-shadow: 0 8px 0 #9b6700; font-size: 2.3rem; }
    .final-card h1 { margin: 0; color: var(--navy); font-size: clamp(1.75rem, 5vw, 2.4rem); letter-spacing: -.8px; }
    .final-card p { color: var(--muted); line-height: 1.5; }
    .score-total { margin: 21px auto 17px; font-size: clamp(2.45rem, 10vw, 4rem); line-height: .95; color: var(--purple); font-weight: 950; letter-spacing: -2px; }
    .score-total small { display: block; margin-top: 8px; color: #77748a; font-size: .85rem; letter-spacing: 0; }
    .result-actions { display: flex; justify-content: center; flex-wrap: wrap; gap: 10px; margin-top: 25px; }
    .result-actions button { min-height: 48px; border-radius: 11px; padding: 0 17px; cursor: pointer; font-weight: 900; }
    .again { border: 0; color: #fff; background: var(--purple); box-shadow: 0 5px 0 #401686; }
    .view-results { border: 2px solid #d9d4ea; color: var(--purple); background: #fff; }

    /* Resultados de demostración */
    .modal-layer { position: fixed; inset: 0; z-index: 5; display: grid; place-items: center; padding: 18px; background: rgba(8,5,30,.68); backdrop-filter: blur(4px); }
    .modal { width: min(100%, 680px); max-height: min(82vh, 680px); overflow: auto; padding: 25px; border-radius: 20px; background: #fff; box-shadow: 0 25px 70px rgba(0,0,0,.36); }
    .modal-header { display: flex; justify-content: space-between; gap: 15px; align-items: flex-start; }
    .modal-header h2 { margin: 0; color: var(--navy); font-size: 1.48rem; }
    .modal-header p { margin: 6px 0 0; color: var(--muted); font-size: .83rem; }
    .close { width: 37px; height: 37px; border: 1px solid #dcd9e7; border-radius: 10px; color: var(--navy); background: #fff; cursor: pointer; font-size: 1.3rem; }
    table { width: 100%; margin-top: 20px; border-collapse: collapse; font-size: .87rem; }
    th { color: #77748a; background: #f2f0f8; font-size: .72rem; letter-spacing: .05em; text-align: left; text-transform: uppercase; }
    th, td { padding: 12px 9px; border-bottom: 1px solid #eceaf2; }
    td:nth-child(2), td:nth-child(3) { font-weight: 800; white-space: nowrap; }
    .empty { margin-top: 20px; padding: 26px; border: 1px dashed #c8c1db; border-radius: 13px; color: var(--muted); text-align: center; }
    .demo-label { display: inline-block; margin-top: 17px; padding: 6px 9px; border-radius: 99px; color: #7a5700; background: #fff3c7; font-size: .71rem; font-weight: 900; letter-spacing: .03em; }

    /* Paleta original de Julvip Dent: azul petróleo y turquesa. */
    :root {
      --navy: #173247;
      --purple: #0c6d8f;
      --purple-light: #25b6bf;
      --pink: #b73845;
      --blue: #168fa3;
      --yellow: #76cbd2;
      --green: #16784f;
      --ink: #173247;
      --muted: #627586;
      --line: #d8e7ed;
      --shadow: 0 20px 50px rgba(19, 65, 85, .14);
    }
    body {
      background:
        radial-gradient(circle at 85% 12%, rgba(37, 182, 191, .22) 0 8%, transparent 29%),
        radial-gradient(circle at 8% 88%, rgba(12, 109, 143, .12) 0 12%, transparent 34%),
        #f3f9fa;
    }
    .masthead { color: var(--brand-dark, #074f6b); }
    .mini-brand { color: var(--brand-dark, #074f6b); }
    .mini-brand .mini-tooth { color: #fff; background: linear-gradient(135deg, #0c6d8f, #25b6bf); box-shadow: 0 7px 15px rgba(12,109,143,.2); }
    .admin-trigger { color: #074f6b; border-color: #b9dbe2; background: #fff; }
    .admin-trigger:hover { background: #eaf8fa; }
    .hero-logo { color: #14384d; }
    .hero-logo span { color: #627586; }
    .tooth-box { background: linear-gradient(145deg, #25b6bf 0%, #0c6d8f 60%, #074f6b 100%); box-shadow: 0 16px 0 rgba(7,79,107,.12), 0 25px 42px rgba(12,109,143,.2); }
    .join-card { border: 1px solid #d8e7ed; box-shadow: var(--shadow); }
    .join-card input:focus { border-color: #25b6bf; box-shadow: 0 0 0 4px rgba(37,182,191,.16); }
    .rules span::before { color: #25b6bf; }
    .start { background: linear-gradient(135deg, #0c6d8f, #074f6b); box-shadow: 0 7px 0 #063d52, 0 12px 20px rgba(7,79,107,.22); }
    .start:hover { box-shadow: 0 9px 0 #063d52, 0 15px 24px rgba(7,79,107,.27); }
    .start:active { box-shadow: 0 2px 0 #063d52; }
    .local-note { color: #627586; }
    .game-status { color: #074f6b; }
    .timer { color: #074f6b; border: 1px solid #d8e7ed; box-shadow: 0 4px 0 rgba(7,79,107,.1); }
    .timer-icon { background: #0c6d8f; }
    .points { color: #074f6b; border-color: #b9dbe2; background: #eaf8fa; }
    .time-track { background: #dceef1; }
    .time-fill { background: linear-gradient(90deg, #0c6d8f, #25b6bf); box-shadow: 0 0 13px rgba(37,182,191,.45); }
    .question-card { border: 1px solid #d8e7ed; }
    .answer:nth-child(1) { background: linear-gradient(145deg, #1594aa, #0c6d8f); }
    .answer:nth-child(2) { background: linear-gradient(145deg, #25b6bf, #168fa3); }
    .answer:nth-child(3) { background: linear-gradient(145deg, #0c7891, #075b75); }
    .answer:nth-child(4) { background: linear-gradient(145deg, #4abec1, #218c98); }
    .round-message { color: #173247; }
    .round-message .good { color: #16784f; }
    .round-message .bad { color: #b73845; }
    .next { color: #fff; background: #0c6d8f; }
    .next:hover { background: #074f6b; }
    .final-card { border: 1px solid #d8e7ed; }
    .trophy { background: linear-gradient(145deg, #25b6bf, #0c6d8f); box-shadow: 0 8px 0 #074f6b; }
    .score-total { color: #0c6d8f; }
    .again { background: #0c6d8f; box-shadow: 0 5px 0 #074f6b; }
    .view-results { border-color: #b9dbe2; color: #074f6b; }
    .modal-header h2 { color: #074f6b; }
    .close { color: #074f6b; border-color: #d8e7ed; }
    th { color: #627586; background: #eaf8fa; }

    /* Controles locales del perfil administrador y podio entre rondas. */
    .admin-mode-badge { display: none; margin-left: 8px; padding: 4px 7px; border-radius: 999px; color: #fff; background: #0c6d8f; font-size: .62rem; font-weight: 900; letter-spacing: .04em; text-transform: uppercase; }
    .admin-mode-badge.visible { display: inline-block; }
    .podium-screen { min-height: calc(100vh - 132px); display: grid; place-items: center; }
    .podium-card { width: min(100%, 760px); padding: 30px; border: 1px solid #d8e7ed; border-radius: 24px; background: #fff; box-shadow: var(--shadow); text-align: center; }
    .podium-card h1 { margin: 0; color: #14384d; font-size: clamp(1.75rem, 5vw, 2.5rem); letter-spacing: -.75px; }
    .podium-card > p { margin: 8px 0 26px; color: #627586; }
    .podium-grid { display: grid; grid-template-columns: repeat(3, 1fr); align-items: end; gap: 12px; min-height: 240px; }
    .podium-place { display: grid; align-content: end; min-width: 0; }
    .podium-place:nth-child(1) { order: 2; }
    .podium-place:nth-child(2) { order: 1; }
    .podium-place:nth-child(3) { order: 3; }
    .podium-medal { display: grid; place-items: center; width: 44px; height: 44px; margin: 0 auto 8px; border-radius: 50%; color: #fff; background: #0c6d8f; font-weight: 950; box-shadow: 0 5px 0 #074f6b; }
    .podium-place:nth-child(2) .podium-medal { background: #4c9aa5; box-shadow: 0 5px 0 #286d77; }
    .podium-place:nth-child(3) .podium-medal { background: #29aeb5; box-shadow: 0 5px 0 #157b83; }
    .podium-name { overflow: hidden; margin-bottom: 7px; color: #173247; font-weight: 900; text-overflow: ellipsis; white-space: nowrap; }
    .podium-points { margin-bottom: 8px; color: #627586; font-size: .8rem; font-weight: 750; }
    .podium-step { min-height: 83px; padding: 12px 7px; border-radius: 12px 12px 0 0; color: #fff; background: linear-gradient(145deg, #0c6d8f, #074f6b); font-weight: 900; }
    .podium-place:nth-child(1) .podium-step { min-height: 138px; padding-top: 20px; background: linear-gradient(145deg, #25b6bf, #0c6d8f); }
    .podium-place:nth-child(3) .podium-step { min-height: 62px; background: linear-gradient(145deg, #49bec3, #218a98); }
    .podium-wait { margin: 27px 0 0; color: #0c6d8f; font-size: .85rem; font-weight: 850; }
    .admin-panel { width: min(100%, 560px); padding: 26px; border-radius: 20px; background: #fff; box-shadow: 0 25px 70px rgba(0,0,0,.36); }
    .admin-panel h2 { margin: 0; color: #074f6b; font-size: 1.45rem; }
    .admin-panel p { color: #627586; line-height: 1.5; font-size: .87rem; }
    .admin-status { margin: 20px 0; padding: 12px 13px; border-left: 4px solid #25b6bf; border-radius: 0 10px 10px 0; color: #173247; background: #eaf8fa; font-size: .86rem; font-weight: 750; }
    .admin-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .admin-actions button { min-height: 47px; border-radius: 11px; cursor: pointer; font-weight: 900; }
    .admin-next { border: 0; color: #fff; background: #0c6d8f; box-shadow: 0 4px 0 #074f6b; }
    .admin-next:disabled { cursor: not-allowed; opacity: .46; box-shadow: none; }
    .admin-podium { border: 1px solid #b9dbe2; color: #074f6b; background: #fff; }
    .admin-note { margin: 17px 0 0 !important; color: #627586; font-size: .74rem !important; }

    @media (max-width: 600px) {
      .app { width: min(100% - 20px, 980px); padding-top: 16px; }
      .masthead { margin-bottom: 14px; }
      .question-card { min-height: 145px; padding: 24px 18px; }
      .answer-grid { gap: 9px; }
      .answer { min-height: 91px; gap: 9px; padding: 12px 11px; border-radius: 11px; }
      .shape { flex-basis: 25px; width: 25px; height: 25px; }
      .shape svg { width: 25px; height: 25px; }
      .answer-text { font-size: .82rem; }
      .game-status { gap: 7px; }
      .points { padding: 8px 9px; font-size: .74rem; }
      .question-count { font-size: .78rem; }
      .timer { padding-right: 10px; }
      .final-card { padding: 35px 18px 28px; }
      .trophy { margin-top: -66px; }
    }
  </style>
</head>
<body>
  <main class="app">
    <header class="masthead">
      <div class="mini-brand" aria-label="Julvip Dent">
        <span class="mini-tooth" aria-hidden="true">
          <svg viewBox="0 0 64 64" fill="currentColor"><path d="M17.2 7.3c-5.9.6-10.6 5.8-10.6 12.4 0 5.4 2.5 8.8 4.6 12.1 1.8 2.9 2.9 6.2 3.9 10.8 1.2 5.6 2.9 11.3 7.1 11.3 3.4 0 4.7-3.5 5.4-7.2l1.1-5.4c.4-1.9 1.4-2.8 3.3-2.8s2.9.9 3.3 2.8l1.1 5.4c.8 3.7 2 7.2 5.4 7.2 4.2 0 5.9-5.7 7.1-11.3 1-4.6 2.1-7.9 3.9-10.8 2.1-3.3 4.6-6.7 4.6-12.1 0-6.6-4.7-11.8-10.6-12.4-4.6-.5-7.1 1.1-10.8 2.3-2.3.8-4.1.8-6.4 0-3.7-1.2-6.2-2.8-10.8-2.3Z"/></svg>
        </span>
        Julvip Dent
      </div>
      <div style="display:flex; align-items:center; gap:8px;">
        <span class="admin-mode-badge" id="adminModeBadge">Admin activo</span>
        <button class="admin-trigger" id="openResults" type="button">Resultados</button>
        <button class="admin-trigger" id="openAdmin" type="button">Administrador</button>
      </div>
    </header>

    <section class="join-screen" id="joinScreen">
      <div class="hero-logo" aria-label="Reto Julvip Dent">
        <div class="tooth-box" aria-hidden="true">
          <svg viewBox="0 0 64 64" fill="currentColor"><path d="M17.2 7.3c-5.9.6-10.6 5.8-10.6 12.4 0 5.4 2.5 8.8 4.6 12.1 1.8 2.9 2.9 6.2 3.9 10.8 1.2 5.6 2.9 11.3 7.1 11.3 3.4 0 4.7-3.5 5.4-7.2l1.1-5.4c.4-1.9 1.4-2.8 3.3-2.8s2.9.9 3.3 2.8l1.1 5.4c.8 3.7 2 7.2 5.4 7.2 4.2 0 5.9-5.7 7.1-11.3 1-4.6 2.1-7.9 3.9-10.8 2.1-3.3 4.6-6.7 4.6-12.1 0-6.6-4.7-11.8-10.6-12.4-4.6-.5-7.1 1.1-10.8 2.3-2.3.8-4.1.8-6.4 0-3.7-1.2-6.2-2.8-10.8-2.3Z"/></svg>
        </div>
        <b>Julvip Dent</b>
        <span>Reto en vivo</span>
      </div>

      <div class="join-card">
        <label for="playerName">Escribe tu nombre para jugar</label>
        <input id="playerName" maxlength="50" autocomplete="name" placeholder="Tu nombre" />
        <div class="rules" aria-label="Reglas del juego">
          <span>20 segundos por pregunta</span>
          <span>Más rapidez, más puntos</span>
          <span>Una respuesta por ronda</span>
        </div>
        <button class="start" id="startButton" type="button">¡Empezar!</button>
      </div>
      <p class="local-note">Demo: los resultados se guardan únicamente en este dispositivo.</p>
    </section>

    <section class="game-screen hidden" id="gameScreen" aria-live="polite">
      <div class="game-status">
        <span class="question-count" id="questionCount">1 / 12</span>
        <div class="timer" aria-label="Tiempo restante"><span class="timer-icon">◷</span><span id="timerValue">20</span></div>
        <span class="points" id="pointsValue">0 puntos</span>
      </div>
      <div class="time-track" aria-hidden="true"><div class="time-fill" id="timeFill"></div></div>
      <div class="question-card"><h1 id="questionText"></h1></div>
      <div class="answer-grid" id="answerGrid" role="group" aria-label="Respuestas"></div>
      <div class="round-message" id="roundMessage"></div>
      <button class="next" id="nextButton" type="button">Siguiente →</button>
    </section>

    <section class="podium-screen hidden" id="podiumScreen" aria-live="polite">
      <article class="podium-card">
        <h1>Podio provisional</h1>
        <p>Así van las posiciones después de esta ronda.</p>
        <div class="podium-grid" id="podiumGrid"></div>
        <p class="podium-wait">Esperando a que el administrador continúe…</p>
      </article>
    </section>

    <section class="final-screen hidden" id="finalScreen">
      <article class="final-card">
        <div class="trophy" aria-hidden="true">★</div>
        <h1 id="finalTitle">¡Buen juego!</h1>
        <p id="finalSummary"></p>
        <div class="score-total" id="finalPoints">0<small>puntos</small></div>
        <div class="result-actions">
          <button class="again" id="playAgain" type="button">Jugar otra vez</button>
          <button class="view-results" id="finalResults" type="button">Ver resultados</button>
        </div>
      </article>
    </section>
  </main>

  <div class="modal-layer hidden" id="resultsModal" role="dialog" aria-modal="true" aria-labelledby="resultsTitle">
    <section class="modal">
      <div class="modal-header">
        <div>
          <h2 id="resultsTitle">Tabla de resultados</h2>
          <p>Vista de demostración en este dispositivo.</p>
        </div>
        <button class="close" id="closeResults" type="button" aria-label="Cerrar">×</button>
      </div>
      <div id="resultsContent"></div>
      <span class="demo-label">DEMO LOCAL · SIN BASE DE DATOS</span>
    </section>
  </div>

  <div class="modal-layer hidden" id="adminModal" role="dialog" aria-modal="true" aria-labelledby="adminTitle">
    <section class="admin-panel">
      <div class="modal-header">
        <div>
          <h2 id="adminTitle">Perfil administrador</h2>
          <p>Controla el ritmo del juego y decide cuándo avanza la siguiente pregunta.</p>
        </div>
        <button class="close" id="closeAdmin" type="button" aria-label="Cerrar">×</button>
      </div>
      <div class="admin-status" id="adminStatus">Activa el modo administrador para controlar las rondas.</div>
      <div class="admin-actions">
        <button class="admin-podium" id="showPodium" type="button" disabled>Mostrar podio</button>
        <button class="admin-next" id="adminNext" type="button" disabled>Pasar pregunta</button>
      </div>
      <p class="admin-note">Demo local: en la publicación final, este perfil debe protegerse con inicio de sesión y sincronizarse con los jugadores conectados.</p>
    </section>
  </div>

  <script src="vendor/gsap.min.js"></script>
  <script src="vendor/canvas-confetti.min.js"></script>
  <script>
    const TIME_PER_QUESTION = 20;
    const questionBank = [
      { question: "¿En qué fecha nació JULVIP DENT Ltda.?", answers: ["31 de marzo de 1973", "31 de marzo de 1993", "1 de enero de 1995", "15 de agosto de 2000"], correct: 1 },
      { question: "¿Cuál fue el propósito inicial con el que nació JULVIP DENT Ltda. en 1993?", answers: ["Comercializar productos odontológicos en todas las ciudades principales de Colombia.", "Comercializar únicamente sistemas de blanqueamiento e higiene oral en Bogotá.", "Comercializar productos para odontología en el sector norte de Bogotá.", "Representar de manera exclusiva marcas internacionales de odontología en todo el país."], correct: 2 },
      { question: "De acuerdo con la misión de JULVIP DENT, ¿cuál es la forma en que busca aportar al crecimiento y desarrollo del país?", answers: ["Ofreciendo exclusivamente equipos odontológicos de marcas internacionales.", "Brindando soluciones innovadoras e integrales mediante productos de calidad, capacitación permanente y servicio.", "Ampliando su red de distribuidores en las principales ciudades de Colombia.", "Prestando atención odontológica directa a pacientes y clínicas."], correct: 1 },
      { question: "¿Cuál de los siguientes sí es un valor corporativo de JULVIP DENT?", answers: ["Competencia", "Honestidad", "Exclusividad", "Velocidad"], correct: 1 },
      { question: "¿Cuántas marcas maneja actualmente Julvip Dent?", answers: ["6 marcas", "8 marcas", "9 marcas", "12 marcas"], correct: 2 },
      { question: "¿Cómo está conformado actualmente el equipo comercial de Julvip Dent a nivel nacional?", answers: ["5 asesores y 2 directores regionales", "9 asesores y 2 directores regionales", "11 asesores y 1 director regional", "9 asesores y 3 directores regionales"], correct: 1 },
      { question: "¿Cuál es el planeta más cercano al Sol?", answers: ["Venus", "Mercurio", "Marte", "Tierra"], correct: 1 },
      { question: "¿Quién escribió la novela Cien años de soledad?", answers: ["Mario Vargas Llosa", "Pablo Neruda", "Gabriel García Márquez", "Jorge Luis Borges"], correct: 2 },
      { question: "¿Cuál es el océano más extenso del planeta?", answers: ["Océano Atlántico", "Océano Índico", "Océano Ártico", "Océano Pacífico"], correct: 3 },
      { question: "¿Qué elemento químico tiene el símbolo Au?", answers: ["Plata", "Aluminio", "Oro", "Cobre"], correct: 2 },
      { question: "¿En qué país se encuentran las pirámides de Giza?", answers: ["Grecia", "Egipto", "Italia", "México"], correct: 1 },
      { question: "¿Cuál de los siguientes animales es un mamífero?", answers: ["Tiburón", "Pingüino", "Delfín", "Cocodrilo"], correct: 2 }
    ];

    // Se alternan los temas sin mostrarlos en pantalla.
    const questions = [questionBank[0], questionBank[6], questionBank[1], questionBank[7], questionBank[2], questionBank[8], questionBank[3], questionBank[9], questionBank[4], questionBank[10], questionBank[5], questionBank[11]];
    const dentalIcons = [
      `<svg viewBox="0 0 64 64" fill="currentColor" aria-hidden="true"><path d="M17.2 7.3c-5.9.6-10.6 5.8-10.6 12.4 0 5.4 2.5 8.8 4.6 12.1 1.8 2.9 2.9 6.2 3.9 10.8 1.2 5.6 2.9 11.3 7.1 11.3 3.4 0 4.7-3.5 5.4-7.2l1.1-5.4c.4-1.9 1.4-2.8 3.3-2.8s2.9.9 3.3 2.8l1.1 5.4c.8 3.7 2 7.2 5.4 7.2 4.2 0 5.9-5.7 7.1-11.3 1-4.6 2.1-7.9 3.9-10.8 2.1-3.3 4.6-6.7 4.6-12.1 0-6.6-4.7-11.8-10.6-12.4-4.6-.5-7.1 1.1-10.8 2.3-2.3.8-4.1.8-6.4 0-3.7-1.2-6.2-2.8-10.8-2.3Z"/></svg>`,
      `<svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m13 51 29-29"/><path d="m38 14 12 12"/><path d="m43 9 12 12"/><path d="M10 54c3 3 7 2 10-1l2-2-8-8-2 2c-3 3-4 7-2 9Z"/><path d="m31 25 8 8"/></svg>`,
      `<svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="44" cy="18" r="11"/><path d="m36 26-22 22"/><path d="m10 52 4 4 8-8-4-4Z"/><path d="m38 14 12 8"/></svg>`,
      `<svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 31c3 13 12 20 20 20s17-7 20-20c-6 4-13 6-20 6s-14-2-20-6Z"/><path d="M22 37v8M32 38v10M42 37v8"/><path d="M51 10v10M46 15h10"/></svg>`
    ];
    const $ = (selector) => document.querySelector(selector);
    const canAnimate = typeof window.gsap !== "undefined" && !window.matchMedia("(prefers-reduced-motion: reduce)").matches;

    // Animaciones GSAP: entrada de la portada, tarjetas de pregunta y retroalimentación.
    function animateJoin() {
      if (!canAnimate) return;
      gsap.timeline({ defaults: { ease: "power3.out" } })
        .from(".masthead", { autoAlpha: 0, y: -16, duration: .42 })
        .from(".tooth-box", { autoAlpha: 0, scale: .64, rotate: -10, duration: .58, ease: "back.out(1.7)" }, "-=.16")
        .from(".hero-logo b, .hero-logo span", { autoAlpha: 0, y: 14, duration: .4, stagger: .1 }, "-=.28")
        .from(".join-card", { autoAlpha: 0, y: 28, scale: .97, duration: .5 }, "-=.18")
        .from(".local-note", { autoAlpha: 0, y: 8, duration: .35 }, "-=.16");
    }

    function animateQuestionCards() {
      if (!canAnimate) return;
      const answerCards = answerGrid.querySelectorAll(".answer");
      gsap.killTweensOf([".question-card", ".answer", ".game-status", ".time-track"]);
      gsap.timeline({ defaults: { ease: "power3.out" } })
        .fromTo(".game-status, .time-track", { autoAlpha: 0, y: -10 }, { autoAlpha: 1, y: 0, duration: .28, stagger: .05 })
        .fromTo(".question-card", { autoAlpha: 0, y: 25, scale: .985 }, { autoAlpha: 1, y: 0, scale: 1, duration: .43 }, "-=.05")
        .fromTo(answerCards, { autoAlpha: 0, y: 32, scale: .96 }, { autoAlpha: 1, y: 0, scale: 1, duration: .38, stagger: .09 }, "-=.18");
    }

    function animateAnswerChoice(chosenCard) {
      if (!canAnimate) return;
      const visibleCards = [...answerGrid.querySelectorAll(".answer")];
      const otherCards = visibleCards.filter(card => card !== chosenCard);
      const animation = gsap.timeline({ defaults: { ease: "power2.out" } });
      if (chosenCard) animation.to(chosenCard, { scale: 1.045, duration: .14, yoyo: true, repeat: 1 });
      animation.to(otherCards, { opacity: .5, scale: .975, duration: .2, stagger: .035 }, chosenCard ? "<" : 0)
        .fromTo("#roundMessage", { autoAlpha: 0, y: 10 }, { autoAlpha: 1, y: 0, duration: .28 }, "-=.04")
        .fromTo("#nextButton", { autoAlpha: 0, x: -8 }, { autoAlpha: 1, x: 0, duration: .25 }, "-=.12");
    }

    function celebrateCorrectAnswer() {
      if (typeof window.confetti !== "function") return;
      const settings = {
        colors: ["#0c6d8f", "#25b6bf", "#76cbd2", "#eaf8fa", "#16784f"],
        startVelocity: 32,
        spread: 80,
        ticks: 180,
        scalar: .95,
        origin: { x: .5, y: .72 },
        disableForReducedMotion: true,
        zIndex: 1000
      };
      confetti({ ...settings, particleCount: 65 });
      setTimeout(() => confetti({ ...settings, particleCount: 38, spread: 115, startVelocity: 24 }), 115);
    }

    function animateFinalCard() {
      if (!canAnimate) return;
      gsap.timeline({ defaults: { ease: "power3.out" } })
        .from(".final-card", { autoAlpha: 0, y: 30, scale: .96, duration: .45 })
        .from(".trophy", { scale: .35, rotate: -16, duration: .52, ease: "back.out(1.8)" }, "-=.18")
        .from(".final-card h1, .final-card p, .score-total, .result-actions", { autoAlpha: 0, y: 13, duration: .34, stagger: .08 }, "-=.24");
    }

    function animatePodium() {
      if (!canAnimate) return;
      gsap.timeline({ defaults: { ease: "power3.out" } })
        .from(".podium-card", { autoAlpha: 0, y: 28, scale: .97, duration: .42 })
        .from(".podium-place", { autoAlpha: 0, y: 32, duration: .42, stagger: .12, ease: "back.out(1.35)" }, "-=.16")
        .from(".podium-wait", { autoAlpha: 0, duration: .28 }, "-=.12");
    }

    let current = 0;
    let points = 0;
    let correctAnswers = 0;
    let playerName = "";
    let timeLeft = TIME_PER_QUESTION;
    let answered = false;
    let roundFinished = false;
    let podiumShown = false;
    let adminMode = false;
    let timerId = null;
    let podiumTimeout = null;

    const joinScreen = $("#joinScreen");
    const gameScreen = $("#gameScreen");
    const podiumScreen = $("#podiumScreen");
    const finalScreen = $("#finalScreen");
    const podiumGrid = $("#podiumGrid");
    const adminModal = $("#adminModal");
    const adminStatus = $("#adminStatus");
    const adminNext = $("#adminNext");
    const showPodiumButton = $("#showPodium");
    const adminModeBadge = $("#adminModeBadge");
    const nameInput = $("#playerName");
    const questionCount = $("#questionCount");
    const timerValue = $("#timerValue");
    const timeFill = $("#timeFill");
    const pointsValue = $("#pointsValue");
    const questionText = $("#questionText");
    const answerGrid = $("#answerGrid");
    const roundMessage = $("#roundMessage");
    const nextButton = $("#nextButton");

    function startGame() {
      const enteredName = nameInput.value.trim();
      if (!enteredName) {
        nameInput.focus();
        nameInput.placeholder = "Escribe tu nombre para continuar";
        nameInput.style.borderColor = "#e94783";
        return;
      }
      playerName = enteredName;
      current = 0;
      points = 0;
      correctAnswers = 0;
      roundFinished = false;
      podiumShown = false;
      clearTimeout(podiumTimeout);
      joinScreen.classList.add("hidden");
      finalScreen.classList.add("hidden");
      podiumScreen.classList.add("hidden");
      gameScreen.classList.remove("hidden");
      updateAdminPanel();
      renderQuestion();
    }

    function renderQuestion() {
      clearInterval(timerId);
      clearTimeout(podiumTimeout);
      answered = false;
      roundFinished = false;
      podiumShown = false;
      timeLeft = TIME_PER_QUESTION;
      updateAdminPanel();
      const item = questions[current];
      questionCount.textContent = `${current + 1} / ${questions.length}`;
      pointsValue.textContent = `${points.toLocaleString("es-CO")} puntos`;
      questionText.textContent = item.question;
      roundMessage.innerHTML = "";
      nextButton.style.display = "none";
      updateTimer();
      answerGrid.innerHTML = "";

      item.answers.forEach((answer, index) => {
        const button = document.createElement("button");
        button.type = "button";
        button.className = "answer";
        button.innerHTML = `<span class="shape" aria-hidden="true">${dentalIcons[index]}</span><span class="answer-text"></span>`;
        button.querySelector(".answer-text").textContent = answer;
        button.addEventListener("click", () => chooseAnswer(index));
        answerGrid.appendChild(button);
      });
      animateQuestionCards();
      startTimer();
    }

    function startTimer() {
      timerId = setInterval(() => {
        timeLeft -= 1;
        updateTimer();
        if (timeLeft <= 0) {
          clearInterval(timerId);
          chooseAnswer(null, true);
        }
      }, 1000);
    }

    function updateTimer() {
      timerValue.textContent = timeLeft;
      timeFill.style.width = `${Math.max(0, timeLeft / TIME_PER_QUESTION * 100)}%`;
      timeFill.style.background = timeLeft <= 5 ? "linear-gradient(90deg,#074f6b,#0c6d8f)" : "linear-gradient(90deg,#0c6d8f,#25b6bf)";
    }

    function chooseAnswer(choice, timedOut = false) {
      if (answered) return;
      answered = true;
      clearInterval(timerId);
      const item = questions[current];
      const options = [...answerGrid.querySelectorAll(".answer")];
      const wasCorrect = choice === item.correct;

      options.forEach((button, index) => {
        button.disabled = true;
        if (index === item.correct) button.classList.add("correct");
        if (choice === index && !wasCorrect) button.classList.add("wrong", "selected");
        if (choice === index && wasCorrect) button.classList.add("selected");
      });

      if (wasCorrect) {
        // Estilo de trivia en vivo: una respuesta acertada vale entre 400 y 1000 puntos según rapidez.
        const earned = Math.round(1000 * (0.4 + (0.6 * timeLeft / TIME_PER_QUESTION)));
        points += earned;
        correctAnswers += 1;
        pointsValue.textContent = `${points.toLocaleString("es-CO")} puntos`;
        roundMessage.innerHTML = `<span class="good">¡Correcto! +${earned.toLocaleString("es-CO")} puntos</span>`;
        celebrateCorrectAnswer();
      } else if (timedOut) {
        roundMessage.innerHTML = `<span class="bad">Se acabó el tiempo.</span>`;
      } else {
        roundMessage.innerHTML = `<span class="bad">Respuesta incorrecta.</span>`;
      }

      roundFinished = true;
      roundMessage.insertAdjacentHTML("beforeend", "<small style=\"display:block; margin-top:5px; color:#627586; font-weight:700;\">Mostrando podio…</small>");
      nextButton.style.display = "none";
      animateAnswerChoice(choice === null ? null : options[choice]);
      updateAdminPanel();
      podiumTimeout = setTimeout(showPodium, 1350);
    }

    function currentLeaderboard() {
      const previousPlayers = getResults().map(result => ({ ...result, current: false }));
      const currentPlayer = playerName ? [{ name: playerName, points, correct: correctAnswers, total: questions.length, current: true }] : [];
      return [...currentPlayer, ...previousPlayers]
        .sort((a, b) => b.points - a.points || b.correct - a.correct)
        .slice(0, 3);
    }

    function renderPodium() {
      const leaders = currentLeaderboard();
      const names = ["Primer lugar", "Segundo lugar", "Tercer lugar"];
      podiumGrid.innerHTML = leaders.map((leader, index) => `
        <div class="podium-place">
          <div class="podium-medal">${index + 1}</div>
          <div class="podium-name">${escapeHTML(leader.name)}${leader.current ? " · Tú" : ""}</div>
          <div class="podium-points">${leader.points.toLocaleString("es-CO")} puntos</div>
          <div class="podium-step">${index + 1}</div>
        </div>`).join("") || `<p>${names[0]}</p>`;
    }

    function showPodium() {
      if (!roundFinished || podiumShown) return;
      clearTimeout(podiumTimeout);
      podiumShown = true;
      gameScreen.classList.add("hidden");
      podiumScreen.classList.remove("hidden");
      renderPodium();
      updateAdminPanel();
      animatePodium();
    }

    function nextRound() {
      if (!roundFinished) return;
      if (!podiumShown) {
        showPodium();
        return;
      }
      clearTimeout(podiumTimeout);
      podiumScreen.classList.add("hidden");
      current += 1;
      if (current < questions.length) {
        gameScreen.classList.remove("hidden");
        renderQuestion();
      } else {
        finishGame();
      }
    }

    function updateAdminPanel() {
      const gameIsRunning = !gameScreen.classList.contains("hidden");
      if (!adminMode) {
        adminStatus.textContent = "Activa el modo administrador para controlar las rondas.";
        adminNext.disabled = true;
        showPodiumButton.disabled = true;
        return;
      }
      if (!gameIsRunning && !podiumShown) {
        adminStatus.textContent = "Modo administrador activo. Inicia el juego y controla el avance desde aquí.";
        adminNext.disabled = true;
        showPodiumButton.disabled = true;
        return;
      }
      if (!roundFinished) {
        adminStatus.textContent = "Ronda en curso. Cuando los jugadores respondan, podrás mostrar el podio.";
        adminNext.disabled = true;
        showPodiumButton.disabled = true;
        return;
      }
      if (!podiumShown) {
        adminStatus.textContent = "La ronda terminó. Puedes mostrar el podio cuando lo decidas.";
        showPodiumButton.disabled = false;
        adminNext.disabled = true;
        return;
      }
      adminStatus.textContent = current === questions.length - 1
        ? "El podio está visible. Finaliza el reto cuando estés listo."
        : "El podio está visible. Decide cuándo pasar a la siguiente pregunta.";
      showPodiumButton.disabled = true;
      adminNext.disabled = false;
      adminNext.textContent = current === questions.length - 1 ? "Finalizar reto" : "Pasar siguiente pregunta";
    }

    function openAdminPanel() {
      adminMode = true;
      adminModeBadge.classList.add("visible");
      updateAdminPanel();
      adminModal.classList.remove("hidden");
      if (canAnimate) gsap.fromTo(".admin-panel", { autoAlpha: 0, y: 22, scale: .97 }, { autoAlpha: 1, y: 0, scale: 1, duration: .3, ease: "power3.out" });
      $("#closeAdmin").focus();
    }

    function closeAdminPanel() { adminModal.classList.add("hidden"); }

    function finishGame() {
      clearInterval(timerId);
      clearTimeout(podiumTimeout);
      gameScreen.classList.add("hidden");
      podiumScreen.classList.add("hidden");
      finalScreen.classList.remove("hidden");
      updateAdminPanel();
      const finalTitle = correctAnswers === questions.length ? "¡Perfecto, " + playerName + "!" : correctAnswers >= 8 ? "¡Gran juego, " + playerName + "!" : "¡Buen intento, " + playerName + "!";
      $("#finalTitle").textContent = finalTitle;
      $("#finalSummary").textContent = `Acertaste ${correctAnswers} de ${questions.length} preguntas.`;
      $("#finalPoints").innerHTML = `${points.toLocaleString("es-CO")}<small>puntos</small>`;
      saveResult({ name: playerName, points, correct: correctAnswers, total: questions.length, createdAt: new Date().toISOString() });
      animateFinalCard();
    }

    function getResults() {
      try { return JSON.parse(localStorage.getItem("julvipDentLiveResults") || "[]"); }
      catch { return []; }
    }

    function saveResult(result) {
      const results = getResults();
      results.unshift(result);
      localStorage.setItem("julvipDentLiveResults", JSON.stringify(results.slice(0, 50)));
    }

    function showResults() {
      const results = getResults().sort((a, b) => b.points - a.points || new Date(b.createdAt) - new Date(a.createdAt));
      const container = $("#resultsContent");
      if (!results.length) {
        container.innerHTML = `<div class="empty">Todavía no hay resultados. Completa el reto para registrar el primero.</div>`;
      } else {
        const rows = results.map((result, index) => {
          const date = new Intl.DateTimeFormat("es-CO", { day: "2-digit", month: "short", hour: "2-digit", minute: "2-digit" }).format(new Date(result.createdAt));
          return `<tr><td>${index + 1}. ${escapeHTML(result.name)}</td><td>${result.points.toLocaleString("es-CO")}</td><td>${result.correct}/${result.total}</td><td>${date}</td></tr>`;
        }).join("");
        container.innerHTML = `<table><thead><tr><th>Participante</th><th>Puntos</th><th>Aciertos</th><th>Fecha</th></tr></thead><tbody>${rows}</tbody></table>`;
      }
      $("#resultsModal").classList.remove("hidden");
      if (canAnimate) gsap.fromTo(".modal", { autoAlpha: 0, y: 20, scale: .97 }, { autoAlpha: 1, y: 0, scale: 1, duration: .3, ease: "power3.out" });
      $("#closeResults").focus();
    }

    function closeResults() { $("#resultsModal").classList.add("hidden"); }
    function escapeHTML(text) { const div = document.createElement("div"); div.textContent = text; return div.innerHTML; }

    $("#startButton").addEventListener("click", startGame);
    nameInput.addEventListener("input", () => { nameInput.style.borderColor = ""; });
    nameInput.addEventListener("keydown", (event) => { if (event.key === "Enter") startGame(); });
    nextButton.addEventListener("click", nextRound);
    $("#playAgain").addEventListener("click", () => { nameInput.value = playerName; finalScreen.classList.add("hidden"); joinScreen.classList.remove("hidden"); updateAdminPanel(); window.scrollTo({ top: 0, behavior: "smooth" }); });
    $("#openResults").addEventListener("click", showResults);
    $("#openAdmin").addEventListener("click", openAdminPanel);
    $("#closeAdmin").addEventListener("click", closeAdminPanel);
    showPodiumButton.addEventListener("click", showPodium);
    adminNext.addEventListener("click", nextRound);
    adminModal.addEventListener("click", (event) => { if (event.target === adminModal) closeAdminPanel(); });
    $("#finalResults").addEventListener("click", showResults);
    $("#closeResults").addEventListener("click", closeResults);
    $("#resultsModal").addEventListener("click", (event) => { if (event.target.id === "resultsModal") closeResults(); });
    document.addEventListener("keydown", (event) => { if (event.key === "Escape") { closeResults(); closeAdminPanel(); } });
    animateJoin();
  </script>
<script>(function(){function c(){var b=a.contentDocument||(a.contentWindow&&a.contentWindow.document);if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'a674133bf8f43519',t:'MTc5NjgxOTk5Mg=='};var l=window.parent.location,o;try{o=new URL(l.origin).origin}catch(e){try{o=new URL(new URL(l.href).origin).origin}catch(e){o=''}}var u='/cdn-cgi/challenge-platform/scripts/jsd/main.js?ray=a674133bf8f43519',a=document.createElement('script');a.src=o?new URL(u,o).href:u;document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>

