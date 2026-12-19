# 汪汪队 ETF 跟踪器（自建版）

宽基 ETF 成交额与资金动向监控 —— 判断当日国家队（汇金）是否通过宽基 ETF 进场。

> 本项目基于开源项目 [NailX/etf-watchdog](https://github.com/NailX/etf-watchdog) 改造，仅做时区适配以便部署到 GitHub Actions。原仓库未声明开源协议，请尊重原作者权益，仅用于个人学习研究。

## 与原版的差异

| 项 | 原版 | 本版 |
|---|---|---|
| 运行方式 | 本地 crontab 每2分钟 | **GitHub Actions 每5分钟**（云端免费，无需常开机器） |
| 时区 | 依赖机器本地时间（北京时间） | 脚本内置 `CST = UTC+8`，不依赖运行环境时区 |
| 数据源 | 腾讯 qt.gtimg.cn + 新浪 quotes.sina.cn | 不变，全免费公开接口 |

> 注：GitHub Actions 定时最小粒度为 5 分钟，故由原版 2 分钟调整为 5 分钟；Actions 还可能因平台繁忙有数分钟延迟。

## 架构

| 层 | 内容 |
|---|---|
| 实时行情 | 腾讯 `qt.gtimg.cn` 批量接口（外盘/内盘/成交额/份额，无认证） |
| 历史基线 | 新浪 `quotes.sina.cn` 日K + 5分钟K |
| 快照生成 | `update_data.py` 交易时段每5分钟生成 `data/snapshot.js` |
| 定时推送 | `.github/workflows/update.yml` 自动 commit + push |
| 前端 | 单静态页 `index.html`，60秒自刷新，点表头排序 |

## 部署步骤（网页端手把手）

### 第1步：新建仓库
1. 浏览器登录 GitHub，点右上角 **+** → **New repository**（或直接访问 `github.com/new`）
2. Repository name 填：`etf-watchdog`
3. Description 可填：`宽基ETF资金动向跟踪器`
4. 勾选 **Public**（必须公开，否则 Pages 免费版无法用）
5. ⚠️ **不要**勾选 "Add a README file"（我们稍后上传自己的 README，避免冲突）
6. 点 **Create repository**

### 第2步：上传文件
1. 创建后页面中部找到 **"uploading an existing file"** 链接并点击（或点 **Add file → Upload files**）
2. 把本目录（`etf-watchdog-build`）里**全部内容**拖进上传区，包括：
   - 根目录：`index.html`、`update_data.py`、`README.md`、`.gitignore`
   - `data` 文件夹（含 `snapshot.js`、`shares_history.json`）
   - ⚠️ **`.github` 隐藏文件夹**（最关键！定时任务配置在里面，漏了就不会自动更新）
   - 💡 隐藏文件/文件夹在电脑上默认不显示：Windows 资源管理器点「查看→显示→隐藏的项目」；Mac 按 `Cmd+Shift+.`
3. 底部 Commit changes 填 `init: 部署ETF跟踪器`，点 **Commit changes**

### 第3步：开启 GitHub Pages
1. 仓库顶部菜单点 **Settings**
2. 左侧栏找到 **Pages**（在 "Code and automation" 分组下）
3. "Build and deployment" → Source 下拉选 **Deploy from a branch**
4. Branch 选 `main`，右侧目录选 **/ (root)**，点 **Save**
5. 刷新页面，顶部出现绿色提示 "Your site is live at https://Xlinge419.github.io/etf-watchdog/"

### 第4步：启用并测试定时任务
1. 仓库顶部菜单点 **Actions** 标签
2. 如果显示 "Workflows aren't being run on this fork" 之类提示，点 **I understand, enable workflows**
3. 左侧选 **ETF Watchdog 自动更新**，右侧点 **Run workflow** → 下拉里再点 **Run workflow**
4. 等约 30–60 秒，刷新看到绿色 ✅ 即成功；点进去看 "运行数据更新并推送" 日志确认无报错
5. 若失败：多半是第2步漏传了 `.github/workflows/update.yml`，回到第2步补传

### 第5步：验证
1. 打开 `https://Xlinge419.github.io/etf-watchdog/`，能看到 ETF 表格即成功
2. 每周一至周五 09:00–15:00（北京时间）自动每5分钟更新；页面 60 秒自动刷新
3. 想手动刷新数据：Actions → 工作流 → Run workflow

## 指标口径

- **同时点倍数** = 当前累计成交额 ÷ (20日均额 × 该时点历史平均已走完比例)
- **主动净买入** = (外盘−内盘)÷(外盘+内盘)×成交额，逐笔方向推算，**非资金净流入/非申赎数据**
- **判定**：🟠 净买≥40亿 或 300系≥25亿 或 (≥1.8x且净买≥15亿)；🔴 净买≥90亿 或 300系≥50亿
- 汇金持仓列为 2025 年报前十大持有人口径（静态历史标签）

## 合规

所有结论均为量价推测，不构成投资建议。
