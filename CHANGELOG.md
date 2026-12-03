# Changelog

## [v0.3.3](https://github.com/toggle-corp/fugit/compare/v0.3.1..v0.3.3) - 2026-12-03
### Changes:

#### 🐛 Bug Fixes

- *(ci)* Render release notes with fugit cliff config ([#5](https://github.com/toggle-corp/fugit/issues/5)) - ([12e13ad](https://github.com/toggle-corp/fugit/commit/12e13ad592888f189ff4252a0b8d2edc0b73449e))
- *(cliff)* Keep commits when typos cannot fix a message ([#8](https://github.com/toggle-corp/fugit/issues/8)) - ([1f0965c](https://github.com/toggle-corp/fugit/commit/1f0965cd70700f4fc128f8a83822825e70bd395c))
- *(cliff)* Resolve changelog URLs without replace_command ([#7](https://github.com/toggle-corp/fugit/issues/7)) - ([f48a413](https://github.com/toggle-corp/fugit/commit/f48a4138652fc286c0344476486c692dbe110571))
- *(helm)* Ignore blank lines and trailing whitespace in snapshot check ([#6](https://github.com/toggle-corp/fugit/issues/6)) - ([12c0cf8](https://github.com/toggle-corp/fugit/commit/12c0cf869748e08840128cf75c6e188a4b474ced))

### 🍻 Pull Requests (4)
- (#5) [Fix(ci): render release notes with fugit cliff config](https://github.com/toggle-corp/fugit/pull/5)
- (#6) [Fix(helm): ignore blank lines and trailing whitespace in snapshot check](https://github.com/toggle-corp/fugit/pull/6)
- (#7) [Fix(cliff): resolve changelog URLs without replace_command](https://github.com/toggle-corp/fugit/pull/7)
- (#8) [Fix(cliff): keep commits when typos cannot fix a message](https://github.com/toggle-corp/fugit/pull/8)


## [v0.3.1](https://github.com/toggle-corp/fugit/compare/v0.3.0..v0.3.1) - 2026-11-17
### Changes:

#### 🐛 Bug Fixes

- *(release)* Avoid SIGPIPE when listing tags under pipefail ([#4](https://github.com/toggle-corp/fugit/issues/4)) - ([1ffc7f1](https://github.com/toggle-corp/fugit/commit/1ffc7f15f9a61e30715c68bfd90144221d2f70f9))

### 🍻 Pull Requests (1)
- (#4) [Fix(release): avoid SIGPIPE when listing tags under pipefail](https://github.com/toggle-corp/fugit/pull/4)

### :tada: New Contributors (1)

- [@susilnem](https://github.com/susilnem) made their first contribution

## [v0.3.0](https://github.com/toggle-corp/fugit/compare/v0.2.0..v0.3.0) - 2026-08-16
### Changes:

#### 🚀  Features

- *(helm)* [**breaking**] Treat tests.yaml keys as snapshot names only - ([17d0f85](https://github.com/toggle-corp/fugit/commit/17d0f854f43374ce97250d1c15bdd2a37d31d21d))


## [v0.2.0](https://github.com/toggle-corp/fugit/compare/v0.1.6..v0.2.0) - 2026-06-12
### Changes:

#### 🚀  Features

- Support for gitea + agent ([#3](https://github.com/toggle-corp/fugit/issues/3)) - ([7200a3a](https://github.com/toggle-corp/fugit/commit/7200a3a921fe13641ddd2e61ff557857f39b03d0))
- Support for gitea - ([0e7cf43](https://github.com/toggle-corp/fugit/commit/0e7cf439725c295b908a5c14f6b1e96bfcd6018d))

#### 🐛 Bug Fixes

- Release.sh optional argument - ([9fc6c2c](https://github.com/toggle-corp/fugit/commit/9fc6c2c67fe7e8ee4779520d78bf80276b471aa2))

#### 📚 Documentation

- *(claude)* Document the CI gotchas around rendering cliff.toml - ([ad0f7cd](https://github.com/toggle-corp/fugit/commit/ad0f7cdc3f98a1c0a59c7d88cfc62239a805ce8e))
- *(claude)* Make the 'git add files you mutate' hook contract loud - ([5f1649c](https://github.com/toggle-corp/fugit/commit/5f1649c292595ccff549e922c1f6bf2a7a877bde))
- Add AGENTS.md and README.md - ([96a4ca7](https://github.com/toggle-corp/fugit/commit/96a4ca721818c61897c059b9ab6be02f976d21c9))

### 🍻 Pull Requests (1)
- (#3) [Feat: support for gitea + agent](https://github.com/toggle-corp/fugit/pull/3)


## [v0.1.6](https://github.com/toggle-corp/fugit/compare/v0.1.5..v0.1.6) - 2026-04-10
### Changes:

#### 🐛 Bug Fixes

- *(helm)* Diff command usages - ([366dce1](https://github.com/toggle-corp/fugit/commit/366dce1037930cae7887394bead65f1af7fcd17c))


## [v0.1.5](https://github.com/toggle-corp/fugit/compare/v0.1.4..v0.1.5) - 2026-04-10
### Changes:

#### 🚀  Features

- Add support for custom diff command for helm-update-snapshots - ([3f8840f](https://github.com/toggle-corp/fugit/commit/3f8840fa019c39cf3760375ebdab1038c464c1f8))


## [v0.1.4](https://github.com/toggle-corp/fugit/compare/v0.1.3..v0.1.4) - 2026-04-06
### Changes:

### 🍻 Pull Requests (1)
- (#1) [Set namespace to default](https://github.com/toggle-corp/fugit/pull/1)

### :tada: New Contributors (1)

- [@sandeshit](https://github.com/sandeshit) made their first contribution in [#1](https://github.com/toggle-corp/fugit/pull/1)

## [v0.1.3](https://github.com/toggle-corp/fugit/compare/v0.1.2..v0.1.3) - 2026-04-03
### Changes:

#### 🚀  Features

- Improve sub-module-sync.sh output - ([967862a](https://github.com/toggle-corp/fugit/commit/967862af726fbcdcc93005c6e7e4b9ccd9b5f1f0))


## [v0.1.2](https://github.com/toggle-corp/fugit/compare/v0.1.1..v0.1.2) - 2026-04-03
### Changes:

#### 🚀  Features

- *(release)* Add support for VERSION_TAG_PREFIX_MODE - ([13cf9ab](https://github.com/toggle-corp/fugit/commit/13cf9abb5072e46787efcea85c69846beea013c7))


## [v0.1.1](https://github.com/toggle-corp/fugit/compare/v0.1.0..v0.1.1) - 2025-11-27
### Changes:

#### 🚀  Features

- Add _utils.sh for common functions - ([f82fbb5](https://github.com/toggle-corp/fugit/commit/f82fbb54cd00a015c5d782a44d10919c72562c64))

#### Lint

- Setup pre-commit - ([d0e2961](https://github.com/toggle-corp/fugit/commit/d0e29616c47c6492420414f94147cc52e0c7f353))


## [v0.1.0] - 2025-11-26
### Changes:

#### 🚀  Features

- *(release)* Add basic git cliff script and config - ([b68aa24](https://github.com/toggle-corp/fugit/commit/b68aa2452aa80f4822cda02b2b60a2ca3902d476))
- Add release workflow - ([939cce4](https://github.com/toggle-corp/fugit/commit/939cce4c355f9c695ebf19b444a060ed2580f777))
- Add sub-module-sync - ([c3c06f2](https://github.com/toggle-corp/fugit/commit/c3c06f268b09dd97650c6153599bd95d595dd4c9))
- Setup release - ([dad1f11](https://github.com/toggle-corp/fugit/commit/dad1f113df8d09fe64430b07b18931fa8126f907))

#### 📚 Documentation

- *(helm)* Add helm-update-snapshots.sh - ([97b7ab6](https://github.com/toggle-corp/fugit/commit/97b7ab66cee534bfd5d3d0a593743b50978077fd))


<!-- generated by git-cliff -->
