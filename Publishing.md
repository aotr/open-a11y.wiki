# Publishing

## Before publishing

```bash
npm run lint
npm test
npm run build
npm run test:dist
```

Confirm `dist/` contains:

- `index.js` / `index.cjs`
- `react.js` / `react.cjs`
- `vue.js` / `vue.cjs`
- `svelte.js` / `svelte.cjs`
- `angular/`
- `open-a11y.js`
- `styles.css`
- `types/`

## Version and changelog

```bash
npm version patch   # or minor / major
```

Update `CHANGELOG.md` for the new version.

## Publish

```bash
npm publish --access public
```

The package name is **`@aotr/open-a11y`**. The `prepublishOnly` hook runs lint,
tests, and the full build.

## Verify

```bash
npm view @aotr/open-a11y version
npm view @aotr/open-a11y dist-tags
```

## Tag and release

```bash
git tag vX.Y.Z
git push origin main vX.Y.Z
gh release create vX.Y.Z --title "open-a11y X.Y.Z"
```

## GitHub Pages

The `Deploy demos` workflow builds all examples and publishes `site/` to:

**https://aotr.github.io/open-a11y/**

Next: [Testing and Development](Testing-and-Development)
