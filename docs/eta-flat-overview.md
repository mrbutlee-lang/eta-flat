# Eta Flat 项目概览

> 本文档由 fork 仓库自行维护，仅描述 Eta Flat 自身的定位与改动，不涉及上游实现细节。

## 一、项目定位

Eta Flat 是基于 [Mangi-11/Eta](https://github.com/Mangi-11/Eta) 的**第三方非官方衍生修改版**，遵循 **GNU General Public License v3.0** 公开发布完整修改后源码与构建脚本。

维护边界：

- 本衍生分支的 UI 调整、新增功能与打包变体均由本仓库独立维护，与上游作者无关
- 使用中遇到的问题请通过本仓库 Issues 或应用内反馈渠道提交，**不要向上游仓库提 Issue**

## 二、分发形态

| 项目 | 说明 |
|---|---|
| 仓库内容 | 源码、构建脚本、版本清单（`update.json`、`CHANGELOG.md`） |
| APK 分发 | 不通过 GitHub Releases，走双网盘分发 |
| 应用内更新 | 更新器读取仓内 `update.json`，比对 `versionCode` 后展示更新日志与网盘跳转 |

## 三、相对上游的主要改动

| 方向 | 具体内容 |
|---|---|
| 界面 | FlatMinimal 扁平化重构：对话主界面、胶囊式可扩展输入栏、Grok 风格极简侧边栏停靠栏、可搜索扁平设置页；扁平模式下跳过全屏毛玻璃离屏采样，专注轻量化与帧率 |
| 外观 | 自定义聊天背景（纯色、渐变预设、自定义壁纸）、背景模糊度调节、消息卡片透明度调节 |
| 富文本 | 增强折线/柱状/环形图表、离线 Mermaid 预览、交互表单、可编辑文档块、图集网格、底部可折叠实时任务进度条 |
| 交互 | 聊天正文长按划选「引用追问」、统一消息操作面板、消息时间显示（Room `v31 → v32`） |
| 插件生态 | 内置 `arm64-v8a` QuickJS-NG 沙盒引擎、Custom Web Connector 插件连接器中心、Web 登录态授权存储与权限详情管理 |
| 稳定性与安全 | 纯本地崩溃捕获自救页（`CrashReportStore` / `:crash` 独立进程）、诊断包一键导出、外链安全跳转策略（`SafeUriHandlerHost`） |
| 独立变体 | 共存包名 `io.github.mangi.eta.coexist`，系统作用域完全隔离 |

## 四、技术栈与第三方组件

- **基础栈**：Kotlin / Android，`minSdk 34`
- **QuickJS-NG**（MIT License）：预编译原生库 `libeta_quickjs.so`（`arm64-v8a`），JNI 桥接源码 `eta_quickjs_jni.c`，可通过 `build-quickjs-native.ps1` 完整复现构建
- **Mermaid**（MIT License）：离线图渲染脚本位于 `app/src/main/assets/mermaid/`

## 五、分支约定

| 分支 | 用途 |
|---|---|
| `feat/chat-flat-rich-ui` | 仓库默认分支，扁平 UI 与富交互主开发线 |
| `docs/eta-flat-overview` | 本文档所在分支，仅包含文档改动 |

## 六、与上游的关系

| 维度 | 上游 `Mangi-11/Eta` | 本仓库 `Eta Flat` |
|---|---|---|
| 维护方 | 原作者 | 独立第三方 |
| 分发 | GitHub Releases | 双网盘 |
| 界面 | 原生 Miuix 质感 | FlatMinimal 扁平化 + 可定制背景 |
| 包名 | 独立 | 共存变体，作用域隔离 |
| 问题反馈 | 上游 Issues | 本仓库 Issues |

---

本文档仅作项目结构说明，不构成对上游项目的任何主张。上游全部版权声明与 GPL-3.0 许可条款继续有效。
