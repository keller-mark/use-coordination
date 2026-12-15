
## 2.0.1

### Patch Changes

- Add a CLI. (`@use-coordination/cli`) ([#111](https://github.com/keller-mark/use-coordination/pull/111))

- Add multi-level concise JSON approach with sentinel keys. (`@use-coordination/config`) ([#115](https://github.com/keller-mark/use-coordination/pull/115))

- Fix externalization of react and react-dom. (`use-coordination`) ([#108](https://github.com/keller-mark/use-coordination/pull/108))

- Upgrade node version for gh actions. (`docs`) ([#109](https://github.com/keller-mark/use-coordination/pull/109))

- Support view.coordinationValues. (`@use-coordination/types`) ([#114](https://github.com/keller-mark/use-coordination/pull/114))


## 2.0.0

### Major Changes

- Move meta-coordination into separate properties. Improve type-checking for hook functions. (`@use-coordination/json-schema`, `@use-coordination/schemas`, `@use-coordination/config`, `@use-coordination/core`) ([#104](https://github.com/keller-mark/use-coordination/pull/104))

### Patch Changes

- Add a shared `@use-coordination/types` sub-package. Improve type-checking in CmvConfig. (`@use-coordination/config`, `@use-coordination/types`, `@use-coordination/core`) ([#107](https://github.com/keller-mark/use-coordination/pull/107))


## 1.0.1

### Patch Changes

- Fix build. (`use-coordination`) ([#102](https://github.com/keller-mark/use-coordination/pull/102))


## 1.0.0

### Major Changes

- Upgrade Zustand from v3 to v5. (`@use-coordination/core`) ([#100](https://github.com/keller-mark/use-coordination/pull/100))

### Patch Changes

- Update coordination types for MNIST example (targetX/targetY -> target [x, y]) (`@use-coordination/plots-example`) ([#91](https://github.com/keller-mark/use-coordination/pull/91))

- Add SPLOM example. (`@use-coordination/plots-example`) ([#99](https://github.com/keller-mark/use-coordination/pull/99))

- Remove unused <rect> element from Visx bar plot. (`@use-coordination/plots-example`) ([#93](https://github.com/keller-mark/use-coordination/pull/93))


## 0.0.11

### Patch Changes

- Add MNIST example comparing UMAP and DensMAP" (`@use-coordination/plots-example`) ([#88](https://github.com/keller-mark/use-coordination/pull/88))

- Fix bug preventing successful bundle step by removing pinned version of @loaders.gl dependency. (`@use-coordination/plots-example`) ([#89](https://github.com/keller-mark/use-coordination/pull/89))


## 0.0.10

### Patch Changes

- Improve examples: add plot library titles. Add color scale legend for Seattle weather example. (`@use-coordination/plots-example`) ([#84](https://github.com/keller-mark/use-coordination/pull/84))

- Fix flow editor bugs and fix docs for hooks. (`@use-coordination/flow-editor`, `docs`) ([#77](https://github.com/keller-mark/use-coordination/pull/77))

- Move usage guidance section into docs page (out of manuscript). (`docs`) ([#85](https://github.com/keller-mark/use-coordination/pull/85))

- Implement Seattle weather example. (`@use-coordination/plots-example`) ([#79](https://github.com/keller-mark/use-coordination/pull/79))

- Adds a volume visualization example using Niivue. (`@use-coordination/volumetric-example`) ([#82](https://github.com/keller-mark/use-coordination/pull/82))


## 0.0.9

### Patch Changes

- Add usage page to docs. (`docs`) ([`763abd7`](https://github.com/keller-mark/use-coordination/commit/763abd745e697a9e78a92748c8fe834bb540ea22))

- Rename the hook functions to improve API. (`@use-coordination/core`) ([#73](https://github.com/keller-mark/use-coordination/pull/73))

- Rename @use-coordination/provider to @use-coordination/core. (`@use-coordination/core`) ([#71](https://github.com/keller-mark/use-coordination/pull/71))

- Implement multi-level example. (`@use-coordination/provider`, `@use-coordination/plots-example`) ([#69](https://github.com/keller-mark/use-coordination/pull/69))

- Rename config to spec everywhere. (`@use-coordination/json-schema`, `@use-coordination/schemas`, `@use-coordination/core`) ([#74](https://github.com/keller-mark/use-coordination/pull/74))


## 0.0.8

### Patch Changes

- Add example that integrates Trrack library for provenance tracking. Implement hook function in helper sub-package. (`@use-coordination/trrack-helpers`) ([#65](https://github.com/keller-mark/use-coordination/pull/65))


## 0.0.7

### Patch Changes

- Add flow editor, initial implementation. (`@use-coordination/flow-editor`) ([#62](https://github.com/keller-mark/use-coordination/pull/62))

- Create documentation pages for flow-editor and graphviz-rendering. (`docs`) ([#64](https://github.com/keller-mark/use-coordination/pull/64))


## 0.0.6

### Patch Changes

- Use more modern graphviz library. (`@use-coordination/graphviz-renderer`) ([#57](https://github.com/keller-mark/use-coordination/pull/57))


## 0.0.5

### Patch Changes

- Browser only for Plotly in docs. (`docs`) ([#54](https://github.com/keller-mark/use-coordination/pull/54))


## 0.0.4

### Patch Changes

- Playwright e2e test for counting re-renders. (`demo`) ([#35](https://github.com/keller-mark/use-coordination/pull/35))

- Add mergeCoordination changes. (`@use-coordination/provider`, `@use-coordination/config`, `@use-coordination/utils`) ([#49](https://github.com/keller-mark/use-coordination/pull/49))

- Add multiple plot libraries example. (`@use-coordination/plots-example`) ([#33](https://github.com/keller-mark/use-coordination/pull/33))

- Add graphviz render function. (`@use-coordination/graphviz-renderer`) ([#45](https://github.com/keller-mark/use-coordination/pull/45))

- License. (`use-coordination`) ([#48](https://github.com/keller-mark/use-coordination/pull/48))

- Add plotly example to multiple plot libraries example. (`@use-coordination/plots-example`) ([#51](https://github.com/keller-mark/use-coordination/pull/51))

- Implement a defineConfig function using TypeScript generics to integrate config with type system. (`@use-coordination/provider`) ([#52](https://github.com/keller-mark/use-coordination/pull/52))

- Rename CmvProvider -> CoordinationProvider. (`@use-coordination/provider`) ([#47](https://github.com/keller-mark/use-coordination/pull/47))


## 0.0.3

### Patch Changes

- Try again. (`use-coordination`) ([#29](https://github.com/keller-mark/use-coordination/pull/29))


## 0.0.2

### Patch Changes

- First deploy from gh. (`use-coordination`) ([#27](https://github.com/keller-mark/use-coordination/pull/27))


## 3.3.3

### Patch Changes

- Improve API again. (`@use-coordination/basic-example`, `@use-coordination/provider`, `@use-coordination/schemas`, `@use-coordination/config`) ([#20](https://github.com/keller-mark/use-coordination/pull/20))


## 3.3.2

### Patch Changes

- Move examples. (`@use-coordination/basic-example`) ([#17](https://github.com/keller-mark/use-coordination/pull/17))


## 3.3.1

### Patch Changes

- Add docs site. (`docs`) ([`c0b3c3d`](https://github.com/keller-mark/use-coordination/commit/c0b3c3d4e74da703776315b0975310f08d7bb20b))

- Remove unused code. Add examples to docs homepage. (`docs`) ([#10](https://github.com/keller-mark/use-coordination/pull/10))

- Renaming lots of things" (`@use-coordination/provider`, `@use-coordination/schemas`, `@use-coordination/config`, `docs`) ([#15](https://github.com/keller-mark/use-coordination/pull/15))

- Examples. (`docs`) ([`b316228`](https://github.com/keller-mark/use-coordination/commit/b3162281a706e378fb50f3e6f8fa931992bfda0b))

