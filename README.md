# Flarum AutoLock

讨论不活跃一段时间后**自动锁定**。
**Automatically locks discussions** after a configurable period of inactivity.

基于 Flarum 调度器每小时巡检一次，把超过设定天数没有新回复的讨论自动上锁，省去手动维护旧帖的麻烦。为 Flarum 2.0（rc.5+）构建。

An hourly sweep on Flarum's scheduler locks discussions that have seen no new replies for more than the configured number of days, so old threads maintain themselves. Built for Flarum 2.0 (rc.5+).

## 功能特性 · Features

- **自动锁定（Auto-lock）**：锁定 N 天不活跃的讨论 · locks discussions inactive for N days
- **每小时巡检（Hourly check）**：通过 Flarum 调度器每小时运行一次 · runs every hour via Flarum's scheduler
- **可配置（Configurable）**：锁定阈值 1–365 天，后台可调 · lock threshold (1–365 days) settable from the admin panel
- **智能过滤（Smart filtering）**：可选择忽略置顶 / 已锁定讨论 · optionally ignore sticky / already-locked discussions
- **日志（Logging）**：记录每次运行锁定了多少讨论 · logs how many discussions were locked each run
- **Flarum 2.0**：为 Flarum 2.0（rc.5+）构建 · built for Flarum 2.0 (rc.5+)

## 安装 · Installation

```bash
composer require acolasialiuliu/flarum-autolock
```

然后在后台启用，或执行：
Then enable it in the admin panel, or run:

```bash
php flarum extension:enable acolasialiuliu-autolock
php flarum cache:clear
```

## 使用 · Usage

1. 进入 **后台 → AutoLock**（侧边栏）
2. 开启 AutoLock
3. 设置不活跃多少天后自动锁定
4. 保存

1. Go to **Admin → AutoLock** (in the sidebar)
2. Enable AutoLock
3. Set the number of days of inactivity before auto-locking
4. Save

系统随后每小时自动巡检一次，锁定符合条件的讨论。
The system then checks every hour and locks eligible discussions automatically.

## 设置项 · Settings

| 设置项 Setting | 默认值 Default | 说明 Description |
|---------|---------|-------------|
| Enabled 启用 | off 关 | 自动锁定总开关 · master switch for auto-locking |
| Days 天数 | 30 | 不活跃多少天后锁定 · days of inactivity before locking |
| Ignore Sticky 忽略置顶 | on 开 | 不锁定置顶讨论 · don't lock pinned discussions |
| Ignore Locked 忽略已锁定 | on 开 | 跳过已锁定的讨论 · skip already-locked discussions |

## License · 许可证

本扩展采用 **LiuFenCN NonCommercial Attribution License 1.0**：非商业用途免费，但必须保留并在产品界面 / 关于页展示仓库、作者与联系方式；商业用途需事先取得作者书面授权。完整条款见 [LICENSE](LICENSE)，版权声明见 [NOTICE](NOTICE)，商业授权见 [COMMERCIAL.md](COMMERCIAL.md)。

This extension is licensed under the **LiuFenCN NonCommercial Attribution License 1.0**. Noncommercial use is free of charge, provided that the repository, author and contact information are displayed in the product UI / About page; commercial use requires prior written authorization from the author. See [LICENSE](LICENSE), [NOTICE](NOTICE), and [COMMERCIAL.md](COMMERCIAL.md).

- Repository: <https://github.com/LiuFenCN/flarum-autolock>
- Author: LiuFenCN（六六）
- Contact: 792818521@qq.com

Versions released before 2026-12-30 remain under GNU AGPL-3.0; see [LICENSE-CHANGE.md](LICENSE-CHANGE.md).

---

## Contact / 联系作者

| 渠道 Channel | 地址 Address |
|---|---|
| 🏝️ Forum (CatIsland) | https://bbs.cathi.cn |
| 💬 QQ Group | 369748859 |
| 📮 Email | 792818521@qq.com |

## 使用限制补充 / Use restrictions

- 不向 Anthropic, PBC 及其关联方、继承方，以及为其工作的员工、承包商、代理人，和为其利益运行的系统（包括 Claude、Claude Code 等）授予任何许可；详见 [LICENSE](LICENSE) 第 6 条。
- 不得用于宣扬、支持、美化、辩解或传播军国主义、日本军国主义、侵略战争、战争罪、反人类罪、恐怖主义等目的；详见 [LICENSE](LICENSE) 第 7 条。
- No license is granted to Anthropic, PBC and its affiliates, successors, agents, or systems (including Claude and Claude Code); see LICENSE Section 6. The Software may not be used for prohibited uses including militarism, Japanese militarism, wars of aggression, war crimes, crimes against humanity, or terrorism; see LICENSE Section 7.
