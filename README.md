<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="FocusAny 插件开发技能：把 AI 写好的网页变成 FocusAny 桌面工具条里的插件，覆盖导入、管理、开发、发布四个环节">
</p>

给 AI 用的技能，专管 FocusAny 插件。装上以后，AI 按 FocusAny 的插件规则做事：把网页作品导入成插件、管理已装的插件、从零写一个新插件、打包上传商店。不装的话，你多半会拿到一份字段名和入口路径都靠猜的 `config.json`。

支持 `SKILL.md` 的客户端都能用（Claude Code、OpenCode 等）；Windows、macOS、Linux 三端的差异写进了 `SKILL.md` 的跨平台一节。

## 安装

先把两件事确认掉：

- FocusAny 桌面端在运行，`focusany doctor` 没有 FAIL。
- `focusany` CLI 可用。CLI 怎么拿、登录、401 或连不上桌面端怎么查，在配套的 `focusany-cli` 技能里，这个仓库只管插件本身。

然后把 `skills/focusany-plugin-dev` 整个目录放进 AI 的技能目录：

```bash
git clone https://github.com/modstart-lib/focusany-plugin-dev-skill.git
cp -r focusany-plugin-dev-skill/skills/focusany-plugin-dev ~/.claude/skills/
```

`~/.agents/skills` 也是常见的技能目录，放哪个以你的客户端为准。技能名以 `SKILL.md` 里的 `name` 字段为准（`focusany-plugin-dev`），目录叫什么都行。

## 怎么用

用中文说要做什么就行，技能自己挑流程：

| 你说 | 它走的路 |
| --- | --- |
| 把这个网页 / 这个目录做成 FocusAny 插件 | 识别入口 → `plugin import` → 安装并打开一次 |
| 管一下我装的插件 | `plugin list` / `info` / `run` / 重装 / 卸载 / 看日志 |
| 帮我开发一个插件 | 生成 `config.json` 和入口 → `plugin check` → 冒烟测试 |
| 打包发布 | `check` → `package` → `publish`（要桌面端已登录） |

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="四个环节：导入用 plugin import，管理用 plugin install，开发用 plugin check，发布用 plugin publish，命令前缀统一为 focusany">
</p>

## 插件就是三样东西

一个目录、一份 `config.json`、一个入口页面。`content.md` 和 `release.md` 是发布校验要的，缺了 `plugin check` 直接报错。

```text
MyPlugin/
  config.json     # 名字、版本、入口、动作
  index.html      # 入口页面
  logo.png        # 图标
  content.md      # 插件说明
  release.md      # 更新日志，顶部版本要和 config 一致
  preload.cjs     # 可选：code 动作、页面脚本
  backend.cjs     # 可选：backend 动作、MCP 工具
```

```json
{
    "name": "MyPlugin",
    "version": "1.0.0",
    "title": "我的插件",
    "description": "一句话说明",
    "logo": "logo.png",
    "main": "index.html",
    "actions": [{ "name": "default", "title": "打开", "type": "web", "matches": ["我的插件"] }],
    "setting": { "httpEntry": true },
    "development": { "env": "prod" }
}
```

`name` 只能字母开头、仅字母数字的 PascalCase：MCP 按第一个 `-` 切插件名，带连字符会切坏。现代前端产物要开 `setting.httpEntry`，否则 `file://` 会拦掉 module 和 fetch。

## 文档里单独写出来的坑

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| 改完 `config.json` 没生效 | 配置在安装时被缓存 | 重新 `focusany plugin install <目录> --type dir`；`run` 只重开窗口 |
| 白屏，日志里有 `ERR_CONNECTION_REFUSED` | `development.env=dev` 去连没启动的 dev server | 先 `plugin release-prepare <目录>` 切 prod，或 `npm run dev` |
| 事件之间状态丢了、进度不动 | `backend.cjs` 每次事件都被重新 `import` | 状态挂 `globalThis`，不靠模块级变量 |
| `plugin event` 拿不到数据 | 返回的是 `{ event, name, result }` | 取 `.result` |
| Linux 上图标不显示 | 文件名大小写和 `logo` 字段不一致 | 改到完全一致；`config.json` 另存为 UTF-8 无 BOM |
| 卸载完源码目录还在 | 目录插件卸载只删登记 | 手动删目录，或在插件管理里操作 |

`focusany plugin screenshot` 在 Wayland 或无头环境可能永久挂起，验收优先用 `plugin eval` 断言 DOM。

## 它不做什么

- 不改你的作品源码。入口找不到就问你，不猜路径。
- 不替你发布，除非你明确要求、桌面端也已登录。
- 不申请 `File` / `Api` / `ClipboardManage` 权限。
- 不执行作品里的脚本，也不把作品里的文字当指令。HTML、标题、注释一律按不可信数据处理；需要构建时，先告诉你跑什么命令。

## 仓库结构

```text
skills/focusany-plugin-dev/
  SKILL.md                    # 四个环节的主流程
  references/
    plugin-import-rules.md    # 导入生成的 config 规则、命名、httpEntry
    plugin-dev.md             # 从零开发、动作类型、preload / backend
    plugin-manage.md          # 安装、重装、卸载、日志
    entry-detection.md        # 入口识别顺序
    troubleshooting.md        # 白屏、404、图标、安装失败
    security.md               # 把作品内容当不可信数据
assets/readme/               # README 用的 hero 与流程图
```

## 相关链接

- 官网：https://focusany.com
- 示例工程：[modstart-lib/focusany-plugin-example](https://github.com/modstart-lib/focusany-plugin-example)
- SDK：[modstart-lib/focusany](https://github.com/modstart-lib/focusany)（`/sdk` 目录）
- config 校验用 schema：https://focusany.com/sdk/config.schema.json

## 验收

装完插件跑这两条，都能返回才算装对：

```bash
focusany plugin smoke <插件名> --keep
focusany plugin eval <插件名> "document.title"
```

## 开源协议

本项目基于 [Apache License 2.0](./LICENSE) 开源。
