# Auto Belt Refill

A [D2RLoader](https://d2rloader.net) plugin for Diablo II: Resurrected that
keeps your potion belt filled from the inventory.

《暗黑破坏神2：重制版》的 D2RLoader 插件：从背包自动补满腰带药水栏。

## Downloads / 下载

Two packages, same plugin, different documentation language.
两个内容相同的整合包，仅文档语言不同——选一个下载即可。

| Folder / 文件夹 | Language | For |
|---|---|---|
| [`Auto-belt-refill-v0.35.9-EN/`](./Auto-belt-refill-v0.35.9-EN/) **Latest / 最新** | English | English-speaking players |
| [`Auto-belt-refill-v0.35.9-CN/`](./Auto-belt-refill-v0.35.9-CN/) **Latest / 最新** | 简体中文 | 中文玩家 |
| [`Auto-belt-refill-v0.35.8-EN/`](./Auto-belt-refill-v0.35.8-EN/) | English | English-speaking players |
| [`Auto-belt-refill-v0.35.8-CN/`](./Auto-belt-refill-v0.35.8-CN/) | 简体中文 | 中文玩家 |

Each package mirrors the D2RLoader directory layout: copy the `plugins\` and
`config\` folders into your `d2rloader\` folder and restart the game.

每个包都按登录器目录结构排好：把 `plugins\` 和 `config\` 两个文件夹拖进
`d2rloader\` 目录，重启游戏即可。

## What's new in v0.35.9 / v0.35.9 更新内容

- Plugin compatibility fix: Removed the observational inline hooks on GetFreeBeltSlot and Pickup (debug-only, no functional dependency).
- 
  Other plugins that patch GetFreeBeltSlot.
  
  e.g. Potion Auto Pickup 1.3.3 by RuffnecKk — no longer fail their integrity checks; the two plugins now coexist.
  
- No functional changes to refills (identical to v0.35.8).
- 
- 插件兼容性修复：移除了 GetFreeBeltSlot 与 Pickup 上的两个观测性内联钩子（纯调试仪表，无功能依赖）。
- 
  同样要修改 GetFreeBeltSlot 的插件。
  
  如 RuffnecKk 的 Potion Auto Pickup 1.3.3 不再校验失败，两插件可正常共存。
  
- 补货功能无变动：与 v0.35.8 完全一致。
