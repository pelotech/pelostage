# Changelog

## [0.3.0](https://github.com/pelotech/pelostage/compare/v0.2.0...v0.3.0) (2026-11-28)


### Features

* upgrade backstage 1.56.2 -&gt; 1.57.4 ([#33](https://github.com/pelotech/pelostage/issues/33)) ([e73ce26](https://github.com/pelotech/pelostage/commit/e73ce26d24191b97e90e9ec454c90079cba087a5))


### Bug Fixes

* build better-sqlite3 now that yarn 4.19 skips install scripts ([#47](https://github.com/pelotech/pelostage/issues/47)) ([8fb8455](https://github.com/pelotech/pelostage/commit/8fb8455795ce9597e3f9ba35529ed993c8d0c400))


### Chores

* **deps:** bump flake-parts from `024633c` to `ea2630b` ([#22](https://github.com/pelotech/pelostage/issues/22)) ([50547a2](https://github.com/pelotech/pelostage/commit/50547a2eda8f91646fc3ff3ce727c6cd009eb16c))
* **deps:** bump nixpkgs from `02c087f` to `0bb8272` ([#28](https://github.com/pelotech/pelostage/issues/28)) ([8bf25c8](https://github.com/pelotech/pelostage/commit/8bf25c8cca548c90ba770552e2a68089a7275381))
* **deps:** bump treefmt-nix from `0d6d739` to `a0a97e3` ([#27](https://github.com/pelotech/pelostage/issues/27)) ([3c0ccca](https://github.com/pelotech/pelostage/commit/3c0cccac3f61ec3a9305581d60416afba9d7264f))
* **deps:** lock file maintenance ([#44](https://github.com/pelotech/pelostage/issues/44)) ([0666f37](https://github.com/pelotech/pelostage/commit/0666f371f07966d0fb2a4292f97c3355894339d6))
* **deps:** lock file maintenance ([#45](https://github.com/pelotech/pelostage/issues/45)) ([143c3c2](https://github.com/pelotech/pelostage/commit/143c3c204cacbfa3e22be8d40f25cc80b6044af1))
* **deps:** pin dependencies ([#14](https://github.com/pelotech/pelostage/issues/14)) ([2835f71](https://github.com/pelotech/pelostage/commit/2835f71d07c8cc6cf7fcef3c1967ba2e07b0510b))
* **deps:** pin dependencies ([#16](https://github.com/pelotech/pelostage/issues/16)) ([5840bf6](https://github.com/pelotech/pelostage/commit/5840bf6cc4edcee0c3b18fb3654cf7a5bc2343a7))
* **deps:** update cachix/install-nix-action action to v32 ([#37](https://github.com/pelotech/pelostage/issues/37)) ([d4bf34d](https://github.com/pelotech/pelostage/commit/d4bf34d85f6773a5470299db81221d474b0e0509))
* **deps:** update dependency @testing-library/jest-dom to v8 ([#38](https://github.com/pelotech/pelostage/issues/38)) ([df31228](https://github.com/pelotech/pelostage/commit/df31228ced7ba4590987cb0529639b654b360168))
* **deps:** update dependency node-gyp to v13 ([#40](https://github.com/pelotech/pelostage/issues/40)) ([33ef51e](https://github.com/pelotech/pelostage/commit/33ef51e5b8f3a19c8b557886d3523d1953567a13))
* **deps:** update dependency pg to v8.23.1 ([#19](https://github.com/pelotech/pelostage/issues/19)) ([2f60806](https://github.com/pelotech/pelostage/commit/2f60806239afa51c49fc5180df6747535ba21f1a))
* **deps:** update dependency prettier to v3 ([#41](https://github.com/pelotech/pelostage/issues/41)) ([e58c524](https://github.com/pelotech/pelostage/commit/e58c524699f9fab9db26026c7797931c4bbb4f03))
* **deps:** update dependency typescript to ~5.9.0 ([#20](https://github.com/pelotech/pelostage/issues/20)) ([fea7c45](https://github.com/pelotech/pelostage/commit/fea7c45fca7031d93bab03c9f4bdb74f7785567b))
* **deps:** update github actions ([#30](https://github.com/pelotech/pelostage/issues/30)) ([ad2d075](https://github.com/pelotech/pelostage/commit/ad2d075c1dd4618e5afa0d8d8a4b749a1f1f5478))
* **deps:** update pre-commit hooks ([#31](https://github.com/pelotech/pelostage/issues/31)) ([9d2759a](https://github.com/pelotech/pelostage/commit/9d2759a6041e532b229499697eea93eee1daaefd))
* **deps:** update testing-library monorepo ([#21](https://github.com/pelotech/pelostage/issues/21)) ([eb38a10](https://github.com/pelotech/pelostage/commit/eb38a107d356f59237bf696636a10110c31d6219))
* **deps:** update yarn monorepo ([#18](https://github.com/pelotech/pelostage/issues/18)) ([02d3882](https://github.com/pelotech/pelostage/commit/02d3882a4ff629a52c07c0e721283498843c24b1))
* hand backstage upgrades to versions:bump and hold majors backstage can't take ([#32](https://github.com/pelotech/pelostage/issues/32)) ([ca09e31](https://github.com/pelotech/pelostage/commit/ca09e3127c48cfa4a66b403875b9300a9f14d086))
* hold jsdom, better-sqlite3 and node majors for dashboard approval ([#46](https://github.com/pelotech/pelostage/issues/46)) ([3439682](https://github.com/pelotech/pelostage/commit/34396823fbc98ab8822703b498db55b525594edd))
* make yarn prettier:check pass ([#36](https://github.com/pelotech/pelostage/issues/36)) ([39b6ebc](https://github.com/pelotech/pelostage/commit/39b6ebcc7a06662ac26f76b1d57e656476561c98))
* move nix updates to renovate and group actions and pre-commit hooks ([#29](https://github.com/pelotech/pelostage/issues/29)) ([5784d9a](https://github.com/pelotech/pelostage/commit/5784d9aa4e36b0a84d24cc82862c32f8d399ddeb))
* remove kustomize gitops manifests now that deploys use the helm chart ([#8](https://github.com/pelotech/pelostage/issues/8)) ([3137c3a](https://github.com/pelotech/pelostage/commit/3137c3a393b9029376889db244fb80def07211fd))

## [0.2.0](https://github.com/pelotech/pelostage/compare/v0.1.0...v0.2.0) (2026-10-24)


### Features

* add github insights, pull requests and tech insights scorecards ([#6](https://github.com/pelotech/pelostage/issues/6)) ([692769c](https://github.com/pelotech/pelostage/commit/692769c696f46c3b9f166fe3193d0d67d02da173))
* start switch to helm ([#7](https://github.com/pelotech/pelostage/issues/7)) ([41ecb6c](https://github.com/pelotech/pelostage/commit/41ecb6c093d2eee260553cb9117a0f2a3f8ed192))
* upgrade backstage from 1.22.0 to 1.28.3 ([aa86c2b](https://github.com/pelotech/pelostage/commit/aa86c2be40a98fd73002153a62558b9dbe10e455))


### Bug Fixes

* general cleanup and fix dark mode and ui layout ([#4](https://github.com/pelotech/pelostage/issues/4)) ([d801e97](https://github.com/pelotech/pelostage/commit/d801e97ea83f6c2284a4042328c0ffa3ae94f762))


### Chores

* add release-please, renovate, prek and nix dev shell ([05baaf7](https://github.com/pelotech/pelostage/commit/05baaf72026f650a363a187a913c0d6ad3e7a21c))
* add release-please, renovate, prek and nix dev shell ([607984c](https://github.com/pelotech/pelostage/commit/607984c80adfd71d830ea0388864e9693976c001))
* upgrade backstage 1.34.0 -&gt; 1.56.2 ([#3](https://github.com/pelotech/pelostage/issues/3)) ([2ecd478](https://github.com/pelotech/pelostage/commit/2ecd478f862a0ba0620bd69980c6441a0f04d6b2))
* upgrade to the latest backstage version 1.28.3 -&gt; 1.34.0 ([796598f](https://github.com/pelotech/pelostage/commit/796598faabbd00ebde3aadbc75b2f99eeffdfd77))
* upgrade to the new frontend ([#5](https://github.com/pelotech/pelostage/issues/5)) ([9009b84](https://github.com/pelotech/pelostage/commit/9009b8476c4dece601a157897cf7da7548937d2e))
