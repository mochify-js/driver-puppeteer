# Changes

Release notes for newer versions are in [GitHub Releases](https://github.com/mochify-js/driver-puppeteer/releases).

## 2.0.0

- [`e524c3d`](https://github.com/mochify-js/driver-puppeteer/commit/e524c3dae648fb9a5416cec47a7ddb34d424cf06)
  chore: update dependencies (Yashar Fakhari)
    >
    > puppeteer: 24.17.1 -> 25.9.0
    >
    > @mochify/mochify (peer): 1.0.1 -> 2.0.0
    >
    > @sinonjs/referee-sinon (dev): 12.0.0 -> 12.0.1
    > c8 (dev): 11.0.0 -> 12.0.0
    > lint-staged (dev): 16.3.0 -> 17.3.0
    > mocha (dev): 11.7.5 -> 12.0.0-rc.6
    > prettier (dev) 3.8.1 -> 3.9.6
    >
    > action/checkout (ci): 6 -> 7
    >
- [`163ef6f`](https://github.com/mochify-js/driver-puppeteer/commit/163ef6f4d774361c3f5540df1567d32d38c0f076)
  chore(deps-dev): upgrade typescript to 7.0.2, drop @studio/tsconfig (Yashar Fakhari)
    >
    > @studio/tsconfig capped typescript at ^5, blocking the upgrade. Its
    > settings are now inlined in tsconfig.json (Node 22+, nodenext), with
    > tsconfig.pack.json and test/tsconfig.types-check.json extending it
    > locally.
    >
- [`86de5e4`](https://github.com/mochify-js/driver-puppeteer/commit/86de5e4945dbaeacf798c0844ae0294fcbda85dc)
  chore(dev): update dependencies (Yashar Fakhari)
    >
    > eslint(dev): 9.39.2 -> 10.9.1
    > @studio/eslint-config(dev): 8.0.1 -> 9.0.1
    >
- [`d278724`](https://github.com/mochify-js/driver-puppeteer/commit/d278724b7b579341787e41addbdebb51c3357ee6)
  ci: use NodeJs 22+; fix dependabot run issues (Yashar Fakhari)
- [`306bf16`](https://github.com/mochify-js/driver-puppeteer/commit/306bf163dac6ca3f54a2417c2a9f2f0fb6d45f38)
  chore(deps-dev): bump rimraf from 6.1.2 to 6.1.3 (#39) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`2b88f57`](https://github.com/mochify-js/driver-puppeteer/commit/2b88f57cd1ed76c850569e5f731262703788ee3f)
  chore(deps-dev): bump c8 from 10.1.3 to 11.0.0 (#43) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`7883465`](https://github.com/mochify-js/driver-puppeteer/commit/7883465b3637ab4c2ed341939da75c4fa9474b7d)
  chore(deps-dev): bump lint-staged from 16.2.7 to 16.3.0 (#44) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`2ab0132`](https://github.com/mochify-js/driver-puppeteer/commit/2ab0132c1764d078f326362d837f04fa8cd9476e)
  chore(deps-dev): bump @types/node from 25.1.0 to 25.3.3 (#41) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`d44fda6`](https://github.com/mochify-js/driver-puppeteer/commit/d44fda6ea2b9cee3677372e68f95ba2b8d44c25f)
  chore(deps-dev): bump prettier from 3.7.3 to 3.8.1 (#38) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`3b6a7fa`](https://github.com/mochify-js/driver-puppeteer/commit/3b6a7fa4e963b81d6e1b08b3ba1f88dd640c39cc)
  chore(deps-dev): bump @types/node from 25.0.3 to 25.1.0 (#36) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`6f63894`](https://github.com/mochify-js/driver-puppeteer/commit/6f638942d103805ed5ad7c9dff0db2ad73a84c3e)
  chore(deps): bump actions/checkout from 5 to 6 (#35) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`36f7cc6`](https://github.com/mochify-js/driver-puppeteer/commit/36f7cc691022e02fbace7a1880b88f429934ca26)
  chore(deps): bump actions/setup-node from 5 to 6 (#34) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`440bee5`](https://github.com/mochify-js/driver-puppeteer/commit/440bee548e8a0b389088f69faf8c59ea77a8096a)
  chore(deps-dev): bump eslint from 9.39.1 to 9.39.2 (#33) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`5bb9434`](https://github.com/mochify-js/driver-puppeteer/commit/5bb94340ffa24a5b758c9b3fe8164cdf00663189)
  chore(deps-dev): bump @types/node from 24.10.1 to 25.0.3 (#31) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`662f6db`](https://github.com/mochify-js/driver-puppeteer/commit/662f6db6fcdadcfd29635b40e4bba189dfde9d9f)
  chore(deps-dev): bump rimraf from 6.1.0 to 6.1.2 (#25) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`f7395a8`](https://github.com/mochify-js/driver-puppeteer/commit/f7395a8712ffb8eff2b9c41bfe17f37a62d1bc16)
  chore(deps-dev): bump lint-staged from 16.2.6 to 16.2.7 (#24) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`db695a1`](https://github.com/mochify-js/driver-puppeteer/commit/db695a16bb2566e4b89a5280761a100b9b70fcfe)
  chore(deps-dev): bump prettier from 3.6.2 to 3.7.3 (#26) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`f98c9d0`](https://github.com/mochify-js/driver-puppeteer/commit/f98c9d0178229a9b4a2b3f0460a556254240e4f8)
  chore(deps-dev): bump eslint from 9.39.0 to 9.39.1 (#29) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`1f65161`](https://github.com/mochify-js/driver-puppeteer/commit/1f65161630fae93b4ab953587b59ff31d204a64f)
  chore(deps-dev): bump @types/node from 24.9.2 to 24.10.1 (#27) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`9b0d70a`](https://github.com/mochify-js/driver-puppeteer/commit/9b0d70ad3c40705b4018032fbe72152a0cc3f838)
  chore(deps-dev): bump mocha from 11.7.4 to 11.7.5 (#23) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`530a302`](https://github.com/mochify-js/driver-puppeteer/commit/530a302cc1f6914af7dc1a6ac55d8dcb06b4ac0d)
  chore(deps-dev): bump eslint from 9.36.0 to 9.39.0 (#21) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`f15a816`](https://github.com/mochify-js/driver-puppeteer/commit/f15a816264e6f66abffe7562dab3ae9ebbc72a76)
  chore(deps-dev): bump mocha from 11.7.3 to 11.7.4 (#17) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`35ef3ff`](https://github.com/mochify-js/driver-puppeteer/commit/35ef3ff1455a3779043627c0b7eb5953d2dcc6f8)
  chore(deps-dev): bump @types/node from 24.6.1 to 24.9.2 (#20) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`c080852`](https://github.com/mochify-js/driver-puppeteer/commit/c08085205a767b63af20fc9881867245be35adfb)
  chore(deps-dev): bump lint-staged from 16.2.3 to 16.2.6 (#19) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`e0f9603`](https://github.com/mochify-js/driver-puppeteer/commit/e0f9603cda4167b6cbce7508b2fa7d5510bbaa40)
  chore(deps-dev): bump rimraf from 6.0.1 to 6.1.0 (#18) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`1d023da`](https://github.com/mochify-js/driver-puppeteer/commit/1d023da4e2700ac348a6452bd3f62a0b93ccef1b)
  chore(deps): bump actions/setup-node from 4 to 5 (#16) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`55dc1e5`](https://github.com/mochify-js/driver-puppeteer/commit/55dc1e5eb90a191494c9791e72459c6e84ca1de1)
  chore(deps-dev): bump typescript from 5.9.2 to 5.9.3 (#14) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`386cbcc`](https://github.com/mochify-js/driver-puppeteer/commit/386cbccba8b40321e173bbc42c1099a2b3e03be6)
  chore(deps-dev): bump mocha from 11.7.1 to 11.7.3 (#13) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`41c7ad6`](https://github.com/mochify-js/driver-puppeteer/commit/41c7ad64d3c463574c0120589026c17f63b71a06)
  chore(deps-dev): bump eslint from 9.34.0 to 9.36.0 (#10) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`9392128`](https://github.com/mochify-js/driver-puppeteer/commit/9392128744b992cf6893234595e7efcb4e3f5bf8)
  chore(deps-dev): bump lint-staged from 16.1.5 to 16.2.3 (#12) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`b50cf52`](https://github.com/mochify-js/driver-puppeteer/commit/b50cf52ff6fc3ed299d2a408dde117de9166af32)
  chore(deps-dev): bump @types/node from 24.3.0 to 24.6.1 (#11) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`db7c874`](https://github.com/mochify-js/driver-puppeteer/commit/db7c874af740f61c3c075cd98373bef6ab702667)
  chore(deps): bump puppeteer from 24.16.2 to 24.17.1 (#9) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
- [`6d2ae87`](https://github.com/mochify-js/driver-puppeteer/commit/6d2ae876a42dafdb20b2b5bc5bd9e973c5d8a5ae)
  chore(deps-dev): bump eslint from 9.33.0 to 9.34.0 (#8) (dependabot[bot])
    >
    > Signed-off-by: dependabot[bot] <support@github.com>
    > Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

_Released by Yashar Fakhari on 2026-08-25._

## 1.0.1

- [`e320a27`](https://github.com/mochify-js/driver-puppeteer/commit/e320a27418f0a89e0078f584607f45d0cd7a4baf)
  doc: update README.md (Yashar Fakhari)
- [`634f35e`](https://github.com/mochify-js/driver-puppeteer/commit/634f35ebf73c3b20e204fb7bf04d163c71bd2353)
  ci: require code coverage (Yashar Fakhari)

_Released by Yashar Fakhari on 2025-08-16._

## 1.0.0

- [`b105ec3`](https://github.com/mochify-js/driver-puppeteer/commit/b105ec33ea20b62521aa3d2b11265bd3e59cdd34)
  doc: update readme.md (Yashar Fakhari)
- [`6ef5b50`](https://github.com/mochify-js/driver-puppeteer/commit/6ef5b50b4a7fededa8436b2e6de8740e6400d9ed)
  ci: add c8 code coverage and Dependabot configs (Yashar Fakhari)
- [`402a189`](https://github.com/mochify-js/driver-puppeteer/commit/402a18909b1e438b288ba8fcab2334a44af4ecb5)
  chore: Update dependencies (Yashar Fakhari)
    >
    > - Upgraded Puppeteer to v24.16.0; PuppeteerLaunchOptions deprecated in favor of LaunchOptions
    > - Upgraded ESLint from v8 to v9; using @studio/eslint-config v8.0.1 with new flat config file: eslint.config.js
    > - Updated minimum Node.js requirement to v20 (Node.js 18 reaches EOL in April 2025)
    > - Updated GitHub workflow: added read-only permissions, updated to Node.js 20/22 matrix, and included build step in CI checks

_Released by Yashar Fakhari on 2025-08-16._

## 0.4.0

- [`15228af`](https://github.com/mochify-js/driver-puppeteer/commit/15228afc643f4a56ced00b7cea981e46d598a3c1)
  Drop node 16, add node 22
- [`373d3d8`](https://github.com/mochify-js/driver-puppeteer/commit/373d3d8a319d4a45dfd23ad2acd2ad88ae0d738d)
  Use new JSDoc imports
- [`e3ffff2`](https://github.com/mochify-js/driver-puppeteer/commit/e3ffff298a5d917a342af0a564a3786b2476ef88)
  Update eslint and eslint-config
- [`7bb5283`](https://github.com/mochify-js/driver-puppeteer/commit/7bb52836eaec6a1fe953be7a10f15f8c5bbd9121)
  Update typescript
- [`781656e`](https://github.com/mochify-js/driver-puppeteer/commit/781656e4fc3775023ef64c0fd7df0abcabcbc36d)
  Update prettier
- [`e0ab308`](https://github.com/mochify-js/driver-puppeteer/commit/e0ab308a69c1d508e7d957da2f2899fb8b251aa7)
  Update lint-staged
- [`4acc38c`](https://github.com/mochify-js/driver-puppeteer/commit/4acc38c7ee0f4f1e86ae829a56fcf0b2145a49fd)
  Upgrade husky
- [`e9e3eac`](https://github.com/mochify-js/driver-puppeteer/commit/e9e3eac9fd95689072fa7dc99f6544a2b62d825c)
  Update @mochify/mochify
- [`6dbfc49`](https://github.com/mochify-js/driver-puppeteer/commit/6dbfc4971e723602241bd0675fc2e94b96f12e98)
  Upgrade puppeteer to v23.1.0

_Released by [Maximilian Antoni](https://github.com/mantoni) on 2024-08-16._

## 0.3.1

- [`8603d93`](https://github.com/mochify-js/driver-puppeteer/commit/8603d934e21f2b8c7fe6de5d4d150406da936487)
  Add mochify v0.5.0 as peer
- [`7cb78da`](https://github.com/mochify-js/driver-puppeteer/commit/7cb78da41b73c89856fe9d306076c7a1947367ef)
  Remove --workspace flag from changes
- [`bbf50c9`](https://github.com/mochify-js/driver-puppeteer/commit/bbf50c971289d05eea4d3e7b8835b5c4e5c3c30e)
  Add husky pre-commit hook

_Released by [Maximilian Antoni](https://github.com/mantoni) on 2023-12-27._

## 0.3.0

- Initial release

_Released by [Maximilian Antoni](https://github.com/mantoni) on 2023-12-24._
