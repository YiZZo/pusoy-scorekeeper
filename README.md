# Pusoy Scorekeeper Pro

A 4-player **Pusoy (Chinese Poker)** scorekeeper and bookkeeping web app with automated head-to-head scoring, row hand bonuses, Royalties (Naturals), 1-click Foul handling, and simplified payout settlement.

### 🚀 Live App
- **[Open Pusoy Scorekeeper](https://yizzo.github.io/pusoy-scorekeeper/)**
- **[View Complete Pusoy Rules & Strategy Guide](https://yizzo.github.io/pusoy-scorekeeper/rules.html)**

---

## ✨ Features

- **4-Player H2H Matchup Tracking:** Tracks all 6 pairwise matchups per round across **Front (Top)**, **Middle**, and **Back (Bottom)** rows with collapsible accordions and live `18 / 18` hand progress indicators.
- **1-Click Foul Toggle:** Mark a player's hand as fouled right from the Royalty/Foul card to automatically lock affected matchups and award `+6` net (`+3` rows + `+3` sweep bonus) to every valid opponent—or `0` (Push) if both players foul.
- **Automated Zero-Sum Auditor:** Verifies every round sums to `0` before committing to the active log and standings.
- **Royalties (Naturals) & Row Hand Bonuses:** Built-in dropdowns for special hands and naturals that adjust H2H totals automatically.
- **Minimized Debt Settlement:** Uses integer-cent math to simplify end-of-game payouts into the fewest possible transactions.
- **Local Persistence & Backups:** Auto-saves active matches and past sessions to `localStorage`, with full **Export / Import JSON** support.
- **Offline-Ready Dark UI:** High-contrast CSS fallbacks ensure dark-theme inputs, buttons, and tabs stay readable even without an internet connection or CDN access.
- **Companion Rules Page (`rules.html`):** Opens in a new tab with complete rules, a full 4-player Sample Round 1 showdown, strategy tips, and table FAQ.

---

## 📊 Scoring Reference

### Base Row Scoring & Sweeps
| Outcome | Points (vs. each opponent) |
| :--- | :---: |
| **Win a row** | `+1` |
| **Lose a row** | `-1` |
| **Tie (Push)** | `0` |
| **Scoop (win all 3 rows)** | `+3` bonus (**`+6` net total**) |
| **Foul (broken hierarchy)** | Auto-loses all 3 rows + sweep (**`-6` net** per valid opponent) |

### Row Hand Bonuses
| Row | Hand Combination | Bonus |
| :--- | :--- | :---: |
| **Top (Front)** | Three of a Kind (Trips) | `+3` |
| **Middle** | Full House | `+2` |
| **Middle** | Four of a Kind (Quads) | `+8` |
| **Middle** | Straight Flush | `+10` |
| **Middle** | Royal Flush | `+20` |
| **Back (Bottom)** | Four of a Kind (Quads) | `+4` |
| **Back (Bottom)** | Straight Flush | `+5` |
| **Back (Bottom)** | Royal Flush | `+10` |

### Royalties (Naturals)
| Royalty | Bonus (vs. each opponent) |
| :--- | :---: |
| **Dragon (A–K)** | `+13` |
| **All Pairs (6 Pairs)** | `+3` |
| **Three Straights** | `+3` |
| **Three Flushes** | `+3` |

*If two players declare a Royalty in the same round, the higher-value Royalty collects the point difference. Equal-value Royalties push (`0`).*

---

## 🗂️ Project Structure

```text
pusoy-scorekeeper/
├── index.html   # Main scorekeeper app, settlement engine & localStorage manager
├── rules.html   # Complete Pusoy (Chinese Poker) rules, Sample Round 1 & FAQ
└── README.md    # Project overview and quick-launch links
