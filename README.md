<div align="center">

# 👁️ Visual AI Lab

**前端视觉与人工智能的跨界实验**

[![Three.js](https://img.shields.io/badge/Three.js-Black?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/js)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0099CC?style=for-the-badge&logo=google&logoColor=white)](https://google.github.io/mediapipe/)
[![WebGL](https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white)](https://get.webgl.org/)

<p align="center">
  <a href="#-projects">查看项目</a> •
  <a href="#-quick-start">快速开始</a> •
  <a href="#-tech-stack">技术栈</a>
</p>

</div>

---

## 🚀 简介 | Introduction

欢迎来到 **Visual AI Lab**。这是一个探索现代浏览器极限的代码库，汇集了基于 **计算机视觉 (CV)** 与 **WebGL 3D 渲染** 的前端交互实验。

这里没有繁琐的后端依赖，所有的 AI 推理与 3D 渲染完全在您的浏览器中**实时 (Real-time)** 运行。我们致力于将枯燥的代码转化为令人惊叹的视觉体验。

---

## 🎨 Projects

| 01. 🖐️ 手势交互粒子系统 (Gesture Particles) | 02. ♻️ AI 智能垃圾分类 (Eco Scanner) |
| :--- | :--- |
| **"像魔法师一样操控粒子"**<br><br>结合 MediaPipe 手势追踪与 Three.js 粒子引擎。<br>通过摄像头检测手指的捏合与张开，实时控制数万个 3D 粒子的聚合与爆炸。<br><br>✨ **核心特性:**<br>• 实时手势骨骼追踪<br>• 15,000+ 粒子动态渲染<br>• 支持爱心、土星、佛像等多种拓扑形态<br>• 纯前端实现，无延迟 | **"让 AI 告诉你可以扔哪里"**<br><br>基于 TensorFlow.js (Coco-SSD) 的实时物体检测系统。<br>自动识别摄像头前的物品，并根据环保标准将其分类为可回收、湿垃圾或干垃圾。<br><br>✨ **核心特性:**<br>• 毫秒级物体识别 (Object Detection)<br>• 动态 HUD 字幕显示<br>• 智能映射垃圾分类数据库<br>• 隐私安全（本地推理，不上传图片） |
| <!-- 请在此处替换您的粒子系统 GIF 链接 --> <img src="https://via.placeholder.com/400x250/000000/FFFFFF?text=Insert+Particles+GIF+Here" width="100%"> | <!-- 请在此处替换您的垃圾分类 GIF 链接 --> <img src="https://via.placeholder.com/400x250/111111/FFFFFF?text=Insert+Garbage+AI+GIF+Here" width="100%"> |
| [查看源码](./particle_system.html) | [查看源码](./garbage_classifier.html) |

---

## 🛠️ Tech Stack

本项目使用了以下前沿技术：

*   **渲染引擎**: [Three.js](https://threejs.org/) - 处理高性能 3D 粒子系统。
*   **计算机视觉**: [MediaPipe Hands](https://google.github.io/mediapipe/) - 实现亚毫米级手部追踪。
*   **深度学习**: [TensorFlow.js](https://www.tensorflow.org/js) & [Coco-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd) - 浏览器端的物体检测模型。
*   **UI 交互**: [Lil-GUI](https://lil-gui.georgealways.com/) - 轻量级参数调试面板。

---

## ⚡ Quick Start

由于浏览器安全策略限制（Camera 权限），本项目必须在 **HTTPS** 或 **Localhost** 环境下运行。

### 方法 A: 使用 VS Code (推荐)

1.  克隆本仓库：
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    ```
2.  在 VS Code 中安装插件 **"Live Server"**。
3.  右键点击 `index.html` (或对应的项目文件)，选择 **"Open with Live Server"**。

### 方法 B: 使用 Python

如果您已安装 Python，可以在项目根目录下快速启动本地服务器：

```bash
# 进入项目目录
cd your-repo-name

# 启动服务器 (默认端口 8000)
python -m http.server
