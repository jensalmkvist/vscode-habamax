# Habamax for VS Code

A port of Vim's built-in [habamax](https://github.com/vim/colorschemes/blob/master/colors/habamax.vim) color scheme for Visual Studio Code.

## Install

Search for **Habamax** in the Extensions view, or:

```bash
code --install-extension jensalmkvist.habamax-theme
```

Then pick it with **Preferences: Color Theme** → **Habamax**.

## Development

Open this folder in VS Code and press `F5` to launch an Extension Development Host with the theme loaded. Edits to `themes/habamax-color-theme.json` apply live.

```bash
npm install
```

```bash
npm run package
```

## Releasing

1. Bump `version` in `package.json` and add an entry to `CHANGELOG.md`.
2. Tag and push: `git tag v0.1.0 && git push --tags`.

The `Publish` workflow then publishes to the Marketplace via Trusted Publishing (OIDC) — no token or secret needed. The publisher's Trusted Publishing policy must point at this repo and `.github/workflows/publish.yml`.

## Credits

Original habamax color scheme by Maxim Kim.

## Contact

Issues and questions: https://github.com/jensalmkvist/vscode-habamax/issues

## License

This is a modified version of habamax, ported from a Vim colorscheme to a VS Code theme. It is distributed under the [Vim license](LICENSE), the same license as the original.
