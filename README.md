<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Calendário 2027 | UNIALFA</title>
<style>
  * { box-sizing: border-box; }
  html, body {
    margin: 0;
    padding: 0;
    min-height: 100%;
  }
  body {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    background: linear-gradient(135deg, #f3f5f7 0%, #e6ecf2 100%);
    color: #26384a;
    font-family: Arial, Helvetica, sans-serif;
  }
  .card {
    width: 100%;
    max-width: 560px;
    background: #fff;
    border: 1px solid #d7dde3;
    border-radius: 16px;
    padding: 40px 32px;
    text-align: center;
    box-shadow: 0 8px 30px rgba(28, 45, 62, .10);
  }
  .icon {
    width: 68px;
    height: 68px;
    margin: 0 auto 20px;
    border-radius: 50%;
    background: #eaf0f5;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icon svg {
    width: 34px;
    height: 34px;
    color: #285b8e;
  }
  h1 {
    margin: 0 0 10px;
    font-size: 24px;
    line-height: 1.25;
    color: #24364a;
  }
  p {
    margin: 0 0 26px;
    font-size: 15px;
    line-height: 1.55;
    color: #5b6b7c;
  }
  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    width: 100%;
    max-width: 360px;
    padding: 15px 26px;
    border-radius: 10px;
    background: #285b8e;
    color: #fff;
    text-decoration: none;
    font-size: 16px;
    font-weight: 700;
    box-shadow: 0 4px 14px rgba(40, 91, 142, .35);
    transition: background .15s ease, transform .1s ease;
  }
  .btn:hover { background: #1e4a75; }
  .btn:active { transform: translateY(1px); }
  .btn svg { width: 18px; height: 18px; }
  .brand {
    margin-top: 28px;
    font-size: 12px;
    color: #8a97a5;
    letter-spacing: .3px;
  }
  @media (max-width: 480px) {
    .card { padding: 32px 20px; }
    h1 { font-size: 20px; }
  }
</style>
</head>
<body>
  <div class="card">
    <div class="icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
        <line x1="16" y1="2" x2="16" y2="6"></line>
        <line x1="8" y1="2" x2="8" y2="6"></line>
        <line x1="3" y1="10" x2="21" y2="10"></line>
      </svg>
    </div>

    <h1>Calendário Acadêmico 2027</h1>
    <p>O calendário agora está em uma página interativa, com opção de <strong>salvar em PDF</strong> em uma única página A4.</p>

    <a class="btn" href="https://heartfelt-bavarois-c237ac.netlify.app" target="_blank" rel="noopener">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
        <polyline points="15 3 21 3 21 9"></polyline>
        <line x1="10" y1="14" x2="21" y2="3"></line>
      </svg>
      Acessar o Calendário 2027
    </a>

    <div class="brand">UNIALFA • Educação a Distância e Semipresencial</div>
  </div>
</body>
</html>
