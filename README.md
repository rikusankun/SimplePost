# 🎨 SimplePost - Minimalist WordPress Theme

<p align="center">
  <strong>English</strong> | <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <strong>A modular, lightning-fast, and distraction-free WordPress theme built for pure reading and writing.</strong>
</p>

---

## ✨ Key Features

- **Blazing Fast & Secure**: No bloated front-end JavaScript dependencies, native CSS driven, and rigorously optimized for security and performance at the code level.
- **Deeply Modular**: Strictly follows WordPress best practices, with logic and views completely separated (`admin/`, `inc/`, `template/`).
- **Micro-Blogging Support**: Ships with a unique built-in `Note` archive template for short thoughts, logs, and snippets — equally at home with long-form articles and fragmented ideas.
- **Typography Obsessed**: Carefully tuned typography, line heights, and whitespace for an immersive reading experience.
- **Strict Standards**: Includes a `phpcs.xml` configuration; code is verified against strict PHP_CodeSniffer rules.

---

## 📂 Repository Structure

```text
├── admin/            # Theme custom options & backend panels
├── assets/           # Frontend stylesheets, scripts & images
├── inc/              # Core functions, initialization & security hooks
├── template/         # Modular template parts and view splits
├── archive-note.php  # Dedicated archive template for micro-notes
└── phpcs.xml         # PHP_CodeSniffer configuration file
```

---

## 📥 Installation

1. Click **Code** → **Download ZIP** at the top right of this repository.
2. Log in to your WordPress dashboard and go to **Appearance → Themes → Add New Theme → Upload Theme**.
3. Choose the downloaded `.zip` file and click **Install Now**.
4. Once installed, click **Activate** to start your minimalist writing journey.

---

## 🛠 For Developers

Contributions and forks are welcome! To keep the codebase rigorous, please lint your changes with PHP_CodeSniffer against the `phpcs.xml` in the repository root before submitting a PR or customizing the theme.

---

## 📜 License

This project is open-sourced under the [MIT License](LICENSE).