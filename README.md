# 宇宙数学粒子漩涡 (Cosmic Math Particle Vortex) 部署与启动说明

这是一个基于 Three.js 和 MediaPipe 打造的实时交互式 3D 粒子系统。它展示了七种经典数学曲线的无缝变形，并支持通过摄像头进行实时手势互动。

## 🌟 核心功能
1. **百万级顶点渲染**：30,000 个粒子使用自定义 Shader 平滑切换心形线、蝴蝶曲线、阿基米德螺旋线、悬链线、伯努利双扭线、玫瑰曲线、科赫曲线。
2. **AI 手势识别**：基于 Google MediaPipe，通过摄像头追踪手势。
3. **沉浸式交互**：
   - **缩放星系**：食指与拇指张开/捏合。
   - **旋转宇宙**：移动手掌位置控制 3D 视角。

---

## 🚀 启动步骤

由于浏览器对调用摄像头及使用 ES Modules 模块有**安全限制**，您必须通过**本地 HTTP 服务器**（不能直接双击打开 `index.html` 文件，否则可能遇到 CORS 或摄像头权限被拒绝的错误）来运行它。

### 方式 1：使用 Python 启动 (推荐，Mac 自带)
如果您使用的是 Mac 并且已安装 Python，在当前目录 (`/Users/mingo/Desktop/小学AI课件/lessondemo`) 打开终端，运行以下命令：

```bash
# Python 3
python3 -m http.server 8000
```
然后在浏览器中访问：[http://localhost:8000](http://localhost:8000)

### 方式 2：使用 Node.js (npx) 启动
如果您已安装 Node.js 环境，可以使用以下命令：

```bash
npx http-server -p 8000
```
然后在浏览器中访问：[http://localhost:8000](http://localhost:8000)

### 方式 3：使用 VS Code 插件
如果您使用 Visual Studio Code：
1. 在扩展商店搜索并安装 `Live Server` 插件。
2. 右键点击 `index.html` 文件。
3. 选择 `Open with Live Server`。

---

## 🕹️ 交互指南与使用说明

1. **允许摄像头权限**：打开页面后，浏览器会请求摄像头权限，请务必点击**允许**。
2. **等待初始化**：首次加载 AI 手势模型（MediaPipe）可能需要 3-5 秒，请耐心等待页面下方提示从“初始化中...”变成“摄像头已就绪”。
3. **开始互动**：
   - 将一只手伸入镜头画面内。
   - **旋转控制**：手掌在画面中的上下左右移动，将带动粒子漩涡在空间中旋转。
   - **缩放控制**：食指和拇指靠拢（捏合）可让宇宙收缩；食指和拇指张开可让宇宙放大。

## 🛠️ 技术栈
- **Three.js (v0.150.0)**：负责 3D 渲染与场景构建。
- **Three.js PostProcessing**：`UnrealBloomPass` 提供后期星空辉光效果。
- **MediaPipe Hands**：提供精确、低延迟的浏览器端 21 点手部追踪。
- **WebGL ShaderMaterial**：在 GPU 端处理所有顶点变换和形变插值，保证性能。