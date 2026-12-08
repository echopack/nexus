# nexus

The HTTP application framework for Echo. Typed from the route to the response: you wire the app by hand, in code you can read, and `nexus gen` writes everything the types already say.

**Docs:** <https://echopack.github.io/nexus> (sources in [`docs/`](docs/), built with [ecodoc](https://github.com/echolang/ecodoc))

## Install

From your project directory:

```bash
epm add echopack/nexus
```

Every module is a package of its own, such as `echopack/nexus/modules/http`. The [installation guide](https://echopack.github.io/nexus/guide/installation) has a full manifest.

## Development

```bash
echoc build
echoc test
```

To preview the docs locally:

```bash
(cd docs/_api && epm install)
ecodoc dev
```
