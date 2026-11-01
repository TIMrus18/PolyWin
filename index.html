<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<title>Калькулятор вилок</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
  :root {
    --fb-bg: #ffffff; --fb-card: #f1f2f4; --fb-text: #111418; --fb-hint: #7d838c;
    --fb-accent: #2f80ed; --fb-accent-text: #ffffff; --fb-line: rgba(0,0,0,.08);
    --good: #1fa65a; --bad: #d9534f; --warn: #e0a100;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --fb-bg: #17212b; --fb-card: #202c38; --fb-text: #f2f4f6; --fb-hint: #8b98a5;
      --fb-accent: #3d8fe8; --fb-line: rgba(255,255,255,.08);
      --good: #3ccf7a; --bad: #ef6b66; --warn: #f0b429;
    }
  }
  :root {
    --bg: var(--tg-theme-bg-color, var(--fb-bg));
    --card: var(--tg-theme-secondary-bg-color, var(--fb-card));
    --text: var(--tg-theme-text-color, var(--fb-text));
    --hint: var(--tg-theme-hint-color, var(--fb-hint));
    --accent: var(--tg-theme-button-color, var(--fb-accent));
    --accent-text: var(--tg-theme-button-text-color, var(--fb-accent-text));
    --line: var(--fb-line);
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body { margin: 0; background: var(--bg); color: var(--text);
    font: 16px/1.4 -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
  body { padding: 14px 14px calc(24px + env(safe-area-inset-bottom)); }
  .wrap { max-width: 480px; margin: 0 auto; }
  [hidden] { display: none !important; }
  h1 { font-size: 20px; margin: 4px 2px 2px; }
  .sub { color: var(--hint); font-size: 13px; margin: 0 2px 14px; }

  .card { background: var(--card); border-radius: 14px; padding: 14px; margin-bottom: 12px; }
  .card h2 { font-size: 13px; font-weight: 600; text-transform: uppercase; letter-spacing: .04em;
    color: var(--hint); margin: 0 0 10px; }

  .seg { display: flex; background: var(--bg); border-radius: 10px; padding: 3px; gap: 3px; margin-bottom: 10px; }
  .seg button { flex: 1; border: 0; background: transparent; color: var(--hint); padding: 8px 4px;
    border-radius: 8px; font: inherit; font-size: 14px; cursor: pointer; }
  .seg button[aria-pressed="true"] { background: var(--accent); color: var(--accent-text); font-weight: 600; }
  #segView { margin-bottom: 12px; }
  #segView button { font-size: 13px; padding: 9px 2px; }

  label.field { display: block; }
  .lbl { display: block; font-size: 13px; color: var(--hint); margin-bottom: 4px; }
  .inp { display: flex; align-items: center; background: var(--bg); border-radius: 10px;
    border: 1px solid transparent; padding: 0 12px; }
  .inp:focus-within { border-color: var(--accent); }
  .inp input { flex: 1; min-width: 0; width: 100%; border: 0; outline: 0; background: transparent;
    color: var(--text); font: inherit; font-size: 18px; font-weight: 600; padding: 11px 0; }
  .inp input.txt { font-size: 16px; font-weight: 500; }
  .inp .unit { color: var(--hint); font-size: 15px; margin-left: 8px; }

  .row { display: flex; gap: 10px; }
  .row > * { flex: 1; min-width: 0; }
  .gap { margin-top: 10px; }
  .hintline { font-size: 13px; color: var(--hint); margin-top: 8px; }
  .hintline b { color: var(--text); }
  .warnline { font-size: 13px; color: var(--warn); margin: 0 0 10px; }

  .check { display: flex; align-items: center; gap: 10px; margin: 12px 0 0; font-size: 15px; cursor: pointer; }
  .check input { width: 20px; height: 20px; accent-color: var(--accent); }
  .feebox { margin-top: 10px; }

  .badge { display: inline-block; padding: 4px 10px; border-radius: 999px; font-size: 13px; font-weight: 700; }
  .badge.good { background: color-mix(in srgb, var(--good) 18%, transparent); color: var(--good); }
  .badge.bad  { background: color-mix(in srgb, var(--bad) 18%, transparent);  color: var(--bad); }
  .badge.warn { background: color-mix(in srgb, var(--warn) 20%, transparent); color: var(--warn); }

  .big { font-size: 34px; font-weight: 800; margin: 8px 0 2px; letter-spacing: -.02em; }
  .big.good { color: var(--good); } .big.bad { color: var(--bad); } .big.warn { color: var(--warn); }
  .profit { color: var(--hint); font-size: 15px; margin-bottom: 12px; }
  .profit b { color: var(--text); }
  .pos { color: var(--good); } .neg { color: var(--bad); }

  .legs { display: grid; gap: 8px; }
  .leg { background: var(--bg); border-radius: 12px; padding: 12px; }
  .leg .top { display: flex; justify-content: space-between; align-items: baseline; gap: 8px; }
  .leg .name { font-weight: 600; overflow-wrap: anywhere; }
  .leg .odd { color: var(--hint); font-size: 14px; }
  .leg .stake { font-size: 24px; font-weight: 800; margin-top: 2px; }
  .leg .meta { color: var(--hint); font-size: 13px; margin-top: 2px; }

  .stats { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }
  .stat { background: var(--bg); border-radius: 12px; padding: 10px 12px; }
  .stat .k { color: var(--hint); font-size: 12px; }
  .stat .v { font-weight: 700; font-size: 16px; margin-top: 2px; }
  .eq { background: var(--bg); border-radius: 12px; padding: 12px; margin-top: 10px; font-size: 14px; line-height: 1.45; }

  .btn { width: 100%; border: 0; border-radius: 12px; padding: 14px; font: inherit; font-size: 16px; font-weight: 600;
    background: var(--accent); color: var(--accent-text); cursor: pointer; margin-top: 4px; }
  .btn:disabled { opacity: .45; }
  .btn.secondary { background: var(--card); color: var(--text); }
  .card .btn.secondary { background: var(--bg); }
  .btnrow { display: flex; gap: 8px; }
  .btnrow .btn { flex: 1; margin-top: 0; }
  .note { color: var(--hint); font-size: 12px; margin: 12px 4px 0; }
  .empty { color: var(--hint); font-size: 14px; padding: 6px 0 2px; }

  /* список ставок */
  .bgrid { display: grid; grid-template-columns: minmax(0,1.4fr) minmax(0,1fr) minmax(0,1.15fr) minmax(0,.8fr) 36px;
    gap: 6px; align-items: center; }
  .bgrid.cols { font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .04em;
    color: var(--hint); margin: 0 0 4px; padding-left: 2px; }
  .bgrid .inp { padding: 0 8px; }
  .bgrid .inp input { font-size: 16px; padding: 10px 0; }
  .sel { position: relative; }
  .sel select { width: 100%; height: 42px; -webkit-appearance: none; appearance: none; border: 1px solid transparent;
    border-radius: 10px; background: var(--bg); color: var(--text); font: inherit; font-size: 15px; font-weight: 600;
    padding: 0 20px 0 8px; outline: 0; text-overflow: ellipsis; }
  .sel select:focus { border-color: var(--accent); }
  .sel::after { content: '▾'; position: absolute; right: 7px; top: 50%; transform: translateY(-50%);
    color: var(--hint); pointer-events: none; font-size: 12px; }
  .xbtn { height: 42px; border: 0; border-radius: 10px; font-size: 20px; line-height: 1; cursor: pointer;
    background: color-mix(in srgb, var(--bad) 14%, transparent); color: var(--bad); }
  .bet { margin-bottom: 2px; }
  .rowmeta { display: flex; justify-content: space-between; align-items: center; gap: 8px;
    font-size: 12px; color: var(--hint); margin: 5px 2px 10px; }
  .polychk { display: flex; align-items: center; gap: 6px; cursor: pointer; }
  .polychk input { width: 16px; height: 16px; accent-color: var(--accent); margin: 0; }
  #bGo { margin-top: 8px; }

  /* история */
  .hitem { background: var(--card); border-radius: 14px; padding: 12px 14px; margin-bottom: 10px; }
  .htop { display: flex; justify-content: space-between; align-items: baseline; gap: 8px; }
  .htitle { font-weight: 700; overflow-wrap: anywhere; }
  .hdate { color: var(--hint); font-size: 12px; white-space: nowrap; }
  .hmeta { color: var(--hint); font-size: 13px; margin-top: 3px; overflow-wrap: anywhere; }
  .hres { margin-top: 8px; font-size: 14px; overflow-wrap: anywhere; }
  .hres b { font-weight: 700; }
  .hbtns { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 10px; }
  .mini { border: 0; border-radius: 8px; padding: 8px 10px; font: inherit; font-size: 13px;
    background: var(--bg); color: var(--text); cursor: pointer; max-width: 100%; overflow-wrap: anywhere; }
  .mini[aria-pressed="true"] { background: var(--accent); color: var(--accent-text); font-weight: 600; }
  .mini.danger { color: var(--bad); }
</style>
</head>
<body>
<div class="wrap">
  <h1>Калькулятор вилок</h1>
  <p class="sub">Polymarket + букмекер · расчёт ставок с комиссией</p>

  <div class="seg" id="segView">
    <button type="button" data-val="calc" aria-pressed="true">Расчёт вилки</button>
    <button type="button" data-val="bets" aria-pressed="false">Мои ставки</button>
    <button type="button" data-val="hist" aria-pressed="false" id="tabHist">История</button>
  </div>

  <!-- ===================== РАСЧЁТ ВИЛКИ ===================== -->
  <div id="viewCalc">
    <section class="card">
      <h2>Polymarket (нога A)</h2>
      <div class="seg" id="segPType">
        <button type="button" data-val="cents" aria-pressed="true">Цена, ¢</button>
        <button type="button" data-val="odds" aria-pressed="false">Коэффициент</button>
      </div>
      <label class="field">
        <span class="lbl" id="pLabel">Цена акции</span>
        <div class="inp"><input id="pIn" type="text" inputmode="decimal" autocomplete="off" placeholder="54"><span class="unit" id="pUnit">¢</span></div>
      </label>
      <label class="check"><input type="checkbox" id="feeOn" checked> Учитывать комиссию тейкера</label>
      <div class="feebox" id="feeBox">
        <label class="field">
          <span class="lbl">Ставка комиссии (спорт/киберспорт ~5%)</span>
          <div class="inp"><input id="fee" type="text" inputmode="decimal" autocomplete="off" value="5"><span class="unit">%</span></div>
        </label>
      </div>
      <div class="hintline" id="pHint"></div>
    </section>

    <section class="card">
      <h2>Букмекер (нога B)</h2>
      <span class="lbl">Валюта букмекера</span>
      <div class="seg" id="segBCur">
        <button type="button" data-val="rub" aria-pressed="true">₽ Рубли</button>
        <button type="button" data-val="usd" aria-pressed="false">$ Доллары</button>
      </div>
      <label class="field">
        <span class="lbl">Коэффициент на противоположный исход</span>
        <div class="inp"><input id="wIn" type="text" inputmode="decimal" autocomplete="off" placeholder="2.27"><span class="unit">×</span></div>
      </label>
    </section>

    <section class="card">
      <h2>Сумма</h2>
      <div class="seg" id="segMode">
        <button type="button" data-val="bank" aria-pressed="true">Общий банк</button>
        <button type="button" data-val="a" aria-pressed="false">Ставка A</button>
        <button type="button" data-val="b" aria-pressed="false">Ставка B</button>
      </div>
      <div class="row">
        <label class="field">
          <span class="lbl" id="amtLabel">Банк</span>
          <div class="inp"><input id="amt" type="text" inputmode="decimal" autocomplete="off" value="100"><span class="unit" id="amtUnit">$</span></div>
        </label>
        <label class="field">
          <span class="lbl" id="rateLbl">Курс (необяз.)</span>
          <div class="inp"><input id="rate" type="text" inputmode="decimal" autocomplete="off" placeholder="95"><span class="unit">₽/$</span></div>
        </label>
      </div>
      <div class="hintline" id="amtHint">Банк и ставка на Poly считаются в долларах.</div>
    </section>

    <section class="card" id="result">
      <h2>Результат</h2>
      <div id="resEmpty" class="empty">Введи цену на Polymarket и коэффициент букмекера.</div>
      <div id="resBody" hidden>
        <span class="badge" id="badge"></span>
        <div class="big" id="roi"></div>
        <div class="profit" id="profit"></div>

        <div class="legs">
          <div class="leg">
            <div class="top"><span class="name">Polymarket</span><span class="odd" id="aOdd"></span></div>
            <div class="stake" id="aStake"></div>
            <div class="meta" id="aMeta"></div>
          </div>
          <div class="leg">
            <div class="top"><span class="name">Букмекер</span><span class="odd" id="bOdd"></span></div>
            <div class="stake" id="bStake"></div>
            <div class="meta" id="bMeta"></div>
          </div>
        </div>

        <div class="stats">
          <div class="stat"><div class="k">Всего вложить</div><div class="v" id="sTotal"></div></div>
          <div class="stat"><div class="k">Вернётся</div><div class="v" id="sReturn"></div></div>
          <div class="stat"><div class="k">Маржа (1/A + 1/B)</div><div class="v" id="sMargin"></div></div>
          <div class="stat"><div class="k">Комиссия Poly</div><div class="v" id="sFee"></div></div>
        </div>
      </div>
    </section>

    <button class="btn" id="copy" disabled>Скопировать расчёт</button>
    <p class="note">Комиссия Polymarket берётся с тейкера и добавляется СВЕРХУ к сумме ордера: комиссия = акции × ставка × p × (1 − p), поэтому в поле ордера вводи крупную цифру «Ставка Poly», а итог спишется с учётом комиссии. Эффективный коэффициент = 1 / (p × (1 + ставка × (1 − p))). Мейкер-ордера (лимитные) комиссию не платят. Проверяй ставку на реальном рынке перед сделкой.</p>
  </div>

  <!-- ===================== МОИ СТАВКИ ===================== -->
  <div id="viewBets" hidden>
    <section class="card">
      <h2>Курс, комиссия, команды</h2>
      <div class="row">
        <label class="field">
          <span class="lbl">Курс USD/RUB</span>
          <div class="inp"><input id="b_rate" type="text" inputmode="decimal" autocomplete="off" enterkeyhint="done" placeholder="95"><span class="unit">₽/$</span></div>
        </label>
        <label class="field">
          <span class="lbl">Комиссия Poly</span>
          <div class="inp"><input id="b_fee" type="text" inputmode="decimal" autocomplete="off" enterkeyhint="done" value="5"><span class="unit">%</span></div>
        </label>
      </div>
      <div class="row gap">
        <label class="field">
          <span class="lbl">Команда А (необяз.)</span>
          <div class="inp"><input id="b_nameA" class="txt" type="text" autocomplete="off" enterkeyhint="done" maxlength="40" placeholder="Команда А"></div>
        </label>
        <label class="field">
          <span class="lbl">Команда Б (необяз.)</span>
          <div class="inp"><input id="b_nameB" class="txt" type="text" autocomplete="off" enterkeyhint="done" maxlength="40" placeholder="Команда Б"></div>
        </label>
      </div>
    </section>

    <section class="card">
      <h2>Ваши ставки</h2>
      <div class="bgrid cols"><span>Команда</span><span>Кэф</span><span>Сумма</span><span>Вал.</span><span></span></div>
      <div id="betsList"></div>
      <button class="btn secondary" id="bAdd" type="button">+ Добавить ставку</button>
      <button class="btn" id="bGo" type="button">Посчитать профит</button>
      <div class="hintline">Кэф на Polymarket = 1 / цена акции (цена 54¢ → 1.852). Для ставки на Poly вводи сумму ордера («Стоимость») и отметь «Poly»: комиссия добавится сверху к затратам, выплата = сумма × кэф.</div>
    </section>

    <section class="card" id="bResCard">
      <h2>Профит по ставкам</h2>
      <div id="bEmpty" class="empty">Добавь ставки: кэф больше 1 и сумма.</div>
      <div id="bBody" hidden>
        <span class="badge" id="bBadge"></span>
        <div class="big" id="bBig"></div>
        <div class="profit" id="bSub"></div>
        <div class="warnline" id="bWarn" hidden></div>

        <div class="legs">
          <div class="leg">
            <div class="top"><span class="name" id="bO1n"></span></div>
            <div class="stake" id="bO1"></div>
            <div class="meta" id="bO1r"></div>
          </div>
          <div class="leg">
            <div class="top"><span class="name" id="bO2n"></span></div>
            <div class="stake" id="bO2"></div>
            <div class="meta" id="bO2r"></div>
          </div>
        </div>

        <div class="stats">
          <div class="stat"><div class="k">Вложено всего</div><div class="v" id="bTotal"></div></div>
          <div class="stat"><div class="k">Лучший исход</div><div class="v" id="bBest"></div></div>
        </div>
        <div class="eq" id="bEq"></div>

        <div class="row gap">
          <label class="field">
            <span class="lbl" id="bEqLA">Кэф докупки</span>
            <div class="inp"><input id="b_eqA" type="text" inputmode="decimal" autocomplete="off" enterkeyhint="done" placeholder="средний"><span class="unit">×</span></div>
          </label>
          <label class="field">
            <span class="lbl" id="bEqLB">Кэф докупки</span>
            <div class="inp"><input id="b_eqB" type="text" inputmode="decimal" autocomplete="off" enterkeyhint="done" placeholder="средний"><span class="unit">×</span></div>
          </label>
        </div>
        <div class="hintline">Кэф докупки указывай с учётом комиссии. Если пусто, берётся средний по уже сделанным ставкам на эту команду.</div>
      </div>
    </section>

    <section class="card">
      <h2>Запись в историю</h2>
      <div class="btnrow">
        <button class="btn" id="bSave" disabled>Сохранить в историю</button>
        <button class="btn secondary" id="bReset">Очистить</button>
      </div>
    </section>
    <p class="note">Профит считается от суммы всех ставок: если выиграла команда А, платят ставки на неё, а остальные сгорают, и наоборот. Рубли пересчитываются в доллары по курсу.</p>
  </div>

  <!-- ===================== ИСТОРИЯ ===================== -->
  <div id="viewHist" hidden>
    <section class="card">
      <h2>Итоги</h2>
      <div id="hEmpty" class="empty">Пока пусто. Во вкладке «Мои ставки» нажми «Сохранить в историю».</div>
      <div id="hSum" class="stats" style="margin-top:0" hidden>
        <div class="stat"><div class="k">Реализовано</div><div class="v" id="hReal"></div></div>
        <div class="stat"><div class="k">Закрыто ставок</div><div class="v" id="hClosed"></div></div>
        <div class="stat"><div class="k">Ждут, минимум</div><div class="v" id="hPendMin"></div></div>
        <div class="stat"><div class="k">Ждут, максимум</div><div class="v" id="hPendMax"></div></div>
      </div>
    </section>
    <div id="histList"></div>
    <div class="btnrow" id="hBtns" hidden>
      <button class="btn secondary" id="hCopy">Копировать список</button>
      <button class="btn secondary" id="hClear">Очистить историю</button>
    </div>
    <p class="note">История хранится на этом устройстве, внутри Telegram. Отметь, кто выиграл, чтобы увидеть реализованный профит.</p>
  </div>
</div>

<script>
(function () {
  var tg = window.Telegram && window.Telegram.WebApp;
  if (tg) { try { tg.ready(); tg.expand(); } catch (e) {} }

  var $ = function (id) { return document.getElementById(id); };
  var el = {
    pIn: $('pIn'), fee: $('fee'), feeOn: $('feeOn'), feeBox: $('feeBox'), wIn: $('wIn'),
    amt: $('amt'), rate: $('rate'), pLabel: $('pLabel'), pUnit: $('pUnit'), pHint: $('pHint'),
    amtLabel: $('amtLabel'), amtUnit: $('amtUnit'), amtHint: $('amtHint'), rateLbl: $('rateLbl'), copy: $('copy')
  };
  var state = { pType: 'cents', mode: 'bank', bCur: 'rub' };
  var view = 'calc';
  var lastText = '';

  /* ---------- утилиты ---------- */
  function num(s) {
    if (s === null || s === undefined) return NaN;
    var v = parseFloat(String(s).replace(',', '.').replace(/\s/g, ''));
    return isNaN(v) ? NaN : v;
  }
  function fmt(v, d) { return v.toLocaleString('ru-RU', { minimumFractionDigits: d, maximumFractionDigits: d }); }
  function usd(v) { return '$' + fmt(v, 2); }
  function rub(v) { return fmt(v, 0) + ' ₽'; }
  function sgn(v) { return (v >= 0 ? '+' : '−') + usd(Math.abs(v)); }
  function sgnRub(v) { return (v >= 0 ? '+' : '−') + fmt(Math.abs(v), 0) + ' ₽'; }
  function cls(v) { return v >= 0 ? 'pos' : 'neg'; }
  function toFrac(p) { return p > 1 ? p / 100 : p; }
  function esc(s) {
    return String(s).replace(/[&<>"']/g, function (c) {
      return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
    });
  }
  function haptic(kind) {
    try { if (tg && tg.HapticFeedback) tg.HapticFeedback.notificationOccurred(kind); } catch (e) {}
  }
  function curSym() { return state.bCur === 'rub' ? '₽' : '$'; }

  /* ---------- сегменты ---------- */
  function setSeg(id, val) {
    var btns = $(id).querySelectorAll('button');
    for (var i = 0; i < btns.length; i++) {
      btns[i].setAttribute('aria-pressed', btns[i].getAttribute('data-val') === val ? 'true' : 'false');
    }
  }
  function bindSeg(id, onPick) {
    $(id).addEventListener('click', function (e) {
      var b = e.target.closest('button');
      if (!b) return;
      onPick(b.getAttribute('data-val'));
    });
  }

  /* ---------- сохранение настроек ---------- */
  var KEY = 'arbcalc_v1';
  function save() {
    try {
      localStorage.setItem(KEY, JSON.stringify({
        pType: state.pType, mode: state.mode, bCur: state.bCur, feeOn: el.feeOn.checked,
        fee: el.fee.value, amt: el.amt.value, rate: el.rate.value
      }));
    } catch (e) {}
  }
  function load() {
    try {
      var s = JSON.parse(localStorage.getItem(KEY) || 'null');
      if (!s) return;
      if (s.pType) state.pType = s.pType;
      if (s.mode) state.mode = s.mode;
      if (s.bCur === 'rub' || s.bCur === 'usd') state.bCur = s.bCur;
      if (typeof s.feeOn === 'boolean') el.feeOn.checked = s.feeOn;
      if (s.fee) el.fee.value = s.fee;
      if (s.amt) el.amt.value = s.amt;
      if (s.rate) el.rate.value = s.rate;
    } catch (e) {}
  }

  /* ---------- применение состояния к интерфейсу ---------- */
  function applyPType() {
    setSeg('segPType', state.pType);
    if (state.pType === 'cents') {
      el.pLabel.textContent = 'Цена акции'; el.pUnit.textContent = '¢'; el.pIn.placeholder = '54';
    } else {
      el.pLabel.textContent = 'Коэффициент (брутто, 1/цена)'; el.pUnit.textContent = '×'; el.pIn.placeholder = '1.85';
    }
  }
  function applyMode() {
    setSeg('segMode', state.mode);
    el.amtLabel.textContent = state.mode === 'bank' ? 'Банк (на обе ноги)'
      : state.mode === 'a' ? 'Сумма ордера на Polymarket' : 'Ставка на букмекере';
    el.amtUnit.textContent = state.mode === 'b' ? curSym() : '$';
    el.amtHint.textContent = state.mode === 'b'
      ? 'Ставка на букмекере вводится в ' + (state.bCur === 'rub' ? 'рублях, нужен курс.' : 'долларах.')
      : 'Банк и ставка на Poly считаются в долларах.';
  }
  function applyBCur() {
    setSeg('segBCur', state.bCur);
    el.rateLbl.textContent = state.bCur === 'rub' ? 'Курс ₽/$ (для рублей)' : 'Курс (необяз.)';
    applyMode();
  }

  /* ---------- расчёт вилки ---------- */
  function calc() {
    var pv = num(el.pIn.value), price, gross;
    if (state.pType === 'cents') {
      if (!(pv > 0 && pv < 100)) return null;
      price = pv / 100; gross = 1 / price;
    } else {
      if (!(pv > 1)) return null;
      gross = pv; price = 1 / pv;
    }
    var feeRate = 0;
    if (el.feeOn.checked) {
      var f = num(el.fee.value);
      feeRate = (f >= 0 && f < 50) ? f / 100 : 0;
    }
    var oA = gross / (1 + feeRate * (1 - price));   // 1 акция стоит p·(1+ставка·(1−p)), выплата $1
    var oB = num(el.wIn.value);
    if (!(oB > 1) || !(oA > 1)) return { partial: true, price: price, gross: gross, oA: oA, feeRate: feeRate };

    var margin = 1 / oA + 1 / oB;
    var rate = num(el.rate.value);
    var out = { price: price, gross: gross, oA: oA, oB: oB, feeRate: feeRate, margin: margin,
                roi: (1 / margin - 1) * 100, rate: rate };
    var amt = num(el.amt.value);
    if (!(amt > 0)) return out;

    var amtUsd = amt;
    if (state.mode === 'b' && state.bCur === 'rub') {
      if (!(rate > 0)) { out.needRate = true; return out; }
      amtUsd = amt / rate;
    }

    var sA, sB, R;
    if (state.mode === 'bank') { R = amtUsd / margin; sA = R / oA; sB = R / oB; }
    else if (state.mode === 'a') { sA = amtUsd * (1 + feeRate * (1 - price)); R = sA * oA; sB = R / oB; }   // введена сумма ОРДЕРА, комиссия сверху
    else { sB = amtUsd; R = sB * oB; sA = R / oA; }

    out.sA = sA; out.sB = sB; out.R = R; out.S = sA + sB; out.profit = R - out.S;
    // sA — всего с комиссией; в поле ордера на Polymarket вводится меньшая сумма, комиссия добавляется сверху
    out.order = sA / (1 + feeRate * (1 - price));
    out.feeUsd = sA - out.order;
    out.sharesBuy = out.order / price;
    return out;
  }

  function render() {
    var r = calc();

    if (r && r.oA) {
      el.pHint.innerHTML = 'Цена <b>' + fmt(r.price * 100, 1) + '¢</b> → брутто <b>' + fmt(r.gross, 3) +
        '</b>, после комиссии <b>' + fmt(r.oA, 3) + '</b>';
    } else {
      el.pHint.textContent = '';
    }

    var empty = $('resEmpty'), body = $('resBody');
    lastText = '';
    el.copy.disabled = true;

    if (!r || r.partial) {
      empty.hidden = false; body.hidden = true;
      empty.textContent = r && r.partial ? 'Введи коэффициент букмекера (больше 1).' : 'Введи цену на Polymarket и коэффициент букмекера.';
      return;
    }
    empty.hidden = true; body.hidden = false;

    var good = r.roi > 0;
    var badge = $('badge');
    badge.className = 'badge ' + (good ? 'good' : 'bad');
    badge.textContent = good ? 'Вилка есть' : 'Вилки нет';
    var big = $('roi');
    big.className = 'big ' + (good ? 'good' : 'bad');
    big.textContent = (r.roi >= 0 ? '+' : '') + fmt(r.roi, 2) + '%';

    $('aOdd').textContent = '× ' + fmt(r.oA, 3) + (r.feeRate ? ' (net)' : '');
    $('bOdd').textContent = '× ' + fmt(r.oB, 3);
    $('sMargin').textContent = fmt(r.margin, 4);

    if (r.sA === undefined) {
      $('profit').innerHTML = r.needRate ? 'Для ставки в рублях укажи курс ₽/$.' : 'Введи сумму, чтобы получить ставки.';
      $('aStake').textContent = '—'; $('bStake').textContent = '—';
      $('aMeta').textContent = ''; $('bMeta').textContent = '';
      $('sTotal').textContent = '—'; $('sReturn').textContent = '—'; $('sFee').textContent = '—';
      return;
    }

    $('profit').innerHTML = (r.profit >= 0 ? 'Гарантированный профит ' : 'Гарантированный убыток ') +
      '<b>' + sgn(r.profit) + '</b>';
    $('aStake').textContent = usd(r.order);
    $('aMeta').textContent = (r.feeRate ? '+ комиссия ' + usd(r.feeUsd) + ' = ' + usd(r.sA) + ' всего · ' : '') +
      '≈ ' + fmt(r.sharesBuy, 2) + ' акций по ' + fmt(r.price * 100, 1) + '¢';

    var bText;
    if (state.bCur === 'rub' && r.rate > 0) {
      $('bStake').textContent = rub(r.sB * r.rate);
      $('bMeta').textContent = '≈ ' + usd(r.sB) + ' по курсу ' + fmt(r.rate, 2);
      bText = rub(r.sB * r.rate) + ' (' + usd(r.sB) + ')';
    } else {
      $('bStake').textContent = usd(r.sB);
      $('bMeta').textContent = state.bCur === 'rub' ? 'Укажи курс ₽/$, чтобы увидеть рубли' :
        (r.rate > 0 ? '≈ ' + rub(r.sB * r.rate) : '');
      bText = usd(r.sB);
    }
    $('sTotal').textContent = usd(r.S);
    $('sReturn').textContent = usd(r.R);
    $('sFee').textContent = r.feeRate ? usd(r.feeUsd) : 'нет';

    lastText =
      'Вилка: ' + (good ? '+' : '') + fmt(r.roi, 2) + '% | профит ' + sgn(r.profit) + '\n' +
      'Poly: ввести в ордер ' + usd(r.order) + (r.feeRate ? ' (+комиссия ' + usd(r.feeUsd) + ' = ' + usd(r.sA) + ' всего)' : '') + ' @ ' + fmt(r.price * 100, 1) + '¢ (кэф ' + fmt(r.oA, 3) + (r.feeRate ? ' после комиссии' : '') + ')\n' +
      'Букмекер: ' + bText + ' @ ' + fmt(r.oB, 2) + '\n' +
      'Банк: ' + usd(r.S) + ' → вернётся ' + usd(r.R);
    el.copy.disabled = false;
  }

  function onChange() { save(); render(); }

  /* =====================================================
     МОИ СТАВКИ: список ставок на две команды
     ===================================================== */
  var BKEY = 'arbcalc_bets_v2';
  var DEF_A = 'Команда А', DEF_B = 'Команда Б';
  var bf = { rate: $('b_rate'), fee: $('b_fee'), nameA: $('b_nameA'), nameB: $('b_nameB'),
             eqA: $('b_eqA'), eqB: $('b_eqB') };
  var listEl = $('betsList');
  var bets = [];
  var seq = 0;
  var lastBets = null;     // последний валидный расчёт (для сохранения в историю)
  var editId = null;       // id записи истории, которую правим

  function nameOf(s) {
    var v = (s === 'a' ? bf.nameA : bf.nameB).value.trim();
    return v || (s === 'a' ? DEF_A : DEF_B);
  }
  function newBet(side, cur) {
    var c = cur || (side === 'a' ? 'usd' : 'rub');
    return { id: 'r' + (++seq), side: side, odds: '', amt: '', cur: c, poly: c === 'usd', pt: false };
  }
  function defaultBets() { return [newBet('a', 'usd'), newBet('b', 'rub')]; }
  function cleanBet(b) {
    if (!b || typeof b !== 'object') return null;
    return { id: 'r' + (++seq), side: b.side === 'b' ? 'b' : 'a',
      odds: typeof b.odds === 'string' ? b.odds : '', amt: typeof b.amt === 'string' ? b.amt : '',
      cur: b.cur === 'usd' ? 'usd' : 'rub', poly: !!b.poly, pt: !!b.pt };
  }
  function betById(id) {
    for (var i = 0; i < bets.length; i++) if (bets[i].id === id) return bets[i];
    return null;
  }

  function saveBets() {
    try {
      localStorage.setItem(BKEY, JSON.stringify({
        view: view, rate: bf.rate.value, fee: bf.fee.value, nameA: bf.nameA.value, nameB: bf.nameB.value,
        eqA: bf.eqA.value, eqB: bf.eqB.value, bets: bets
      }));
    } catch (e) {}
  }
  function loadBets() {
    try {
      var o = JSON.parse(localStorage.getItem(BKEY) || 'null');
      if (o && typeof o === 'object') {
        if (o.view === 'calc' || o.view === 'bets' || o.view === 'hist') view = o.view;
        ['rate', 'fee', 'nameA', 'nameB', 'eqA', 'eqB'].forEach(function (k) {
          if (typeof o[k] === 'string') bf[k].value = o[k];
        });
        if (Array.isArray(o.bets)) bets = o.bets.map(cleanBet).filter(Boolean).slice(0, 60);
      }
    } catch (e) {}
    if (!bets.length) bets = defaultBets();
  }

  function rowHtml(b) {
    return '<div class="bet" data-id="' + esc(b.id) + '">' +
      '<div class="bgrid">' +
        '<div class="sel"><select class="f-side" aria-label="Команда">' +
          '<option value="a"' + (b.side === 'a' ? ' selected' : '') + '>' + esc(nameOf('a')) + '</option>' +
          '<option value="b"' + (b.side === 'b' ? ' selected' : '') + '>' + esc(nameOf('b')) + '</option>' +
        '</select></div>' +
        '<div class="inp"><input class="f-odds" type="text" inputmode="decimal" autocomplete="off" enterkeyhint="done" placeholder="2.39" aria-label="Коэффициент" value="' + esc(b.odds) + '"></div>' +
        '<div class="inp"><input class="f-amt" type="text" inputmode="decimal" autocomplete="off" enterkeyhint="done" placeholder="100" aria-label="Сумма" value="' + esc(b.amt) + '"></div>' +
        '<div class="sel"><select class="f-cur" aria-label="Валюта">' +
          '<option value="usd"' + (b.cur === 'usd' ? ' selected' : '') + '>$</option>' +
          '<option value="rub"' + (b.cur === 'rub' ? ' selected' : '') + '>₽</option>' +
        '</select></div>' +
        '<button type="button" class="xbtn" aria-label="Удалить ставку">×</button>' +
      '</div>' +
      '<div class="rowmeta">' +
        '<label class="polychk"><input type="checkbox" class="f-poly"' + (b.poly ? ' checked' : '') + '> Poly (+комиссия сверху)</label>' +
        '<span class="rpay"></span>' +
      '</div></div>';
  }
  function renderRows() { listEl.innerHTML = bets.map(rowHtml).join(''); }

  function refreshNames() {
    var sels = listEl.querySelectorAll('.f-side');
    for (var i = 0; i < sels.length; i++) {
      sels[i].options[0].textContent = nameOf('a');
      sels[i].options[1].textContent = nameOf('b');
    }
    $('bEqLA').textContent = 'Кэф докупки: ' + nameOf('a');
    $('bEqLB').textContent = 'Кэф докупки: ' + nameOf('b');
  }

  function betsCalc() {
    var rate = num(bf.rate.value), hasRate = rate > 0;
    var f = num(bf.fee.value), fr = (f >= 0 && f < 50) ? f / 100 : 0;
    var c = { rate: rate, hasRate: hasRate, rows: [], needRate: false, skipped: 0,
              T: 0, PA: 0, PB: 0, SA: 0, SB: 0, nA: 0, nB: 0 };
    bets.forEach(function (b) {
      var o = num(b.odds), a = num(b.amt), info = { ok: false, text: '' };
      if (o > 1 && a > 0) {
        if (b.cur === 'rub' && !hasRate) {
          c.needRate = true; c.skipped++; info.text = 'нужен курс';
        } else {
          var u = b.cur === 'rub' ? a / rate : a;
          // Poly: u — сумма ордера («Стоимость»), комиссия платится сверху: u·ставка·(1−p), p = 1/кэф
          var fee = b.poly ? u * fr * (1 - 1 / o) : 0;
          var cost = u + fee;
          var pay = u * o;
          info = { ok: true, usd: cost, pay: pay,
                   text: 'выплата ' + usd(pay) + (hasRate ? ' (' + rub(pay * rate) + ')' : '') +
                         (fee > 0 ? ' · комиссия ' + usd(fee) : '') };
          c.T += cost;
          if (b.side === 'a') { c.PA += pay; c.SA += cost; c.nA++; }
          else { c.PB += pay; c.SB += cost; c.nB++; }
        }
      }
      c.rows.push(info);
    });
    c.n = c.nA + c.nB;
    return c;
  }

  function renderBets() {
    var c = betsCalc();
    var hasRate = c.hasRate, rate = c.rate;

    var rowEls = listEl.querySelectorAll('.bet');
    for (var i = 0; i < rowEls.length && i < c.rows.length; i++) {
      rowEls[i].querySelector('.rpay').textContent = c.rows[i].text;
    }
    refreshNames();

    var empty = $('bEmpty'), body = $('bBody');
    lastBets = null;
    if (!c.n) {
      empty.hidden = false; body.hidden = true;
      empty.textContent = c.needRate ? 'Есть ставки в рублях: укажи курс USD/RUB.'
                                     : 'Добавь ставки: кэф больше 1 и сумма.';
      $('bSave').disabled = true;
      return;
    }
    empty.hidden = true; body.hidden = false;

    var p1 = c.PA - c.T, p2 = c.PB - c.T;
    var mn = Math.min(p1, p2), mx = Math.max(p1, p2);

    var kind = mn > 0 ? 'good' : (mx > 0 ? 'warn' : 'bad');
    var kindText = kind === 'good' ? 'Гарантированный профит' : kind === 'warn' ? 'Есть риск убытка' : 'Убыток в обоих исходах';
    var badge = $('bBadge'), big = $('bBig');
    badge.className = 'badge ' + kind; badge.textContent = kindText;
    big.className = 'big ' + kind; big.textContent = sgn(mn);
    $('bSub').innerHTML = 'В худшем исходе · ROI <b>' + (mn >= 0 ? '+' : '−') + fmt(Math.abs(mn / c.T * 100), 2) + '%</b>';

    var warn = $('bWarn');
    if (c.skipped) {
      warn.hidden = false;
      warn.textContent = 'Не учтено ставок в рублях: ' + c.skipped + '. Укажи курс USD/RUB.';
    } else { warn.hidden = true; warn.textContent = ''; }

    $('bO1n').textContent = 'Победит ' + nameOf('a');
    $('bO2n').textContent = 'Победит ' + nameOf('b');
    var o1 = $('bO1'), o2 = $('bO2');
    o1.textContent = sgn(p1); o1.className = 'stake ' + cls(p1);
    o2.textContent = sgn(p2); o2.className = 'stake ' + cls(p2);
    $('bO1r').textContent = (hasRate ? sgnRub(p1 * rate) + ' · ' : '') + 'вложено ' + usd(c.SA) + ', ставок: ' + c.nA;
    $('bO2r').textContent = (hasRate ? sgnRub(p2 * rate) + ' · ' : '') + 'вложено ' + usd(c.SB) + ', ставок: ' + c.nB;

    $('bTotal').textContent = usd(c.T) + (hasRate ? ' (' + rub(c.T * rate) + ')' : '');
    $('bBest').textContent = sgn(mx);

    // выравнивание: докупаем на сторону с меньшим профитом
    var eq = $('bEq');
    var diff = p1 - p2;
    if (Math.abs(diff) < 0.01) {
      eq.innerHTML = 'Исходы уже выровнены: профит ≈ <b>' + sgn(mn) + '</b> в любом исходе.';
    } else {
      var weak = diff < 0 ? 'a' : 'b';
      var wName = nameOf(weak);
      var ov = num((weak === 'a' ? bf.eqA : bf.eqB).value);
      var avgO = weak === 'a' ? (c.SA > 0 ? c.PA / c.SA : 0) : (c.SB > 0 ? c.PB / c.SB : 0);
      var o = ov > 1 ? ov : avgO;
      if (o > 1) {
        var x = Math.abs(diff) / o;
        eq.innerHTML = 'Чтобы выровнять, докупи на <b>' + esc(wName) + '</b> ' + usd(x) +
          (hasRate ? ' (' + rub(x * rate) + ')' : '') + ' по кэфу ' + fmt(o, 2) +
          '. Профит станет <b>' + sgn(mx - x) + '</b> в любом исходе.';
      } else {
        eq.innerHTML = 'Чтобы выровнять, укажи кэф докупки на <b>' + esc(wName) + '</b> (поле ниже).';
      }
    }

    lastBets = { p1: p1, p2: p2, total: c.T, kind: kind, kindText: kindText,
                 sa: c.SA, sb: c.SB, na: c.nA, nb: c.nB };
    $('bSave').disabled = false;
  }

  function onBetsChange() { saveBets(); renderBets(); }

  /* ---------- события списка ставок ---------- */
  listEl.addEventListener('input', function (e) {
    var row = e.target.closest('.bet');
    if (!row) return;
    var b = betById(row.getAttribute('data-id'));
    if (!b) return;
    if (e.target.classList.contains('f-odds')) b.odds = e.target.value;
    else if (e.target.classList.contains('f-amt')) b.amt = e.target.value;
    else return;
    onBetsChange();
  });
  listEl.addEventListener('change', function (e) {
    var row = e.target.closest('.bet');
    if (!row) return;
    var b = betById(row.getAttribute('data-id'));
    if (!b) return;
    var t = e.target;
    if (t.classList.contains('f-side')) {
      b.side = t.value === 'b' ? 'b' : 'a';
    } else if (t.classList.contains('f-cur')) {
      b.cur = t.value === 'usd' ? 'usd' : 'rub';
      if (!b.pt) { b.poly = b.cur === 'usd'; row.querySelector('.f-poly').checked = b.poly; }
    } else if (t.classList.contains('f-poly')) {
      b.poly = t.checked; b.pt = true;
    } else { return; }
    onBetsChange();
  });
  listEl.addEventListener('click', function (e) {
    var x = e.target.closest('.xbtn');
    if (!x) return;
    var row = x.closest('.bet');
    var id = row && row.getAttribute('data-id');
    bets = bets.filter(function (b) { return b.id !== id; });
    renderRows(); refreshNames(); onBetsChange();
  });

  $('bAdd').addEventListener('click', function () {
    if (bets.length >= 60) return;
    var last = bets[bets.length - 1];
    var side = last && last.side === 'a' ? 'b' : 'a';
    var cur = null;
    for (var i = bets.length - 1; i >= 0; i--) { if (bets[i].side === side) { cur = bets[i].cur; break; } }
    if (!cur) cur = last ? (last.cur === 'usd' ? 'rub' : 'usd') : (side === 'a' ? 'usd' : 'rub');
    bets.push(newBet(side, cur));
    renderRows(); refreshNames(); onBetsChange();
  });

  $('bGo').addEventListener('click', function () {
    var a = document.activeElement;
    if (a && a.blur) a.blur();
    renderBets();
    haptic(lastBets ? 'success' : 'warning');
    try { var t = $('bResCard'); if (t && t.scrollIntoView) t.scrollIntoView({ behavior: 'smooth', block: 'start' }); } catch (e) {}
  });

  ['rate', 'fee', 'eqA', 'eqB'].forEach(function (k) { bf[k].addEventListener('input', onBetsChange); });
  ['nameA', 'nameB'].forEach(function (k) {
    bf[k].addEventListener('input', function () { refreshNames(); onBetsChange(); });
  });

  /* =====================================================
     ИСТОРИЯ
     ===================================================== */
  var HKEY = 'arbcalc_hist_v1';
  var hist = [];
  function loadHist() {
    try {
      var a = JSON.parse(localStorage.getItem(HKEY) || '[]');
      if (Array.isArray(a)) hist = a;
    } catch (e) {}
  }
  function saveHist() {
    try { localStorage.setItem(HKEY, JSON.stringify(hist.slice(0, 300))); return true; }
    catch (e) { return false; }
  }
  function updateTabCount() {
    $('tabHist').textContent = hist.length ? 'История (' + hist.length + ')' : 'История';
  }
  function realized(r) { return r.result === 'a' ? r.p1 : r.result === 'b' ? r.p2 : null; }
  function fmtDate(ts) {
    try {
      return new Date(ts).toLocaleString('ru-RU', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' });
    } catch (e) { return ''; }
  }
  function recTitle(r) { return r.title ? r.title : 'Без названия'; }
  function sideName(r, s) {
    if (r.bets) {
      var n = r.names || {};
      var v = n[s] ? String(n[s]).trim() : '';
      return v || (s === 'a' ? DEF_A : DEF_B);
    }
    return s === 'a' ? 'A (Poly)' : 'B (букмекер)';
  }
  function recMeta(r) {
    if (r.bets) {
      return sideName(r, 'a') + ': ' + (r.na || 0) + ' ст. на ' + usd(r.sa || 0) + ' · ' +
             sideName(r, 'b') + ': ' + (r.nb || 0) + ' ст. на ' + usd(r.sb || 0);
    }
    var f = r.f || {};
    var wTxt = r.cur === 'rub' ? fmt(num(f.wStake) || 0, 0) + ' ₽' : usd(num(f.wStake) || 0);
    return 'Poly ' + usd(num(f.pStake) || 0) + ' @ ' + (f.pPrice || '?') + '¢ · букмекер ' + wTxt +
      ' @ ' + (f.wOdd || '?');
  }

  function renderHist() {
    updateTabCount();
    var list = $('histList');
    var empty = $('hEmpty'), sum = $('hSum'), btns = $('hBtns');

    if (!hist.length) {
      empty.hidden = false; sum.hidden = true; btns.hidden = true; list.innerHTML = '';
      return;
    }
    empty.hidden = true; sum.hidden = false; btns.hidden = false;

    var real = 0, closed = 0, pMin = 0, pMax = 0, pending = 0;
    hist.forEach(function (r) {
      var v = realized(r);
      if (v === null) { pending++; pMin += Math.min(r.p1, r.p2); pMax += Math.max(r.p1, r.p2); }
      else { closed++; real += v; }
    });
    var hr = $('hReal');
    hr.textContent = closed ? sgn(real) : '—';
    hr.className = 'v ' + (closed ? cls(real) : '');
    $('hClosed').textContent = closed + ' из ' + hist.length;
    $('hPendMin').textContent = pending ? sgn(pMin) : '—';
    $('hPendMax').textContent = pending ? sgn(pMax) : '—';

    var html = '';
    hist.forEach(function (r) {
      var v = realized(r);
      var res;
      if (v === null) {
        res = '<span class="badge ' + esc(r.kind) + '">' + esc(r.kindText) + '</span> ' +
          'мин <b class="' + cls(Math.min(r.p1, r.p2)) + '">' + sgn(Math.min(r.p1, r.p2)) + '</b> · ' +
          'макс <b class="' + cls(Math.max(r.p1, r.p2)) + '">' + sgn(Math.max(r.p1, r.p2)) + '</b>';
      } else {
        res = 'Итог: выиграл ' + esc(sideName(r, r.result)) + ' → <b class="' + cls(v) + '">' + sgn(v) + '</b>';
      }
      html += '<div class="hitem" data-id="' + esc(r.id) + '">' +
        '<div class="htop"><span class="htitle">' + esc(recTitle(r)) + '</span><span class="hdate">' + esc(fmtDate(r.ts)) + '</span></div>' +
        '<div class="hmeta">' + esc(recMeta(r)) + '</div>' +
        '<div class="hres">' + res + '</div>' +
        '<div class="hbtns">' +
          '<button class="mini" data-act="a" aria-pressed="' + (r.result === 'a') + '">' + esc(sideName(r, 'a')) + ' выиграл</button>' +
          '<button class="mini" data-act="b" aria-pressed="' + (r.result === 'b') + '">' + esc(sideName(r, 'b')) + ' выиграл</button>' +
          '<button class="mini" data-act="open">Открыть</button>' +
          '<button class="mini danger" data-act="del">Удалить</button>' +
        '</div></div>';
    });
    list.innerHTML = html;
  }

  function askConfirm(text, cb) {
    try {
      if (tg && tg.showConfirm) { tg.showConfirm(text, function (ok) { if (ok) cb(); }); return; }
    } catch (e) {}
    if (window.confirm(text)) cb();
  }

  function findRec(id) {
    for (var i = 0; i < hist.length; i++) if (hist[i].id === id) return i;
    return -1;
  }

  function currentTitle() {
    var a = bf.nameA.value.trim(), b = bf.nameB.value.trim();
    return a && b ? a + ' vs ' + b : (a || b);
  }

  function saveToHistory() {
    if (!lastBets) return;
    var idx = editId ? findRec(editId) : -1;
    var data = {
      title: currentTitle(),
      bets: bets.map(function (b) { return { side: b.side, odds: b.odds, amt: b.amt, cur: b.cur, poly: b.poly, pt: b.pt }; }),
      rate: bf.rate.value, fee: bf.fee.value, names: { a: bf.nameA.value.trim(), b: bf.nameB.value.trim() },
      p1: lastBets.p1, p2: lastBets.p2, total: lastBets.total, kind: lastBets.kind, kindText: lastBets.kindText,
      sa: lastBets.sa, sb: lastBets.sb, na: lastBets.na, nb: lastBets.nb
    };

    if (idx >= 0) {
      var old = hist[idx];
      data.id = old.id; data.ts = old.ts; data.result = old.result || null;
      hist[idx] = data;
    } else {
      data.id = 'h' + Date.now().toString(36) + Math.floor(Math.random() * 1e4).toString(36);
      data.ts = Date.now(); data.result = null;
      hist.unshift(data);
      editId = data.id;
    }
    var ok = saveHist();
    updateTabCount();
    refreshSaveBtn(ok ? 'Сохранено ✓' : 'Не удалось сохранить');
    haptic(ok ? 'success' : 'error');
  }

  function refreshSaveBtn(flash) {
    var b = $('bSave');
    var base = editId && findRec(editId) >= 0 ? 'Обновить запись' : 'Сохранить в историю';
    b.textContent = flash || base;
    if (flash) setTimeout(function () { refreshSaveBtn(); }, 1400);
  }

  function resetBetsForm() {
    bets = defaultBets();
    bf.nameA.value = ''; bf.nameB.value = ''; bf.eqA.value = ''; bf.eqB.value = '';
    editId = null;
    renderRows(); refreshNames(); refreshSaveBtn(); onBetsChange();
  }

  // запись старого формата (одна ставка на Poly + одна на букмекере) → список ставок
  function migrateOld(r) {
    var f = r.f || {};
    var pp = toFrac(num(f.pPrice));
    var rows = [
      { side: 'a', odds: (pp > 0 && pp < 1) ? String(Math.round(1e6 / pp) / 1e6) : '',
        amt: f.pStake || '', cur: 'usd', poly: true, pt: true },
      { side: 'b', odds: f.wOdd || '', amt: f.wStake || '', cur: r.cur === 'usd' ? 'usd' : 'rub', poly: false, pt: true }
    ];
    bets = rows.map(cleanBet);
    bf.rate.value = f.rate || '';
    bf.fee.value = typeof f.pFee === 'string' ? f.pFee : '5';
    var t = String(r.title || '').split(/\s+vs\.?\s+/i);
    bf.nameA.value = t.length === 2 ? t[0].trim() : '';
    bf.nameB.value = t.length === 2 ? t[1].trim() : '';
  }

  function openRecord(r) {
    if (r.bets) {
      bets = r.bets.map(cleanBet).filter(Boolean);
      bf.rate.value = r.rate || '';
      bf.fee.value = (r.fee === undefined || r.fee === null) ? '5' : String(r.fee);
      bf.nameA.value = (r.names && r.names.a) || '';
      bf.nameB.value = (r.names && r.names.b) || '';
    } else {
      migrateOld(r);
    }
    if (!bets.length) bets = defaultBets();
    bf.eqA.value = ''; bf.eqB.value = '';
    editId = r.id;
    renderRows(); refreshNames();
    view = 'bets'; applyView();
    refreshSaveBtn();
    onBetsChange();
    try { window.scrollTo(0, 0); } catch (e) {}
  }

  $('histList').addEventListener('click', function (e) {
    var b = e.target.closest('button[data-act]');
    var item = e.target.closest('.hitem');
    if (!b || !item) return;
    var idx = findRec(item.getAttribute('data-id'));
    if (idx < 0) return;
    var r = hist[idx], act = b.getAttribute('data-act');

    if (act === 'a' || act === 'b') {
      r.result = (r.result === act) ? null : act;
      saveHist(); renderHist(); haptic('success');
    } else if (act === 'open') {
      openRecord(r);
    } else if (act === 'del') {
      askConfirm('Удалить запись «' + recTitle(r) + '»?', function () {
        hist.splice(findRec(r.id), 1);
        if (editId === r.id) { editId = null; refreshSaveBtn(); }
        saveHist(); renderHist();
      });
    }
  });

  $('hClear').addEventListener('click', function () {
    askConfirm('Удалить всю историю (' + hist.length + ' записей)?', function () {
      hist = []; editId = null; saveHist(); renderHist(); refreshSaveBtn();
    });
  });

  function copyText(text, btn) {
    var done = function () {
      var old = btn.textContent;
      btn.textContent = 'Скопировано ✓';
      haptic('success');
      setTimeout(function () { btn.textContent = old; }, 1400);
    };
    function fallback() {
      var ta = document.createElement('textarea');
      ta.value = text; ta.style.position = 'fixed'; ta.style.opacity = '0';
      document.body.appendChild(ta); ta.select();
      try { document.execCommand('copy'); done(); } catch (e) {}
      document.body.removeChild(ta);
    }
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(done, fallback);
    } else { fallback(); }
  }

  $('hCopy').addEventListener('click', function () {
    var lines = hist.map(function (r) {
      var v = realized(r);
      return fmtDate(r.ts) + ' | ' + recTitle(r) + ' | ' + recMeta(r) + ' | ' +
        (v === null ? 'ждёт: ' + sgn(Math.min(r.p1, r.p2)) + '…' + sgn(Math.max(r.p1, r.p2))
                    : 'итог ' + sideName(r, r.result) + ': ' + sgn(v));
    });
    copyText(lines.join('\n'), $('hCopy'));
  });

  $('bSave').addEventListener('click', saveToHistory);
  $('bReset').addEventListener('click', resetBetsForm);

  /* ---------- вкладки ---------- */
  function applyView() {
    setSeg('segView', view);
    $('viewCalc').hidden = view !== 'calc';
    $('viewBets').hidden = view !== 'bets';
    $('viewHist').hidden = view !== 'hist';
    if (view === 'bets' && !bf.rate.value && el.rate.value) bf.rate.value = el.rate.value;
    if (view === 'calc' && !el.rate.value && bf.rate.value) el.rate.value = bf.rate.value;
  }

  /* ---------- события ---------- */
  bindSeg('segView', function (v) {
    view = v; applyView(); saveBets();
    if (v === 'bets') renderBets();
    if (v === 'hist') renderHist();
    if (v === 'calc') render();
  });
  bindSeg('segPType', function (v) {
    if (v === state.pType) return;
    var pv = num(el.pIn.value);
    if (pv > 0) {
      if (v === 'odds' && pv < 100) el.pIn.value = String(Math.round(10000 / pv) / 100);
      else if (v === 'cents' && pv > 1) el.pIn.value = String(Math.round(10000 / pv) / 100);
    }
    state.pType = v; applyPType(); onChange();
  });
  bindSeg('segMode', function (v) { state.mode = v; applyMode(); onChange(); });
  bindSeg('segBCur', function (v) { state.bCur = v; applyBCur(); onChange(); });

  ['pIn', 'fee', 'wIn', 'amt', 'rate'].forEach(function (id) { el[id].addEventListener('input', onChange); });
  el.feeOn.addEventListener('change', function () { el.feeBox.hidden = !el.feeOn.checked; onChange(); });

  el.copy.addEventListener('click', function () { if (lastText) copyText(lastText, el.copy); });

  /* ---------- параметры из ссылки: ?p=54&w=2.27&b=100&fee=5&mode=bank&cur=usd ---------- */
  function fromUrl() {
    var q = new URLSearchParams(location.search);
    var startParam = '';
    try { startParam = (tg && tg.initDataUnsafe && tg.initDataUnsafe.start_param) || ''; } catch (e) {}
    if (!q.has('p') && startParam) { q = new URLSearchParams(startParam.replace(/_/g, '&').replace(/-/g, '=')); }

    if (q.has('p')) {
      var p = num(q.get('p'));
      if (p > 0) {
        if (p <= 1) p = p * 100;
        state.pType = 'cents';
        el.pIn.value = String(Math.round(p * 100) / 100);
        view = 'calc';
      }
    }
    if (q.has('w')) el.wIn.value = q.get('w');
    if (q.has('b')) { el.amt.value = q.get('b'); state.mode = 'bank'; }
    if (q.has('fee')) { el.fee.value = q.get('fee'); el.feeOn.checked = num(q.get('fee')) > 0; }
    if (q.has('rate')) el.rate.value = q.get('rate');
    if (q.get('cur') === 'usd' || q.get('cur') === 'rub') state.bCur = q.get('cur');
    if (q.get('mode') === 'a' || q.get('mode') === 'b') state.mode = q.get('mode');
  }

  /* =====================================================
     КЛАВИАТУРА: тап в любое место вне поля закрывает её
     ===================================================== */
  document.addEventListener('pointerdown', function (e) {
    var a = document.activeElement;
    if (a && a.tagName === 'INPUT' && a.type === 'text' && !e.target.closest('.inp')) a.blur();
  }, true);
  document.addEventListener('keydown', function (e) {
    var a = document.activeElement;
    if (e.key === 'Enter' && a && a.tagName === 'INPUT') a.blur();
  });
  Array.prototype.forEach.call(document.querySelectorAll('input[type="text"]'), function (i) {
    i.setAttribute('enterkeyhint', 'done');
  });

  /* ---------- старт ---------- */
  load();
  loadBets();
  loadHist();
  fromUrl();
  applyPType(); applyBCur(); applyMode(); applyView();
  el.feeBox.hidden = !el.feeOn.checked;
  renderRows();
  refreshSaveBtn();
  updateTabCount();
  render();
  renderBets();
  if (view === 'hist') renderHist();
})();
</script>
</body>
</html>
