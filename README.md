# TypeScript Format

MyPaste extension `mypaste.format-typescript` (version `3.0.2`).

使用本机可用工具格式化 TypeScript；依赖缺失或语法错误时保留原文。

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo at commit `2af6675ab1473c9e38146ea0b6da68256a293440`. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity and capability declaration.
- `run.sh`, `src/`, `panel.html`, or `run`: package implementation.

## 致谢

格式化调用本机的 Node.js（MIT）执行包内脚本：https://nodejs.org/ 。Node.js 不随扩展分发。

进程、数据访问与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
