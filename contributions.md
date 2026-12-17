# Selected open-source contributions

A collection of links to my contributions to various projects. I created this page after recruiters asked me to collect my portfolio in one place. Most entries are in reverse chronological order, with older projects at the end.

## Cellar

- <https://github.com/avnik/cellar> -- My pet project in Rust, simple Docker-style CLI manager for Wine prefixes.

## Ghaf (Unikie and TII/SSRC)

- <https://github.com/tiiuae/ghaf/commits?author=avnik> — Contributed to Ghaf development and cross-compilation support as part of the project team. Most of my changes were upstreamed; see the NixOS section below.
- <https://github.com/tiiuae/ghaf/commits?author=avnik> — Co-authored components of the Rust- and Go-based management software for Ghaf. This work demonstrates my Rust experience.

## Mantl and Converge

- <https://github.com/asteris-llc/converge/commits?author=avnik> — Contributed the Go storage subsystem to Converge, a standalone tool designed as an Ansible alternative for Cisco's Mantl. The subsystem reworked Mantl's `mantl-storage-setup` module.
- <https://github.com/mantl/mantl/commits?author=avnik> — Contributed LVM partitioning code and scripts for version upgrades to Mantl, Cisco's cloud deployment and orchestration project. I also helped test and verify user-reported issues, mainly those related to storage and boot order.

## SendGrid

- Go bindings for GMime — <https://github.com/sendgrid/go-gmime>. Most of the commit history was squashed before publication. SendGrid colleagues can confirm that I wrote approximately 80% of the code.
- <https://github.com/sendgridlabs/mr.cython> — Wrote this small utility for my own use while working with a large, complex Python codebase.

## LogicEditor

- <https://github.com/avnik/lz4stream> — A small library based on LZ4 for reading and writing files compatible with the `lz4` command-line tool. It uses the New BSD license, like the core LZ4 library.
- <https://github.com/luaposix/luaposix/commits?author=avnik> — Contributed regularly to the Lua POSIX/libc bindings and briefly served as an upstream maintainer.
- <https://github.com/lua-nucleo/lua-nucleo/commits?author=avnik>
- <https://github.com/lua-aplicado/lua-aplicado/commits?author=avnik>
- Other open-source projects, mainly `pk-test` and public libraries: <https://github.com/logiceditor-com>

## OpenInkpot e-book firmware

These projects were part of the OpenInkpot e-book firmware. Their GitHub repositories were mirrored after the project's main site shut down.

- <https://github.com/OpenInkpot/unsuspendd> — Co-authored a power-management tool comprising a daemon, library, and command-line interface. It prevents an e-book reader from sleeping while its music player or recorder is active. The implementation uses Unix socket semantics.
- <https://github.com/OpenInkpot/madaudio> — Designed and implemented an audio player and recorder for e-books, with limited help from teammates. It uses MPD for playback and SoX with a custom fixed-point MP3 encoder plugin for recording.
- <https://github.com/OpenInkpot/libfixedlame> — Fixed-point MP3 encoder and SoX plugin used by `madaudio`.
- <https://github.com/avnik/iplinux-fakeltdl> — A drop-in replacement for `libltdl`, part of GNU Libtool. It wraps `dlopen` and `dlsym` with an interface similar to `libltdl`, without `.la` file handling. I developed it for `madaudio` to reduce SoX's dependencies.

## Older projects

Smaller projects extracted from my own work, including projects that were never fully public or are no longer maintained.

- <https://github.com/avnik/php_syntax> — A parser and serializer that uses PHP syntax as JSON and can read and write WordPress and MediaWiki configuration files.
- <https://github.com/avnik/svgsize> — An SVG counterpart to Python's `imgsize` utility.

## NixOS

My NixOS contributions have their own section because they are ongoing and consist mainly of cross-compilation fixes related to my work at Unikie.

<https://github.com/NixOS/nixpkgs/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Amerged%20author%3Aavnik> (merged pull requests only)
