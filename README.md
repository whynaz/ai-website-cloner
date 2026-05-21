# ⚡ SiteClone AI — AI Website Cloner

> Clone any landing page in seconds using Claude AI. Input a URL → get a pixel-perfect HTML clone.

---

## 🚀 What is this?

**SiteClone AI** is a web tool that lets anyone clone the visual design of any landing page by simply entering a URL (or describing the site). Claude AI generates a complete, single-file HTML clone with matching layout, colors, typography, and sections.

Built as a submission for the **Xiaomi MiMo Orbit 100T Token Creator Incentive Program**.

---

## ✨ Features

- 🌐 **URL-based cloning** — paste any URL, AI figures out the layout
- 📝 **Description mode** — describe a site in plain text, AI builds it
- 📱 **Responsive output** — generated pages work on mobile & desktop
- ⬇️ **Download HTML** — get a clean single-file HTML you can use anywhere
- ⚡ **Fast** — results in ~15–30 seconds
- 🎨 **Visual preview** — see the clone live in an iframe before downloading

---

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Framework | Vanilla JS (single-file HTML) |
| AI Backend | Anthropic Claude API (`claude-sonnet-4-20250514`) |
| Styling | Inline CSS with CSS variables |
| Output | Single-file HTML (no dependencies) |
| Hosting | GitHub Pages |

---

## 🎯 Use Cases

- **Developers** — quickly prototype a layout based on inspiration
- **Designers** — study how landing pages are structured
- **Marketers** — test page variations without a dev
- **Students** — learn HTML/CSS by studying generated output

---

## 🔐 Security Notes

- This demo calls the Anthropic API directly from the browser (suitable for local use / hackathons)
- For a production deployment, proxy API calls through a backend to protect your API key
- Generated HTML runs in a sandboxed `<iframe>` — safe to preview

---

## 📋 Xiaomi MiMo Form — Field Descriptions

> These descriptions are for filling out the [100T Token Creator Incentive Program](http://100t.xiaomimimo.com/) application form:

### Email Address (申请用邮箱)
Use the email address registered (or to be registered) on the [MiMo API Platform](https://platform.xiaomimimo.com). This is the email where your Token credits will be delivered. Make sure this email matches your Xiaomi account binding.

### AI Tools Used (使用的 AI 工具)
List the AI tools and IDEs you regularly use, e.g.:
`Claude Code, Cursor, VSCode + Copilot, ChatGPT, Anthropic API`

### Underlying Model (底层模型)
Specify which AI models power your workflow, e.g.:
`Claude Sonnet 4, GPT-4o, Gemini 1.5 Pro, MiMo V2.5`

### Project Description (项目描述)
Describe your project clearly and specifically. Example for this project:
> "SiteClone AI — an AI-powered web tool that clones any landing page from a URL. Built with Vanilla JS + Claude API. Users enter a URL, Claude generates a single-file HTML clone matching the design, which can be previewed live and downloaded. Target users: developers, designers, marketers."

### Proof / Evidence (证明材料)
Provide links that demonstrate your project:
- GitHub repository URL: https://github.com/whynaz/ai-website-cloner
- Live demo URL: https://whynaz.github.io/ai-website-cloner/
- Screenshots or screen recordings

---

## 🤝 Contributing

PRs welcome! Ideas for improvement:
- [ ] Add screenshot capture via Puppeteer/Playwright for URL input
- [ ] Support multi-page clones
- [ ] Add edit mode (tweak the generated HTML in-browser)
- [ ] Export to React component format

---

## 📄 License

MIT — free to use, modify, and distribute.

---

Made with ❤️ using [Claude AI](https://claude.ai) & [Xiaomi MiMo API](https://platform.xiaomimimo.com)
