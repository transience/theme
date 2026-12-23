# Transience's VS Code theme

## Install

1. Get `transience-theme-<version>.vsix`.
2. Install it:
   ```sh
   code --install-extension transience-theme-<version>.vsix
   ```
   Or: Extensions view → `…` menu → **Install from VSIX…**
3. Command Palette → **Preferences: Color Theme** → **Transience**.

## Build

Requires Node 18+.

1. Edit colors in `themes/transience-color-theme.json`.
2. Bump `version` in `package.json`.
3. Package:
   ```sh
   npm run package
   ```
