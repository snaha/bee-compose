# Changelog

## [0.3.1](https://github.com/snaha/bee-compose/compare/v0.3.0...v0.3.1) (2026-12-14)


### Bug Fixes

* build Bee with Go 1.27, which Bee 2.8.4 requires ([#35](https://github.com/snaha/bee-compose/issues/35)) ([68e32ed](https://github.com/snaha/bee-compose/commit/68e32ed364a1c4007bded6c142cf78e2b84db640))

## [0.3.0](https://github.com/snaha/bee-compose/compare/v0.2.0...v0.3.0) (2026-08-26)


### ⚠ BREAKING CHANGES

* warm both BZZ routes, so the offline chain prices like mainnet ([#28](https://github.com/snaha/bee-compose/issues/28))

### Features

* warm both BZZ routes, so the offline chain prices like mainnet ([#28](https://github.com/snaha/bee-compose/issues/28)) ([2a289d5](https://github.com/snaha/bee-compose/commit/2a289d5101c6bc5cf402733bb4705f1bdca4466d))

## [0.2.0](https://github.com/snaha/bee-compose/compare/v0.1.5...v0.2.0) (2026-08-14)


### ⚠ BREAKING CHANGES

* run the cluster on a hybrid chain — a real BZZ market, fresh Swarm contracts ([#19](https://github.com/snaha/bee-compose/issues/19))

### Features

* run the cluster on a hybrid chain — a real BZZ market, fresh Swarm contracts ([#19](https://github.com/snaha/bee-compose/issues/19)) ([27e9c47](https://github.com/snaha/bee-compose/commit/27e9c47bd9df37b1e77664832475bb1bf607fa69))

## [0.1.5](https://github.com/snaha/bee-compose/compare/v0.1.4...v0.1.5) (2026-06-13)


### Features

* upgrade Bee to 2.8.0 ([#15](https://github.com/snaha/bee-compose/issues/15)) ([e516ebe](https://github.com/snaha/bee-compose/commit/e516ebe109a824cbda5f652db44fbcb1004bd73a))

## [0.1.4](https://github.com/snaha/bee-compose/compare/v0.1.3...v0.1.4) (2026-06-03)


### Bug Fixes

* recompile bee with reachabilityOverridePublic=true so pushsync receipts complete ([#12](https://github.com/snaha/bee-compose/issues/12)) ([b3a81e2](https://github.com/snaha/bee-compose/commit/b3a81e2dba85522c20f17bbe0cb609b3d3480f85)), closes [#11](https://github.com/snaha/bee-compose/issues/11)

## [0.1.3](https://github.com/snaha/bee-compose/compare/v0.1.2...v0.1.3) (2026-05-27)


### Bug Fixes

* rebuild images on --pull instead of failing to pull from registry ([#8](https://github.com/snaha/bee-compose/issues/8)) ([46c5a12](https://github.com/snaha/bee-compose/commit/46c5a12bc93072b37197c66ed96945ece17aff61))

## [0.1.2](https://github.com/snaha/bee-compose/compare/v0.1.1...v0.1.2) (2026-05-27)


### Bug Fixes

* persist blockchain state across container restarts ([#4](https://github.com/snaha/bee-compose/issues/4)) ([0a2b974](https://github.com/snaha/bee-compose/commit/0a2b9740f42968540065975b798f045a5080cbef))

## [0.1.1](https://github.com/snaha/bee-compose/compare/v0.1.0...v0.1.1) (2026-04-29)


### Features

* bee-compose npm package ([142c136](https://github.com/snaha/bee-compose/commit/142c13614d725f36f397b1d68e210bfa450dd237))
* deploy Swarm contracts from source instead of replaying upstream ([eb1c8df](https://github.com/snaha/bee-compose/commit/eb1c8df0a75cae50ce0c38b5c5f62829944f88d9))
* initial bee-compose stack ([06f8707](https://github.com/snaha/bee-compose/commit/06f8707bc211283d0d44146e2be7c52f9ec05df2))
* more workers and ability to switch to full node ([f3a2c96](https://github.com/snaha/bee-compose/commit/f3a2c96efa93719c4d80602a790e7cd21c1052cd))
* use anvil instead of geth ([45bc5b3](https://github.com/snaha/bee-compose/commit/45bc5b3e4697ab4b00f61496e333be9adf90beb3))


### Bug Fixes

* package description on npmjs ([#2](https://github.com/snaha/bee-compose/issues/2)) ([40a6b4b](https://github.com/snaha/bee-compose/commit/40a6b4bfbcd28ceb10ae5460ae9e8479710e4c0d))
