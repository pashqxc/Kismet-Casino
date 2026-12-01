# 🎰 Kismet Casino

**Kismet Casino** is a single-page web application (SPA) simulating an online casino that runs entirely client-side using virtual chips[cite: 1]. The project is built into a single HTML file with zero external frameworks or bundlers[cite: 1].

> **Disclaimer:** Gameplay uses virtual chips (demo currency) only[cite: 1]. No real money is involved, and balance top-ups are free and instant[cite: 1].

---

## 🎮 Available Games

The lobby features **8 mini-games** complete with quick bet controls (`½`, `2×`, `Max`) and recent round history:

| Game | Description | Max Multiplier | Claimed RTP |
| :--- | :--- | :--- | :--- |
| **Dice** | Set a target threshold and direction ("Under" / "Over"). | up to `49.5×` | 99% |
| **Crash** | Watch the multiplier climb until it crashes, with an optional auto-cashout feature. | uncapped | 99% |
| **Plinko** | Drop a ball through pegs across 8, 12, or 16 rows with 3 risk levels. | up to `1000×` | up to 99% |
| **Mines** | A 5×5 grid customizable from 1 to 24 mines—cash out at any time. | varies by mines | 99% |
| **Limbo** | Set a target multiplier between `1.01×` and `1000×`. | up to `1000×` | 99% |
| **Coin Flip** | Classic heads-or-tails toss featuring a 3D flip animation. | `1.98×` | 99% |
| **Slots** | 3 reels with a center payline and a bet refund for matching the left pair. | up to `100×` | ≈ 97% |
| **Roulette** | European single-zero roulette (color, even/odd, dozens, and zero bets). | up to `36×` | 97.3%[cite: 1] |

---

## ✨ Features

* **Wallet & Statistics:** A dedicated tab for quick balance top-ups (presets from `500` to `100,000` chips or custom amounts), total rounds played, total wagered, net profit/loss, and transaction history.
* **Local Persistence:** All progress, balances, and round histories are automatically saved to the browser's `localStorage`, with an option to reset the demo account back to the starting `10,000` chips.
* **Cryptographic RNG:** Outcomes are generated using the Web Crypto API (`crypto.getRandomValues`).
* **Responsive UI:** Dark casino-felt theme (deep emerald green with brass accents), mobile viewport support (`safe-area-inset`), HTML5 Canvas animations, and `prefers-reduced-motion` support[cite: 1].

---

## 🛠 Tech Stack

* **HTML5** (semantic markup, Canvas API, inline SVG icons)
* **CSS3** (CSS Variables, Grid, Flexbox, 3D transforms)
* **Vanilla JavaScript** (hash-based routing, state management, `ResizeObserver`)
* **Google Fonts** (`Unbounded`, `Manrope`, `JetBrains Mono`)[cite: 1]

---

## 🚀 Getting Started

No dependencies or local server are required to run the project:

1. Clone the repository or download `Kismet Casino.html`.
2. Open the file in any modern web browser[cite: 1].
