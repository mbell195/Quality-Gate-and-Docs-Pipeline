# Quality Gate & Docs Pipeline

This repository implements a strict "Docs as Code" pipeline using open-source tools (MIT/Apache). It enforces parity between your local VS Code environment and GitHub CI.

## The Quality Gate
To merge a Pull Request, the following checks must pass:
1.  **Spelling:** Zero typos allowed (uses `CSpell`).
2.  **Grammar:** No basic grammar errors (uses `Harper`).
3.  **Style:** Adherence to a corporate Style Guide (uses `Vale`).

## Quick Start
1.  **VS Code:** Install the recommended extensions when prompted.
2.  **Initialize Styles:** Run `vale sync` in your terminal to download the style guide rules.
3.  **Write:** Edit Markdown files; errors will appear instantly.

## Customizing Styles
Want to switch from Google to Microsoft or RedHat? See [docs/changing_styles.md](docs/changing_styles.md).

## License
MIT
