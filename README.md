# Calculator
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Calculator</title>
  <style>
    :root{
      --bg:#f3f6fb;
      --panel:#ffffff;
      --accent:#004080;
      --btn:#e7eefc;
      --btn-dark:#d0d9ea;
      --op:#ff9f43;
      --text:#102a43;
      --muted:#6b7a90;
      --shadow: 0 6px 18px rgba(16,42,67,0.08);
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: linear-gradient(180deg, var(--bg), #eef4fb);
      color:var(--text);
      display:flex;
      align-items:center;
      justify-content:center;
      padding:24px;
    }

    .calculator {
      width: 360px;
      max-width: 100%;
      background:var(--panel);
      border-radius:16px;
      box-shadow: var(--shadow);
      overflow: hidden;
      border: 1px solid rgba(3, 27, 63, 0.04);
    }

    .header {
      background: linear-gradient(90deg, rgba(0,64,128,0.95), rgba(0,48,96,0.95));
      color: #fff;
      padding: 16px 20px;
      display:flex;
      align-items:center;
      justify-content:space-between;
    }
    .header h1{
      font-size:16px;
      margin:0;
      font-weight:600;
      letter-spacing:0.2px;
    }
    .header small{opacity:0.9;color:rgba(255,255,255,0.9)}

    .display {
      padding: 18px 20px;
      text-align:right;
      background: linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,255,255,0.85));
    }
    .prev {
      color:var(--muted);
      font-size:14px;
      min-height:18px;
      opacity:0.9;
      word-wrap:break-word;
    }
    .current {
      font-size:32px;
      font-weight:600;
      line-height:1;
      word-wrap:break-word;
    }

    .pad {
      padding:16px;
      display:grid;
      grid-template-columns: repeat(4, 1fr);
      gap:12px;
      background:transparent;
    }

    button.key {
      height:56px;
      border-radius:10px;
      border: none;
      font-size:18px;
      font-weight:600;
      cursor:pointer;
      box-shadow: 0 4px 10px rgba(2,18,43,0.04);
      background:var(--btn);
      color:var(--text);
      transition: transform .06s ease, box-shadow .06s ease;
    }
    button.key:active{ transform: translateY(1px); }

    /* special buttons */
    .key.op { background:var(--op); color:#fff; }
    .key.wide { grid-column: span 2; }
    .key.gray { background:var(--btn-dark); }

    /* responsive */
    @media (max-width:380px){
      .header h1{font-size:14px}
      .current{font-size:28px}
      button.key{height:50px;font-size:17px}
    }
  </style>
</head>
<body>
  <div class="calculator" role="application" aria-label="Calculator">
    <div class="header">
      <h1>Calculator</h1>
      
    </div>

    <div class="display" aria-live="polite">
      <div id="prev" class="prev" aria-hidden="true"></div>
      <div id="cur" class="current" aria-atomic="true">0</div>
    </div>

    <div class="pad" role="group" aria-label="Calculator keypad">
      <!-- row 1 -->
      <button class="key gray" data-action="clear" aria-label="Clear (Escape)">AC</button>
      <button class="key gray" data-action="back" aria-label="Backspace (Backspace)">⌫</button>
      <button class="key gray" data-action="percent" aria-label="Percent">%</button>
      <button class="key op" data-action="operator" data-value="/" aria-label="Divide">÷</button>

      <!-- row 2 -->
      <button class="key" data-number="7">7</button>
      <button class="key" data-number="8">8</button>
      <button class="key" data-number="9">9</button>
      <button class="key op" data-action="operator" data-value="*" aria-label="Multiply">×</button>

      <!-- row 3 -->
      <button class="key" data-number="4">4</button>
      <button class="key" data-number="5">5</button>
      <button class="key" data-number="6">6</button>
      <button class="key op" data-action="operator" data-value="-" aria-label="Subtract">−</button>

      <!-- row 4 -->
      <button class="key" data-number="1">1</button>
      <button class="key" data-number="2">2</button>
      <button class="key" data-number="3">3</button>
      <button class="key op" data-action="operator" data-value="+" aria-label="Add">+</button>

      <!-- row 5 -->
      <button class="key wide" data-action="neg" aria-label="Plus minus">±</button>
      <button class="key" data-number="0">0</button>
      <button class="key" data-action="dot" aria-label="Decimal point">.</button>
      <button class="key op" data-action="equals" aria-label="Equals (Enter)">=</button>
    </div>
  </div>

  <script>
    // Basic calculator logic with keyboard support
    (function(){
      const curEl = document.getElementById('cur');
      const prevEl = document.getElementById('prev');
      const keys = document.querySelectorAll('.pad button');

      let current = '0';
      let previous = '';
      let operator = null;
      let lastWasEqual = false;

      function updateDisplay(){
        curEl.textContent = current;
        prevEl.textContent = previous ? `${previous} ${operator || ''}` : '';
      }

      function inputNumber(n){
        if (lastWasEqual){ // start fresh after result when numeric input
          current = '0';
          previous = '';
          operator = null;
          lastWasEqual = false;
        }
        if (current === '0' && n !== '.') current = n;
        else if (n === '.' && current.includes('.')) return;
        else current += n;
        updateDisplay();
      }

      function clearAll(){
        current = '0';
        previous = '';
        operator = null;
        lastWasEqual = false;
        updateDisplay();
      }

      function backspace(){
        if (lastWasEqual){ clearAll(); return; }
        if (current.length <= 1){ current = '0'; }
        else current = current.slice(0, -1);
        updateDisplay();
      }

      function toggleNeg(){
        if (current === '0') return;
        current = current.startsWith('-') ? current.slice(1) : '-' + current;
        updateDisplay();
      }

      function applyPercent(){
        const num = parseFloat(current || '0');
        current = String(num / 100);
        updateDisplay();
      }

      function setOperator(op){
        if (operator && previous && !lastWasEqual){
          calculate();
        }
        operator = op;
        previous = current;
        current = '0';
        lastWasEqual = false;
        updateDisplay();
      }

      function calculate(){
        const a = parseFloat(previous || '0');
        const b = parseFloat(current || '0');
        let res = 0;
        switch (operator) {
          case '+': res = a + b; break;
          case '-': res = a - b; break;
          case '*': res = a * b; break;
          case '/':
            if (b === 0) { alert('Error: Division by zero'); clearAll(); return; }
            res = a / b; break;
          default: return;
        }
        current = String(Number.isFinite(res) ? roundResult(res) : 0);
        previous = '';
        operator = null;
        lastWasEqual = true;
        updateDisplay();
      }

      function roundResult(num){
        // Limit floating errors, show max 12 significant digits
        return parseFloat(Math.round((num + Number.EPSILON) * 1e12) / 1e12);
      }

      // Button clicks
      keys.forEach(btn => {
        btn.addEventListener('click', () => {
          const n = btn.dataset.number;
          const action = btn.dataset.action;
          if (n !== undefined) inputNumber(n);
          else if (action === 'clear') clearAll();
          else if (action === 'back') backspace();
          else if (action === 'dot') inputNumber('.');
          else if (action === 'neg') toggleNeg();
          else if (action === 'percent') applyPercent();
          else if (action === 'operator') setOperator(btn.dataset.value);
          else if (action === 'equals') calculate();
        });
      });

      // Keyboard support
      window.addEventListener('keydown', (e) => {
        if (e.key >= '0' && e.key <= '9'){ inputNumber(e.key); e.preventDefault(); }
        else if (e.key === '.' || e.key === ','){ inputNumber('.'); e.preventDefault(); }
        else if (e.key === '+' || e.key === '-' || e.key === '*' || e.key === '/'){
          setOperator(e.key); e.preventDefault();
        } else if (e.key === 'Enter' || e.key === '='){ calculate(); e.preventDefault(); }
        else if (e.key === 'Backspace'){ backspace(); e.preventDefault(); }
        else if (e.key === 'Escape'){ clearAll(); e.preventDefault(); }
        else if (e.key === '%'){ applyPercent(); e.preventDefault(); }
      });

      // Initialize
      clearAll();
    })();
  </script>
</body>
</html>

