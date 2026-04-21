# Use Cases

This document extracts practical use cases from the codebase. It is based on the exported scripts, inline documentation, tests, and build scripts in this repository.

## Primary use cases

1. **Build and package the J base library release tree.**
   The repository’s central job is to assemble J source projects into generated scripts under `release/install/system/...` and package them for distribution. This is driven by [`save/save.ijs`](./save/save.ijs), the per-project `build.ijs` files, and the CI workflow in [`.github/workflows/base9.yaml`](./.github/workflows/base9.yaml).

2. **Boot a J runtime with standard library modules and user configuration.**
   The boot sequence loads the generated standard library, registers public script names, loads core modules like `regex` and `task`, and then runs user startup hooks if present. See [`config/boot.ijs`](./config/boot.ijs), [`config/profile.ijs`](./config/profile.ijs), and [`config/scripts.ijs`](./config/scripts.ijs).

3. **Manage J addons and base-library updates.**
   `pacman` exposes commands for installing, upgrading, removing, searching, and showing packages, as well as updating the base library and JE in place. See [`pacman/zfns.ijs`](./pacman/zfns.ijs), [`pacman/install.ijs`](./pacman/install.ijs), [`pacman/remove.ijs`](./pacman/remove.ijs), and [`pacman/check.ijs`](./pacman/check.ijs).

4. **Install or upgrade runtime components such as the Qt IDE and binary libraries.**
   The package-management layer includes standard-library entry points for downloading and installing the Qt IDE, Qt runtime pieces, and other platform-specific binaries. See [`pacman/stdlib.ijs`](./pacman/stdlib.ijs).

5. **Download package contents directly over HTTP and from git-hosted repositories.**
   The repository includes its own download helpers built on top of the socket layer and repo-host support for GitHub/GitLab-style archives. See [`pacman/httpget.ijs`](./pacman/httpget.ijs) and [`pacman/gitrepo.ijs`](./pacman/gitrepo.ijs).

6. **Create, inspect, and extract tar and tar.gz archives from J.**
   The `tar` module supports create, test/list, and extract workflows for `.tar`, `.tar.gz`, and `.tgz` archives. See [`tar/main.ijs`](./tar/main.ijs) and the examples in [`tar/test0.ijs`](./tar/test0.ijs).

7. **Perform regular-expression based text processing in J.**
   The `regex` project provides regular-expression utilities backed by PCRE2, including helper scripts for building the required shared libraries. See [`regex/init.ijs`](./regex/init.ijs), [`regex/main.ijs`](./regex/main.ijs), and [`regex/make/readme.txt`](./regex/make/readme.txt).

8. **Build network clients and servers using socket APIs.**
   The socket layer supports opening sockets, binding, listening, accepting connections, reading, writing, host lookup, async mode, and socket option management. See [`socket/sockmain.ijs`](./socket/sockmain.ijs) and the summary in [`socket/doc.ijs`](./socket/doc.ijs).

9. **Run external programs, shell commands, and default applications from J.**
   The `task` module supports fire-and-forget process launch, waiting with timeouts, capturing stdout, piping stdin, and opening files with the host default application. See [`task/init.ijs`](./task/init.ijs) and [`task/main.ijs`](./task/main.ijs).

10. **Interrupt or signal running J engines from another process.**
    The break subsystem creates per-process break files and lets other tasks trigger attention or break behavior by class or PID. See [`main/break.ijs`](./main/break.ijs).

11. **Load scripts by short name, inspect available scripts, and work with J session utilities.**
    The `jade` utilities provide high-level helpers for resolving script names, loading scripts, requiring them once, showing definitions, opening files in an external editor, and querying terminal size. See [`jade/jade.ijs`](./jade/jade.ijs).

12. **Assemble multi-file J projects into generated single-file artifacts.**
    The `project` utilities read `.jproj` files, resolve source members, concatenate project sources, and optionally strip comments when writing generated outputs. See [`project/source.ijs`](./project/source.ijs) and [`project/build.ijs`](./project/build.ijs).

13. **Migrate older project definitions into `.**jproj` format.
    The migration support scans trees for older project files and rewrites them into the newer project format. See [`project/migrate.ijs`](./project/migrate.ijs).

14. **Compare text buffers and files, including comparisons that ignore line-ending differences.**
    The `compare` module supports comparing character data directly, comparing two text files, and comparing files while normalizing line separators. See [`compare/init.ijs`](./compare/init.ijs) and [`compare/compare.ijs`](./compare/compare.ijs).

15. **Pretty-print J form definitions stored in script files.**
    The `pp` module reformats GUI form/control blocks in script files to make them more readable and consistently aligned. See [`pp/ppf.ijs`](./pp/ppf.ijs).

16. **Inspect performance-monitoring output and identify used or unused names.**
    The `pm` tools read PM records, summarize timing/space data, and help identify which names/locales were used versus unused during execution. See [`pm/read.ijs`](./pm/read.ijs) and [`pm/usage.ijs`](./pm/usage.ijs).

17. **Generate platform-specific host and network definition files for multiple operating systems.**
    The `defs` project packages OS-specific host and networking constants used by the rest of the system. See [`defs/build.ijs`](./defs/build.ijs) and the files under [`defs/`](./defs/).

## Supporting use cases

1. **Set up per-user J folder structure and configuration on first
   run.**
   The profile code creates user folders such as `projects`, `break`, `config`, `snap`, and `temp`, then hands off to the system boot script. See [`config/profile.ijs`](./config/profile.ijs).

2. **Customize startup behavior with optional user config files.**
   The runtime looks for user-editable configuration such as `base.cfg`, folder definitions, and `startup.ijs`. See [`config/config.txt`](./config/config.txt) and [`config/base.cfg`](./config/base.cfg).

3. **Expose convenient standard-library aliases in the public script registry.**
   The script registry maps short names like `pacman`, `project`, `regex`, `socket`, `tar`, and `task` to their installed paths so users can load them succinctly. See [`config/scripts.ijs`](./config/scripts.ijs).

4. **Create desktop launchers for different J entry points.**
   The package tools include helper logic to create platform-specific launch icons or app bundles for targets such as `jbreak`, `jc`, `jhs`, and `jqt`. See [`pacman/new.ijs`](./pacman/new.ijs).

## Inferred audience workflows

- J runtime maintainers packaging the standard library for release
- J users installing or updating addons and runtime components
- J developers building tooling around sockets, shell commands, archives, and regex
- J developers managing multi-file projects and generated combined scripts
- J developers comparing files, formatting forms, and inspecting performance traces
