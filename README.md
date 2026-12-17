
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#000000">
<title>Calculator Pro</title>

<style>
* {
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
}

body {
  margin: 0;
  min-height: 100dvh;
  background: #000;
  color: #fff;
  font-family: -apple-system, BlinkMacSystemFont, Arial, sans-serif;
  display: flex;
  justify-content: center;
}

.app {
  width: 100%;
  max-width: 430px;
  min-height: 100dvh;
  padding: max(25px, env(safe-area-inset-top)) 20px max(25px, env(safe-area-inset-bottom));
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #888;
  font-size: 13px;
  letter-spacing: 2px;
  margin-bottom: 15px;
}

.header button {
  background: #242424;
  color: white;
  border: none;
  border-radius: 20px;
  padding: 10px 15px;
  font-size: 13px;
}

.display {
  min-height: 170px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  align-items: flex-end;
  overflow: hidden;
  padding-bottom: 20px;
}

#expression {
  min-height: 28px;
  color: #888;
  font-size: 19px;
  overflow-wrap: anywhere;
}

#result {
  font-size: clamp(52px, 16vw, 82px);
  font-weight: 300;
  letter-spacing: -3px;
  overflow-wrap: anywhere;
  max-width: 100%;
}

.keys {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

.key {
  border: none;
  border-radius: 50%;
  aspect-ratio: 1;
  background: #333;
  color: white;
  font-size: clamp(23px, 7vw, 31px);
  font-weight: 400;
  cursor: pointer;
  transition: transform .12s, filter .12s;
}

.key:active {
  transform: scale(.89);
  filter: brightness(1.5);
}

.utility {
  background: #a5a5a5;
  color: #000;
}

.operator {
  background: #ff9f0a;
  color: white;
}

.operator.selected {
  background: white;
  color: #ff9f0a;
}

.zero {
  grid-column: span 2;
  aspect-ratio: auto;
  border-radius: 50px;
  text-align: left;
  padding-left: 29px;
}

.history {
  display: none;
  background: #171717;
  border: 1px solid #292929;
  border-radius: 18px;
  padding: 15px;
  margin-bottom: 15px;
  max-height: 220px;
  overflow-y: auto;
}

.history.active {
  display: block;
}

.history-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #aaa;
  font-size: 14px;
  margin-bottom: 10px;
}

.history-title button {
  background: transparent;
  color: #ff9f0a;
  border: none;
  font-size: 13px;
}

.history-item {
  padding: 10px 0;
  border-bottom: 1px solid #303030;
  text-align: right;
  font-size: 16px;
  overflow-wrap: anywhere;
}

.history-item:last-child {
  border: none;
}

.empty {
  color: #777;
  text-align: center;
  padding: 15px 0;
  font-size: 14px;
}

@media (max-height: 650px) {
  .app { padding-top: 12px; }
  .display { min-height: 110px; }
  .keys { gap: 8px; }
}
</style>
</head>

<body>
<div class="app">

  <div class="header">
    <span>CALCULATOR PRO</span>
    <button onclick="toggleHistory()">◷ История</button>
  </div>

  <div class="history" id="history">
    <div class="history-title">
      <span>Последние вычисления</span>
      <button onclick="clearHistory()">Очистить</button>
    </div>
    <div id="historyList"></div>
  </div>

  <div class="display">
    <div id="expression"></div>
    <div id="result">0</div>
  </div>

  <div class="keys">

    <button class="key utility" onclick="clearAll()">AC</button>
    <button class="key utility" onclick="changeSign()">+/−</button>
    <button class="key utility" onclick="percent()">%</button>
    <button class="key operator" data-op="/" onclick="choose('/')">÷</button>

    <button class="key" onclick="digit('7')">7</button>
    <button class="key" onclick="digit('8')">8</button>
    <button class="key" onclick="digit('9')">9</button>
    <button class="key operator" data-op="*" onclick="choose('*')">×</button>

    <button class="key" onclick="digit('4')">4</button>
    <button class="key" onclick="digit('5')">5</button>
    <button class="key" onclick="digit('6')">6</button>
    <button class="key operator" data-op="-" onclick="choose('-')">−</button>

    <button class="key" onclick="digit('1')">1</button>
    <button class="key" onclick="digit('2')">2</button>
    <button class="key" onclick="digit('3')">3</button>
    <button class="key operator" data-op="+" onclick="choose('+')">+</button>

    <button class="key zero" onclick="digit('0')">0</button>
    <button class="key" onclick="decimal()">.</button>
    <button class="key operator" onclick="calculate()">=</button>

  </div>
</div>

<script>
const result = document.getElementById("result");
const expression = document.getElementById("expression");
const historyBox = document.getElementById("history");
const historyList = document.getElementById("historyList");

let current = "0";
let previous = null;
let operation = null;
let reset = false;
let historyItems = loadHistory();

function loadHistory() {
  try {
    const saved = JSON.parse(
      localStorage.getItem("calculatorHistory") || "[]"
    );
    return Array.isArray(saved) ? saved : [];
  } catch {
    return [];
  }
}

// Звук нажатия кнопок
let audioContext = null;

function playSound() {
  try {
    const Audio = window.AudioContext || window.webkitAudioContext;
    if (!Audio) return;

    if (!audioContext) audioContext = new Audio();

    if (audioContext.state === "suspended") {
      audioContext.resume();
    }

    const oscillator = audioContext.createOscillator();
    const gain = audioContext.createGain();

    oscillator.type = "sine";
    oscillator.frequency.value = 650;

    gain.gain.setValueAtTime(0.035, audioContext.currentTime);
    gain.gain.exponentialRampToValueAtTime(
      0.001,
      audioContext.currentTime + 0.06
    );

    oscillator.connect(gain);
    gain.connect(audioContext.destination);

    oscillator.start();
    oscillator.stop(audioContext.currentTime + 0.06);
  } catch (error) {
    // Звук необязателен
  }
}

// Звук для всех кнопок
document.querySelectorAll("button").forEach(button => {
  button.addEventListener("click", playSound);
});

function update() {
  result.textContent = current;
}

function formatNumber(number) {
  return String(Number(number.toPrecision(12)));
}

function clearSelected() {
  document.querySelectorAll(".operator").forEach(button => {
    button.classList.remove("selected");
  });
}

function digit(n) {
  if (current === "Ошибка" || reset) {
    current = n;
    reset = false;
  } else if (current.length < 14) {
    current = current === "0" ? n : current + n;
  }

  clearSelected();
  update();
}

function decimal() {
  if (current === "Ошибка" || reset) {
    current = "0";
    reset = false;
  }

  if (!current.includes(".")) {
    current += ".";
  }

  update();
}

function clearAll() {
  current = "0";
  previous = null;
  operation = null;
  reset = false;

  expression.textContent = "";
  clearSelected();
  update();
}

function changeSign() {
  if (current === "Ошибка") return;

  if (current !== "0") {
    current = formatNumber(-Number(current));
  }

  update();
}

function percent() {
  if (current === "Ошибка") return;

  current = formatNumber(Number(current) / 100);
  update();
}

function choose(op) {
  if (current === "Ошибка") return;

  if (operation !== null && !reset) {
    calculate(false);
  }

  previous = Number(current);
  operation = op;
  reset = true;

  clearSelected();

  const button = document.querySelector(
    `[data-op="${op}"]`
  );

  if (button) button.classList.add("selected");

  expression.textContent =
    previous + " " + getSymbol(op);
}

function getSymbol(op) {
  return {
    "+": "+",
    "-": "−",
    "*": "×",
    "/": "÷"
  }[op];
}

function calculate(save = true) {
  if (previous === null || operation === null) return;

  const a = previous;
  const b = Number(current);

  let answer;

  switch (operation) {
    case "+":
      answer = a + b;
      break;

    case "-":
      answer = a - b;
      break;

    case "*":
      answer = a * b;
      break;

    case "/":
      answer = b === 0 ? NaN : a / b;
      break;
  }

  if (!Number.isFinite(answer)) {
    current = "Ошибка";
    expression.textContent = "";
  } else {
    const oldExpression =
      a + " " + getSymbol(operation) + " " + b;

    current = formatNumber(answer);

    if (save) {
      addHistory(oldExpression + " = " + current);
      expression.textContent = oldExpression + " =";
    }
  }

  previous = null;
  operation = null;
  reset = true;

  clearSelected();
  update();
}

function addHistory(item) {
  historyItems.unshift(item);
  historyItems = historyItems.slice(0, 20);

  try {
    localStorage.setItem(
      "calculatorHistory",
      JSON.stringify(historyItems)
    );
  } catch (error) {
    // История продолжит работать до закрытия страницы
  }

  renderHistory();
}

function renderHistory() {
  historyList.innerHTML = "";

  if (historyItems.length === 0) {
    historyList.innerHTML =
      '<div class="empty">История пока пуста</div>';
    return;
  }

  historyItems.forEach(item => {
    const line = document.createElement("div");
    line.className = "history-item";
    line.textContent = item;
    historyList.appendChild(line);
  });
}

function toggleHistory() {
  historyBox.classList.toggle("active");
  renderHistory();
}

function clearHistory() {
  historyItems = [];

  try {
    localStorage.removeItem("calculatorHistory");
  } catch (error) {}

  renderHistory();
}

renderHistory();
update();
</script>

</body>
</html>
