# 🏝️ Windows Dynamic Island (Windows 灵动岛)

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue.svg)
![Framework](https://img.shields.io/badge/Framework-WPF%20%7C%20.NET%2010-purple.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

这是一个基于 C# WPF 开发的 Windows 桌面端“灵动岛”应用。它不仅完美复刻了 iOS 灵动岛的丝滑动画与 UI 交互，还针对 Windows 用户的日常痛点进行了深度定制，独创了 **“Win32 物理雷达微信消息捕获”** 和 **“QQ 音乐官方歌词解析”** 功能。

## ✨ 核心特性 (Features)

### 🎵 沉浸式音乐体验
* **全网歌词精准匹配**：直连 QQ 音乐官方 Web API，通过 `songmid` 精准获取并解析 Base64 官方歌词，准确率 100%。
* **丝滑跑马灯 (Marquee)**：收起状态下，超长歌词采用单向无限循环的像素级平滑滚动，告别卡顿。
* **智能歌词保留**：在歌曲间奏或无歌词时，智能保留上一句歌词，视觉体验不割裂。
* **全局媒体控制**：支持播放/暂停、上一首/下一首，以及全局系统音量的无极滑块调节。

### 💬 微信消息“物理雷达” (独创)
* **突破系统限制**：由于 PC 微信使用了私有弹窗，常规 Windows 通知 API 无法抓取。本项目内置了 **Win32 底层物理窗口雷达 (Win32 API Hooking)**。
* **毫秒级捕获**：每秒高频扫描屏幕可见窗口，一旦侦测到微信右下角的私有小弹窗，瞬间拦截并提取发信人，强行在灵动岛最高优先级展示！
* **快捷跳转**：点击灵动岛上的微信通知，即可一键唤醒并置顶微信主窗口。

### 🎨 极致的 UI 与自定义
* **完美圆角与阴影**：采用 WPF 依赖属性 (DependencyProperty) 重写动画逻辑，无论如何展开收起，圆角始终完美无瑕。
* **高度可定制**：支持右键呼出设置菜单，实时调节灵动岛的**透明度**、**圆角程度**，以及是否**始终置顶**。
* **防误触设计**：点击灵动岛外部区域或切换到其他软件时，灵动岛自动优雅收起。

---

## 🚀 安装与使用 (Installation)

### 方式一：直接安装 (推荐)
1. 前往 [Releases](../../releases) 页面下载最新的 `DynamicIsland_Setup_v1.x.exe`。
2. 双击安装包，按照提示完成安装。
3. 安装完成后，**双击桌面上的“Windows 灵动岛”快捷方式**即可运行。

### 方式二：源码编译
1. 确保你的电脑已安装 **Visual Studio 2022** 及 **.NET 10.0 SDK**。
2. 克隆本仓库：
   ```bash
   git clone https://github.com/22221323/DynamicIslandApp.git
