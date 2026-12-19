<div align="center">

# Hi, I'm Yaksh 👋

**I make open-source runtimes and developer tools feel at home on Android.**

[Termux](https://github.com/termux) maintainer · Node.js & Python packaging · Build systems & CI

[LinkedIn](https://www.linkedin.com/in/codingthunder/) · [Mastodon](https://mastodon.social/@CodingThunder) · [Email](mailto:yakshbari4@gmail.com)

</div>

A Discord bot that needed a newer Node.js got me into Termux. I helped update it, eventually became a maintainer, and [stayed for the fun](https://github.com/fossunited/forklore/blob/develop/content/maintainers/thunder-coding.md). These days I work on packages, build infrastructure, portability fixes, and upstream patches.

### Selected work

| Project | What I do there |
| --- | --- |
| [termux/termux-packages](https://github.com/termux/termux-packages) | Maintain Node.js, Node.js LTS, npm, and Python; also own parts of the build system, CI, and repository tooling. |
| [termux/command-not-found](https://github.com/termux/command-not-found) | Modernize the C++ utility and its package database generator, and ship fixes and releases. |
| [termux/repology-metadata](https://github.com/termux/repology-metadata) | Generate Repology metadata for Termux and make the generation faster and cheaper. |
| [ZincOxide](https://github.com/thunder-coding/zincoxide) | A Lua plugin that brings zoxide-powered directory jumping to Neovim. |

### Upstream patches

- **[Node.js](https://github.com/nodejs/node/pull/59623)** — corrected V8 external-memory accounting.
- **[CPython](https://github.com/python/cpython/pull/144776)** — fixed `python3.pc` variable substitution for Android.
- **[libuv](https://github.com/libuv/libuv/pull/3311)** — fixed Android builds without CMake.
- **[maturin](https://github.com/PyO3/maturin/pull/3023)** — fixed Android wheel platform-tag detection.
- **[uvwasi](https://github.com/nodejs/uvwasi/pull/317)** — enabled directory reading on Android.

I have [250+ merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Athunder-coding+-user%3Athunder-coding&type=pullrequests) across Termux and other open-source projects.

### Writing

- **[Docker on tmpfs](https://github.com/thunder-coding/CodingThunder/blob/main/content/posts/2026-01-10-docker-on-tmpfs.md)** — experimenting with write-heavy container builds, overlayfs, and tmpfs.
- **[Interesting case of `/proc` and `/dev` on POSIX systems](https://github.com/thunder-coding/CodingThunder/blob/main/content/posts/interesting-case-of-procfs-and-dev-on-posix-systems.md)** — portability surprises found while running Node.js tests on Android.

---

<div align="center">

**Software guy by day, musician by night.**<br>
Open to remote opportunities. If my work helped you, [you can sponsor it](https://github.com/sponsors/thunder-coding).

</div>
