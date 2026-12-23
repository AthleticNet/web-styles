# Athletic Styles
Shared Bootstrap 5 + in-house styles for AthleticNet and anet-angular repos

## Usage of SCSS dependencies
1. `npm install @athletic/web-styles`
2.  - In a Webpack project (like Angular), add `@import "@athletic/web-styles/src/site-dependencies";` to use the SCSS variables and mixins supplied in this package.
    - In Visual Studio, use a relative path to the package in `node_modules/@athletic/web-styles/src/site-dependencies` which could end you up with an import like `@import "../../node_modules/@athletic/web-styles/src/site-dependencies";`

## Usage of compiled styles
1. `npm install @athletic/web-styles`
2. Use `@athletic/web-styles/dist/Athletic.min.css`

## Updating

1. Make changes, run `npm run build`, compare the diffs in the outputted css, then commit
2. Run `npm run patch` (bumps 8.0.2 to 8.0.3, for example; `.npmrc` turns off npm's own commit and tag), then commit `package.json` and `package-lock.json`
3. Merge to `main`. The release workflow publishes to npm, then tags `vX.Y.Z` and creates the GitHub release. To create a missing release for a version already on npm, run the workflow manually from the Actions tab.

`sass` is pinned to 1.78.0, the version our Bootstrap 5.3.9 source builds with. Sass 1.79+ writes mixed colors as `rgb(%)`, which puts raw `%` into SVG data URIs, and Sass 2 cannot compile the source.

## To Discuss
- Do we want to authorize Gitpod w/ AthleticNet organization if wanting to do easy devving via Gitpod

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/AthleticNet/web-styles)
