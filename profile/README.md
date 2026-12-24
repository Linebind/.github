<p align="left">
  <a href="https://linebind.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://linebind.com/favicon-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://linebind.com/favicon-light.svg" />
      <img src="https://linebind.com/favicon-dark.svg" alt="Linebind" width="52" height="52" />
    </picture>
  </a>
</p>

# Linebind

**Treat your drawing set like a real workspace.**

Linebind is a custom-engineered, native desktop PDF workspace for dense architectural, engineering, and construction plans on **macOS, Windows, and Linux**—built by **[Tiger12, LLC](https://tiger12.com)**.

- **Website:** [linebind.com](https://linebind.com)
- **Extensions SDK (`linebind/v1`, MIT):** [Linebind/sdk](https://github.com/Linebind/sdk)
- **Articles & Guides:** [linebind.com/articles](https://linebind.com/articles)
- **YouTube:** [Linebind Channel](https://www.youtube.com/channel/UCnZZ2RIYTjaZZdvPfL5QFbA)
- **Security & IT Governance:** [linebind.com/security](https://linebind.com/security)

---

### Build Local PDF Extensions (`Linebind/sdk`)

Linebind keeps the core PDF workspace fast, native, and uncluttered while letting engineering teams extend it locally in **Lua 5.4**, **Python**, or **declarative JSON**—writing standard **ISO 32000** PDFs with zero cloud uploads and two-layer IT governance.

```bash
git clone https://github.com/Linebind/sdk
cd sdk
python3 verify_extension.py ./examples/lua-qa-dashboard --smoke --strict
```
