# KeyboardBar

iOS 键盘底栏工具栏（越狱 / TrollStore 注入 dylib，arm64e，iOS 16+）。

- 功能：全选 / 复制 / 粘贴 / 左移光标 / 右移光标 / 收起键盘
- 原理：hook `UIKeyboardDockView` 的 `layoutSubviews` 与 `didMoveToWindow`，以关联对象挂载 `KBKeyboardBar`
- 安装：下载 Release 中的 `KeyboardBar_<版本>_iphoneos-arm64e.deb`，用 Filza / Sileo 安装或 `dpkg -i`

## 构建

GitHub Actions 自动构建（每次 push 生成 Release），或本地 Theos：`make package`。
