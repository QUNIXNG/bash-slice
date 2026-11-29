# bash-slice

Pi 扩展：把 `bash` / `powershell` 的大块终端输出压成「头部 + 关键行 + 尾部」，省 token 且不丢原文。

一次 `npm install` 刷出 500 行日志、一次 `pytest` 吐 300 行点号、一次 `gradlew build` 滚 2000 行进度条——模型真正要看的只有开头的上下文、结尾的结论，和中间那几行 `error`。其余全是按 token 付费的噪音。这个扩展就干这一件事。

## 解决什么问题

Pi 内置的行数截断会把全量写到 `details.fullOutputPath`，然后只把前 N 行交回模型。问题有两个：

- **前 N 行往往不含结论**。构建失败的原因在第 380 行，截断后模型看不到，只能再去 `grep` 一遍。
- **`structuredContent.output` 还留着全文**。压缩 `content[*].text` 而不动它，等于没省——那份副本一样进上下文。

本扩展同时处理这两份，并把「原文在盘上」作为底线：只要拿到 `fullOutputPath`，尾注就写明路径，模型需要时可以自己回去读全量。

## 规则（写死，不随数据漂移）

| 项 | 值 |
|---|---|
| 触发门槛 | 行数 > 120 **或** 字节 > 8192 |
| 最小收益 | 至少省 15%，否则原样返回 |
| 保留 | 头部 40 行 + 尾部 60 行 + 中间命中报错正则的行（最多 40 行） |
| 报错正则 | `error` / `fail(ed\|ure\|ing)?` / `fatal` / `exception` / `panic` / `traceback` / `segfault` / `denied` / `refused` / `unhandled` / `timed? ?out` / `crashed` / `warn(ing)?` / `错误` / `失败` / `异常` / `超时` / `警告` / `未找到` / `不存在` |
| 清洗 | 剥掉 ANSI 颜色与光标控制序列；行内含 `\r` 的进度条只留最后一次刷新 |
| 幂等 | 已带 `…[省略 ` 标记的文本直接放行，不会被切第二次 |

保留行会标注原行号（如 `[切片保留 3 条关键行]`），尾注给出总行数 / 字节数与省下的比例。

## 安装

```bash
pi install git:github.com/QUNIXNG/bash-slice
```

或者手工把 `bash-slice.ts` 放进 `~/.pi/agent/extensions/` 后 `/reload`。

## 用法

| 命令 | 作用 |
|---|---|
| `/slice status` | 开关状态、本会话触发次数、累计省下的字节、最近一次统计 |
| `/slice on` / `off` | 开关（写入状态文件，跨会话保留） |
| `/slice selftest` | 纯函数 + 钩子接线的自检，失败项逐条列出 |

默认开启。每次 `session_start` 会静默跑一遍自检（微秒级）：只有失败**且失败特征和上次一样**才弹通知，升级 pi 之后不用记着手动验证；自愈后标记自动清除。

状态文件默认 `~/.pi/agent/lib/bash-slice/state.json`，可用 `BASH_SLICE_STATE` 覆盖。

## 为什么是单文件

`/reload` 只重载 `extensions/` 下的入口文件，入口 `import` 的 `lib/*.mjs` 走 jiti 模块缓存不刷新。实测过：入口重载了（`/slice status` 计数归零），但 `lib` 里改的尾注文案没跟着变。并成单文件后，改逻辑 `/reload` 就够。

## 环境要求

- Pi / PiDeck 的扩展运行环境。
- 依赖 `@earendil-works/pi-coding-agent` 提供的扩展 API（`isBashToolResult` / `isPowerShellToolResult`）；不额外安装运行时依赖。

## 版本

当前 `v0.1.2`。历次改动见 [Releases](https://github.com/QUNIXNG/bash-slice/releases)。

## 许可

未声明许可证。如需复用请先开 issue 说明用途。
