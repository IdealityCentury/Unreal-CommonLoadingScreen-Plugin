# CommonLoading Plugin for UE5

<p align="center">
  <a href="#english-version">English</a> | <a href="#chinese-version">中文版</a>
</p>

---

<a name="english-version"></a>
## 🇬🇧 English Version

**CommonLoading Plugin** is an advanced extension of the **Lyra** `CommonLoadingScreen` module for Unreal Engine 5. It provides an industry-standard loading solution designed to enhance player immersion and technical stability during game transitions.

### 🚀 Key Features
* **Shader Compilation Tracking**: Real-time monitoring and display of shader pre-caching/compiling status to eliminate post-load frame drops.
* **Multi-Stage Startup Workflow**: Supports customizable startup splash screens and animated Logo sequences for a seamless "Desktop-to-Gameplay" transition.
* **Enhanced Progress Feedback**: Features a robust, customizable loading bar with accurate data synchronization and polished UI components.
* **Modular Architecture**: Built upon Lyra’s decoupled design philosophy, allowing easy integration into any CommonUI-based project.

### 🛠️ Technical Implementation
1.  **Staged Loading Logic**: Segments the flow into: Startup Animation -> Resource Pre-loading -> Shader Compilation -> Scene Initialization.
2.  **Async UI Threading**: Leverages UE's async loading mechanisms to ensure the UI remains responsive during heavy background tasks.
3.  **Decoupled Plugin Architecture**: Encapsulated as a standalone plugin without modifying engine source code.

---

<a name="chinese-version"></a>
## 🇨🇳 中文版

**CommonLoading 插件** 是基于虚幻引擎 **Lyra** 示例项目 `CommonLoadingScreen` 模块的深度扩展。它旨在为 UE5 项目提供一套工业级的加载流程解决方案，提升玩家进入游戏时的沉浸感与技术稳健性。

### 🚀 核心特性
* **着色器编译进度集成**：实时监控并显示着色器编译（Shader Compiling）状态，有效避免加载完成后的瞬间掉帧。
* **多阶段流程管理**：支持自定义启动游戏 Logo 动画序列，确保从桌面到游戏场景的平滑过渡。
* **增强型进度反馈**：内置可定制的加载进度条功能，提供精准的数据同步与 UI 反馈。
* **模块化扩展**：延续 Lyra 的解耦设计哲学，支持无缝集成到任何基于 CommonUI 的 UE5 项目。

### 🛠️ 技术实现
1.  **分段式加载逻辑**：将流程拆分为：启动动画 -> 资源预加载 -> 着色器编译 -> 场景初始化。
2.  **异步 UI 交互**：利用异步加载机制，确保加载界面在后台处理大数据量时依然保持高帧率运行。
3.  **插件化解耦**：封装为独立插件，无需修改引擎底层逻辑即可快速集成。

---

## 🤝 Community & Contribution / 社区与贡献

This project is a core component of **《InfernoHeart》**. We believe in technical sharing to advance the UE community:
本项目是 **《InfernoHeart》** 核心技术栈的一部分，我们秉持开源精神：
* **Fork** & **Pull Request** are welcome.
* Submit **Issues** for suggestions or bug reports.
