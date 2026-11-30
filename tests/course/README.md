# Browser checks

These checks use a local HTTP server and Playwright Chromium. From the repository root, install the locked dependency and browser once:

```sh
npm ci
npx playwright install chromium
```

Run each issue check separately:

```sh
node tests/course/r56-t041.mjs
node tests/course/r56-t042.mjs
node tests/course/r56-t043.mjs
node tests/course/r56-t044.mjs
node tests/course/r56-t045.mjs
```

Each script exits non-zero on assertion failure or an unexpected page error, and writes its baseline, inputs, expected and actual results, and tool versions to the matching `work/R56-T0xx/results.md` file. The helper closes its server and browser context in a `finally` block.
