# Harness Doctor

![Harness Doctor — one command, four AI harnesses, no secrets](https://raw.githubusercontent.com/dongsheng123132/harness-doctor/main/assets/social-preview.png)

作者 / Author：He Fangsheng (贺方升 / 贺去病; also known as Dosen)· [hequbing.com](https://www.hequbing.com)

本项目的官网卡片：[Harness Doctor](https://www.hequbing.com/#p-harness-doctor)

[![npm version](https://img.shields.io/npm/v/harness-doctor)](https://www.npmjs.com/package/harness-doctor)
[![skills.sh](https://skills.sh/b/dongsheng123132/harness-doctor)](https://skills.sh/dongsheng123132/harness-doctor/harness-doctor)

## 什么时候需要它

AI 编程工具突然跑不起来了：`codex` 找不到、`claude` 版本不对、装了三个 Node 不知道在用哪个、PATH 里躺着两份同名命令、某个端口被占。这些故障有一个共同点——**它们都发生在你看到报错之前**。

`harness-doctor` 在报错之前先做一遍体检：把这些事实列出来，让你知道是环境的问题还是工具的问题。

## 它做什么

零依赖、只读优先的 AI Agent Harness 体检工具。目前检查：

- DeepSeek Harness (`dsh`)
- Claude Code
- Codex CLI
- OpenClaw

它检查命令路径、版本、Node 兼容性、已知配置位置、凭据环境变量是否存在、localhost 服务端口和 PATH 重复项。它不读取或输出凭据值，也不修改配置。

## 安装

```bash
npm install -g harness-doctor
```

也可以锁定 GitHub Release 安装：

```bash
npm install -g github:dongsheng123132/harness-doctor#v0.3.2
```

需要 Node.js 20+。检查 DSH 时会额外验证 DSH 自己要求的 Node.js 22.19+ 或 24+。

### 安装到 Codex 插件市场

```bash
codex plugin marketplace add dongsheng123132/harness-doctor --ref v0.3.2
codex plugin add harness-doctor@harness-doctor
```

插件会教 Codex 运行只读体检、解释稳定 JSON、生成脱敏支持包，并在执行任何 DSH 安装/修复前要求用户明确选择一个 `fix_id`。CLI 仍是唯一诊断核心，插件不复制业务逻辑。

也可以从 [GitHub Releases](https://github.com/dongsheng123132/harness-doctor/releases) 下载 npm tarball 后离线安装。

### 安装为通用 Agent Skill

```bash
npx skills add dongsheng123132/harness-doctor --skill harness-doctor --full-depth
```

该入口已收录到 [skills.sh](https://skills.sh/dongsheng123132/harness-doctor/harness-doctor)，可供 Codex、Claude Code、Cursor、Kimi Code、OpenCode 等支持 Agent Skills 的客户端发现和安装。

## 相关工具

如果你要把 DeepSeek Harness 接进脚本、CI 或其它 Agent，请使用 [`@hfshfg/dshx`](https://github.com/dongsheng123132/dshx)：它提供 `--cwd`、stdin、timeout、稳定 JSON 和 `doctor`。

需要对外介绍本项目时，可直接复用 [`docs/launch-kit.md`](docs/launch-kit.md) 中的中英文首发文案和 30 秒演示脚本。

## 使用

```bash
harness-doctor
harness-doctor --target dsh
harness-doctor --target dsh,codex --json
harness-doctor --target all --strict
```

生成可发给售后的脱敏支持包：

```bash
harness-doctor bundle --target all --output ./harness-support.json --json
```

支持包会把 HOME、工作目录和 token 形状的文本替换成占位符；默认拒绝覆盖已有文件，并返回 SHA-256。

查看允许执行的修复：

```bash
harness-doctor fixes --json
harness-doctor fix install_dsh          # 只显示确认要求，不执行
harness-doctor fix install_dsh --yes    # 只执行这一个明确修复
```

当前可执行修复只有锁定版本的 `install_dsh` 和 `repair_dsh`。其它 `fix_id` 是给 U-King 或未来修复器消费的建议标识，不会被猜测执行；没有 `--fix-all`。

默认检查 localhost 端口；完全离线扫描可用：

```bash
harness-doctor --no-ports
```

## JSON 契约

```json
{
  "schema_version": "harness-doctor/v1",
  "ok": true,
  "exit_code": 0,
  "mode": "read_only",
  "targets": ["dsh"],
  "summary": {
    "pass": 4,
    "warn": 2,
    "fail": 0
  },
  "checks": [
    {
      "id": "tool.dsh.command",
      "target": "dsh",
      "status": "pass",
      "summary": "DeepSeek Harness: 0.1.0-rc.6",
      "details": {
        "path": "C:\\...\\dsh.cmd",
        "version": "0.1.0-rc.6",
        "error": null
      },
      "fix_id": null
    }
  ]
}
```

退出码：

- `0`：没有失败项；普通模式允许 warning
- `1`：存在失败项，或 `--strict` 下存在 warning
- `2`：参数错误

`fix_id` 是稳定的修复建议标识，目前只报告、不自动执行。后续修复器可以显式选择某一个 `fix_id`，不会用一个危险的 `--fix-all` 静默改机器。

## 安全边界

- 不读 Key 内容，只报告哪些环境变量名称存在。
- 不联网；端口探测只连接 `127.0.0.1`。
- doctor/bundle 不创建、修改或删除 Harness 配置；fix 只执行用户明确选择且再次确认的白名单动作。
- 版本探测有超时。
- stdout 只输出报告，意外错误走 stderr。

报告会包含本机命令和配置路径，公开贴日志前请自行确认路径中的用户名是否需要隐藏。

## 开发

```bash
npm test
npm run check
npm pack --dry-run
```

## License

MIT。Harness Doctor 不是 DeepSeek、Anthropic、OpenAI 或 OpenClaw 的官方产品。

<!-- xlink:related -->

## 相关项目

- [CliFleet](https://github.com/dongsheng123132/clifleet): 原名 OpenCodex。以项目文件夹为起点，在同一工作台分屏运行 AI 编程终端；轻量原生桌面应用，持续迭代中。
- [U-DSH 便携版](https://github.com/dongsheng123132/u-dsh-deepseek-harness-portable): 解压即用、免安装的 DeepSeek Harness：Windows 与 macOS 同一支盘，会话与配置跟着文件夹走，不写系统盘；内置设备钱包额度，首次启动不需要自己配 Key。
- [AI 优化大师](https://github.com/dongsheng123132/ai-optimize-master): 审计同时安装的多个 AI 工具的技能目录：同名重复、断链引用、过期配置。只读扫描、改动可回滚。

全部项目见[官网项目索引](https://www.hequbing.com/#p-harness-doctor)。
