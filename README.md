# PanoramaModelViewer

一个基于 **Vue 3 + Vite + Three.js** 的 360 度全景查看器，支持在画面中加载并展示 `glb` 模型（例如 Recliner 按摩椅），并提供“点击模型部件弹窗提示”的交互能力。

## 功能特性
- 360 度全景浏览（拖拽旋转、滚轮缩放）
- 两种进入模式：
  - **展示图片**：仅加载全景贴图（`public/img/test.jpg`）
  - **加载模型**：加载 `public/img/Recliner.glb`，并使用环境光提升模型观感
- 若 `glb` 内包含 `animations`（如按摩/旋转机构动画），会自动播放
- 点击模型部件：
  - 弹出面板显示命中的 **部件名称**（mesh name / parent name / uuid）
  - 显示点击点的 **3D 坐标**（x/y/z）

## 技术栈
- 前端：Vue 3（Composition API）
- 构建工具：Vite
- 3D：Three.js
  - `GLTFLoader`：加载 glb
  - `AnimationMixer`：播放 glb 动画
  - `Raycaster`：点击拾取命中对象

## 项目结构（关键文件）
- `src/App.vue`：入口选择（图片 / 模型）
- `src/components/PanoramaViewer.vue`：Three.js 场景与交互实现
  - 全景模式加载 `test.jpg`
  - 模型模式加载 `Recliner.glb`，并支持点击弹窗

## 安装与运行
```bash
npm install
npm run dev