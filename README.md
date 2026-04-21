# base9

`base9` is a J library build repository. It contains the source for the core scripts and utility modules that are assembled into a J 9.7 runtime/library tree.

This repo is not a typical single-program application. Instead, it is a collection of J projects that get packaged into `release/install/system/...` so they can be loaded by a J installation. The generated output is then bundled as `base9.tar.gz` in CI.

## What this repository contains

The code is organized as a set of J projects, each with a `*.jproj` file that lists the source files used to build the generated script:

- `main/`: core library code used during startup and normal runtime
- `config/`: boot files, default configuration, script registry, and version metadata
- `project/`: project/source-management helpers used to read `.jproj` files and write combined output scripts
- `pacman/`: package-management support for J addons and related downloads
- `regex/`: regular-expression support, including notes and helper scripts for building PCRE2 shared libraries
- `socket/`: socket/network support
- `task/`: process-launching and shell/task execution helpers
- `tar/`: tar archive helpers
- `jade/`: editor/viewer-related utilities
- `compare/`, `pp/`, `pm/`, `save/`, `defs/`: supporting utilities, pretty-printing, reports, build/save scripts, and generated platform definition files

## How the build works

The build is script-driven and expects to run inside J with this checkout registered as the `Main` folder.

The important pieces are:

- `save/save.ijs`: orchestrates a full build into `release/install/system`
- `main/build.ijs`, `project/build.ijs`, `pacman/build.ijs`, etc.: build each subproject into a generated script under `release/`
- `config/build.ijs`: copies configuration and boot files into the release tree
- `defs/build.ijs`: copies generated host/network definition files into the release tree

During a full build, the scripts:

1. Remove any existing `release/` directory.
2. Generate combined `.ijs` files for the subprojects.
3. Copy config and definition files into the install layout.
4. Produce `release/install/system/...`, which mirrors the structure expected by a J installation.

## Build requirements

You need:

- J 9.7 with `jconsole`
- A checkout of this repository
- Write access to the working tree

On Linux, the GitHub Actions workflow downloads `j9.7_linux64.tar.gz` from JSoftware and runs the build with that `jconsole`.

## Building locally

From the repository root, create a small build script that points the J runtime at this checkout as `Main`:

```sh
echo "UserFolders_j_=: ~. UserFolders_j_,'Main';'`pwd`'" > bld.ijs
echo "load 'project'" >> bld.ijs
echo "load '~Main/save/build.ijs'" >> bld.ijs
echo "exit 0" >> bld.ijs
```

Then run it with `jconsole`:

```sh
/path/to/jconsole bld.ijs
```

After a successful build, the generated files will be under:

```text
release/install/system
```

If you want a distributable archive similar to CI:

```sh
mkdir -p release/install/bin
cp config/profile* release/install/bin/.
cd release
tar -czf ../base9.tar.gz install
```

## CI build

The GitHub Actions workflow in [`.github/workflows/base9.yaml`](./.github/workflows/base9.yaml) shows the intended automated build:

- download J 9.7 for Linux
- register this checkout as `Main`
- run the J build script
- copy `config/profile*` into `release/install/bin`
- create `base9.tar.gz`

That workflow is the best reference if you want to reproduce the release packaging exactly.

## Notes on generated output

- The repo source lives in per-project directories such as `main/`, `pacman/`, and `task/`.
- The build writes generated combined scripts into `release/`.
- `.gitignore` excludes `release/`, so build artifacts are not committed.

## Regex native libraries

The `regex/` project includes `regex/make/` helper scripts and notes for building the PCRE2 shared libraries used by J 9.7 regular-expression support. See [`regex/make/readme.txt`](./regex/make/readme.txt) for platform-specific notes.

Those native-library scripts are separate from the main J-script packaging step described above.
