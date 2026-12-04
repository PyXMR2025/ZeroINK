# ZeroINK

> [Jackie](https://github.com/PyXMR2025)'s personal blog, built with [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) and hosted on GitHub Pages and Cloudflare.

**URL**: [https://blog.zjackie.ink](https://blog.zjackie.ink)

[![License: Code MIT](https://img.shields.io/badge/License-Code%20MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![License: Content CC BY-SA 4.0](https://img.shields.io/badge/License-Content%20CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Deploy Status](https://github.com/PyXMR2025/ZeroINK/actions/workflows/ci.yml/badge.svg)](https://github.com/PyXMR2025/ZeroINK/actions)

## Local Development

To run this blog locally, you need **Hugo (Extended edition)** installed.

1. **Clone the repository** (the theme is a Git submodule):
   ```bash
   git clone --recurse-submodules https://github.com/PyXMR2025/ZeroINK.git
   cd ZeroINK
   ```
   If you already cloned without submodules:
   ```bash
   git submodule update --init --recursive
   ```

2. **Start the local preview server**:
   ```bash
   hugo server -D
   ```
   Open your browser and navigate to `http://localhost:1313`.

3. **Create a new post**:
   ```bash
   hugo new content content/posts/my-post.md
   ```
   Set `draft: false` in the front matter when you're ready to publish.

## Support & Donate

If you find this blog helpful or the writing here rewarding, consider supporting my work. Your contributions help keep the domain and other infrastructure running, and let me keep investing in open-source projects.

👉 [Donate via Stacker News](https://stacker.news/ohyijia)

## License

This project uses a **Dual License** approach to protect both the code and the content:

- **Code & Infrastructure**: The build scripts, configuration files, and custom code are licensed under the [MIT License](https://opensource.org/licenses/MIT).
- **Blog Content**: All original blog posts, articles, and media content (located in the `/content` directory) are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

---

Made with ❤️ by [Jackie](https://github.com/PyXMR2025)
