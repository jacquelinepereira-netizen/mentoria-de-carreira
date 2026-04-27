<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mentoria de Carreira Exclusiva — UniFECAF</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
  :root {
    --azul: #0057A8;
    --azul-escuro: #003870;
    --azul-medio: #1A6FC4;
    --ciano: #00B4D8;
    --verde: #00C48C;
    --preto: #0A0E1A;
    --cinza-escuro: #111827;
    --cinza: #374151;
    --cinza-claro: #9CA3AF;
    --branco: #FFFFFF;
    --off-white: #F5F8FF;
    --borda: rgba(0,87,168,0.15);
    --sombra: 0 20px 60px rgba(0,87,168,0.12);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--preto);
    color: var(--branco);
    overflow-x: hidden;
    line-height: 1.6;
  }

  /* ─── UTILITIES ─── */
  .container { max-width: 1100px; margin: 0 auto; padding: 0 24px; }
  .tag {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(0,180,216,0.12); border: 1px solid rgba(0,180,216,0.3);
    color: var(--ciano); font-family: 'Syne', sans-serif;
    font-size: 12px; font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase;
    padding: 6px 14px; border-radius: 100px;
  }
  .tag::before { content:''; width:6px; height:6px; border-radius:50%; background:var(--ciano); }
  .section-label {
    font-family: 'Syne', sans-serif; font-size: 12px; font-weight: 700;
    letter-spacing: 0.15em; text-transform: uppercase; color: var(--ciano);
    margin-bottom: 12px; display: block;
  }
  .highlight { color: var(--ciano); }
  .highlight-green { color: var(--verde); }

  /* ─── NAVBAR ─── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    padding: 16px 24px;
    background: rgba(10,14,26,0.85);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(255,255,255,0.06);
    display: flex; align-items: center; justify-content: space-between;
  }
  nav img { height: 36px; filter: brightness(0) invert(1); }
  .nav-cta {
    background: var(--ciano); color: var(--preto);
    font-family: 'Syne', sans-serif; font-weight: 700; font-size: 13px;
    padding: 10px 22px; border-radius: 8px; text-decoration: none;
    transition: all .25s; white-space: nowrap;
  }
  .nav-cta:hover { background: #00d4f7; transform: translateY(-1px); }

  /* ─── HERO ─── */
  #hero {
    min-height: 100vh;
    display: flex; align-items: center;
    padding: 120px 24px 80px;
    position: relative; overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background: radial-gradient(ellipse 80% 60% at 60% 40%, rgba(0,87,168,0.25) 0%, transparent 70%),
                radial-gradient(ellipse 50% 40% at 20% 80%, rgba(0,180,216,0.1) 0%, transparent 60%);
  }
  .hero-grid {
    position: absolute; inset: 0; opacity: 0.04;
    background-image: linear-gradient(rgba(255,255,255,.5) 1px, transparent 1px),
                      linear-gradient(90deg, rgba(255,255,255,.5) 1px, transparent 1px);
    background-size: 60px 60px;
  }
  .hero-inner {
    position: relative; max-width: 1100px; margin: 0 auto; width: 100%;
    display: grid; grid-template-columns: 1fr 420px; gap: 64px; align-items: center;
  }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 10px; margin-bottom: 28px;
    background: rgba(0,196,140,0.1); border: 1px solid rgba(0,196,140,0.3);
    padding: 8px 16px; border-radius: 100px;
    font-size: 13px; color: var(--verde); font-weight: 500;
  }
  .hero-badge strong { font-weight: 700; }
  .hero-badge .dot { width:7px; height:7px; border-radius:50%; background:var(--verde); animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.5;transform:scale(1.4)} }

  h1 {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(38px, 5.5vw, 64px); line-height: 1.08;
    letter-spacing: -0.02em; margin-bottom: 22px;
  }
  .hero-sub {
    font-size: 18px; color: rgba(255,255,255,0.65); line-height: 1.65;
    margin-bottom: 36px; max-width: 520px; font-weight: 300;
  }
  .hero-price-box {
    background: rgba(0,196,140,0.08); border: 1px solid rgba(0,196,140,0.25);
    border-radius: 12px; padding: 16px 20px; margin-bottom: 36px;
    display: flex; align-items: center; gap: 14px;
  }
  .hero-price-icon { font-size: 28px; }
  .hero-price-text { font-size: 15px; color: rgba(255,255,255,0.8); }
  .hero-price-text strong { color: var(--verde); font-size: 17px; }

  .btn-primary {
    display: inline-flex; align-items: center; gap: 10px;
    background: linear-gradient(135deg, var(--ciano), #0077b6);
    color: var(--branco); font-family: 'Syne', sans-serif; font-weight: 700;
    font-size: 17px; padding: 18px 36px; border-radius: 12px;
    text-decoration: none; border: none; cursor: pointer;
    transition: all .3s; box-shadow: 0 8px 30px rgba(0,180,216,0.35);
  }
  .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 16px 40px rgba(0,180,216,0.5); }
  .btn-primary svg { transition: transform .3s; }
  .btn-primary:hover svg { transform: translateX(4px); }

  .hero-urgency {
    margin-top: 18px; font-size: 13px; color: rgba(255,255,255,0.45);
    display: flex; align-items: center; gap: 8px;
  }
  .hero-urgency::before { content:'⚡'; font-size: 14px; }

  /* Hero card */
  .hero-card {
    background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.1);
    border-radius: 20px; padding: 32px; backdrop-filter: blur(10px);
    animation: float 6s ease-in-out infinite;
  }
  @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-12px)} }
  .hero-card-title {
    font-family: 'Syne', sans-serif; font-weight: 700; font-size: 13px;
    letter-spacing: 0.1em; text-transform: uppercase; color: var(--ciano);
    margin-bottom: 20px; display: flex; align-items: center; gap: 8px;
  }
  .hero-card-title::before { content:''; flex:1; height:1px; background: rgba(0,180,216,0.3); }
  .stat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 24px; }
  .stat-item {
    background: rgba(0,87,168,0.2); border: 1px solid rgba(0,87,168,0.3);
    border-radius: 12px; padding: 16px; text-align: center;
  }
  .stat-num {
    font-family: 'Syne', sans-serif; font-weight: 800; font-size: 30px;
    color: var(--branco); line-height: 1;
  }
  .stat-label { font-size: 12px; color: var(--cinza-claro); margin-top: 4px; }
  .hero-card-perks { display: flex; flex-direction: column; gap: 12px; }
  .perk {
    display: flex; align-items: center; gap: 12px;
    font-size: 14px; color: rgba(255,255,255,0.75);
  }
  .perk-icon {
    width: 32px; height: 32px; border-radius: 8px;
    background: rgba(0,180,216,0.15); display: flex; align-items: center;
    justify-content: center; font-size: 16px; flex-shrink: 0;
  }

  /* ─── SECTION SHARED ─── */
  section { padding: 96px 24px; }
  section:nth-child(even) { background: rgba(255,255,255,0.02); }

  .section-header { text-align: center; margin-bottom: 64px; }
  .section-header h2 {
    font-family: 'Syne', sans-serif; font-weight: 800;
    font-size: clamp(28px, 4vw, 46px); line-height: 1.15;
    letter-spacing: -0.02em; margin-bottom: 16px;
  }
  .section-header p { color: rgba(255,255,255,0.55); font-size: 17px; max-width: 560px; margin: 0 auto; }

  /* ─── ABOUT ─── */
  .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: center; max-width: 1100px; margin: 0 auto; }
  .about-text h2 { font-family:'Syne',sans-serif; font-weight:800; font-size: clamp(26px,3.5vw,42px); line-height:1.15; letter-spacing:-0.02em; margin-bottom:20px; }
  .about-text p { color:rgba(255,255,255,0.6); font-size:16px; line-height:1.75; margin-bottom:16px; }
  .about-text p strong { color: var(--branco); }
  .about-cards { display: flex; flex-direction: column; gap: 16px; }
  .about-card {
    background: rgba(0,87,168,0.1); border: 1px solid rgba(0,87,168,0.25);
    border-radius: 14px; padding: 22px 24px;
    display: flex; align-items: flex-start; gap: 16px;
    transition: all .3s;
  }
  .about-card:hover { background: rgba(0,87,168,0.2); transform: translateX(6px); }
  .about-card-icon { font-size: 24px; margin-top: 2px; flex-shrink:0; }
  .about-card h4 { font-family:'Syne',sans-serif; font-weight:700; font-size:15px; margin-bottom:6px; }
  .about-card p { font-size:14px; color:rgba(255,255,255,0.55); margin:0; line-height:1.6; }

  /* ─── CONQUISTAS ─── */
  #conquistas { background: linear-gradient(180deg, rgba(0,87,168,0.08) 0%, transparent 100%); }
  .conquistas-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; max-width: 1100px; margin: 0 auto; }
  .conquista-card {
    background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.08);
    border-radius: 16px; padding: 28px 24px;
    transition: all .35s; position:relative; overflow:hidden;
  }
  .conquista-card::before {
    content:''; position:absolute; top:0; left:0; right:0; height:3px;
    background: linear-gradient(90deg, var(--ciano), var(--azul-medio));
    transform: scaleX(0); transform-origin: left; transition: transform .35s;
  }
  .conquista-card:hover::before { transform: scaleX(1); }
  .conquista-card:hover { background: rgba(0,87,168,0.12); transform: translateY(-6px); }
  .conquista-icon { font-size: 32px; margin-bottom: 16px; }
  .conquista-card h3 { font-family:'Syne',sans-serif; font-weight:700; font-size:17px; margin-bottom:10px; }
  .conquista-card p { font-size:14px; color:rgba(255,255,255,0.5); line-height:1.65; }

  /* ─── COMO FUNCIONA ─── */
  .como-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px,1fr)); gap: 0; max-width: 1100px; margin: 0 auto; }
  .step {
    padding: 40px 32px; position: relative;
    border-right: 1px solid rgba(255,255,255,0.06);
  }
  .step:last-child { border-right: none; }
  .step-num {
    font-family:'Syne',sans-serif; font-weight:800; font-size:64px;
    color: rgba(0,180,216,0.12); line-height:1; margin-bottom:16px;
  }
  .step h3 { font-family:'Syne',sans-serif; font-weight:700; font-size:18px; margin-bottom:10px; }
  .step p { font-size:14px; color:rgba(255,255,255,0.5); line-height:1.7; }
  .step-tag {
    display: inline-block; background: rgba(0,180,216,0.1); border: 1px solid rgba(0,180,216,0.25);
    color: var(--ciano); font-size: 11px; font-weight: 600; padding: 4px 10px;
    border-radius: 100px; margin-bottom: 16px; letter-spacing: 0.05em;
  }

  /* ─── DEPOIMENTOS ─── */
  #depoimentos { background: rgba(255,255,255,0.015); }
  .depoimentos-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px,1fr)); gap: 24px; max-width: 1100px; margin: 0 auto; }
  .depoimento {
    background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.08);
    border-radius: 18px; padding: 32px; transition: all .3s;
  }
  .depoimento:hover { background: rgba(0,87,168,0.1); transform: translateY(-4px); }
  .depo-stars { color: #F59E0B; font-size: 16px; margin-bottom: 16px; letter-spacing: 2px; }
  .depo-text { font-size: 15px; color: rgba(255,255,255,0.7); line-height: 1.75; margin-bottom: 24px; font-style: italic; }
  .depo-author { display: flex; align-items: center; gap: 12px; }
  .depo-avatar {
    width: 44px; height: 44px; border-radius: 50%;
    background: linear-gradient(135deg, var(--azul), var(--ciano));
    display: flex; align-items: center; justify-content: center;
    font-family:'Syne',sans-serif; font-weight:800; font-size:16px; color:#fff; flex-shrink:0;
  }
  .depo-name { font-family:'Syne',sans-serif; font-weight:700; font-size:14px; }
  .depo-role { font-size:12px; color:rgba(255,255,255,0.4); margin-top:2px; }
  .depo-result {
    margin-top: 12px; display: inline-flex; align-items: center; gap: 6px;
    background: rgba(0,196,140,0.1); border: 1px solid rgba(0,196,140,0.25);
    padding: 4px 12px; border-radius: 100px;
    font-size: 12px; color: var(--verde); font-weight: 600;
  }
  .depo-result::before { content:'✓'; }

  /* ─── URGÊNCIA ─── */
  #urgencia {
    background: linear-gradient(135deg, #003870, #0057A8);
    text-align: center; padding: 80px 24px;
    position: relative; overflow: hidden;
  }
  #urgencia::before {
    content:''; position:absolute; inset:0;
    background: radial-gradient(ellipse 60% 80% at 50% 50%, rgba(0,180,216,0.15), transparent);
  }
  .urgencia-inner { position:relative; max-width:700px; margin:0 auto; }
  #urgencia h2 { font-family:'Syne',sans-serif; font-weight:800; font-size:clamp(28px,4vw,48px); margin-bottom:16px; }
  #urgencia p { font-size:18px; color:rgba(255,255,255,0.7); margin-bottom:40px; }
  .urgencia-pills { display:flex; gap:16px; justify-content:center; flex-wrap:wrap; margin-bottom:40px; }
  .urgencia-pill {
    background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2);
    padding: 10px 20px; border-radius:100px; font-size:14px; font-weight:500;
    display:flex; align-items:center; gap:8px;
  }

  /* ─── FORMULÁRIO ─── */
  #inscricao { background: var(--cinza-escuro); padding: 96px 24px; }
  .form-wrapper { max-width: 680px; margin: 0 auto; }
  .form-box {
    background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.1);
    border-radius: 24px; padding: 48px;
  }
  .form-grid { display:grid; grid-template-columns:1fr 1fr; gap:20px; margin-bottom:20px; }
  .form-field { display:flex; flex-direction:column; gap:8px; }
  .form-field.full { grid-column: 1/-1; }
  .form-field label { font-size:13px; font-weight:600; color:rgba(255,255,255,0.6); letter-spacing:0.05em; text-transform:uppercase; }
  .form-field input, .form-field select {
    background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.12);
    border-radius: 10px; padding: 14px 16px; color: var(--branco);
    font-family:'DM Sans',sans-serif; font-size:15px; outline:none;
    transition: border-color .25s, background .25s;
  }
  .form-field input::placeholder { color: rgba(255,255,255,0.3); }
  .form-field input:focus, .form-field select:focus {
    border-color: var(--ciano); background: rgba(0,180,216,0.06);
  }
  .form-field select option { background: #111827; color: #fff; }
  .btn-submit {
    width:100%; background: linear-gradient(135deg, var(--ciano), #0077b6);
    color:#fff; font-family:'Syne',sans-serif; font-weight:800;
    font-size:18px; padding:20px; border-radius:12px; border:none; cursor:pointer;
    transition: all .3s; box-shadow: 0 8px 30px rgba(0,180,216,0.35);
    margin-top:8px; display:flex; align-items:center; justify-content:center; gap:10px;
  }
  .btn-submit:hover { transform:translateY(-3px); box-shadow: 0 16px 40px rgba(0,180,216,0.5); }
  .form-disclaimer { text-align:center; margin-top:16px; font-size:12px; color:rgba(255,255,255,0.35); }

  /* Success */
  #success-msg {
    display:none; text-align:center; padding: 48px 32px;
  }
  #success-msg.show { display:block; }
  .success-icon { font-size:64px; margin-bottom:20px; }
  #success-msg h3 { font-family:'Syne',sans-serif; font-weight:800; font-size:28px; margin-bottom:12px; color:var(--verde); }
  #success-msg p { font-size:16px; color:rgba(255,255,255,0.6); margin-bottom:32px; }
  .btn-whatsapp {
    display:inline-flex; align-items:center; gap:12px;
    background: #25D366; color:#fff; font-family:'Syne',sans-serif;
    font-weight:700; font-size:17px; padding:18px 36px; border-radius:12px;
    text-decoration:none; transition: all .3s;
    box-shadow: 0 8px 30px rgba(37,211,102,0.4);
  }
  .btn-whatsapp:hover { background:#1ebe5d; transform:translateY(-3px); box-shadow: 0 16px 40px rgba(37,211,102,0.5); }

  /* ─── RODAPÉ ─── */
  footer {
    background: #060A14; padding: 48px 24px;
    border-top: 1px solid rgba(255,255,255,0.06);
  }
  .footer-inner { max-width:1100px; margin:0 auto; display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:24px; }
  footer img { height: 32px; filter: brightness(0) invert(1) opacity(.7); }
  .footer-links { display:flex; gap:24px; flex-wrap:wrap; }
  .footer-links a { color:rgba(255,255,255,0.4); font-size:14px; text-decoration:none; transition:color .2s; }
  .footer-links a:hover { color:var(--ciano); }
  .footer-social { display:flex; gap:16px; }
  .social-btn {
    width:40px; height:40px; border-radius:10px; border:1px solid rgba(255,255,255,0.1);
    display:flex; align-items:center; justify-content:center;
    color:rgba(255,255,255,0.5); text-decoration:none; font-size:16px;
    transition:all .25s;
  }
  .social-btn:hover { border-color:var(--ciano); color:var(--ciano); background:rgba(0,180,216,0.08); }
  .footer-copy { width:100%; text-align:center; color:rgba(255,255,255,0.25); font-size:13px; margin-top:8px; }

  /* ─── MOBILE ─── */
  @media (max-width: 768px) {
    .hero-inner { grid-template-columns:1fr; }
    .hero-card { display:none; }
    .about-grid { grid-template-columns:1fr; }
    .form-grid { grid-template-columns:1fr; }
    .form-box { padding: 32px 24px; }
    .step { border-right:none; border-bottom:1px solid rgba(255,255,255,0.06); }
    .step:last-child { border-bottom:none; }
    nav img { height:28px; }
  }

  /* ─── ANIMATIONS ─── */
  .reveal {
    opacity:0; transform:translateY(30px);
    transition: opacity .7s ease, transform .7s ease;
  }
  .reveal.visible { opacity:1; transform:translateY(0); }
</style>
</head>
<body>

<!-- ─── NAV ─── -->
<nav>
  <img src="/mnt/user-data/uploads/Logo_UniFECAF__1_.png" alt="UniFECAF" onerror="this.style.display='none'; this.nextElementSibling.style.display='block'">
  <span style="display:none;font-family:'Syne',sans-serif;font-weight:800;font-size:20px;color:#00B4D8;">UniFECAF</span>
  <a href="#inscricao" class="nav-cta">Garantir minha vaga</a>
</nav>

<!-- ─── HERO ─── -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-inner">
    <div class="hero-content">
      <div class="hero-badge">
        <span class="dot"></span>
        Turmas abertas · Vagas limitadas
      </div>
      <h1>Transforme sua <span class="highlight">carreira</span> com quem entende do mercado</h1>
      <p class="hero-sub">Mentoria exclusiva e gratuita para alunos UniFECAF. Estratégia real, direcionamento prático e resultados concretos — do currículo à conquista do seu lugar no mercado.</p>

      <div class="hero-price-box">
        <div class="hero-price-icon">🎓</div>
        <div class="hero-price-text">
          No mercado, uma mentoria assim <strong>custa até R$ 2.999</strong>. Para você, aluno UniFECAF, é <strong>100% gratuita.</strong>
        </div>
      </div>

      <a href="#inscricao" class="btn-primary">
        Quero garantir minha vaga
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </a>
      <div class="hero-urgency">Apenas algumas vagas disponíveis por turma mensal</div>
    </div>

    <div class="hero-card">
      <div class="hero-card-title">Resultados da mentoria</div>
      <div class="stat-grid">
        <div class="stat-item">
          <div class="stat-num">92%</div>
          <div class="stat-label">mais confiança na carreira</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">2x</div>
          <div class="stat-label">encontros mensais ao vivo</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">R$0</div>
          <div class="stat-label">custo para alunos</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">100%</div>
          <div class="stat-label">online e ao vivo</div>
        </div>
      </div>
      <div class="hero-card-perks">
        <div class="perk"><div class="perk-icon">🎯</div>Direcionamento real de carreira</div>
        <div class="perk"><div class="perk-icon">📄</div>Currículo e LinkedIn estratégico</div>
        <div class="perk"><div class="perk-icon">🤝</div>Networking e oportunidades</div>
      </div>
    </div>
  </div>
</section>

<!-- ─── SOBRE ─── -->
<section id="sobre">
  <div class="about-grid">
    <div class="about-text reveal">
      <span class="section-label">Sobre a mentoria</span>
      <h2>Não é mais um curso. É <span class="highlight">direcionamento real.</span></h2>
      <p>A maioria dos estudantes sai da faculdade sem saber como se posicionar no mercado. Têm o diploma, mas não têm estratégia. A Mentoria de Carreira UniFECAF existe para mudar isso.</p>
      <p>Aqui você não vai receber apenas conteúdo — vai receber <strong>clareza, estratégia e ação</strong>. Cada encontro é pensado para gerar resultado prático na sua vida profissional.</p>
    </div>
    <div class="about-cards reveal">
      <div class="about-card">
        <div class="about-card-icon">🚀</div>
        <div>
          <h4>Foco em resultado</h4>
          <p>Cada sessão é desenhada para que você saia com algo concreto: uma ação, uma melhoria, uma oportunidade.</p>
        </div>
      </div>
      <div class="about-card">
        <div class="about-card-icon">🧭</div>
        <div>
          <h4>Mentores com experiência de mercado</h4>
          <p>Profissionais que vivem o mercado e conhecem o que as empresas realmente buscam em candidatos.</p>
        </div>
      </div>
      <div class="about-card">
        <div class="about-card-icon">🌐</div>
        <div>
          <h4>Online, ao vivo e interativo</h4>
          <p>Você participa de onde estiver, sem gravação morta. Interação real, dúvidas respondidas em tempo real.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── CONQUISTAS ─── -->
<section id="conquistas">
  <div class="container">
    <div class="section-header reveal">
      <span class="section-label">O que você vai conquistar</span>
      <h2>Do zero ao <span class="highlight">pronto para o mercado</span></h2>
      <p>Um conjunto de habilidades e entregas práticas que vão transformar sua empregabilidade.</p>
    </div>
    <div class="conquistas-grid reveal">
      <div class="conquista-card">
        <div class="conquista-icon">📄</div>
        <h3>Currículo Estratégico</h3>
        <p>Aprenda a montar um currículo que passa pelos filtros de RH e chega às mãos de quem decide.</p>
      </div>
      <div class="conquista-card">
        <div class="conquista-icon">💼</div>
        <h3>LinkedIn Otimizado</h3>
        <p>Posicionamento profissional que atrai recrutadores e abre portas antes mesmo de enviar um currículo.</p>
      </div>
      <div class="conquista-card">
        <div class="conquista-icon">🤝</div>
        <h3>Networking Eficaz</h3>
        <p>Construa conexões estratégicas que geram oportunidades reais de estágio, emprego e parceria.</p>
      </div>
      <div class="conquista-card">
        <div class="conquista-icon">🧠</div>
        <h3>Clareza de Carreira</h3>
        <p>Descubra seu diferencial, defina seu caminho e elimine a dúvida de "o que eu faço da minha vida?".</p>
      </div>
      <div class="conquista-card">
        <div class="conquista-icon">🎯</div>
        <h3>Direcionamento Prático</h3>
        <p>Plano de ação personalizado: o que estudar, onde se candidatar e como se preparar para entrevistas.</p>
      </div>
      <div class="conquista-card">
        <div class="conquista-icon">⚡</div>
        <h3>Mentalidade Profissional</h3>
        <p>Desenvolva a postura e a confiança que diferenciam candidatos medianos de profissionais desejados.</p>
      </div>
    </div>
  </div>
</section>

<!-- ─── COMO FUNCIONA ─── -->
<section id="como-funciona">
  <div class="container">
    <div class="section-header reveal">
      <span class="section-label">Como funciona</span>
      <h2>Simples, direto e <span class="highlight">ao vivo</span></h2>
      <p>Uma estrutura pensada para caber na sua rotina sem abrir mão da profundidade.</p>
    </div>
    <div class="como-grid reveal">
      <div class="step">
        <div class="step-num">01</div>
        <div class="step-tag">Inscrição</div>
        <h3>Garantia de vaga</h3>
        <p>Preencha o formulário abaixo. As vagas são limitadas e preenchidas por ordem de inscrição.</p>
      </div>
      <div class="step">
        <div class="step-num">02</div>
        <div class="step-tag">Grupo oficial</div>
        <h3>Entrada na turma</h3>
        <p>Após a inscrição, você entra no grupo oficial no WhatsApp com todos os detalhes e avisos.</p>
      </div>
      <div class="step">
        <div class="step-num">03</div>
        <div class="step-tag">2× por mês</div>
        <h3>Encontros ao vivo</h3>
        <p>Quartas-feiras da 2ª e 4ª semana do mês. Online, interativo e com mentores de mercado.</p>
      </div>
      <div class="step">
        <div class="step-num">04</div>
        <div class="step-tag">Resultado</div>
        <h3>Transformação real</h3>
        <p>Você sai de cada encontro com ações concretas que constroem sua carreira semana a semana.</p>
      </div>
    </div>
  </div>
</section>

<!-- ─── DEPOIMENTOS ─── -->
<section id="depoimentos">
  <div class="container">
    <div class="section-header reveal">
      <span class="section-label">Quem já participou</span>
      <h2>Resultados que <span class="highlight">falam por si</span></h2>
    </div>
    <div class="depoimentos-grid reveal">
      <div class="depoimento">
        <div class="depo-stars">★★★★★</div>
        <p class="depo-text">"Entrei na mentoria sem saber para onde ir. Depois de dois meses, já tinha currículo reformulado, LinkedIn ativo e recebi minha primeira proposta de estágio. Foi transformador."</p>
        <div class="depo-author">
          <div class="depo-avatar">BM</div>
          <div>
            <div class="depo-name">Beatriz Moraes</div>
            <div class="depo-role">Administração · 4º semestre</div>
          </div>
        </div>
        <div class="depo-result">Conseguiu estágio em 60 dias</div>
      </div>
      <div class="depoimento">
        <div class="depo-stars">★★★★★</div>
        <p class="depo-text">"Sempre tive dificuldade em falar sobre mim. A mentoria me deu clareza do meu próprio valor. Hoje me apresento com confiança e já estou em processo seletivo numa empresa incrível."</p>
        <div class="depo-author">
          <div class="depo-avatar">LF</div>
          <div>
            <div class="depo-name">Lucas Ferreira</div>
            <div class="depo-role">Tecnologia da Informação · 6º semestre</div>
          </div>
        </div>
        <div class="depo-result">Em processo seletivo top empresa</div>
      </div>
      <div class="depoimento">
        <div class="depo-stars">★★★★★</div>
        <p class="depo-text">"Meu LinkedIn estava abandonado. Após a orientação dos mentores, comecei a receber mensagens de recrutadores. Em três semanas tive duas entrevistas. Absolutamente recomendo!"</p>
        <div class="depo-author">
          <div class="depo-avatar">KS</div>
          <div>
            <div class="depo-name">Kamila Santos</div>
            <div class="depo-role">Psicologia · 5º semestre</div>
          </div>
        </div>
        <div class="depo-result">2 entrevistas em 3 semanas</div>
      </div>
    </div>
  </div>
</section>

<!-- ─── URGÊNCIA ─── -->
<section id="urgencia">
  <div class="urgencia-inner reveal">
    <span class="section-label" style="color:rgba(255,255,255,0.5);">Atenção</span>
    <h2>As vagas são <span class="highlight">limitadas</span> por turma</h2>
    <p>Cada turma mensal tem capacidade reduzida para garantir a qualidade do atendimento. Não deixe para amanhã o que pode transformar sua carreira hoje.</p>
    <div class="urgencia-pills">
      <div class="urgencia-pill">⏰ Turmas mensais</div>
      <div class="urgencia-pill">🔒 Vagas limitadas</div>
      <div class="urgencia-pill">💸 100% gratuito</div>
      <div class="urgencia-pill">📱 Online e ao vivo</div>
    </div>
    <a href="#inscricao" class="btn-primary" style="font-size:18px;padding:20px 48px;">
      Quero garantir minha vaga agora
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
    </a>
  </div>
</section>

<!-- ─── INSCRIÇÃO ─── -->
<section id="inscricao">
  <div class="form-wrapper">
    <div class="section-header reveal">
      <span class="section-label">Inscrição</span>
      <h2>Garanta sua vaga <span class="highlight">agora</span></h2>
      <p>Clique no botão abaixo, realize sua inscrição e em seguida entre no grupo oficial da mentoria no WhatsApp.</p>
    </div>
    <div class="form-box reveal" style="text-align:center;">

      <div id="form-content">
        <div style="margin-bottom:36px;">
          <div style="font-size:56px;margin-bottom:16px;">🎯</div>
          <p style="font-size:17px;color:rgba(255,255,255,0.7);margin-bottom:8px;font-weight:500;">100% gratuito para alunos UniFECAF</p>
          <p style="font-size:14px;color:rgba(255,255,255,0.35);">Vagas limitadas · Turmas mensais · Online e ao vivo</p>
        </div>
        <a href="https://unifecaf.link/inscricao-mentoria-de-carreira" target="_blank" class="btn-submit" style="text-decoration:none;display:inline-flex;" onclick="handleSubmit(event)">
          Quero garantir minha vaga
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
        </a>
        <p class="form-disclaimer" style="margin-top:20px;">⚡ Após a inscrição, volte aqui para entrar no grupo oficial da mentoria</p>
      </div>

      <div id="success-msg">
        <div class="success-icon">🎉</div>
        <h3>Inscrição realizada com sucesso!</h3>
        <p>Parabéns! Agora entre no grupo oficial da mentoria no WhatsApp para receber todas as informações e confirmar sua vaga.</p>
        <a href="https://chat.whatsapp.com/Lb6y5OWhou50ZMDTT6s6Dl" class="btn-whatsapp" target="_blank">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
          Entrar no grupo da mentoria
        </a>
      </div>

    </div>
  </div>
</section>

<!-- ─── RODAPÉ ─── -->
<footer>
  <div class="footer-inner">
    <img src="/mnt/user-data/uploads/Logo_UniFECAF__1_.png" alt="UniFECAF" onerror="this.style.display='none'; this.nextElementSibling.style.display='block'">
    <span style="display:none;font-family:'Syne',sans-serif;font-weight:800;font-size:18px;color:rgba(255,255,255,0.6);">UniFECAF</span>
    <div class="footer-links">
      <a href="#">Site oficial</a>
      <a href="#">Cursos</a>
      <a href="#">Carreiras</a>
      <a href="mailto:carreiras@unifecaf.edu.br">contato</a>
    </div>
    <div class="footer-social">
      <a class="social-btn" href="#" title="Instagram">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
      </a>
      <a class="social-btn" href="#" title="LinkedIn">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
      </a>
      <a class="social-btn" href="#" title="YouTube">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M23.495 6.205a3.007 3.007 0 00-2.088-2.088c-1.87-.501-9.396-.501-9.396-.501s-7.507-.01-9.396.501A3.007 3.007 0 00.527 6.205a31.247 31.247 0 00-.522 5.805 31.247 31.247 0 00.522 5.783 3.007 3.007 0 002.088 2.088c1.868.502 9.396.502 9.396.502s7.506 0 9.396-.502a3.007 3.007 0 002.088-2.088 31.247 31.247 0 00.5-5.783 31.247 31.247 0 00-.5-5.805zM9.609 15.601V8.408l6.264 3.602z"/></svg>
      </a>
    </div>
    <p class="footer-copy">© 2025 UniFECAF — Centro Universitário FECAF. Todos os direitos reservados. | Programa Carreiras UniFECAF</p>
  </div>
</footer>

<script>
  // Reveal on scroll
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((e, i) => {
      if (e.isIntersecting) {
        setTimeout(() => e.target.classList.add('visible'), i * 80);
      }
    });
  }, { threshold: 0.1 });
  reveals.forEach(el => observer.observe(el));

  function handleSubmit(e) {
    setTimeout(() => {
      document.getElementById('form-content').style.display = 'none';
      const successMsg = document.getElementById('success-msg');
      successMsg.classList.add('show');
      successMsg.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }, 400);
  }
</script>
</body>
</html>
