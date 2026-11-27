# morse-decoder-neural-network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/morse-decoder-neural-network)](https://github.com/smartlegionlab/morse-decoder-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/morse-decoder-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/morse-decoder-neural-network)](https://github.com/smartlegionlab/morse-decoder-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/morse-decoder-neural-network?style=social)](https://github.com/smartlegionlab/morse-decoder-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/morse-decoder-neural-network?style=social)](https://github.com/smartlegionlab/morse-decoder-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-MLP-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![No Frameworks](https://img.shields.io/badge/no%20frameworks-yes-00e676)
![Backprop](https://img.shields.io/badge/backpropagation-momentum%20%2F%20Adam-ff5252)
![SGD / Adam](https://img.shields.io/badge/optimizers-SGD%20%2F%20Adam-ff7043)
![Web Audio](https://img.shields.io/badge/audio-Web%20Audio%20API-9cf)
![Morse Code](https://img.shields.io/badge/morse-A--Z%20%2F%200--9-ffb74d)
![Model Export](https://img.shields.io/badge/model-export%20%2F%20import-00c853)

An interactive **Morse Decoder** - a from-scratch multilayer perceptron (**10 → 16 → 36**) in pure JavaScript that learns the International Morse code and decodes your telegraph key presses live, with realistic dit and dah sounds synthesized by the Web Audio API.

---

## Overview

This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, weight updates with gradient descent - and teaches a network to decode a complete Morse alphabet. Once trained to ~100%, the brain answers live for any dot-dash sequence of up to 5 symbols.

Every key press sounds like a real telegraph key: dit, dah and a mechanical click are generated natively in the browser, no samples needed.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (sigmoid activation, backpropagation, mini-batch SGD / Adam).
- **Complete Morse table** - 36 symbols (A-Z and 0-9), encoded with blank padding; answers live for any sequence of up to 5 symbols.
- **Live decoding** - press **dot .** / **dash -** (or **A** / **S**) and watch the network guess the letter, with the top-3 candidates shown.
- **Realistic sound** - a native Web Audio engine synthesizes dit, dah and the mechanical key click on every press; no samples.
- **Word building** - **Space** commits a letter, **X** deletes the last symbol, **C** clears everything.
- **Live visualization** - neurons as pulsing orbs, synapses by weight sign and magnitude, and the full Morse reference table rendered on screen.
- **Model persistence** - export / import the trained brain as a JSON file.
- **Responsive layout** - 3-column panels on desktop/landscape, single column in portrait.
- **Built-in Help and About** dialogs.

---

## Getting started

### Run with a local server

The application is split into an HTML file, a stylesheet and a script, so **opening the HTML file directly by double-click will not work** - serve the folder over HTTP:

```bash
python -m http.server 8000
```

then open [http://localhost:8000](http://localhost:8000). Any static server works (for example `npx serve` or a GitHub Pages deployment). No build step, no package manager, and no internet connection is required.

### How to use

1. Press the big **dot .** and **dash -** keys (or keyboard **A** / **S**) - each press sounds like a real telegraph key.
2. The network guesses the letter live, with the top 3 candidates in panel 3.
3. Press **Space** (or the space bar) to commit the current code into the decoded word.
4. **X** deletes the last symbol, **C** clears everything.
5. Press **Fast Learn** - the net memorizes all 36 Morse codes to 100% and stops.
6. **Export / Import** saves and loads the trained brain as a JSON file.

---

## Architecture

- **Network**: 10 inputs (5 Morse slots, each encoded as a dot/dash pair) → 16 sigmoid hidden neurons → 36 softmax outputs (A-Z and 0-9).
- **Loss**: cross-entropy with softmax, trained by mini-batch SGD with momentum (default) or Adam; stops automatically at 100%.
- **Dataset**: the complete International Morse table, encoded with blank padding, so the network answers live for any dot-dash sequence of up to 5 symbols.
- **Sound**: a native Web Audio engine synthesizes dit, dah and the mechanical key click on every press - no samples, everything generated live.

An educational demo that shows a network learning an alphabet by ear, live in the browser.

---

## License

This project is licensed under the **BSD 3-Clause License** - see [LICENSE](LICENSE).

---

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/morse-decoder-neural-network](https://github.com/smartlegionlab/morse-decoder-neural-network)

