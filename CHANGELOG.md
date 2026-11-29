# Changelog

## [0.2.3](https://github.com/Victor02091/template_react_front/compare/v0.2.2...v0.2.3) (2026-11-29)


### Bug Fixes

* verify release-please workflow ([239d25c](https://github.com/Victor02091/template_react_front/commit/239d25cc53657ab19d8f0adea16e8fe8743f94ce))

## 0.2.2 (2026-11-26)


### Bug Fixes

* enforce fixed port

### Documentation

* make text bold for clarity

## 0.2.1 (2026-11-01)


### Features

* add node.js 26

### Bug Fixes

* uv action version
* use head commit in ci instead of latest tag
* avoid dynamic oidc redirect_uri definition to make it for easier with most IDPs

### Documentation

* add copier demo

### Miscellaneous Chores

* bump actions versions

## 0.2.0 (2026-08-07)


### Features

* add import sort eslint
* use validators to check user input
* add end of generation message

### Bug Fixes

* correct header on the edges
* use python for crossplaform commands

## 0.1.3 (2026-08-06)


### Features

* add dockerignore

### Bug Fixes

* correct copier-answers file generation
* header stopping on the edges

### Code Refactoring

* fix typo

## 0.1.2 (2026-08-05)


### Bug Fixes

* make pre-commit executable
* make husky precommit executable

## 0.1.1 (2026-08-04)


### Bug Fixes

* set backend url immediatly on startup

### Documentation

* add authentication in features
* add screenshot of welcome page
* add comment on temporary fetch function
* remove the git ignore client comment
* add comment on redirect uri whitelist in idp
* adapt docker docs to oidc

### Miscellaneous Chores

* add license

## 0.1.0 (2026-08-03)


### Features

* config oidc
* add login button
* parametrize oidc config
* correct folder layout in readme

### Bug Fixes

* ignore generated client folder for linting and formating

### Documentation

* add template parameters documentation

## 0.0.1 (2026-07-31)


### Features

* first version of template
* add node 24
* check format in CI
* use latest openapi config to make tsc pass

### Bug Fixes

* resolve broken openapi import
* don't run precommit for initial commit
* use newer openapi setup

### Documentation

* add readme
* update readme to match other template format

### Styles

* fix formatting

### Miscellaneous Chores

* add ci to test template
* add gitignore
