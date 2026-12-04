# ZeroINK

> Jackie 的个人博客，基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题构建，并托管于 GitHub Pages 与 Cloudflare。

**URL**: [https://blog.zjackie.ink](https://blog.zjackie.ink)

## 本地开发

要在本地运行此博客，请确保您的环境中已安装 **Hugo（Extended 版本）**。

1. **克隆仓库**（主题为 Git submodule）：
   ```bash
   git clone --recurse-submodules https://github.com/PyXMR2025/ZeroINK.git
   cd ZeroINK
   ```
   如果克隆时未包含 submodule：
   ```bash
   git submodule update --init --recursive
   ```

2. **启动本地预览服务**：
   ```bash
   hugo server -D
   ```
   命令执行后，请在浏览器中访问 `http://localhost:1313` 即可查看博客效果。

3. **创建新文章**：
   ```bash
   hugo new content content/posts/my-post.md
   ```
   准备发布时，将文章 Front Matter 中的 `draft` 设为 `false`。

## 支持与赞助

如果这个博客对你有帮助，或是这里的文字让你有所收获，欢迎支持我的工作。你的赞助将用于维持域名等基础设施的运转，并支持我持续投入开源项目。

👉 [前往 Stacker News 赞助](https://stacker.news/ohyijia)

## 开源协议

本项目采用**双重许可 (Dual License)** 策略，以同时保护代码与内容：

- **代码与基础设施**：构建脚本、配置文件及自定义代码均采用 [MIT 许可证](https://opensource.org/licenses/MIT)。
- **博客内容**：所有原创博客文章、文本及媒体内容（位于 `/content` 目录下）均采用 [知识共享 署名-相同方式共享 4.0 国际许可协议 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)。

---

Made with ❤️ by Jackie
