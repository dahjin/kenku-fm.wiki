# Development and releases

## Local checks

Use Node.js 22 and Yarn 1.22.22:

```bash
yarn install --frozen-lockfile
yarn check:ci
```

`yarn check:ci` runs the feature regression suites and TypeScript type checking.
Run the app in development mode with `yarn start`.

## Packaging

```bash
yarn make:zip
```

Linux x64 can be built directly with `yarn make:linux`. Arch Linux needs the
`zip` package installed.

The [fork build workflow](https://github.com/dahjin/kenku-fm/actions/workflows/build-fork.yaml)
runs the same checks and creates ZIP packages for Linux x64, Windows x64,
macOS Intel, and macOS Apple Silicon. Workflow artifacts are retained for 14
days.

## Tagged releases

The tag must match the version in `package.json`:

```bash
git tag v1.11.0
git push origin v1.11.0
```

A matching tag creates a
[GitHub Release](https://github.com/dahjin/kenku-fm/releases) and attaches all
the Windows installer, Linux ZIP, Debian and RPM packages, and macOS Intel and
Apple Silicon ZIP packages. The fork workflow produces unsigned builds and does
not have Owlbear Rodeo's private signing credentials or private background assets.
