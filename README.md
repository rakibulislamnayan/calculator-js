# 🧮 Scientific Calculator

A fully-featured Scientific Calculator built with vanilla HTML, CSS, and JavaScript. No frameworks, no dependencies.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Play%20Now-brightgreen?style=for-the-badge)](https://rakibulislamnayan.github.io/calculator-js)
[![GitHub](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github)](https://github.com/rakibulislamnayan/calculator-js)

***

## ✨ Features

| Feature | Details |
|---|---|
| Two modes | Basic and Scientific — switchable via toggle |
| Basic mode | Standard arithmetic: +, −, ×, ÷, %, +/− |
| Scientific mode | Trig, inverse trig, hyperbolic, log, power, factorial, constants, memory |
| DEG / RAD toggle | Switch angle units in scientific mode |
| Memory system | MS (store), MR (recall), MC (clear) |
| Calculation history | Last 20 results — click any to reuse |
| Expression display | Shows the full expression above the main number |
| Keyboard support | Full keyboard input for digits, operators, Enter, Backspace, Escape |
| Auto-shrink display | Font size adapts for long numbers |
| Clean light theme | iOS-style design with physical button feel |
| Zero dependencies | Pure HTML, CSS, JavaScript |

***

## 🚀 Live Demo

👉 [Try it here](https://rakibulislamnayan.github.io/calculator-js)

***

## 📸 Screenshot

![Calculator Screenshot](screenshot.png)

***

## 🔢 Basic Mode

| Button | Function |
|---|---|
| AC | Clear all |
| +/− | Toggle positive / negative |
| % | Percentage |
| ÷ × − + | Arithmetic operators |
| = | Evaluate result |

***

## 🧪 Scientific Mode

| Category | Functions |
|---|---|
| Trigonometry | sin, cos, tan |
| Inverse trig | sin⁻¹, cos⁻¹, tan⁻¹ |
| Hyperbolic | sinh, cosh, tanh |
| Logarithms | log (base 10), ln (natural log) |
| Power & roots | x², xʸ, √ |
| Extra | n! (factorial), |x| (absolute value), mod |
| Constants | π (pi), e (Euler's number) |
| Parentheses | ( ) for grouping |
| Memory | MS, MR, MC |
| Angle unit | DEG / RAD toggle |

***

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| 0 – 9 | Digit input |
| . | Decimal point |
| + − * / | Operators |
| ^ | Power (xʸ) |
| Enter / = | Evaluate |
| Backspace | Delete last digit |
| Escape | Clear all |
| % | Percentage |

***

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Calculator structure and layout |
| CSS3 | Light theme, button shadows, history panel |
| Vanilla JavaScript | Calculation engine, state management, history |

***

## 🧠 How It Works

### Calculation engine
The calculator stores the previous value, current display value, and active operator separately. When a new operator is pressed, the pending operation is evaluated first — matching the behaviour of a real calculator.

### Scientific functions
All scientific operations (trig, log, hyperbolic, power, factorial) read the current display value, compute the result immediately, and push the expression to history. Trig functions respect the current DEG/RAD setting.

### DEG / RAD conversion
Before passing a value to `Math.sin`, `Math.cos`, or `Math.tan`, the engine converts degrees to radians when in DEG mode. Inverse trig results are converted back from radians to degrees.

### Memory system
Memory is stored as a plain JavaScript variable. MS saves the current display value, MR recalls it back to the display, and MC resets it to zero. An M indicator appears on the display when memory is non-zero.

### History panel
Every completed calculation — both arithmetic and scientific — is pushed to a history array (capped at 20 entries). Clicking any history entry restores that result to the display for further calculations.

***

## 📂 Project Structure

```
calculator-js/
├── index.html       ← entire calculator in one file
├── README.md        ← this file
└── screenshot.png   ← calculator screenshot
```

***

## ▶️ Run Locally

```bash
git clone https://github.com/rakibulislamnayan/calculator-js.git
cd calculator-js
open index.html
```

***

## 🌐 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Live at `https://rakibulislamnayan.github.io/calculator-js`

***

## 📌 What I Learned

| Topic | Details |
|---|---|
| Calculator state machine | Managing operator, operands, and evaluation order |
| Math functions in JS | Applying trig, log, hyperbolic, and factorial correctly |
| DEG/RAD conversion | Converting angle units before and after trig calls |
| History system | Capped array with click-to-restore functionality |
| Keyboard event handling | Mapping key events to calculator actions cleanly |
| CSS button design | Physical button feel using box-shadow and active states |

***

## 📬 Connect

Made by **Md. Rakibul Islam Nayan** · [LinkedIn](https://www.linkedin.com/in/rakibul-islam-nayan/) · [GitHub](https://github.com/rakibulislamnayan)

> If you like it, please ⭐ star the repo. It means a lot!
