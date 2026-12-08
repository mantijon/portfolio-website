# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
# portfolio-website
# portfolio-website

## Security

This repository is public. Never commit secrets: SSH keys, API tokens, passwords or `.env` files.

- Create SSH keys in `~/.ssh/`, never inside the project folder. When `ssh-keygen` asks *"Enter file in which to save the key"*, press Enter to accept the default path.
- Check what you are about to commit with `git status` and `git diff --cached --stat`; do not use `git add .` blindly.
- Scan for secrets before pushing: `gitleaks git . --redact` (install with `brew install gitleaks`).
- If a secret is ever committed, treat it as compromised: revoke or rotate it first, then remove it from the Git history.
