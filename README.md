I maintain the Node.js and Python packages for [Termux](https://github.com/termux/termux-packages), help with its build system and CI, and look after [command-not-found](https://github.com/termux/command-not-found) and [repology-metadata](https://github.com/termux/repology-metadata). The build system is mostly Bash. I have opinions about that.

This all started because a Discord bot needed a newer Node.js. I helped update the package, became a maintainer, and never really stopped.

When a fix belongs upstream, I try to send it there. Some have landed in [Node.js](https://github.com/nodejs/node/pull/59623) (V8 memory accounting), [CPython](https://github.com/python/cpython/pull/144776) (Android pkg-config), [libuv](https://github.com/libuv/libuv/pull/3311) (Android builds), [maturin](https://github.com/PyO3/maturin/pull/3023) (Android wheel tags), and [uvwasi](https://github.com/nodejs/uvwasi/pull/317) (directory reading on Android).

Elsewhere, I made [ZincOxide](https://github.com/thunder-coding/zincoxide), a Neovim plugin for zoxide, and occasionally write about things I learned the hard way: [Docker on tmpfs](https://github.com/thunder-coding/CodingThunder/blob/main/content/posts/2026-01-10-docker-on-tmpfs.md) and [the strange portability rules around `/proc` and `/dev`](https://github.com/thunder-coding/CodingThunder/blob/main/content/posts/interesting-case-of-procfs-and-dev-on-posix-systems.md).

Software by day, music by night.

[LinkedIn](https://www.linkedin.com/in/codingthunder/) · [Mastodon](https://mastodon.social/@CodingThunder) · [Email](mailto:yakshbari4@gmail.com) · [Sponsor my open-source work](https://github.com/sponsors/thunder-coding)
