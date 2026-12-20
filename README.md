# AinaSnow FFXIV Dalamud Plugin Repository

## English

Add this URL in Dalamud settings → Experimental → Custom plugin repositories, then refresh the plugin installer:

```text
https://raw.githubusercontent.com/AinaSnow/FFXIV-Dalamud-Plugins/main/pluginmaster.json
```

| Plugin | Version | Project |
| --- | --- | --- |
| Party Marker Party List | 0.2.0 | [Source and releases](https://github.com/AinaSnow/PartyMarkerPartyList) |
| XIVChatNext Server | 1.9.0 | [Source and releases](https://github.com/AinaSnow/XIVChatNext) · [Client guide](https://ainasnow.github.io/XIVChatNext-site/guide.html) |
| Siren Triad · 幻卡助手 | 0.1.9.0 | [Source and releases](https://github.com/AinaSnow/SirenTriad) · [External solver (TTC_Siren)](https://github.com/AinaSnow/TTC_Siren) |
| Siren Atlas · 幻卡全图鉴编排器 | 0.1.19.0 | [Source and releases](https://github.com/AinaSnow/SirenAtlas) · [External solver (TTC_Siren)](https://github.com/AinaSnow/TTC_Siren) |
| SMSM Native Shader Studio | 1.12.6.0 (r12.6) | [Source and releases](https://github.com/AinaSnow/smsm-ff14) |

XIVChat Next pairs with desktop client 1.3.7. Its install, update and testing download links point to the same stable release. New plugin configurations default to English.

**Siren Triad** and **Siren Atlas** require the external local Triple Triad solver service **[TTC_Siren](https://github.com/AinaSnow/TTC_Siren)** running locally (default `http://127.0.0.1:5000`) for move solving and deck recommendation. **Siren Atlas** also depends on **Siren Triad** (along with `vnavmesh` and `Lifestream`, plus optional `Questionable` / `AutoDuty` / `RotationSolverReborn` / `BossMod`).

This is a third-party repository. Its entries are not reviewed by the official Dalamud plugin repository. Future releases update the version, changelog and download links in `pluginmaster.json`.

## 简体中文

在 Dalamud 设置 → 实验性 → 自定义插件仓库中添加上方地址，再刷新插件安装器。

| 插件 | 版本 | 项目 |
| --- | --- | --- |
| Party Marker Party List | 0.2.0 | [源码与发布](https://github.com/AinaSnow/PartyMarkerPartyList) |
| XIVChatNext Server | 1.9.0 | [源码与发布](https://github.com/AinaSnow/XIVChatNext) · [客户端指南](https://ainasnow.github.io/XIVChatNext-site/zh/guide.html) |
| Siren Triad · 幻卡助手 | 0.1.9.0 | [源码与发布](https://github.com/AinaSnow/SirenTriad) · [外部求解器 (TTC_Siren)](https://github.com/AinaSnow/TTC_Siren) |
| Siren Atlas · 幻卡全图鉴编排器 | 0.1.19.0 | [源码与发布](https://github.com/AinaSnow/SirenAtlas) · [外部求解器 (TTC_Siren)](https://github.com/AinaSnow/TTC_Siren) |
| SMSM Native Shader Studio | 1.12.6.0 (r12.6) | [源码与发布](https://github.com/AinaSnow/smsm-ff14) |

XIVChat Next 请搭配 1.3.7 客户端使用。安装、更新和测试下载地址均指向同一正式版本，插件新配置默认英文。

**Siren Triad** 与 **Siren Atlas** 需要搭配外部本机幻卡求解器 **[TTC_Siren](https://github.com/AinaSnow/TTC_Siren)**（默认服务地址 `http://127.0.0.1:5000`）使用，插件本体不包含求解引擎。**Siren Atlas** 需同时安装并加载 **Siren Triad**（以及 `vnavmesh`、`Lifestream`，可选联动 `Questionable`、`AutoDuty`、`RotationSolverReborn`、`BossMod`）。

这是第三方插件仓库，条目未经 Dalamud 官方插件仓库审核。后续发布在 `pluginmaster.json` 中同步版本、更新说明和下载地址。
