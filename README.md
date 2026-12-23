# Transience's VS Code theme

## Install

Search for **Transience** in the Extensions view, or run:

```sh
code --install-extension transience.transience-theme
```

Then: Command Palette → **Preferences: Color Theme** → **Transience**.

## Build

Requires Node 18+.

1. Edit colors in `themes/transience-color-theme.json`.
2. Bump `version` in `package.json`.
3. Package:
   ```sh
   npm run package
   ```
