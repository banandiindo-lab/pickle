
# ДЕПАРТАМЕНТ АБСУРДА

Telegram Mini App — pixel-art idle game.

## Концепция
Управление абсурдным учреждением, необычными существами и поручениями.

## Статус
MVP — разработка.


<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Департамент Абсурда</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    min-height: 100vh; min-height: 100dvh;
    display: flex; justify-content: center;
    background: #100d1a; color: #f4ecd8;
    font-family: ui-monospace, "Courier New", monospace;
    padding: env(safe-area-inset-top) 0 env(safe-area-inset-bottom);
  }
  main { width: 100%; max-width: 420px; padding: 12px; display: flex; flex-direction: column; gap: 12px; }
  h1 { font-size: 20px; text-align: center; text-transform: uppercase; color: #ffd45e; text-shadow: 3px 3px 0 #7a2e5d; }
  .panel { border: 4px solid #5b4b8a; background: #1d1830; box-shadow: 4px 4px 0 #000; }
  .balance { padding: 10px; text-align: center; font-size: 16px; }
  .balance strong { display: block; font-size: 30px; color: #7dffb0; overflow-wrap: anywhere; }
  .room {
    position: relative; height: 300px; overflow: hidden;
    background:
      linear-gradient(#0000 55%, #000 55%, #000 57%, #0000 57%),
      repeating-conic-gradient(#4a3428 0 25%, #3d2a21 0 50%) 0 0 / 40px 40px;
  }
  .wall { position: absolute; inset: 0 0 45% 0; background: repeating-linear-gradient(90deg, #2e3a5c 0 22px, #34426a 22px 24px); border-bottom: 6px solid #1a1f33; }
  .window { position: absolute; top: 24px; left: 24px; width: 64px; height: 52px; border: 4px solid #c9a36a;
    background: linear-gradient(90deg, #0000 26px, #c9a36a 26px 30px, #0000 30px), #0b1030; }
  .window::after { content: ""; position: absolute; top: 8px; right: 8px; width: 8px; height: 8px; background: #fff6b0; }
  .sign { position: absolute; top: 30px; right: 20px; padding: 6px 8px; background: #e8dcc0; color: #222; border: 3px solid #7a2e5d; font-size: 11px; text-align: center; }
  .desk { position: absolute; right: 16px; top: 46%; width: 90px; height: 34px; background: #9a6a3c; border: 4px solid #3d2414; }
  .creatures { position: absolute; left: 0; right: 0; bottom: 16px; display: flex; justify-content: space-around; }
  .creature { text-align: center; font-size: 13px; }
  .creature canvas { display: block; width: 64px; height: 64px; margin: 0 auto 4px; image-rendering: pixelated; animation: bob 1s steps(2) infinite; }
  .creature:nth-child(2) canvas { animation-duration: .7s; }
  .creature:nth-child(3) canvas { animation-duration: 1.4s; }
  .creature span { background: #100d1a; padding: 2px 6px; }
  @keyframes bob { 50% { transform: translateY(-6px); } }
  button {
    min-height: 60px; font: bold 18px ui-monospace, "Courier New", monospace;
    background: #ffd45e; color: #241a05; border: 4px solid #fff0b8; box-shadow: 0 6px 0 #8a6412;
    cursor: pointer; touch-action: manipulation; user-select: none;
  }
  button:active { transform: translateY(4px); box-shadow: 0 2px 0 #8a6412; }
  button:disabled { opacity: .5; cursor: default; }
  #status { min-height: 36px; font-size: 13px; text-align: center; color: #b8b0d0; }
  #status.error { color: #ff8b8b; }
</style>
</head>
<body>
<main>
  <h1>Департамент Абсурда</h1>
  <div class="panel balance">Баланс, абсурдиков: <strong id="balance">—</strong></div>
  <section class="panel room" aria-label="Комната департамента">
    <div class="wall"></div>
    <div class="window"></div>
    <div class="sign">ОТДЕЛ<br>СТРАННОСТЕЙ</div>
    <div class="desk"></div>
    <div class="creatures" id="creatures"></div>
  </section>
  <button id="earn" type="button">+10 абсурдиков</button>
  <p id="status" role="status"></p>
  <noscript>Для игры включите JavaScript.</noscript>
</main>
<script>
(function () {
  "use strict";

  var SAVE_KEY = "absurd-department-save";
  var START_BALANCE = 100;
  var REWARD = 10;

  var balanceEl = document.getElementById("balance");
  var statusEl = document.getElementById("status");
  var earnButton = document.getElementById("earn");

  function showStatus(text, isError) {
    statusEl.textContent = text;
    statusEl.className = isError ? "error" : "";
  }

  function isValidBalance(value) {
    return Number.isSafeInteger(value) && value >= 0;
  }

  function loadBalance() {
    var raw;
    try {
      raw = window.localStorage.getItem(SAVE_KEY);
    } catch (error) {
      showStatus("Хранилище недоступно: прогресс не сохранится после перезагрузки.", true);
      return START_BALANCE;
    }
    if (raw === null) {
      showStatus("Новый департамент открыт.", false);
      return START_BALANCE;
    }
    try {
      var data = JSON.parse(raw);
      if (data && isValidBalance(data.balance)) {
        showStatus("Прогресс загружен.", false);
        return data.balance;
      }
    } catch (error) {
      console.warn("Повреждённое сохранение", error);
    }
    showStatus("Сохранение повреждено. Начинаем со 100.", true);
    return START_BALANCE;
  }

  function saveBalance(value) {
    try {
      window.localStorage.setItem(SAVE_KEY, JSON.stringify({ version: 1, balance: value }));
      return true;
    } catch (error) {
      console.warn("Не удалось сохранить", error);
      return false;
    }
  }

  var balance = loadBalance();

  function render() {
    balanceEl.textContent = balance.toLocaleString("ru-RU");
  }

  earnButton.addEventListener("click", function () {
    if (!isValidBalance(balance + REWARD)) {
      showStatus("Достигнут максимум абсурдиков.", true);
      return;
    }
    balance += REWARD;
    render();
    if (saveBalance(balance)) {
      showStatus("Сохранено.", false);
    } else {
      showStatus("Начислено, но сохранить не удалось.", true);
    }
  });

  // Пиксельные спрайты 8x8: "." - пусто, буквы - цвета
  var COLORS = { k: "#111018", w: "#ffffff", r: "#e0574f", y: "#ffd45e", p: "#c58bff", b: "#9fd8ff", g: "#63d98b" };
  var CREATURES = [
    { name: "Бубен", sprite: [".yyyyyy.", "yrrrrrry", "yrwrrwry", "yrkrrkry", "yrrrrrry", "yrrkkrry", ".yyyyyy.", ".k....k."] },
    { name: "Жужа",  sprite: [".k....k.", "..k..k..", "bbppppbb", "bbwkwkbb", "bbppppbb", ".pyyyyp.", "..pppp..", "..k..k.."] },
    { name: "Плюх",  sprite: ["........", "...gg...", "..gggg..", ".gggggg.", ".gwkgwk.", "gggggggg", "gggkkggg", ".gggggg."] }
  ];

  var list = document.getElementById("creatures");
  CREATURES.forEach(function (creature) {
    var box = document.createElement("div");
    var canvas = document.createElement("canvas");
    var label = document.createElement("span");
    box.className = "creature";
    canvas.width = 8;
    canvas.height = 8;
    canvas.setAttribute("aria-hidden", "true");
    label.textContent = creature.name;

    var context = canvas.getContext("2d");
    if (context) {
      creature.sprite.forEach(function (row, y) {
        row.split("").forEach(function (code, x) {
          if (code !== ".") {
            context.fillStyle = COLORS[code];
            context.fillRect(x, y, 1, 1);
          }
        });
      });
    }
    box.appendChild(canvas);
    box.appendChild(label);
    list.appendChild(box);
  });

  render();
})();
</script>
</body>
</html>