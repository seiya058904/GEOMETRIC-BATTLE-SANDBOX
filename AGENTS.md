# GEOMETRIC-BATTLE-SANDBOX Agent Guide

JavaScript Canvas 2D browser sandbox. Preserve seeded combat, formation saves, and the standalone offline distribution (`GEOBATTLE-OFFLINE.html`).

## Verification & Delivery
- Node 22+ and existing lockfile: run `npm run check`, `npm test`, and `npm run build` for relevant changes; pick browser/offline checks proportionately from `README.md` (`PLAYWRIGHT_MODULE` and optional `PLAYWRIGHT_EXECUTABLE` select existing Playwright/Chromium).
- CI verifies source and distribution artifacts but does not replace real browser/device acceptance. `main` Pages deployment and remote writes require explicit user authorization; preserve user saves and unrelated changes.

## 已知问题处理决定
- 2026-10-24 审计 A02（2026-11-05 复核编号 AG-GEO-K01）：同源旧标签页可将另一页已保存的新布阵覆盖回旧自动存档。2026-11-05 经用户授权已修复：`PresetStore.saveAutosave` 写入前比对本页最后读取/写入的存档原文，不一致则返回 `code: 'stale'` 且不写入（刷新页面可载入最新布阵）；回归见 `tests/editor.test.js` 的 A02 用例。局限：localStorage 无跨标签事务，比对与写入之间的极短窗口无法完全串行化。
