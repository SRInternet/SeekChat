# SeekChat Web

一个基于DeepSeek API的现代化AI对话网页应用，支持多轮对话、上下文管理、深色模式和Markdown渲染。

## 🌐 项目简介

SeekChat Web是一个轻量级的AI对话网页应用，使用纯HTML、CSS和JavaScript开发，无需后端服务器即可运行。通过对接DeepSeek API，用户可以在浏览器中直接与AI进行多轮对话，支持上下文的保存和恢复，为用户提供流畅的对话体验。

## ✨ 主要功能

- **多轮对话**：支持连续的AI对话，保持上下文连贯性
- **上下文管理**：可将对话上下文下载到本地，也可从本地上传恢复
- **深色模式**：内置深色/浅色主题切换，保护视力
- **Markdown渲染**：AI回复支持Markdown格式，显示更美观
- **对话预设**：可编辑对话预设，定制AI的行为和风格
- **多对话管理**：支持创建和切换多个对话
- **API配置**：可自定义模型名称和API Key
- **响应式设计**：适配桌面端和移动端
- **安全输入**：API Key默认隐藏为星号，保护隐私

## 🚀 快速开始

### 1. 获取DeepSeek API Key

- 访问 [DeepSeek API](https://platform.deepseek.com/) 官网
- 注册并登录账号
- 在控制台创建API Key

### 2. 配置API Key

- 打开 `index.html` 文件
- 在页面顶部的API配置区域输入你的API Key
- 模型名称默认设置为 `deepseek-chat`，可根据需要修改

### 3. 开始对话

- 在消息输入框中输入你的问题
- 点击「发送」按钮或按回车键发送消息
- 等待AI回复，回复会自动以Markdown格式渲染

### 4. 管理对话

- 点击左上角的菜单按钮打开侧边栏
- 点击「新对话」创建新的对话
- 点击对话列表中的项目切换不同对话

### 5. 下载/上传上下文

- 点击侧边栏底部的「下载上下文」按钮，保存当前所有对话
- 点击「上传上下文」按钮，选择之前下载的JSON文件恢复对话

### 6. 编辑预设

- 点击顶部的「预设」按钮
- 在弹出的对话框中编辑预设内容
- 点击「保存」按钮应用预设

## 📦 部署到GitHub Pages

1. **创建GitHub仓库**
   - 在GitHub上创建一个新的仓库
   - 命名为 `seekchat-web` 或其他合适的名称

2. **上传文件**
   - 将 `index.html` 文件上传到仓库根目录
   - 可选：上传 `README.md` 文件作为项目说明

3. **配置GitHub Pages**
   - 进入仓库设置 → Pages
   - 选择 `main` 分支作为源
   - 点击「Save」保存设置

4. **访问网站**
   - 部署完成后，GitHub会提供一个访问URL
   - 通常格式为 `https://username.github.io/seekchat-web`

## 🛠️ 技术栈

- **前端框架**：纯HTML5 + CSS3 + JavaScript
- **Markdown渲染**：[Marked.js](https://marked.js.org/)
- **API对接**：DeepSeek API
- **存储**：localStorage（本地存储）
- **响应式设计**：CSS Flexbox + Media Queries

## 📁 项目结构

```
SeekChat Web/
├── index.html          # 主页面文件
└── README.md           # 项目说明文件
```

## 🔒 隐私说明

- API Key仅存储在本地浏览器的localStorage中，不会上传到任何服务器
- 下载的上下文文件包含API Key，请妥善保管
- 所有对话均通过DeepSeek API处理，本应用不存储任何对话内容

## 📄 许可证

本项目采用 MIT 许可证，详见 LICENSE 文件。

## 🙏 致谢

- [DeepSeek](https://deepseek.com/) - 提供AI模型
- [Marked.js](https://marked.js.org/) - 提供Markdown渲染功能

---

**Enjoy!  Have fun with SeekChat Web!** 🤖💬