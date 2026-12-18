# Contributing to Keyboard Layout Visualizer

Thanks for your interest in Keyboard Layout Visualizer! Contributions of all sizes are welcome.

## Before you start

- **Open an issue first** for anything bigger than a small fix, so we can agree on the approach before you put in the work.
- **Keep pull requests small and focused.** One change per PR is much easier to review.
- **Use [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages and PR titles, e.g. `fix: handle empty input` or `feat: add export command`.
- **Be kind.** This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security issues:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Development

This is a [Raycast](https://raycast.com) extension. You need Node.js (CI uses Node 24) and Raycast installed.

```sh
npm install
(cd assets/helper && npm install)   # optional, for the USB detection helper in dev
npm run dev            # start Raycast dev mode
npm run lint           # Raycast ESLint config (npm run fix-lint to auto-fix)
npm run typecheck      # tsc --noEmit
npm test               # vitest
npm run build          # production build
```

CI (`.github/workflows/ci.yml`) runs `npm ci`, `npm run lint`, `npm run typecheck`, `npm run test:coverage` and `npm run build`. Please make sure they pass before opening a PR.

## License

By contributing, you agree that your contributions will be licensed under the MIT License, the same licence as the project (see [LICENSE](LICENSE)).
