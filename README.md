# DalamudPlugins-TW-API13-Luo

FFXIV 繁中服 Dalamud API 13 插件倉庫（洛移植版）。

## 使用方式

在遊戲內 `/xlsettings` → 實驗性功能 → 自訂插件倉庫，加入：

```
https://raw.githubusercontent.com/Lawrance00197/DalamudPlugins-TW-API13-Luo/main/repo.json
```

之後在 `/xlplugins` 搜尋插件名稱即可安裝與更新。

## 包含插件

- Slappy & Grabby（繁中服版）0.2.13.1 — CandyApple，GPL-3.0，18+
- Plappy 1.1.2.2 — Luci_xiv
- SodiumXIV 0.17.37.7 — FirstMelody
- WorldLyrics 0.3.6.1 — Lindomes
- Proteus 2612.1603.1 — Solona
- Mog Playlist Helper 1.0.0.1 — Ozvin
- MMD to PAP 0.3.5 — Muse (洛)

各插件版權與授權歸原作者，授權文件隨插件包附上。

## 維護方式

1. 新版 zip 上傳到 GitHub Release，tag 固定 `plugins-api13`，檔名與 repo.json 的 DownloadLink 一致。
2. 更新 repo.json 對應插件的 AssemblyVersion / TestingAssemblyVersion 與下載連結。
3. SHA-256 見 SHA256SUMS.txt。
