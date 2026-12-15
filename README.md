# chatgpt-vscode-theme

把 ChatGPT 桌面版的 **Proof**（设置里显示名为 ChatGPT）暖纸色浅色配色移植为 **VS Code / CodeBuddy** 的颜色主题扩展。

配色取自本机 ChatGPT Desktop 26.x（Windows MSIX，`resources/app.asar` 内 `early-bootstrap-*.js` 的主题注册表）：`surface #f5f3ed` · `ink #2f312d` · `accent #3d755d`（灰绿，仅浅色变体）。ChatGPT 设置面板展示的 背景 `#F9F9ED` / 前景 `#2F312D` 对应本主题的编辑器背景与正文色。

参考 [onedark-zcode-theme](https://github.com/songwenhao/onedark-zcode-theme) 与 [chatgpt-zcode-theme](https://github.com/songwenhao/chatgpt-zcode-theme)（同一配色在 ZCode 上的深色/浅色移植）制作。VS Code 与 CodeBuddy（VS Code fork）共用标准 color theme 格式，**一个 VSIX 两边通用**：

- 289 个 workbench 颜色（编辑器、活动栏、侧栏、标签栏、状态栏、终端 ANSI、git/diff、调试、测试、设置页、AI 聊天面板等）按 Proof 暖纸色阶梯重映射；
- 28 条 token 规则（keyword 深绿、string 叶绿、literal 橙、function 蓝、type 黄、variable 红、comment 暖灰斜体）。

## 配色

| 用途 | 颜色 |
| --- | --- |
| 编辑器 / 终端背景 | `#f9f9ed` |
| 侧栏 / 标题栏 / 活动栏 / 页签带 | `#f5f3ed` |
| 浮层 / 菜单 / 输入框 / 代码块 | `#fffdf6` |
| 悬浮 | `#ece9db` · 选中 `#e3e0cd` |
| 正文 | `#2f312d` |
| 品牌色（灰绿） | `#3d755d`（hover 深一档 `#2d5f4a`） |
| 语法/状态 | red `#b3554d` · green `#3d755d` · yellow `#b8860b` · purple `#7d6a94` · cyan `#4a8a8a` · blue `#4a6fa5` · orange `#c27a3a` |

编辑器背景在 proof surface（`#f5f3ed`）基础上略提亮为 `#f9f9ed`，与 ChatGPT 设置面板展示值一致；侧栏页签保持 proof 原始纸色形成层次。

## 安装

### 方式一：VSIX 安装（推荐）

```sh
# 需要已安装 Node.js；vsce 是打包工具
npm install -g @vscode/vsce
cd chatgpt-vscode-theme
vsce package          # 生成 chatgpt-vscode-theme-0.1.0.vsix

# VS Code
code --install-extension chatgpt-vscode-theme-0.1.0.vsix
# CodeBuddy（可执行文件名以实际安装为准）
codebuddy --install-extension chatgpt-vscode-theme-0.1.0.vsix
```

或图形方式：VS Code / CodeBuddy → 扩展面板右上角 `…` → **从 VSIX 安装…**。

装完后 `Ctrl+K Ctrl+T` 打开主题选择器，选 **ChatGPT Paper Light**。

### 方式二：本地开发运行

把整个目录放到 `%USERPROFILE%\.vscode\extensions\chatgpt-vscode-theme-0.1.0\`（CodeBuddy 对应其扩展目录）后重启即可。

## 目录结构

```
chatgpt-vscode-theme/
  package.json                              扩展清单（contributes.themes）
  themes/chatgpt-paper-light-color-theme.json  主题（JSONC，289 色 + 28 语法规则）
  icon.png                                  扩展图标
```

## 致谢

- OpenAI ChatGPT Desktop — Proof 主题（本机程序包内提取）
- [songwenhao/onedark-zcode-theme](https://github.com/songwenhao/onedark-zcode-theme) · [songwenhao/chatgpt-zcode-theme](https://github.com/songwenhao/chatgpt-zcode-theme) — 同配色在 ZCode 上的移植

## License

[MIT](LICENSE)
