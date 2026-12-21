<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Calendário 2027 | UNIALFA</title>
<style>
:root {
  --ink:#26384a; --line:#aab6c2; --q1:#fff3a6; --q2:#f9d8d2;
  --q3:#d7f4d8; --q4:#dce3fb; --marked:#f5c928; --holiday:#ed1c24;
}
* { box-sizing:border-box; }
body { margin:0; background:#f3f5f7; color:var(--ink); font-family:Arial,Helvetica,sans-serif; }
.page { max-width:1500px; margin:0 auto; padding:28px clamp(14px,3vw,42px) 40px; }
.header { display:flex; align-items:center; justify-content:space-between; gap:24px; margin-bottom:26px; }
.header img { display:block; width:min(24%,180px); height:auto; object-fit:contain; }
h1 { margin:0; font-size:clamp(25px,3vw,38px); letter-spacing:.2px; }
.subtitle { margin-top:7px; color:#637486; font-size:14px; }
.grid { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:24px; }
.month-card { background:#fff; border:1px solid #d7dde3; border-radius:10px; overflow:hidden; padding:0 15px 14px; box-shadow:0 3px 12px rgba(28,45,62,.07); break-inside:avoid; }
.month-card h2 { margin:0 -15px 12px; padding:10px 8px; text-align:center; font-size:17px; color:#24364a; letter-spacing:.35px; }
.q1 h2 { background:var(--q1); } .q2 h2 { background:var(--q2); }
.q3 h2 { background:var(--q3); } .q4 h2 { background:var(--q4); }
.month-grid { width:100%; border-collapse:collapse; table-layout:fixed; text-align:center; }
.month-grid th { background:#eaf0f5; color:#285b8e; font-weight:700; height:27px; }
.month-grid td { border:1px solid var(--line); height:32px; font-size:14px; }
.month-grid td.empty { background:#fbfcfd; }
.month-grid td.marked { background:var(--marked); color:#263238; font-weight:700; }
.month-grid td.holiday { background:var(--holiday); color:#fff; font-weight:700; }
.events { margin:11px 0 0; padding-left:18px; font-size:12px; line-height:1.42; }
.events li { margin:2px 0; }
.legend { display:flex; flex-wrap:wrap; gap:12px 20px; margin:0 0 20px; font-size:12px; color:#526273; }
.legend span { display:inline-flex; align-items:center; gap:7px; }
.swatch { width:13px; height:13px; border-radius:3px; display:inline-block; border:1px solid #c3cbd2; }
.swatch.period { background:var(--marked); } .swatch.holiday { background:var(--holiday); }
.footer { margin-top:22px; font-size:11px; color:#6a7886; text-align:right; }

/* Botão de salvar PDF — dentro do header, centralizado e compacto */
.pdf-btn {
  padding:7px 16px; font-size:13px; border:0; border-radius:6px;
  background:#285b8e; color:#fff; cursor:pointer; font-weight:700;
  box-shadow:0 2px 6px rgba(40,91,142,.35);
  display:inline-flex; align-items:center; gap:6px;
  align-self:center;
  white-space:nowrap;
}
.pdf-btn:hover { background:#1e4a75; }
.pdf-btn[disabled] { opacity:.6; cursor:wait; }
.pdf-btn svg { width:15px; height:15px; }

@media (max-width:900px) { .grid { grid-template-columns:repeat(2,minmax(0,1fr)); } }
@media (max-width:600px) {
 .page { padding:18px 12px 28px; } .header { align-items:flex-start; flex-direction:column; }
 .header img { width:min(75%,300px); } .grid { grid-template-columns:1fr; gap:16px; }
 .month-grid td { height:36px; }
 .pdf-btn { align-self:flex-start; }
}

/* ===== IMPRESSÃO / PDF EM UMA PÁGINA A4 PAISAGEM ===== */
@media print {
  @page { size: A4 landscape; margin: 6mm 6mm; }
  html, body {
    background: #fff !important;
    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
  }
  .page { max-width:none; padding:0; margin:0; }
  .pdf-btn { display:none !important; }
  .header { margin-bottom: 3px; gap: 8px; align-items: center; }
  .header img { width: 58px; }
  h1 { font-size: 13pt; line-height:1; }
  .subtitle { font-size: 6.5pt; margin-top:2px; }
  .legend { margin: 0 0 3px; font-size: 7pt; gap: 6px 14px; }
  .swatch { width:9px; height:9px; }
  .grid {
    grid-template-columns: repeat(4, minmax(0, 1fr));
    grid-auto-rows: 58mm;
    gap: 2.5mm;
    display: grid;
  }
  .month-card {
    box-shadow: none !important;
    border: 1px solid #cbd2d9;
    border-radius: 3px;
    padding: 0 4px 4px;
    break-inside: avoid;
    page-break-inside: avoid;
    display: flex;
    flex-direction: column;
    height: 100%;
    overflow: hidden;
  }
  .month-card h2 {
    font-size: 8pt; padding: 2px 2px; margin: 0 -4px 3px;
    letter-spacing: 0; flex: 0 0 auto;
  }
  .month-grid { flex: 0 0 auto; }
  .month-grid th { height: 13px; font-size: 6.5pt; }
  .month-grid td { height: 15px; font-size: 7.5pt; }
  .month-grid td.marked,
  .month-grid td.holiday,
  .month-grid th,
  .month-card h2,
  .swatch {
    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
  }
  .events {
    font-size: 7pt; line-height: 1.18; margin-top: 3px;
    padding-left: 10px; flex: 1 1 auto; overflow: hidden;
    align-content: flex-start;
  }
  .events li { margin: 0; }
  .footer { margin-top: 2px; font-size: 6pt; }
}
</style>
</head>
<body>
<main class="page">
  <header class="header">
    <div><h1>Calendário 2027</h1><div class="subtitle">Calendário acadêmico • Educação a Distância e Semipresencial</div></div>

    <button id="btnPdf" class="pdf-btn" type="button">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
      Salvar em PDF
    </button>

    <img src="data:image/webp;base64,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" alt="Logo UNIALFA">
  </header>
  <div class="legend">
    <span><i class="swatch period"></i> Períodos acadêmicos destacados</span>
    <span><i class="swatch holiday"></i> Feriados e datas especiais</span>
  </div>
  <section class="grid">
    
      <article class="month-card q1">
        <h2>JANEIRO</h2>
        <table class="month-grid" aria-label="JANEIRO">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="holiday">1</td><td class="">2</td></tr><tr><td class="">3</td><td class="">4</td><td class="">5</td><td class="">6</td><td class="">7</td><td class="">8</td><td class="">9</td></tr><tr><td class="">10</td><td class="">11</td><td class="">12</td><td class="">13</td><td class="">14</td><td class="">15</td><td class="">16</td></tr><tr><td class="">17</td><td class="">18</td><td class="">19</td><td class="">20</td><td class="">21</td><td class="">22</td><td class="">23</td></tr><tr><td class="">24</td><td class="">25</td><td class="">26</td><td class="">27</td><td class="">28</td><td class="">29</td><td class="">30</td></tr><tr><td class="">31</td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>01 -  Feriado Confraternização Universal</li></ul>
      </article>
      <article class="month-card q1">
        <h2>FEVEREIRO – 2027/31</h2>
        <table class="month-grid" aria-label="FEVEREIRO – 2027/31">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="marked">1</td><td class="">2</td><td class="">3</td><td class="">4</td><td class="">5</td><td class="">6</td></tr><tr><td class="">7</td><td class="marked">8</td><td class="holiday">9</td><td class="">10</td><td class="">11</td><td class="">12</td><td class="">13</td></tr><tr><td class="">14</td><td class="">15</td><td class="">16</td><td class="">17</td><td class="">18</td><td class="">19</td><td class="">20</td></tr><tr><td class="">21</td><td class="">22</td><td class="">23</td><td class="">24</td><td class="">25</td><td class="">26</td><td class="">27</td></tr><tr><td class="">28</td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>01 – Início do trimestre 2027/31</li><li>08 - Recesso de Carnaval</li><li>09 – Feriado de Carnaval</li></ul>
      </article>
      <article class="month-card q1">
        <h2>MARÇO</h2>
        <table class="month-grid" aria-label="MARÇO">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="">1</td><td class="">2</td><td class="">3</td><td class="">4</td><td class="">5</td><td class="">6</td></tr><tr><td class="">7</td><td class="">8</td><td class="">9</td><td class="">10</td><td class="">11</td><td class="">12</td><td class="">13</td></tr><tr><td class="">14</td><td class="">15</td><td class="">16</td><td class="">17</td><td class="">18</td><td class="">19</td><td class="">20</td></tr><tr><td class="">21</td><td class="">22</td><td class="">23</td><td class="">24</td><td class="">25</td><td class="holiday">26</td><td class="marked">27</td></tr><tr><td class="">28</td><td class="">29</td><td class="">30</td><td class="">31</td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>01 – Final da Captação e renovação para 2027/31 e solicitação de serviços;</li><li>08 – Início da Captação para 2027/32</li><li>15 – Início da Renovação de Matrícula para 2027/32</li><li>26 – Sexta-feira Santa e Feriado - Paixão de Cristo</li><li>27 – Recesso Acadêmico</li><li>30 - Início do agendamento das avaliações regulares</li></ul>
      </article>
      <article class="month-card q2">
        <h2>ABRIL</h2>
        <table class="month-grid" aria-label="ABRIL">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="">1</td><td class="">2</td><td class="">3</td></tr><tr><td class="">4</td><td class="">5</td><td class="">6</td><td class="marked">7</td><td class="marked">8</td><td class="marked">9</td><td class="marked">10</td></tr><tr><td class="">11</td><td class="marked">12</td><td class="marked">13</td><td class="marked">14</td><td class="marked">15</td><td class="">16</td><td class="">17</td></tr><tr><td class="">18</td><td class="">19</td><td class="marked">20</td><td class="holiday">21</td><td class="marked">22</td><td class="">23</td><td class="">24</td></tr><tr><td class="">25</td><td class="">26</td><td class="">27</td><td class="">28</td><td class="">29</td><td class="">30</td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>01 a 06 - Período de agendamento das avaliações regulares</li><li>07 a 15 – Avaliações Regulares</li><li>16 a 19 – Agendamento das Avaliações Substitutivas</li><li>21 – Feriado Tiradentes</li><li>20 e 22 – Avaliações Substitutivas</li><li>23 – Final de 2027/31</li><li>26 – Início 202732</li></ul>
      </article>
      <article class="month-card q2">
        <h2>MAIO – 2027/32</h2>
        <table class="month-grid" aria-label="MAIO – 2027/32">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="holiday">1</td></tr><tr><td class="">2</td><td class="">3</td><td class="">4</td><td class="">5</td><td class="">6</td><td class="">7</td><td class="">8</td></tr><tr><td class="">9</td><td class="">10</td><td class="">11</td><td class="">12</td><td class="">13</td><td class="">14</td><td class="">15</td></tr><tr><td class="">16</td><td class="">17</td><td class="">18</td><td class="">19</td><td class="">20</td><td class="">21</td><td class="">22</td></tr><tr><td class="">23</td><td class="holiday">24</td><td class="">25</td><td class="">26</td><td class="">27</td><td class="">28</td><td class="">29</td></tr><tr><td class="">30</td><td class="">31</td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>01 – Feriado: Dia do Trabalhador</li><li>24 – Feriado Padroeira de Goiânia</li><li>31– Final da captação e renovação para 2027/32 e solicitação de serviços;</li></ul>
      </article>
      <article class="month-card q2">
        <h2>JUNHO</h2>
        <table class="month-grid" aria-label="JUNHO">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="">1</td><td class="">2</td><td class="">3</td><td class="">4</td><td class="">5</td></tr><tr><td class="">6</td><td class="">7</td><td class="">8</td><td class="">9</td><td class="">10</td><td class="">11</td><td class="">12</td></tr><tr><td class="">13</td><td class="">14</td><td class="">15</td><td class="">16</td><td class="">17</td><td class="">18</td><td class="">19</td></tr><tr><td class="">20</td><td class="">21</td><td class="">22</td><td class="">23</td><td class="">24</td><td class="">25</td><td class="">26</td></tr><tr><td class="">27</td><td class="">28</td><td class="">29</td><td class="">30</td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>03 – Início da Captação para 2027/33</li><li>25 a 30 – Período de Agendamento das Avaliações Regulares</li><li>28 – Início Renovação de Matrícula para 2027/33</li></ul>
      </article>
      <article class="month-card q3">
        <h2>JULHO – 2027/33</h2>
        <table class="month-grid" aria-label="JULHO – 2027/33">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="marked">1</td><td class="marked">2</td><td class="marked">3</td></tr><tr><td class="">4</td><td class="marked">5</td><td class="marked">6</td><td class="marked">7</td><td class="marked">8</td><td class="">9</td><td class="">10</td></tr><tr><td class="">11</td><td class="">12</td><td class="marked">13</td><td class="marked">14</td><td class="marked">15</td><td class="">16</td><td class="">17</td></tr><tr><td class="">18</td><td class="">19</td><td class="">20</td><td class="">21</td><td class="">22</td><td class="">23</td><td class="">24</td></tr><tr><td class="">25</td><td class="">26</td><td class="">27</td><td class="">28</td><td class="">29</td><td class="">30</td><td class="">31</td></tr></tbody>
        </table>
        <ul class="events"><li>01 a 08 – Avaliações Regulares</li><li>09 a 12 – Agendamento Avaliações Substitutivas</li><li>13 a 15 – Avaliações Substitutivas</li><li>16 - Final do Trimestre 2027/32</li><li>19 – Início de 2027/33</li></ul>
      </article>
      <article class="month-card q3">
        <h2>AGOSTO</h2>
        <table class="month-grid" aria-label="AGOSTO">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="">1</td><td class="">2</td><td class="">3</td><td class="">4</td><td class="">5</td><td class="">6</td><td class="">7</td></tr><tr><td class="">8</td><td class="">9</td><td class="">10</td><td class="">11</td><td class="">12</td><td class="">13</td><td class="">14</td></tr><tr><td class="">15</td><td class="">16</td><td class="">17</td><td class="">18</td><td class="">19</td><td class="">20</td><td class="">21</td></tr><tr><td class="">22</td><td class="">23</td><td class="">24</td><td class="">25</td><td class="">26</td><td class="">27</td><td class="">28</td></tr><tr><td class="">29</td><td class="">30</td><td class="">31</td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>27 – Final da captação e renovação para 2027/33 e solicitação de serviços;</li></ul>
      </article>
      <article class="month-card q3">
        <h2>SETEMBRO</h2>
        <table class="month-grid" aria-label="SETEMBRO">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="">1</td><td class="">2</td><td class="">3</td><td class="">4</td></tr><tr><td class="">5</td><td class="">6</td><td class="">7</td><td class="">8</td><td class="">9</td><td class="">10</td><td class="">11</td></tr><tr><td class="">12</td><td class="">13</td><td class="">14</td><td class="">15</td><td class="">16</td><td class="">17</td><td class="">18</td></tr><tr><td class="">19</td><td class="marked">20</td><td class="marked">21</td><td class="marked">22</td><td class="marked">23</td><td class="marked">24</td><td class="marked">25</td></tr><tr><td class="">26</td><td class="marked">27</td><td class="marked">28</td><td class="">29</td><td class="">30</td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>03 - Início da Captação para 2027/34</li><li>13 – Início Renovação de Matrícula para 2027/34</li><li>13 a 18 – Período do Agendamento das Avaliações Regulares</li><li>20 a 28 – Avaliações Regulares</li><li>29 e 30 - Agendamento das avaliações Substitutivas</li></ul>
      </article>
      <article class="month-card q4">
        <h2>OUTUBRO – 2027/34</h2>
        <table class="month-grid" aria-label="OUTUBRO – 2027/34">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="marked">1</td><td class="marked">2</td></tr><tr><td class="">3</td><td class="marked">4</td><td class="">5</td><td class="">6</td><td class="">7</td><td class="">8</td><td class="">9</td></tr><tr><td class="">10</td><td class="">11</td><td class="holiday">12</td><td class="">13</td><td class="">14</td><td class="holiday">15</td><td class="marked">16</td></tr><tr><td class="">17</td><td class="">18</td><td class="">19</td><td class="">20</td><td class="">21</td><td class="">22</td><td class="">23</td></tr><tr><td class="holiday">24</td><td class="">25</td><td class="">26</td><td class="">27</td><td class="">28</td><td class="">29</td><td class="">30</td></tr><tr><td class="">31</td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>1 a 4 – Avaliações Substitutivas</li><li>5 – Final 2027/33 e Início 2027/34</li><li>12 - Feriado Padroeira do Brasil</li><li>15 - Dia do Professor</li><li>16 - Recesso Acadêmico</li><li>24 - Feriado - Aniversário de Goiânia</li></ul>
      </article>
      <article class="month-card q4">
        <h2>NOVEMBRO</h2>
        <table class="month-grid" aria-label="NOVEMBRO">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="">1</td><td class="holiday">2</td><td class="">3</td><td class="">4</td><td class="">5</td><td class="">6</td></tr><tr><td class="">7</td><td class="">8</td><td class="">9</td><td class="">10</td><td class="">11</td><td class="">12</td><td class="">13</td></tr><tr><td class="">14</td><td class="holiday">15</td><td class="">16</td><td class="">17</td><td class="">18</td><td class="">19</td><td class="holiday">20</td></tr><tr><td class="">21</td><td class="">22</td><td class="">23</td><td class="">24</td><td class="">25</td><td class="">26</td><td class="">27</td></tr><tr><td class="">28</td><td class="">29</td><td class="">30</td><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>02 - Feriado - Finados</li><li>05 – Final da captação e renovação para 2027.34 e solicitação de serviços;</li><li>15 - Feriado - Proclamação da República</li><li>16 – Início Captação para 2028/31;</li><li>20 – Feriado - Consciência Negra</li></ul>
      </article>
      <article class="month-card q4">
        <h2>DEZEMBRO</h2>
        <table class="month-grid" aria-label="DEZEMBRO">
          <thead><tr><th>D</th><th>S</th><th>T</th><th>Q</th><th>Q</th><th>S</th><th>S</th></tr></thead>
          <tbody><tr><td class="empty"></td><td class="empty"></td><td class="empty"></td><td class="">1</td><td class="">2</td><td class="">3</td><td class="">4</td></tr><tr><td class="">5</td><td class="">6</td><td class="">7</td><td class="marked">8</td><td class="marked">9</td><td class="marked">10</td><td class="marked">11</td></tr><tr><td class="">12</td><td class="marked">13</td><td class="marked">14</td><td class="marked">15</td><td class="">16</td><td class="">17</td><td class="">18</td></tr><tr><td class="">19</td><td class="">20</td><td class="">21</td><td class="">22</td><td class="">23</td><td class="">24</td><td class="holiday">25</td></tr><tr><td class="">26</td><td class="">27</td><td class="">28</td><td class="">29</td><td class="">30</td><td class="">31</td><td class="empty"></td></tr></tbody>
        </table>
        <ul class="events"><li>01 a 07 – Agendamento das Avaliações Regulares</li><li>08 a 15 - Avaliações Regulares</li><li>13 – Início da Renovação de Matrícula para 2028/31</li><li>16 e 18 – Agendamento das Avaliações Substitutivas</li><li>20 e 21 – Avaliações Substitutivas</li><li>22 – Fim do trimestre 2027/34</li><li>25 - Feriado de Natal</li></ul>
      </article>
  </section>
  <div class="footer">Calendário 2027 • UNIALFA</div>
</main>

<!-- Biblioteca html2pdf.js (CDN) -->
<!-- Bibliotecas separadas: html2canvas + jsPDF -->
<!-- Bibliotecas separadas: html2canvas + jsPDF -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
(function () {
  const btn = document.getElementById('btnPdf');
  if (!btn) return;

  btn.addEventListener('click', async function () {
    const original = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = 'Gerando PDF...';

    const page = document.querySelector('.page');
    const prevStyle = page.getAttribute('style') || '';

    try {
      // 1) CSS de impressão temporário — SEM padding no .page (a margem vai no jsPDF)
      const styleEl = document.createElement('style');
      styleEl.id = '__pdf_print_style__';
      styleEl.textContent = `
        .page { max-width:none !important; padding:0 !important; margin:0 !important; width:285mm !important; background:#fff !important; }
        .header { margin-bottom: 3px !important; gap: 8px !important; align-items: center !important; }
        .header img { width: 58px !important; }
        h1 { font-size: 13pt !important; line-height:1 !important; }
        .subtitle { font-size: 6.5pt !important; margin-top:2px !important; }
        .legend { margin: 0 0 3px !important; font-size: 7pt !important; gap: 6px 14px !important; }
        .swatch { width:9px !important; height:9px !important; }
        .grid {
          grid-template-columns: repeat(4, minmax(0, 1fr)) !important;
          grid-auto-rows: 58mm !important;
          gap: 2.5mm !important;
          display: grid !important;
        }
        .month-card {
          box-shadow: none !important;
          border: 1px solid #cbd2d9 !important;
          border-radius: 3px !important;
          padding: 0 4px 4px !important;
          display: flex !important;
          flex-direction: column !important;
          height: 100% !important;
          overflow: hidden !important;
          background: #fff !important;
        }
        .month-card h2 {
          font-size: 8pt !important; padding: 2px 2px !important;
          margin: 0 -4px 3px !important; letter-spacing: 0 !important; flex: 0 0 auto !important;
        }
        .month-grid { flex: 0 0 auto !important; }
        .month-grid th { height: 13px !important; font-size: 6.5pt !important; }
        .month-grid td { height: 15px !important; font-size: 7.5pt !important; }
        .events {
          font-size: 7pt !important; line-height: 1.18 !important; margin-top: 3px !important;
          padding-left: 10px !important; flex: 1 1 auto !important; overflow: hidden !important;
          align-content: flex-start !important;
        }
        .events li { margin: 0 !important; }
        .footer { margin-top: 2px !important; font-size: 6pt !important; }
        .pdf-btn { display: none !important; }
      `;
      document.head.appendChild(styleEl);

      // 2) Força largura útil (A4 paisagem 297mm - 12mm de margem = 285mm)
      page.style.width = '285mm';
      page.style.maxWidth = 'none';
      page.style.padding = '0';
      page.style.margin = '0';
      page.style.background = '#fff';

      await new Promise(r => requestAnimationFrame(() => requestAnimationFrame(r)));

      // 3) Captura
      const canvas = await html2canvas(page, {
        scale: 2,
        useCORS: true,
        backgroundColor: '#ffffff',
        logging: false,
        windowWidth: page.scrollWidth,
        windowHeight: page.scrollHeight
      });

      // 4) jsPDF com margem de 6mm em todos os lados
      const jsPDFCtor = (window.jspdf && window.jspdf.jsPDF) || window.jsPDF;
      if (!jsPDFCtor) throw new Error('jsPDF não carregou');

      const pdf = new jsPDFCtor({
        unit: 'mm',
        format: 'a4',
        orientation: 'landscape'
      });

      const pdfW = pdf.internal.pageSize.getWidth();   // 297
      const pdfH = pdf.internal.pageSize.getHeight();  // 210
      const margin = 6;                                // margem em mm

      const availW = pdfW - margin * 2;                // 285
      const availH = pdfH - margin * 2;                // 198

      const imgData = canvas.toDataURL('image/jpeg', 0.98);
      const imgRatio = canvas.width / canvas.height;
      const availRatio = availW / availH;

      let drawW, drawH;
      if (imgRatio > availRatio) {
        drawW = availW;
        drawH = availW / imgRatio;
      } else {
        drawH = availH;
        drawW = availH * imgRatio;
      }

      // Centraliza a imagem na área útil (caso sobre espaço em uma dimensão)
      const offsetX = margin + (availW - drawW) / 2;
      const offsetY = margin + (availH - drawH) / 2;

      pdf.addImage(imgData, 'JPEG', offsetX, offsetY, drawW, drawH);
      pdf.save('Calendario-2027-UNIALFA.pdf');

    } catch (err) {
      console.error('Erro ao gerar PDF:', err);
      alert('Não foi possível gerar o PDF: ' + (err && err.message ? err.message : err));
    } finally {
      const st = document.getElementById('__pdf_print_style__');
      if (st) st.remove();
      if (prevStyle) page.setAttribute('style', prevStyle);
      else page.removeAttribute('style');

      btn.disabled = false;
      btn.innerHTML = original;
    }
  });
})();
</script>
</body>
</html>
