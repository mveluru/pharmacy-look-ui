# React + Vite
Quick setup — if you’ve done this kind of thing before
brew update
brew install node@22
brew link --overwrite --force node@22
node -v
npm -v

Also run:

brew --version

This will tell us:

Your current Node.js version
Your npm version
Whether Homebrew is installed
or	
https://github.com/mveluru/pharmacy-look-ui.git
Get started by creating a new file or uploading an existing file. We recommend every repository include a README, LICENSE, and .gitignore.

…or create a new repository on the command line
echo "# pharmacy-look-ui" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/mveluru/pharmacy-look-ui.git
git push -u origin main
…or push an existing repository from the command line
git remote add origin https://github.com/mveluru/pharmacy-look-ui.git
git branch -M main
git push -u origin main
This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.
