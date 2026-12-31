# lookpath

[![npm version](https://badge.fury.io/js/lookpath.svg)](https://badge.fury.io/js/lookpath)
[![npm download](https://img.shields.io/npm/dt/lookpath.svg)](https://www.npmjs.com/package/lookpath)
[![Node.js CI](https://github.com/otiai10/lookpath/actions/workflows/node.js.yml/badge.svg)](https://github.com/otiai10/lookpath/actions/workflows/node.js.yml)
[![CodeQL](https://github.com/otiai10/lookpath/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/otiai10/lookpath/actions/workflows/codeql-analysis.yml)
[![codecov](https://codecov.io/gh/otiai10/lookpath/branch/main/graph/badge.svg)](https://codecov.io/gh/otiai10/lookpath)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fotiai10%2Flookpath.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fotiai10%2Flookpath?ref=badge_shield)

To check if the command exists and where the executable file is, **WITHOUT** using `child_process`.

```
npm install lookpath
```

# Example usage

```js
// ES modules
import { lookpath } from 'lookpath';

// CommonJS
const { lookpath } = require('lookpath');

const p = await lookpath('bash');
// "/bin/bash", otherwise "undefined"
```

`lookpath` resolves the absolute path of the first executable file found, or `undefined` if there is none. It never throws for a missing command.

- A command that contains a path separator, such as `./bin/foo` or `/usr/local/bin/foo`, is checked directly instead of being searched in `PATH`.
- Directories are never returned, even if they have the executable bit.
- On Windows, the `Path` environment variable is used, and each extension in `PATHEXT` (such as `.EXE` or `.CMD`) is tried.

# Advanced usage

```js
const p = await lookpath('bash', {
  include: ['/home/hiromu/.bin'],
  exclude: ['/mnt']
});
// include: Do scan also under `~/.bin`
// exclude: Do NOT scan under `/mnt`
```

| Option | Type | Description |
|---|---|---|
| `include` | `string[]` | Additional directories to search, after the ones in `PATH`. |
| `exclude` | `string[]` | Directories to skip, even if they are in `PATH` or `include`. |
| `env` | `NodeJS.ProcessEnv` | Environment variables to use instead of `process.env`. `PATH` (or `Path` on Windows) and `PATHEXT` are read from it. |

```js
// Search only the directories given here, ignoring the PATH of the current process.
const p = await lookpath('node', { env: { PATH: '/usr/local/bin:/usr/bin' } });
```

# CLI

```
$ npx lookpath bash
/bin/bash
```

It exits with status 1 and prints `Not found: <command>` to stderr if the command is not found.

# Requirements

- Node.js 22 or later
- Tested on CI with Node.js 22, 24 and 26 on the latest Ubuntu, macOS and Windows runners of GitHub Actions

# Motivation

- I don't want to spawn `child_process` in order to kick `which`, `where`, `whereis`, or `command -v`.
    - [node.js - Node - check existence of command in path - Stack Overflow](https://stackoverflow.com/questions/34953168/node-check-existence-of-command-in-path/)
    - [Node.js: Check if a command exists - Gist](https://gist.github.com/jmptable/7a3aa580efffdef50fa9f0dd3d068d6f)
    - [mathisonian/command-exists: node module to check if a command-line command exists - GitHub](https://github.com/mathisonian/command-exists)
- then I checked Go implementation of [`exec.LookPath`](https://pkg.go.dev/os/exec#LookPath).
    - [src/os/exec/lp_unix.go - The Go Programming Language](https://go.dev/src/os/exec/lp_unix.go)
- so I concluded that scanning under `$PATH` or `$Path` is the best straightforward way to check if the command exists.


# Issues

- https://github.com/otiai10/lookpath/issues

Any feedback would be appreciated ;)


# License

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fotiai10%2Flookpath.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fotiai10%2Flookpath?ref=badge_large)
