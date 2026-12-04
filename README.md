<!-- ============================================================
     Véu — Seletor de idioma (EN / PT-BR / ES) · padrão EN
     Drop-in: cole o <style>, o botão e o <script> na sua página.
     1) Marque cada texto traduzível com data-i18n="chave"
        OU use blocos por idioma: data-lang="en|pt|es"
     Este switcher suporta OS DOIS modos.
     ============================================================ -->

<!-- 1. BOTÃO DE BANDEIRAS (coloque onde quiser, ex: topo/header) -->
<div class="veu-lang" role="group" aria-label="Language">
  <button type="button" class="veu-lang__btn" data-set-lang="en" aria-label="English">🇺🇸 <span>EN</span></button>
  <button type="button" class="veu-lang__btn" data-set-lang="pt" aria-label="Português (Brasil)">🇧🇷 <span>PT</span></button>
  <button type="button" class="veu-lang__btn" data-set-lang="es" aria-label="Español">🇪🇸 <span>ES</span></button>
</div>

<!-- 2. ESTILO -->
<style>
  .veu-lang{display:inline-flex;gap:6px;padding:4px;border-radius:999px;background:rgba(108,92,231,.08);backdrop-filter:blur(4px)}
  .veu-lang__btn{display:inline-flex;align-items:center;gap:6px;border:0;cursor:pointer;
    font:600 14px/1 system-ui,sans-serif;color:#2d3436;background:transparent;
    padding:7px 12px;border-radius:999px;transition:all .15s ease}
  .veu-lang__btn:hover{background:rgba(108,92,231,.15)}
  .veu-lang__btn[aria-current="true"]{background:#6c5ce7;color:#fff;box-shadow:0 2px 8px rgba(108,92,231,.4)}
  .veu-lang__btn span{letter-spacing:.3px}
  /* esconde blocos de idioma que não estão ativos (modo data-lang) */
  [data-lang]{display:none}
  [data-lang].veu-lang-on{display:revert}
</style>

<!-- 3. SCRIPT (uma vez por página, no fim do <body>) -->
<script>
(function(){
  var SUPPORTED = ['en','pt','es'];
  var DEFAULT   = 'en';                 // padrão EN
  var KEY = 'veu_lang';

  function pick(){
    var saved = localStorage.getItem(KEY);
    if (saved && SUPPORTED.indexOf(saved) > -1) return saved;
    // tenta o idioma do navegador; se não suportado, cai no padrão EN
    var nav = (navigator.language || 'en').slice(0,2).toLowerCase();
    nav = (nav === 'pt') ? 'pt' : (nav === 'es') ? 'es' : 'en';
    return SUPPORTED.indexOf(nav) > -1 ? nav : DEFAULT;
  }

  // ==== TRADUÇÕES (modo data-i18n). Preencha com os seus textos. ====
  var I18N = {
    en: { tagline: 'Per-app privacy for rooted Android',
          cta: 'Try free for 1 hour', plans: 'Plans' },
    pt: { tagline: 'Privacidade por app para Android com root',
          cta: 'Testar grátis por 1 hora', plans: 'Planos' },
    es: { tagline: 'Privacidad por app para Android con root',
          cta: 'Probar gratis por 1 hora', plans: 'Planes' }
  };

  function apply(lang){
    document.documentElement.setAttribute('lang', lang);
    // modo data-i18n: substitui texto por chave
    document.querySelectorAll('[data-i18n]').forEach(function(el){
      var k = el.getAttribute('data-i18n');
      if (I18N[lang] && I18N[lang][k] != null) el.textContent = I18N[lang][k];
    });
    // modo data-lang: mostra só os blocos do idioma ativo
    document.querySelectorAll('[data-lang]').forEach(function(el){
      el.classList.toggle('veu-lang-on', el.getAttribute('data-lang') === lang);
    });
    // estado dos botões
    document.querySelectorAll('[data-set-lang]').forEach(function(b){
      b.setAttribute('aria-current', b.getAttribute('data-set-lang') === lang ? 'true' : 'false');
    });
    localStorage.setItem(KEY, lang);
  }

  document.querySelectorAll('[data-set-lang]').forEach(function(b){
    b.addEventListener('click', function(){ apply(b.getAttribute('data-set-lang')); });
  });

  apply(pick());
})();
</script>

<!-- ============================================================
  COMO USAR

  Modo A (recomendado p/ textos curtos) — data-i18n:
    <h2 data-i18n="tagline">Per-app privacy for rooted Android</h2>
    <a data-i18n="cta" href="https://veuprivacidade.com.br">Try free for 1 hour</a>
    ...e adicione as chaves no objeto I18N acima (en/pt/es).

  Modo B (p/ parágrafos/blocos inteiros) — data-lang:
    <div data-lang="en"> ...texto inglês... </div>
    <div data-lang="pt"> ...texto português... </div>
    <div data-lang="es"> ...texto espanhol... </div>
    (só o bloco do idioma ativo aparece; padrão EN)

  Os dois modos funcionam juntos. A escolha fica salva no navegador.
  ============================================================ -->
