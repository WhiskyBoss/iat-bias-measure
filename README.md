# 內隱聯結測驗 IAT Bias Measure

Single-file, zero-dependency Implicit Association Test (zh-Hant UI): classic flower/insect × pleasant/unpleasant categories.

## Features
- Full standard 7-block IAT flow (target, attribute, combined practice/test, reversed target, combined practice/test), short teaching mode or full 180-trial mode.
- Counterbalancing: compatible-first vs incompatible-first pairing order, with correct D-score sign handling.
- D-score via the improved algorithm (Greenwald, Nosek & Banaji, 2003): delete RT > 10,000 ms, flag >10% trials < 300 ms, pooled SDs for blocks 3+6 and 4+7, error penalty = block correct mean + 600 ms, D = mean of practice/test D.
- Per-block stats table and penalized-RT bar chart; effect-size magnitude bands.
- Simulated participant with adjustable association strength (ms) for testing without human input.
- `window.__app` exposes core logic (`blockPlan`, `makeTest`, `computeDScore`, `simulateParticipant`, …) for automated tests.

## Disclaimer
非營利教育用途，結果僅供教學，**非診斷**、非醫療或心理評估建議，不得作為臨床、人事或任何決策依據。所有資料僅在本機瀏覽器處理。
