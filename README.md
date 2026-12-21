# Static Site Generation using [Solid](https://github.com/ryansolid/solid) Framework

Configured from https://github.com/ryansolid/solid-ssr-workbench, very experimental.

Does not have Routing!

## GitHub Pages archive

[View the 2021 portfolio](https://aquaductape.github.io/my_portfolio/)

Install dependencies with Yarn Classic (`yarn install --frozen-lockfile`), then
run `npm run build:pages`. Publish the contents of `build/`, including
`.nojekyll`, at the root of the `gh-pages` branch.

The archive uses relative asset paths and hash navigation under
`/my_portfolio/`. The Pages build sets the sharing URL and asks search engines
to skip indexing this historical version.
