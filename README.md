# powerChrome-Edge
# PowerEdge

> 一个基于 Chromium 内核的轻量级 Windows 桌面浏览器，主打简洁清爽的多标签体验。它采用多语言混合架构：TypeScript 驱动窗口与标签管理，C++ 与 C 打造多连接并发下载引擎，Python 负责本地历史与统计服务。内置开发者工具与多语言界面，打包后免安装、开箱即用，体积仅数百 MB，不依赖系统预装任何运行环境。

*（以上约 150 字自描述可直接用作 GitHub 仓库简介。）*

## 功能特性

- **多标签浏览**：每个标签独立原生视图，渲染能力与 Chrome/Edge 一致，支持任意网站（不受 iframe 嵌入限制）
- **多线程下载管理器**：C++ 引擎多连接分段并行下载，充分利用带宽；支持暂停 / 断点续传 / CRC32 完整性校验
- **开发者工具**：F12 随时唤出完整 Chromium DevTools
- **多语言界面**：内置 15 种常用语言，即时切换，JSON 框架可扩展至更多语言
- **本地历史与统计**：Python + SQLite 服务，数据全部留在本机
- **简洁浅色 UI**：标签条 + 地址栏 + 少量按钮，无多余干扰
- **便携免安装**：解压即用，随包携带全部运行依赖

> 说明：PowerEdge 不包含任何代理 / 网络加速功能，网页可达范围与系统浏览器一致；网站自身的登录与地区策略无法由浏览器改变。

## 多语言架构

| 语言 | 职责 | 运行方式 |
|---|---|---|
| TypeScript / JavaScript | Electron 主进程：多标签、窗口、IPC、下载调度 | Node 运行时 |
| HTML / CSS | 标签条、地址栏、下载面板、设置页 | Chromium 渲染 |
| C++ | 下载引擎：WinHTTP 多连接分段拉流、并发写入、断点续传 | 独立原生程序 `downloader.exe`，JSON 行协议 |
| C | 校验模块：CRC32 / 文件指纹计算 | 编译进 `downloader.exe` |
| Python | 历史与统计服务：SQLite 存储、检索、访问统计 | 随包嵌入式 Python 子进程 |

## 目录结构

```
poweredge/
├── src/
│   ├── main/          # Electron 主进程（TypeScript）
│   └── ui/            # 界面层（HTML/CSS/TS）
├── native/            # C++ 下载引擎 + C 校验模块
├── history/           # Python 历史服务
├── locales/           # i18n 语言文件（JSON）
├── tools/             # 构建期工具链（不入库）
└── dist/              # 打包产物（不入库）
```

## 构建与运行

环境要求（仅构建时需要）：Node.js ≥ 22、MinGW-w64（g++）、Python 3.12。

```powershell
# 1. 安装依赖（Electron 二进制走国内镜像）
$env:ELECTRON_MIRROR = 'https://npmmirror.com/mirrors/electron/'
npm install

# 2. 编译原生下载引擎
g++ -O2 -static -o native/build/downloader.exe native/*.cpp native/*.c -lwinhttp

# 3. 开发运行
npm start

# 4. 打包便携版
npm run package   # 产物：dist/PowerEdge-win32-x64/PowerEdge.exe
```

最终用户无需安装任何环境，双击 `PowerEdge.exe` 即可使用。

## 许可证

MIT License
tips：（cjj-bai真说）：可以随便改！！！！！！！！！！！！！！！！！！！

