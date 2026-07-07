# OADP Rebase Status: oadp-1.3

_Generated 2026-07-07 13:18 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**1/12 repos ready (8%)** | 22 errors | 5 warnings

### :construction: Velero Tag Alignment

2/3 repos at or after `v1.12.4` (`7d8417b2c587`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`2a19a7bf1ac3`](https://github.com/openshift/velero/commit/2a19a7bf1ac3) | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`21733ac177a2`](https://github.com/openshift/velero/commit/21733ac177a2) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`926f317d8f75`](https://github.com/openshift/velero/commit/926f317d8f75) | :white_check_mark: |


### :shield: Open CVE Fix PRs (4)

| Repo | PR | Opened |
| --- | --- | --- |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [#129 oadp-1.3: OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update dependencies](https://github.com/openshift/velero-plugin-for-aws/pull/129) | 2026-04-17 |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [#119 DNM: update golang to 1.25.3 for future CVE](https://github.com/openshift/velero-plugin-for-aws/pull/119) | 2026-02-18 |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [#116 DNM: update golang to 1.25.3 for future CVE](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/116) | 2026-02-18 |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [#394 oadp-1.3: OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update dependencies](https://github.com/openshift/openshift-velero-plugin/pull/394) | 2026-04-17 |


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.13.0-velero.1](https://github.com/project-velero/kopia/tree/v0.13.0-velero.1) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/migtools/kopia/blob/oadp-1.3/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.4](https://github.com/velero-io/velero/tree/v1.12.4) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.3/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.3): `e8a1ecd858b7` → `83febd3dd228`
  - [`42cd86ac3cdc`](https://github.com/migtools/kopia/commit/42cd86ac3cdcf760a20d7f0b0d3d4a00fa88d623) fix issue velero 6391
  - [`1fc67a83d521`](https://github.com/migtools/kopia/commit/1fc67a83d52138315d5bc5df79d50373c303075f) merge upstream/v0.13.0-velero.1 into oadp-1.3
  - [`fa74726b568c`](https://github.com/migtools/kopia/commit/fa74726b568c52580648183762d5eb2aaad4ef4f) build(deps-dev): bump @playwright/test from 1.32.3 to 1.33.0 in /app (#2994)
  - [`d7b6150fb43b`](https://github.com/migtools/kopia/commit/d7b6150fb43b25e484d643de4b92b3659c4a3bc7) build(deps): bump github.com/aws/aws-sdk-go from 1.44.253 to 1.44.254 (#2996)
  - [`28dbaf6e7266`](https://github.com/migtools/kopia/commit/28dbaf6e72662dd33626e4e1e457174392ca1152) build(deps-dev): bump playwright-core from 1.32.3 to 1.33.0 in /app (#2995)
  - [`0a41e2b9efd5`](https://github.com/migtools/kopia/commit/0a41e2b9efd5b807a560533df9cf48558eafeafa) build(deps): bump go.opentelemetry.io/otel from 1.14.0 to 1.15.1 (#3001)
  - [`5c33b73d4acd`](https://github.com/migtools/kopia/commit/5c33b73d4acd536d4cd0dec893d6b64096580eba) build(deps): bump google.golang.org/api from 0.120.0 to 0.121.0 (#3008)
  - [`39cbcf643a78`](https://github.com/migtools/kopia/commit/39cbcf643a787445d047d0324a091b1ab1ede7b6) build(deps): bump github.com/prometheus/client_golang (#3007)
  - [`e4d18532c742`](https://github.com/migtools/kopia/commit/e4d18532c74249368d69395af9585540fb9fd133) build(deps): bump github.com/aws/aws-sdk-go from 1.44.254 to 1.44.256 (#3009)
  - [`92177a542160`](https://github.com/migtools/kopia/commit/92177a542160cf7da8c35ac931d4673ed905664f) chore(ci): disable dependabot and replace with Snyk (#3017)
  - [`d61edc12fd7f`](https://github.com/migtools/kopia/commit/d61edc12fd7f94eff17aff67dc94b6bae0df8a83) docs(site): fixing typo. (#3025)
  - [`6598dd1021a9`](https://github.com/migtools/kopia/commit/6598dd1021a9bed64916b89c6e23839d53cb581b) build(deps): upgrade Azure blob module to latest (#3056)
  - [`0ce38aa3f255`](https://github.com/migtools/kopia/commit/0ce38aa3f2550f47520a083ff30fe27ce7a92c09) chore(ci): exclude docsy theme from snyk (#3065)
  - [`d6f7ba879fdc`](https://github.com/migtools/kopia/commit/d6f7ba879fdca5f0d2495c044e0c74252ed18a29) build(deps): update all golang dependencies (#3066)
  - [`4e79d33cd5fd`](https://github.com/migtools/kopia/commit/4e79d33cd5fd5e5e5f46b9d60605924b3c190b33) build(deps): app/package.json & app/package-lock.json to reduce vulnerabilities (#3075)
  - [`ea6e3b5b9304`](https://github.com/migtools/kopia/commit/ea6e3b5b93040b08cb1da0f1993d4852c7344eb3) build(deps): switch to ubuntu:kinetic in tools/docker/Dockerfile to reduce vulnerabilities (#3076)
  - [`be66e8f5aa82`](https://github.com/migtools/kopia/commit/be66e8f5aa82f678d24f6f17944bd5581a7fd464) chore(site): upgraded site to latest hugo and removed vendored files (#3078)
  - [`a45f23734193`](https://github.com/migtools/kopia/commit/a45f23734193d3654ddd0df1994897cfb75d3b76) docs(site): minor tweaks (#3082)
  - [`8bb19a07351a`](https://github.com/migtools/kopia/commit/8bb19a07351a78d4870af02f7d2bdeeb89c6a8b1) chore(ci): upgraded linter to 1.53.3 (#3079)
  - [`7abab6b70807`](https://github.com/migtools/kopia/commit/7abab6b70807fe9071ccef1cebae393355afe685) chore(ci): bump gotestsum to v1.10.0 (#3083)
  - [`04490ed7eac4`](https://github.com/migtools/kopia/commit/04490ed7eac4c5c8286e7d10519a94b994ae7f7e) test(general): Handle no space left errors in robustness tests (#3043)
  - [`a885097310e8`](https://github.com/migtools/kopia/commit/a885097310e8140fb2893edbf50e050b8e56dc84) chore(ci): fix `npm audit` failure by removing `electron-first-run` and upgrading `electron` and `semver` (#3101)
  - [`0d51d869fa3b`](https://github.com/migtools/kopia/commit/0d51d869fa3b9178221f8856ce04198ab7cffd06) chore(ci): restore dependabot removed in PR3017 (#3102)
  - [`f29b2ac6df0a`](https://github.com/migtools/kopia/commit/f29b2ac6df0a532107e2cede4d53ee44ec8d6ac3) build(deps-dev): bump playwright-core from 1.33.0 to 1.35.1 in /app (#3104)
  - [`3970108c32c3`](https://github.com/migtools/kopia/commit/3970108c32c3c3ef075fffa36f4b0666ca28e824) chore(ci): group dependabot upgrades and switch to weekly (#3103)
  - [`cab3119f4864`](https://github.com/migtools/kopia/commit/cab3119f4864505eaae1ec62a9c8109a7bdc14b8) chore(ci): typo fix (#3118)
  - [`ae4c4184ea64`](https://github.com/migtools/kopia/commit/ae4c4184ea64d146c2cef94614510d87d2921248) feat(repository): Implement retention time extension on S3 buckets using Object Locks (#2179)
  - [`4db6d504474e`](https://github.com/migtools/kopia/commit/4db6d504474e8670cc80aa132b0749e0eca01784) build(deps): bump github.com/stretchr/testify from 1.8.3 to 1.8.4 (#3119)
  - [`3cf3e087e25c`](https://github.com/migtools/kopia/commit/3cf3e087e25ceabb6d745bca685d861852806724) build(deps): bump github.com/klauspost/reedsolomon from 1.11.7 to 1.11.8 (#3117)
  - [`e1651fa9fbb0`](https://github.com/migtools/kopia/commit/e1651fa9fbb0d5554737cdb2038472634b8852d2) build(deps): bump github.com/studio-b12/gowebdav (#3116)
  - [`36b26110f9d7`](https://github.com/migtools/kopia/commit/36b26110f9d796e5ca7675b8d711b03418ff05a5) build(deps): bump the common-golang-dependencies group with 9 updates (#3115)
  - [`ae1c8053bb0e`](https://github.com/migtools/kopia/commit/ae1c8053bb0ec3c94049982b409ef11053f037c2) chore(ci): skip license check for non-dev dependencies since we don't ship those (#3121)
  - [`d8566a3e4cf9`](https://github.com/migtools/kopia/commit/d8566a3e4cf9355d6975b4556e1492e3a7499650) build(deps): bump the kopia-ui-npm-dependencies group in /app with 8 updates (#3120)
  - [`f5ad2e3a1120`](https://github.com/migtools/kopia/commit/f5ad2e3a1120cf7daf4108b19b34a3d318f9d523) chore(general): output `content rewritten bytes` to INFO (#3061)
  - [`d194ecde08e1`](https://github.com/migtools/kopia/commit/d194ecde08e15dd30623a9e89d5647daa3019333) chore(infra): update stale workflow settings (#3124)
  - [`23bf7dc47279`](https://github.com/migtools/kopia/commit/23bf7dc47279636affe0ea92dc419a3e5898c27e) fix(infra): use correct parameter for message in stale action (#3126)
  - [`4d230663703c`](https://github.com/migtools/kopia/commit/4d230663703c3d8a99fbfe922b58d10d02b97ec0) chore(general): cleanup "stale" error naming (#3129)
  - [`89ee99a74c02`](https://github.com/migtools/kopia/commit/89ee99a74c028ee0821382b53c33fa0d65d566f5) docs(site): Add documentation about Ransomware Protection (#2160)
  - [`8995dcdd170c`](https://github.com/migtools/kopia/commit/8995dcdd170c07b72a67d13b819b1302122d3159) build(deps): bump github.com/aws/aws-sdk-go from 1.44.256 to 1.44.298 (#3138)
  - [`ac7797ab180b`](https://github.com/migtools/kopia/commit/ac7797ab180b02d794f65f4991800d29ae85c302) build(deps): bump the common-golang-dependencies group with 6 updates (#3137)
  - [`b37a4e07943f`](https://github.com/migtools/kopia/commit/b37a4e07943f89120f8116d268f4ff379f1ea5f9) Potential fix for TestLogFileMaxTotalSize. (#3140)
  - [`72b87fe4f2d0`](https://github.com/migtools/kopia/commit/72b87fe4f2d08043371696a44c1961075da5cee2) feat(cli): add --override-source parameter to allow overriding source when snapshotting (#3041)
  - [`923acf7b0bf2`](https://github.com/migtools/kopia/commit/923acf7b0bf284442570f68038e8668a30a516f9) style(general): minor followups to #3041 (#3141)
  - [`1f76893be613`](https://github.com/migtools/kopia/commit/1f76893be613bcedd93063aa1d3dcbf22b1b1600) docs(site): fix typo (#3144)
  - [`5b1a68c88bac`](https://github.com/migtools/kopia/commit/5b1a68c88bac38870ee850d889613ce140e20f57) feat(ui): UI updates (Theming support, action fix) (#3145)
  - [`928477aa945b`](https://github.com/migtools/kopia/commit/928477aa945b985fbf1735211de23a8e6c8101e9) refactor(providers): use minio SDK credentials package in S3 STS test (#3148)
  - [`c472c1d7cbb4`](https://github.com/migtools/kopia/commit/c472c1d7cbb4fa0a15978f388e8a3455d37a6145) build(deps): bump the common-golang-dependencies group with 2 updates (#3151)
  - [`cdcc4edc40bc`](https://github.com/migtools/kopia/commit/cdcc4edc40bc9feb80155e5d59d211621c505b19) build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/storage/azblob (#3153)
  - [`f4edf5d701ad`](https://github.com/migtools/kopia/commit/f4edf5d701add92ce96846a695b0cfb9b022506e) build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azcore (#3152)
  - [`ae09db53464e`](https://github.com/migtools/kopia/commit/ae09db53464ef83393eaef9603ecbc86cf430dff) fix: Update instructions to start server in BUILD.md (#3037)
  - [`f94bc5d6f80e`](https://github.com/migtools/kopia/commit/f94bc5d6f80e990bd55d3fe22c706e6adfd3a457) chore(infra): run golangci_lint in Go version from go.mod (#3154)
  - [`f6fdbed37db0`](https://github.com/migtools/kopia/commit/f6fdbed37db093441bcda00d67b6962da9995454) docs(site): Fix ransomware protection section (#3139)
  - [`efff1a405f57`](https://github.com/migtools/kopia/commit/efff1a405f57426762095f09820c753a8d1884ee) build(deps): bump the kopia-ui-npm-dependencies group (#3156)
  - [`47f02078d5b1`](https://github.com/migtools/kopia/commit/47f02078d5b14cf3733da42c76e59203f74712b3) chore(deps): add Azure to common-golang dependabot group (#3155)
  - [`8ec27909f6db`](https://github.com/migtools/kopia/commit/8ec27909f6dbd481d8e68292e81efec7523740e8) test(providers): split providers test workflow (#3158)
  - [`1f6beb4e6676`](https://github.com/migtools/kopia/commit/1f6beb4e6676d04d06584eae25269245f54d2940) test(providers): use target ref in repo checkout (#3159)
  - [`5191eea49a32`](https://github.com/migtools/kopia/commit/5191eea49a3205ea0e0fbb7516c0362663201172) build(deps): bump the common-golang-dependencies group with 1 update (#3160)
  - [`6216c8b75ebf`](https://github.com/migtools/kopia/commit/6216c8b75ebf64e3d85f6236e8725942b6e05fd8) feat(snapshots): added ability to use cron expressions to schedule snapshots (#3149)
  - [`d5a954d573d0`](https://github.com/migtools/kopia/commit/d5a954d573d0264ca16bcdb26d93e830904686eb) fix(cli): preserve error exit code when '--json' output is specified (#3163)
  - [`de94ead19cf9`](https://github.com/migtools/kopia/commit/de94ead19cf9a5e856bf1d7a6b2ad726c1f3eacb) refactor(general): Cleaner error checking in retention tests (#3164)
  - [`8d8dfa053ef2`](https://github.com/migtools/kopia/commit/8d8dfa053ef20f3c5baffa517aa400fa7d957fb5) fix(ci): add test for theme selection (#3157)
  - [`741383266ed7`](https://github.com/migtools/kopia/commit/741383266ed705fea2d99925268195602e0afd6d) fix(deps): have dependabot ignore kopia/htmluibuild updates (#3166)
  - [`79ab20df421c`](https://github.com/migtools/kopia/commit/79ab20df421c55e5bfc0e605c67f4c89b595f1d6) build(deps-dev): bump the kopia-ui-npm-dependencies group (#3167)
  - [`04f4ad7affff`](https://github.com/migtools/kopia/commit/04f4ad7affff95e49e040eed16e6306d506910b0) fix(ci): avoid hung CI jobs while notarizing the kopia app on MacOS  (#3168)
  - [`829a5d6c362f`](https://github.com/migtools/kopia/commit/829a5d6c362f5b279b134d1058e9700f96694c22) fix: upgrade electron-updater from 6.1.1 to 6.1.2 (#3150)
  - [`b30c73ebf49d`](https://github.com/migtools/kopia/commit/b30c73ebf49d9b3b0c11808f7eb0e4894305eba0) fix: upgrade electron-updater from 6.1.2 to 6.1.3 (#3169)
  - [`86e453804b6b`](https://github.com/migtools/kopia/commit/86e453804b6b87e41dddbab69c008329181ea8d1) fix: mac tray icon (#3170)
  - [`908d37d805fd`](https://github.com/migtools/kopia/commit/908d37d805fdf2450e1aae311d1d178f0728991c) build(deps): bump the common-golang-dependencies group with 1 update (#3173)
  - [`e08efd13bffe`](https://github.com/migtools/kopia/commit/e08efd13bffe187036588eed32ca4c96c185f245) chore(ci): fixes for ARM64 runner on AWS (#3179)
  - [`cdbafc86ca20`](https://github.com/migtools/kopia/commit/cdbafc86ca202ff714d8ac34ce83366a3c278d68) feat(cli): new storage config input from file when creating a repo (#2756)
  - [`793ed4d907ae`](https://github.com/migtools/kopia/commit/793ed4d907aebdeee251761c03cc04b29821522d) chore(ci): switched to @electron/notarize (#3175)
  - [`3a50134ae44d`](https://github.com/migtools/kopia/commit/3a50134ae44d2ce2f0f937c1a48f8d08cbfc53c2) build(deps): bump the common-golang-dependencies group with 2 updates (#3186)
  - [`187f9dfc4b92`](https://github.com/migtools/kopia/commit/187f9dfc4b92daebf16aef110f398a7612636aa7) build(deps): bump the kopia-ui-npm-dependencies group (#3188)
  - [`6a4f5d60479f`](https://github.com/migtools/kopia/commit/6a4f5d60479f6e7c22465d2de883d37115a12e71) test(general): add crash consistency test to validate repository consistency when kopia stops abruptly (#3142)
  - [`dfb2dc85a3f6`](https://github.com/migtools/kopia/commit/dfb2dc85a3f649cfe13fbf6a65db54b9b40e4c9e) fix(ui): fixed error counter reported on task level (#3190)
  - [`95e9cadd8b2a`](https://github.com/migtools/kopia/commit/95e9cadd8b2aa4d807164c6cc257a27a31cbb8d0) fix(cli): log cache full when on debug level (#3085)
  - [`fcd4c7497726`](https://github.com/migtools/kopia/commit/fcd4c74977260c9e48225f8a99ba05ef64a3768f) fix(cli): prevent duplicate snapshots when --all and a source path are given (#3067)
  - [`38bb6558e382`](https://github.com/migtools/kopia/commit/38bb6558e382fa8912769549f91a916bdd2b6178) fix(general): change cache full logging frequency & message (#3193)
  - [`2628ad6a4c8f`](https://github.com/migtools/kopia/commit/2628ad6a4c8fd8dee51b8bd0abde5afdbc7163a3) chore(cli): correct typo in blob stats command (#3194)
  - [`25151f77bab5`](https://github.com/migtools/kopia/commit/25151f77bab5b582666bf0e1439e08696575a8ef) Update Dockerfile to install tzdata (#3191)
  - [`c96e97bf2afe`](https://github.com/migtools/kopia/commit/c96e97bf2afec2de1288b1e83d8801b145a58f72) refactor(cli): break down observability.startMetrics() (#3196)
  - [`48fbe7300b49`](https://github.com/migtools/kopia/commit/48fbe7300b49bcc28ab089e4f1bb124a36081079) build(deps): bump github.com/chromedp/chromedp from 0.9.1 to 0.9.2 (#3200)
  - [`36bda1d0157e`](https://github.com/migtools/kopia/commit/36bda1d0157e8235c87b0e95cc9c8c7e4d7f9a9b) build(deps): bump go.uber.org/zap from 1.24.0 to 1.25.0 (#3199)
  - [`799f3a70608f`](https://github.com/migtools/kopia/commit/799f3a70608fb4c4ca216eb798ed5e3609d7bfe7) build(deps): bump the common-golang-dependencies group with 4 updates (#3198)
  - [`04abaccccc99`](https://github.com/migtools/kopia/commit/04abaccccc993381d3ff1877343ec03910587df7) fix(infra): add timeout for make.yml build.Build step (#3202)
  - [`f82404d95497`](https://github.com/migtools/kopia/commit/f82404d954970cac052c8f08b7b0f696ff4f12ee) feat(cli): save observability metric before exiting the process (#3201)
  - [`a4b0d3fdb628`](https://github.com/migtools/kopia/commit/a4b0d3fdb6287fb2e1bf80421123b8622bde3171) docs(site): change wording for storage provider choice (#3206)
  - [`373c19dd12cd`](https://github.com/migtools/kopia/commit/373c19dd12cd110d1f8117cb5dbcfdf7be75d20c) refactor(cli): minor nits for observability flags (#3209)
  - [`6bfb514d91e6`](https://github.com/migtools/kopia/commit/6bfb514d91e6903b043232d58450eeb15d37a0ea) refactor(general): rename cache variable in test (#3211)
  - [`1f480688e1f9`](https://github.com/migtools/kopia/commit/1f480688e1f9c6857e06cd7829679f7f14bfc81f) fix(repository): Storage config blob caching (#3192)
  - [`6d4eb42ea063`](https://github.com/migtools/kopia/commit/6d4eb42ea06302ead79bb2c9080f7d1c203bacbc) build(deps): bump the common-golang-dependencies group with 2 updates (#3221)
  - [`29a8a07c664e`](https://github.com/migtools/kopia/commit/29a8a07c664edf4792eaa39e6b8e2ec8ac457489) build(deps): bump github.com/pkg/sftp from 1.13.5 to 1.13.6 (#3222)
  - [`4791e8b67f0d`](https://github.com/migtools/kopia/commit/4791e8b67f0d1cafdcbf9894aff9f93e1cde997e) feat(providers): support for auth with Azure AD (#3131)
  - [`ae82aa845728`](https://github.com/migtools/kopia/commit/ae82aa845728da5d8c539eeb1f3741365f10d087) test(repository): More precise check for retention in tests (#3220)
  - [`ec0e620099b4`](https://github.com/migtools/kopia/commit/ec0e620099b42f5239c272c6ef2b3cc39cf59e73) feat(providers): improve performance of SFTP uploads (#3235)
  - [`38a851caab93`](https://github.com/migtools/kopia/commit/38a851caab93b57484075574b598549cb89da2dd) docs(site): fix typo "maintence" (#3234)
  - [`ee87e3c05699`](https://github.com/migtools/kopia/commit/ee87e3c05699d8e7e31cce3c6a0671387ed28534) fix(ci): fixed notarization, switched to using API keys (#3236)
  - [`5f0e56c93ed3`](https://github.com/migtools/kopia/commit/5f0e56c93ed3d22bd044024e8781193d320c1fb1) chore(ci): notarization fix (#3237)
  - [`0f68c2797241`](https://github.com/migtools/kopia/commit/0f68c279724113c810149f02d6cce809f11bbe7b) chore(ci): upgraded linter to 1.54.0 (#3239)
  - [`964e05c78bd8`](https://github.com/migtools/kopia/commit/964e05c78bd8ffb3bd71aa57bdc5c8bfb5085f9b) feat(server): add server support for unix domain sockets (#3216)
  - [`c3b3f17ba6dd`](https://github.com/migtools/kopia/commit/c3b3f17ba6dd611d5653e271afc9d8fd81617442) feat(providers): Create IsReadOnly API for blob storage (#3230)
  - [`0d6d6d9bac16`](https://github.com/migtools/kopia/commit/0d6d6d9bac167ee99e1054bc332ba4ac89c2b2a6) refactor(providers): Create default provider that has common functions (#3241)
  - [`06d37e1c6140`](https://github.com/migtools/kopia/commit/06d37e1c6140199e216c78c3495277d276493d6c) fix(repository): skip epoch compaction and advancement on read-only storage (#3225)
  - [`3bd41198ff84`](https://github.com/migtools/kopia/commit/3bd41198ff841bf7e1ef0e8f76a5f79aa39d4e6c) build(deps): bump github.com/google/uuid from 1.3.0 to 1.3.1 (#3243)
  - [`6e2f2fbd4dd8`](https://github.com/migtools/kopia/commit/6e2f2fbd4dd8a1c5406c8534172cb371091b25f5) build(deps): bump the common-golang-dependencies group with 4 updates (#3242)
  - [`2679492712e8`](https://github.com/migtools/kopia/commit/2679492712e8f86599c89b54f89c21eed7e9447d) fix(repository): Disable manifest manager compaction when in read-only mode (#3226)
  - [`ac5040abdb62`](https://github.com/migtools/kopia/commit/ac5040abdb626b65f6005adf8fb7e82194a2402e) Add options struct to test helper (#3244)
  - [`ad2a284af63d`](https://github.com/migtools/kopia/commit/ad2a284af63d1c529095b3dc9dd03bad651885a4) chore(ci): reenable check-locks after the fix was merged upstream (#3245)
  - [`996b31776a1d`](https://github.com/migtools/kopia/commit/996b31776a1d09dd14ae2062373299b010af6b78) feat(repository): allow configuring auto compaction count (#3240)
  - [`486c0ff8e9d0`](https://github.com/migtools/kopia/commit/486c0ff8e9d02b48c71dc26cc0119a9559c60034) fix(general): add checklocks annotation (#3247)
  - [`46b4cab31357`](https://github.com/migtools/kopia/commit/46b4cab31357e08b94b010f2dc59abb45f05d15e) feat(providers): allow other GCS OAuth2.0 credential types (#3064)
  - [`686b99b4ee65`](https://github.com/migtools/kopia/commit/686b99b4ee657ca7a3776b5be420d9e0a9c05c05) chore(ci): add page with workflow status badges for quick reference (#3248)
  - [`7e516b03e646`](https://github.com/migtools/kopia/commit/7e516b03e646c5d4815fc9550355bb4e9650ac74) feat(repository): added hard size limit to the on-disk cache (#3238)
  - [`3bb15f886c93`](https://github.com/migtools/kopia/commit/3bb15f886c93a9532badf6cf2cb3383b981d9eb4) chore(ci): add govulncheck step to lint workflow (#3252)
  - [`93218241a6d3`](https://github.com/migtools/kopia/commit/93218241a6d37c68e688e78235b5094e1fb46056) chore(general): remove unnecessary //nolint directives (#3256)
  - [`15570a85441c`](https://github.com/migtools/kopia/commit/15570a85441c7dd6e09bb3a15b1600a86cd64774) test(general): fixed TestOnNthCompletion test flake, which was 1-5/10000 runs (#3263)
  - [`c62cf87612ba`](https://github.com/migtools/kopia/commit/c62cf87612ba5a47437940d68052e370f0afa921) build(deps-dev): bump the kopia-ui-npm-dependencies group (#3261)
  - [`38bdfb59f20e`](https://github.com/migtools/kopia/commit/38bdfb59f20e6b6999e1881f54ba33986fd5aeb8) feat(server): fixed server logging file & console (#3262)
  - [`5dc264ac6014`](https://github.com/migtools/kopia/commit/5dc264ac601496314867a9d32e222448ebadbda0) feat(repository): apply retention policies server-side (#3249)
  - [`34b8b76eded6`](https://github.com/migtools/kopia/commit/34b8b76eded6410c2f6a3006be73798b8fac4a7a) chore(ci): added exponential back-off to gettool (#3267)
  - [`8728f134f79b`](https://github.com/migtools/kopia/commit/8728f134f79b039fc938c74cd600c1bc048cce54) build(deps): bump github.com/hanwen/go-fuse/v2 from 2.3.0 to 2.4.0 (#3270)
  - [`ce8d79138fe3`](https://github.com/migtools/kopia/commit/ce8d79138fe3a7bde208af02ab41019995187ca9) feat(cli): added '--otlp-trace' flag that replaces Jaeger tracing with OTLP over gRPC (#3264)
  - [`e53868256f0d`](https://github.com/migtools/kopia/commit/e53868256f0d277d1ec5c43244b3aeb7d4aead0d) feat(ui): imported latest UI changes (#3272)
  - [`b27d318bb93a`](https://github.com/migtools/kopia/commit/b27d318bb93a6932c48dedb474f106ccb60d9156) build(deps): bump the common-golang-dependencies group with 4 updates (#3273)
  - [`ac8d7378be47`](https://github.com/migtools/kopia/commit/ac8d7378be47ae38f5f4a6f4570204d0126c402c) build(deps): bump github.com/google/fswalker from 0.3.0 to 0.3.2 (#3268)
  - [`bf4e0346ee47`](https://github.com/migtools/kopia/commit/bf4e0346ee47774777aaf0c1c81e7ddf716a7f1d) build(deps): bump actions/checkout from 3 to 4 (#3271)
  - [`0c31d8a6ee59`](https://github.com/migtools/kopia/commit/0c31d8a6ee5953226eabb1512d3ac7cba0714bbe) chore(ci): add OSSF Scorecard workflow (#3260)
  - [`739f14e89f10`](https://github.com/migtools/kopia/commit/739f14e89f107a65281c5d3b24d383f5ae562fdf) fix(cli): added output to indicate completion of snapshot verification (#3275)
  - [`771c00da9846`](https://github.com/migtools/kopia/commit/771c00da9846353abecb85e76fe49a48fb86fbec) chore(ci): upgrade rclone to 1.63.1 (#3278)
  - [`f26d38d37aa8`](https://github.com/migtools/kopia/commit/f26d38d37aa8b115286630cb7d6fac940d1587a5) chore(ci): upgrade golang to 1.21 (#3277)
  - [`e9fd6e4b5c65`](https://github.com/migtools/kopia/commit/e9fd6e4b5c6552fe095f0ff7f8e44b96e54eaeb2) chore(ci): always use latest patch version of Go (#3280)
  - [`db847ed10dcc`](https://github.com/migtools/kopia/commit/db847ed10dccff4b96dfd4566ff3da38c81740eb) chore(ci): use 'with.go-version-file' in actions/setup-go (#3282)
  - [`d67309885cca`](https://github.com/migtools/kopia/commit/d67309885ccadadff9ddc068c48ad492054d8f28) fix(providers): fixed list/get caching with rclone providers (#3284)
  - [`1201ec95c513`](https://github.com/migtools/kopia/commit/1201ec95c5134cd72fa9646704123ff4f4097fa2) docs(site): Add LVM example for actions (#3286)
  - [`0376c3ad86b3`](https://github.com/migtools/kopia/commit/0376c3ad86b3089c3442975ddbcd1d3b6ae079a3) feat(server): Add socket-activation support (#3283)
  - [`93f5bf2e2c06`](https://github.com/migtools/kopia/commit/93f5bf2e2c063497ddaeb876b95ac69603426e7d) feat(ui): Allow specifying whether local or all snapshots are shown by default in the UI (#3289)
  - [`aae898f3acc7`](https://github.com/migtools/kopia/commit/aae898f3acc7c453d5d4611a6230ffbc177607d6) feat(server): introduced generic scheduler (#3293)
  - [`b9a4c0278d40`](https://github.com/migtools/kopia/commit/b9a4c0278d4083e7d99e68ad046588251e9ed419) chore(ci): switched back to LTS version of Ubuntu for Docker image (#3295)
  - [`f9dc2f3147be`](https://github.com/migtools/kopia/commit/f9dc2f3147becd2da24824995ec5445d0fc12dcb) build(deps): bump actions/checkout from 3.1.0 to 4.0.0 (#3290)
  - [`e8d41f6c0411`](https://github.com/migtools/kopia/commit/e8d41f6c04113b0c4ec7d621d19137be15d4be8a) build(deps): bump github/codeql-action from 2.2.4 to 2.21.5 (#3292)
  - [`1634d16cb6db`](https://github.com/migtools/kopia/commit/1634d16cb6dbfcaf02ae739275e9bd61d1e919a0) build(deps): bump ossf/scorecard-action from 2.1.2 to 2.2.0 (#3291)
  - [`ed4d3d485404`](https://github.com/migtools/kopia/commit/ed4d3d485404ba7ee278cab2128cacca1fdec0b3) chore(deps): use commit id for GH action versions (#3298)
  - [`e3b1c7725e9f`](https://github.com/migtools/kopia/commit/e3b1c7725e9f36def5259bd3fea758d0ef08ab1d) fix(repository): removed useless log (#3299)
  - [`96747da803e3`](https://github.com/migtools/kopia/commit/96747da803e313b2c4f222120e7a846a5c102d7e) feat(server): reduce server refreshes of the repository  (#3265)
  - [`dba8af150e95`](https://github.com/migtools/kopia/commit/dba8af150e95f5e8d5569010d84ad442433af88d) chore(ci): upgraded UI (#3305)
  - [`b088ade8625a`](https://github.com/migtools/kopia/commit/b088ade8625aea9366611d2be6948c36f55e760c) feat(kopiaui): Retain window size and location after close (#3302)
  - [`ba7ac3c5c938`](https://github.com/migtools/kopia/commit/ba7ac3c5c9384a906ed619bf08cdfe97b75d8a6d) fix(kopiaui): fixed opening file browser for mounted directories (#3307)
  - [`7f97191acb3e`](https://github.com/migtools/kopia/commit/7f97191acb3e0522ff65a128a5e9fb7bfb53d92c) fix(ui): changed default tab to Snapshots (#3308)
  - [`460fcbf5e731`](https://github.com/migtools/kopia/commit/460fcbf5e731ae4397914099f23cec86b80d2b10) chore(ci): auto-delete old RPM and DEB packages (#3310)
  - [`315b61467731`](https://github.com/migtools/kopia/commit/315b61467731101af3b756395adca907164cdcf9) fix(ui): fixed dark mode via https://github.com/kopia/htmlui/pull/191 (#3314)
  - [`9a221ce6f689`](https://github.com/migtools/kopia/commit/9a221ce6f689f4c8b6de9dafe85a6c376f2b19ff) feat(cli): Added option to allow running missed snapshots on Kopia start (#3311)
  - [`eb23d2494643`](https://github.com/migtools/kopia/commit/eb23d2494643eb65b9e8368536a8c1ad6c1833c7) fix(kopiaui): Workaround for wrong window bounds in multi display environments (#3315)
  - [`fc75981ed64e`](https://github.com/migtools/kopia/commit/fc75981ed64e51f8c293655d5139c9d514823625) CVE-2025-22869+CVE-2025-22868+CVE-2025-22870
  - [`17d7214fd526`](https://github.com/migtools/kopia/commit/17d7214fd5262027a72341522a3aa5cab908efb7) OADP-5855: fix CVE-2025-30204
  - [`fbbe8d9329e7`](https://github.com/migtools/kopia/commit/fbbe8d9329e7eeaf22ca12547814c0f96a18262c) remove old tests
  - [`8ef38546f566`](https://github.com/migtools/kopia/commit/8ef38546f56640d5118fcb71655a0eaf0880ba32) Fix multiple HIGH/CRITICAL CVEs in Go dependencies
  - [`aea45a970ffc`](https://github.com/migtools/kopia/commit/aea45a970ffccad0297163bbfd535ed806932d64) update otel cves
  - [`16dffe28016f`](https://github.com/migtools/kopia/commit/16dffe28016f9fb43e3e13a58562f348bec2f784) UPSTREAM: <drop>: Updating go modules
  - [`83febd3dd228`](https://github.com/migtools/kopia/commit/83febd3dd228f65432ddcced4327d43c11483811) Merge pull request #33 from oadp-rebasebot/rebase-bot-oadp-1.3

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.3` (2026-07-07)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.3` (2026-07-07)

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.6.2](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.6.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3) | — | ❌ | [1.23.0 (tc 1.23.6)](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/go.mod) | ❌ | ✅ | ✅ | ❌ | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-3) | — | ❌ | ⚠️ N/A | — | ✅ | — | — | — |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3) | [#2275](https://github.com/openshift/oadp-operator/pull/2275) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.3) | [1.23.0 (tc 1.23.6)](https://github.com/openshift/oadp-operator/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/1 | — | [2026-07-07](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/oadp-operator/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3) | — | ❌ | [1.25.11](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | ✅ | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-3) | — | ❌ | ⚠️ N/A | ❌ | ✅ | — | ❌ | ❌ |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | ✅ | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | ✅ | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :package: [kubevirt-velero-plugin](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags): missing `:oadp-1.3`
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/kubevirt-velero-plugin
- :x: no ci-operator config for branch oadp-1.3 in openshift/release
- :x: no images found with tag oadp-1.3 on quay.io; push upstream images

**hypershift-oadp-plugin**
- :x: no rebase config for openshift/hypershift-oadp-plugin on branch oadp-1.3
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/hypershift-oadp-plugin (inferred, no config)
- :warning: go.mod not found on branch

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `926f317d8f75` → `8f01b731a523`
  - [`9123420f1bea`](https://github.com/openshift/velero/commit/9123420f1bead4fbe67d0d54bd339f05a02e6a03) OADP-5859: CVE-2025-30204 (#372)
  - [`ef94930c57e0`](https://github.com/openshift/velero/commit/ef94930c57e05790bee9e1e8f37d8379a482743b) Red Hat Konflux update oadp-velero-oadp-1-3 (#420)
  - [`c56f18a099f5`](https://github.com/openshift/velero/commit/c56f18a099f59da72289894042ec9ad60e1bed51) Red Hat Konflux update oadp-velero-restic-restore-helper-oadp-1-3 (#419)
  - [`6dbe3b040c8e`](https://github.com/openshift/velero/commit/6dbe3b040c8e0873766cbdf930fd4ea50bdf3a77) add velero release to container tags (#426)
  - [`e315e52ebaff`](https://github.com/openshift/velero/commit/e315e52ebaff1efc3f4e33b6ff926d94857bac97) oadp-1.3: Update Konflux references (#428)
  - [`3ea0764a6e0c`](https://github.com/openshift/velero/commit/3ea0764a6e0c9d65d8211defcdc3e7f4485c4445) Red Hat Konflux purge oadp-velero-restic-restore-helper-oadp-1-3
  - [`a4ae327ad87e`](https://github.com/openshift/velero/commit/a4ae327ad87e67f7a3acab3648f2e2f02df95a30) Merge pull request #448 from openshift/konflux-purge-oadp-velero-restic-restore-helper-oadp-1-3
  - [`8389e60bd61b`](https://github.com/openshift/velero/commit/8389e60bd61b458abe6b19a0cab2ba618d076d78) Red Hat Konflux purge oadp-velero-oadp-1-3 (#447)
  - [`f1fed09c7480`](https://github.com/openshift/velero/commit/f1fed09c748080719d968daed11166ee4cf26bef) oadp-1.3: Prepare for ART Konflux builds
  - [`de5c55b86417`](https://github.com/openshift/velero/commit/de5c55b864173720ddf94fd58e1fc9eb4259dcfc) Merge pull request #451 from rayfordj/konflux/1.3/art
  - [`0d14443f4122`](https://github.com/openshift/velero/commit/0d14443f41228aeb3fbf99a4255df68cec617481) Konflux: ART: Add LABEL(s)
  - [`a6f2c0373600`](https://github.com/openshift/velero/commit/a6f2c0373600f8827fe1ad4103ab32638476355b) Merge pull request #453 from rayfordj/konflux/1-3/add-labels
  - [`1307ab9fe3e9`](https://github.com/openshift/velero/commit/1307ab9fe3e9035a3e856c5266be74e93fee5c34) OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update x/crypto, x/net, grpc, logrus
  - [`6aaa6c1421e3`](https://github.com/openshift/velero/commit/6aaa6c1421e3bd83e48193d026fc987f8ddadc58) Merge pull request #497 from kaovilai/oadp-13-cve
  - [`7730d4a6bdae`](https://github.com/openshift/velero/commit/7730d4a6bdae685c6031240433cea6b60588e762) OADP-7568: Fix unit-test CI: update setup-envtest to use new artifact location
  - [`9171f65293f3`](https://github.com/openshift/velero/commit/9171f65293f3aefb9fa74dd37d0dbcc6af35886f) OADP-7568: Update restic submodule to include goimports + vet fixes
  - [`e9e81790f1c7`](https://github.com/openshift/velero/commit/e9e81790f1c7c12adb00f9996192233ebefee08f) OADP-7568: Bump controller-gen to v0.17.0 for Go 1.25 compatibility
  - [`7727dfdc834c`](https://github.com/openshift/velero/commit/7727dfdc834c9e2e05dbdfad655c01cb85947b62) OADP-7568: Drop -coverprofile to fix covdata error on Go 1.25
  - [`e74e72558340`](https://github.com/openshift/velero/commit/e74e7255834051178f4e31e344d8e8d4ee9f9329) OADP-7568: Replace deprecated kubebuilder downloads with setup-envtest
  - [`5d3147538650`](https://github.com/openshift/velero/commit/5d3147538650070664ba31f3d00e41881d216a00) make update-crd
  - [`cc7f070aec04`](https://github.com/openshift/velero/commit/cc7f070aec049fd7c78b8c8134de512b7f481cce) UPSTREAM: <drop>: Update golangci-lint to v2.5.0, migrate config, auto-fix lint
  - [`6c52a12cd8ab`](https://github.com/openshift/velero/commit/6c52a12cd8ab0236aab5a110b1d69d5c9e31a018) UPSTREAM: <drop>: Fix goimports ordering for stdlib context import
  - [`d403eb3771ec`](https://github.com/openshift/velero/commit/d403eb3771ec04f7289fe0ad27088503b448a662) UPSTREAM: <drop>: Exclude restic submodule from goimports/gofmt verification
  - [`2d75065f4068`](https://github.com/openshift/velero/commit/2d75065f40682d67dcb18551e0101fc14ca586a8) Merge pull request #498 from kaovilai/oadp-13-fix-envtest
  - [`866183b1157b`](https://github.com/openshift/velero/commit/866183b1157bf3bfea90701f78c61ac6464bbbfb) Bump dependencies to fix CVEs
  - [`b08e19abe5ec`](https://github.com/openshift/velero/commit/b08e19abe5ec3ffa95a6d27a774a935808398d5c) Merge pull request #523 from weshayutin/oadp1310cve
  - [`0d1ebb86fc1c`](https://github.com/openshift/velero/commit/0d1ebb86fc1c3d656f2f662c3c11347af68b9e47) Add joeavaikath to OWNERS
  - [`21733ac177a2`](https://github.com/openshift/velero/commit/21733ac177a2ca6742062f5f9b7312b7a39eb13f) Merge pull request #530 from Joeavaikath/owners-add-joeavaikath-oadp-1.3
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3
  - [`0828261ce1d4`](https://github.com/openshift/velero/commit/0828261ce1d44e48f7988e714ff5ef81ad72c9f4) UPSTREAM: <carry>: Fix ApplyRetentionPolicy mock return type
  - [`c77a5530ddc9`](https://github.com/openshift/velero/commit/c77a5530ddc93a51682e52543ea82f193efebd71) UPSTREAM: <carry>: Update kopia dependency to migtools/kopia 1.3
  - [`8f01b731a523`](https://github.com/openshift/velero/commit/8f01b731a5239aaf14b1efd92ba5900e740fbacc) Merge pull request #538 from kaovilai/kopiaCompatBump

**velero-plugin-for-aws**
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-aws

**velero-plugin-for-legacy-aws**
- :package: [velero-plugin-for-legacy-aws](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags): missing `:oadp-1.3`
- :x: no rebase config for openshift/velero-plugin-for-legacy-aws on branch oadp-1.3
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-legacy-aws (inferred, no config)
- :warning: go.mod not found on branch
- :x: no ci-operator config for branch oadp-1.3 in openshift/release
- :x: no images found with tag oadp-1.3 on quay.io; push upstream images
- :x: no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.3/images
- :warning: not in image-references; add entry to https://github.com/openshift/oadp-operator/blob/oadp-1.3/bundle/image-references

**velero-plugin-for-microsoft-azure**
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-microsoft-azure

**velero-plugin-for-gcp**
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-gcp

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-3) | — | ❌ | ⚠️ N/A | ❌ | ✅ | — | ❌ | ❌ |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3) | [#425](https://github.com/openshift/openshift-velero-plugin/pull/425) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.3) | [1.23.0 (tc 1.23.6)](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-07-07](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |

**oadp-non-admin**
- :package: [oadp-non-admin](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags): missing `:oadp-1.3`
- :x: no rebase config for migtools/oadp-non-admin on branch oadp-1.3
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/oadp-non-admin (inferred, no config)
- :warning: go.mod not found on branch
- :x: no ci-operator config for branch oadp-1.3 in openshift/release
- :x: no images found with tag oadp-1.3 on quay.io; push upstream images
- :x: no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.3/images
- :warning: not in image-references; add entry to https://github.com/openshift/oadp-operator/blob/oadp-1.3/bundle/image-references

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `2a19a7bf1ac3` → `8f01b731a523`
  - [`343e54f1b85b`](https://github.com/openshift/velero/commit/343e54f1b85bbe05879131d7706b568e8f3fc35f) Add 'orLabelSelector' for backup, restore command
  - [`bc4dc6c0c8fa`](https://github.com/openshift/velero/commit/bc4dc6c0c8fae715c8be333ac61f40a03653f966) Rename the changelog
  - [`a097094bcf56`](https://github.com/openshift/velero/commit/a097094bcf568422e63989e4e1d966188418f88b) Merge pull request #6881 from ywk253100/230927_cherry_pick
  - [`edefe7a63ba3`](https://github.com/openshift/velero/commit/edefe7a63ba315301f41600c7007c0f0aef63b9d) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`e4c2b2b157b0`](https://github.com/openshift/velero/commit/e4c2b2b157b087758fa4849d4133462177df50b5) Merge pull request #6886 from Lyndon-Li/release-1.12
  - [`27a89df34dbf`](https://github.com/openshift/velero/commit/27a89df34dbf0a9a0f86c96147a9050f8c7f4aca) code clean for repository (#6768)
  - [`2cd15f1e4b31`](https://github.com/openshift/velero/commit/2cd15f1e4b31261166c297fab6238a0569751b46) Merge pull request #6892 from reasonerjt/cp-6768-1.12
  - [`83f892d81f9d`](https://github.com/openshift/velero/commit/83f892d81f9d6e01c72f2cde0554bd879d63c9fc) Add go clean in Dockerfile and action. (#6896)
  - [`610307355144`](https://github.com/openshift/velero/commit/61030735514411d911218d4a413dca4719e004d5) Fix some wrong logs and code clean.
  - [`9d5dd8e09d35`](https://github.com/openshift/velero/commit/9d5dd8e09d358103ea2bc211b16dcf34009118fc) Merge pull request #6899 from sseago/pvb-start-logs
  - [`2f92f78be513`](https://github.com/openshift/velero/commit/2f92f78be513e11b4ad18e4f6cc927bcd064718b) Handle 1.27 k8s job label changes
  - [`3a410c9f0456`](https://github.com/openshift/velero/commit/3a410c9f04569b2987a3dbf87f56170d43c528b7) changelog
  - [`aba64ba15136`](https://github.com/openshift/velero/commit/aba64ba15136495c5a80b6122b59c7a76111c8c6) Remove legacy label version check, to be added back when version is known
  - [`554403df5c6a`](https://github.com/openshift/velero/commit/554403df5c6ac45e09a78eca7e98c4ed6e8a6450) Merge pull request #6713 from kaovilai/jobs-label-k8s1.27-velero1.12
  - [`c415fd4bcc99`](https://github.com/openshift/velero/commit/c415fd4bcc99051235498868107881436417b6d2) Add support for block volumes (#6680) (#6897)
  - [`0eaf14ed1992`](https://github.com/openshift/velero/commit/0eaf14ed1992432cca553c54ad98857fbcba091d) Code clean for backup cmd client. (#6750)
  - [`175047baa996`](https://github.com/openshift/velero/commit/175047baa9966930151a004b0a80f8c2c37b1f2e) Merge pull request #6912 from blackpiglet/6750_cherry_pick
  - [`432a5fe56654`](https://github.com/openshift/velero/commit/432a5fe56654845273b0b2c56503e850534ced70) [Cherry-pick v1.12]Keep the logs info ns/name is the same with other modules.
  - [`52878de077f5`](https://github.com/openshift/velero/commit/52878de077f508accb5134cfc59af71cbcbfbcc8) Merge branch 'release-1.12' into target-v1.12.1
  - [`a789976a0358`](https://github.com/openshift/velero/commit/a789976a0358d5553fdbbf6c161bdddc908b4cca) Merge pull request #6925 from qiuming-best/target-v1.12.1
  - [`b99a59480dff`](https://github.com/openshift/velero/commit/b99a59480dff2294fa5fda93d93ced699a11dc7e) Replace the base image with paketobuildpacks image
  - [`17b495fcfd3e`](https://github.com/openshift/velero/commit/17b495fcfd3ed78a58737ffc4ed555410efca16f) Merge pull request #6934 from ywk253100/231010_image
  - [`877592194b76`](https://github.com/openshift/velero/commit/877592194b76ddfd472cde71e56f434fd73a8eb4) issue 6734: spread backup pod evenly
  - [`15dd67e203a8`](https://github.com/openshift/velero/commit/15dd67e203a8f1fbbba7fd17c3c18e6e237ce301) Merge pull request #6935 from Lyndon-Li/release-1.12
  - [`d93cc9094a87`](https://github.com/openshift/velero/commit/d93cc9094a87435fb2a4ec064d483aee65558989) Add doc links for new features to release note
  - [`e53cfdf85e0b`](https://github.com/openshift/velero/commit/e53cfdf85e0b998b63334ecad470e7a342c9bd56) Merge pull request #6887 from allenxu404/release-1.12
  - [`8bf98e88954e`](https://github.com/openshift/velero/commit/8bf98e88954e2a9f58c813b758925610d851c4dd) fix issue 6647
  - [`c1ace314662e`](https://github.com/openshift/velero/commit/c1ace314662ea0a25c6751b9fe035b2087703423) Merge pull request #6940 from Lyndon-Li/release-1.12
  - [`a3cb39d62ed0`](https://github.com/openshift/velero/commit/a3cb39d62ed00de10404bcb622a4c68efed7972d) Perf improvements for existing resource restore
  - [`d92a05179583`](https://github.com/openshift/velero/commit/d92a051795837c038088ae821490833b19400581) Merge pull request #6948 from sseago/restore-get-perf1.12
  - [`af9697814e9b`](https://github.com/openshift/velero/commit/af9697814e9bd0679039516ca2dbc6a87bfecf28) Fix CVE-2023-39325.
  - [`b498847b5bd8`](https://github.com/openshift/velero/commit/b498847b5bd8558dac8523857f59b99d0deabb55) Merge pull request #6951 from blackpiglet/fix_CVE-2023-39325
  - [`457fcc689366`](https://github.com/openshift/velero/commit/457fcc689366276c20c282f26c825115035ade1a) issue #6807: Retry failed create when using generateName
  - [`ef1b9816b279`](https://github.com/openshift/velero/commit/ef1b9816b279730ada3eac337c3271bc28accb6b) Merge pull request #6943 from sseago/retry-generateName1.12
  - [`7a909d8ff562`](https://github.com/openshift/velero/commit/7a909d8ff56206c5e2b4ad40e85b807dc7bdb20e) Import auth provider plugins
  - [`6bf705fd2539`](https://github.com/openshift/velero/commit/6bf705fd2539d2ab2c48881946db17b225dc0bef) Merge pull request #6970 from ywk253100/231018_auth
  - [`468017d7db3a`](https://github.com/openshift/velero/commit/468017d7db3aa2d1aa21ca5282213a9bd333d40a) Add v1.12.1 changelog
  - [`353ff55e4278`](https://github.com/openshift/velero/commit/353ff55e427840fb785442809af9e3510d9e4fe7) Merge pull request #6984 from allenxu404/release-1.12
  - [`3034cdb44818`](https://github.com/openshift/velero/commit/3034cdb44818f0c0dedd59fd99326ca6f303ac26) Make Windows build skip BlockMode code.
  - [`905cd43140cb`](https://github.com/openshift/velero/commit/905cd43140cbdbdbcf953feabe7cfcd5dd6da78e) Merge pull request #6986 from blackpiglet/support_windows_build
  - [`10744ec5160e`](https://github.com/openshift/velero/commit/10744ec5160e2eeea1511178c88aeb5163c675e5) udmrepo use region specified in BSL when s3URL is empty
  - [`bbc979031658`](https://github.com/openshift/velero/commit/bbc9790316583377a9abce27e077c4d114697199) Merge pull request #6991 from Lyndon-Li/release-1.12
  - [`226237bab4fb`](https://github.com/openshift/velero/commit/226237bab4fb02e069140bc6ac5e50630eff63c6) Change v1.12.1 changelog
  - [`5c4fdfe14735`](https://github.com/openshift/velero/commit/5c4fdfe147357ec7b908339f4516cd96d6b97c61) Merge pull request #6993 from allenxu404/release-1.12
  - [`72b5e7aad6b8`](https://github.com/openshift/velero/commit/72b5e7aad6b8d5db2a2baf1fac349f9465ff9478) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`32deef7ae314`](https://github.com/openshift/velero/commit/32deef7ae31471e3f56df4e8d9d6e8bf8a3b1d04) Merge pull request #6997 from kaovilai/kopias3profilecred-1.12
  - [`1c462d5f6dbf`](https://github.com/openshift/velero/commit/1c462d5f6dbf0a2f2ce8370bbbbcff81d7e177ae) Update testbed matrix for v1.12.1
  - [`0be6ad3a06b5`](https://github.com/openshift/velero/commit/0be6ad3a06b5fe0067044bc2bd9818a92295b49c) Merge pull request #7019 from danfengliu/update-testbed-matrix-1.12.1
  - [`bb6c1f60ea01`](https://github.com/openshift/velero/commit/bb6c1f60ea01aff10d02ecd37bd6177791690572) CVE-2023-44487 gRPC-Go HTTP/2 Rapid Reset vulnerability
  - [`17ad48780347`](https://github.com/openshift/velero/commit/17ad48780347b83c0c053d73858a3870e434a2a0) Merge pull request #7020 from kaovilai/CVE-2023-44487-gRPC-Go-release-1.12
  - [`f1fcec35142c`](https://github.com/openshift/velero/commit/f1fcec35142cd8cb1574242669051b8c944602c0) Fix issue 6913
  - [`7b76047596af`](https://github.com/openshift/velero/commit/7b76047596af4936678e47b0698676f54ce97419) Make configmapref check case insensitive (#6804) (#7023)
  - [`36ad5dafa949`](https://github.com/openshift/velero/commit/36ad5dafa949c05f2775bff83e1f318e44beeb7d) Merge branch 'release-1.12' into cp-fix-ducr-cancel
  - [`dc525aa04543`](https://github.com/openshift/velero/commit/dc525aa045437edf841b8369729672e937562bba) Merge pull request #7025 from shubham-pampattiwar/cp-fix-ducr-cancel
  - [`dd825ef8bb5c`](https://github.com/openshift/velero/commit/dd825ef8bb5ce777815c20713581c3b6e5996701) Read information from the credential specified by BSL
  - [`482ec13d38e7`](https://github.com/openshift/velero/commit/482ec13d38e734eb721864bc8892841c89d34a55) Merge pull request #7033 from ywk253100/231030_azure
  - [`7e35fd32612f`](https://github.com/openshift/velero/commit/7e35fd32612f11beabfbaa39cbdffd83bdcaa9f7) restore: Use warning when Create IsAlreadyExist and Get error (#7004)
  - [`1264c438c163`](https://github.com/openshift/velero/commit/1264c438c16306f9cd99143c2188d95359bb4ca5) Merge pull request #7054 from kaovilai/warnOnCreateAlreadyExistsGetError-release-1.12
  - [`bb4f9094fd92`](https://github.com/openshift/velero/commit/bb4f9094fd92fc93d2feb36709fd2aed07273571) issue 7027: backup exposer -- don't assume first volume as the backup volume
  - [`a674a1eaff14`](https://github.com/openshift/velero/commit/a674a1eaff1414547148bad4cf55ca54da57f2c8) Merge pull request #7060 from Lyndon-Li/release-1.12
  - [`6438fc9a694a`](https://github.com/openshift/velero/commit/6438fc9a694a9e03bac2cb6c2075aa29e1301476) Truncate the credential file to avoid the change of secret content messing it up
  - [`dd9de76381a9`](https://github.com/openshift/velero/commit/dd9de76381a9fe7b552599f454690296f8929347) add description markers for dataupload and datadownload CRDs (#7028)
  - [`88732e9b510d`](https://github.com/openshift/velero/commit/88732e9b510d5c6c4c02387c3b1b04a1290f261c) Merge branch 'release-1.12' into add-desc-markers-1.12-rel
  - [`d1399225da59`](https://github.com/openshift/velero/commit/d1399225da594bf055891a326269c0554b8b47a0) Merge pull request #7058 from ywk253100/231106_file
  - [`5923046471a1`](https://github.com/openshift/velero/commit/5923046471a1b3e9e3ac011cae70c0da023fe614) Add DataUpload Result and CSI VolumeSnapshot check for restore PV.
  - [`86e34eec2828`](https://github.com/openshift/velero/commit/86e34eec2828ff326c31d5852b69276ff76ecf84) Merge pull request #7087 from blackpiglet/cherry_pick_7061_to_1.12
  - [`84d8bbda247a`](https://github.com/openshift/velero/commit/84d8bbda247a7c7841ca74a1b2911fceeeed00da) issue 7094: fallback to full backup if previous snapshot is not found
  - [`32a8bbb9ace1`](https://github.com/openshift/velero/commit/32a8bbb9ace1ccb26e94c337f5099e5f0d5529a7) Merge pull request #7097 from Lyndon-Li/release-1.12
  - [`06e3773b22e6`](https://github.com/openshift/velero/commit/06e3773b22e6f5cfe72091c7fe8678e49827bdd5) Fix node-agent missing metrics-addr parms to define the server start.
  - [`f1c93bd6c47a`](https://github.com/openshift/velero/commit/f1c93bd6c47a6284310b8427edcab7ceadc81053) Merge pull request #7098 from allenxu404/release-1.12
  - [`d7b4b0a77023`](https://github.com/openshift/velero/commit/d7b4b0a770230473bdb84495369a83229494c042) Merge pull request #6917 from 27149chen/rm-improvement
  - [`de55794381cb`](https://github.com/openshift/velero/commit/de55794381cb82ef47f68fe2a057652759f4a4ad) update changelog
  - [`0531dbb1a226`](https://github.com/openshift/velero/commit/0531dbb1a226aca974c9794fb5bc1b3aace77d5a) Merge branch 'release-1.12' into cherry-pick-6917
  - [`f92cdb1f7641`](https://github.com/openshift/velero/commit/f92cdb1f76410e6edf2bc07797e8074518859922) Bump up Velero base image to latest patch release
  - [`a036e8d463dc`](https://github.com/openshift/velero/commit/a036e8d463dcf644ebaf43c23a17c77539993d3c) Merge pull request #7110 from allenxu404/release-1.12
  - [`25fc2f4d6e8b`](https://github.com/openshift/velero/commit/25fc2f4d6e8bdc2fc11f862ada34108685816635) Issue 7068: add a finalizer to protect retained VSC
  - [`b2d3fa0bec8f`](https://github.com/openshift/velero/commit/b2d3fa0bec8f43c2287fe45730b269b865c4ddbe) Merge branch 'release-1.12' into cherry-pick-6917
  - [`3325a0cd1b89`](https://github.com/openshift/velero/commit/3325a0cd1b89d75e8831231482327ac94d50f8d1) Merge pull request #7114 from Lyndon-Li/release-1.12
  - [`5c44ed49a562`](https://github.com/openshift/velero/commit/5c44ed49a562184866e8f47f9341134bbf3757ae) Merge branch 'release-1.12' into cherry-pick-6917
  - [`c042d477ab1c`](https://github.com/openshift/velero/commit/c042d477ab1c1812b502b3ab5b93bfd285b6204e) Merge pull request #7049 from 27149chen/cherry-pick-6917
  - [`65939c920e11`](https://github.com/openshift/velero/commit/65939c920e119ed3614737465e6a6ab03c136308) Add PatchResource unit test for backup status
  - [`453bd93c909d`](https://github.com/openshift/velero/commit/453bd93c909dfde78cd0581c810723addbd76665) refactor backup snapshot status updates into UpdateBackupSnapshotsStatus() and run in backup_finalizer_controller
  - [`df7274590901`](https://github.com/openshift/velero/commit/df7274590901a819983bf6f911606da19eb6608a) skip this if SnapshotMoveData
  - [`fc44f3b8f03b`](https://github.com/openshift/velero/commit/fc44f3b8f03bd5e1180b68cef905ae29b35a3668) remove waiting during finalize
  - [`2d6578635dcf`](https://github.com/openshift/velero/commit/2d6578635dcf9e8126190687a5a88498226b56ba) CSIFeatureFlag enable check
  - [`ea25b8a79308`](https://github.com/openshift/velero/commit/ea25b8a79308307d08de7f530189875c093f23f0) update changelog to reflect removed waits
  - [`ccfbcc545507`](https://github.com/openshift/velero/commit/ccfbcc5455070cdc49f25fe5ac4eb5560245223c) `make update`
  - [`c8fd9d4d62dd`](https://github.com/openshift/velero/commit/c8fd9d4d62ddc7861303ae9dd7e452acde4ab430) revert test changes
  - [`7c051514fda8`](https://github.com/openshift/velero/commit/7c051514fda8dc40dd0a3fe8e5ae54c9367055d5) Merge pull request #7111 from kaovilai/backup-patch-status-unittest-release-1.12
  - [`5abd318b2c93`](https://github.com/openshift/velero/commit/5abd318b2c93622cdb21e00bf1c1219afd78554a) Add v1.12.2 changelog
  - [`b68486221d76`](https://github.com/openshift/velero/commit/b68486221d76e5245b1432b3a3ca8a78ec2aabe5) Merge pull request #7126 from allenxu404/release-1.12
  - [`06d12dec4030`](https://github.com/openshift/velero/commit/06d12dec4030703cb46b2699ca434cdabd9edbb0) RM support for Escaped bool, float, null (#7118) (#7131)
  - [`5e71b3899360`](https://github.com/openshift/velero/commit/5e71b3899360b173d7d4f78a09add49e72b8349e) issue 7189: generic restore - don't assume the first volume as the restore volume
  - [`a80981524b77`](https://github.com/openshift/velero/commit/a80981524b77012b653e1a615584226f3ea50f4d) Merge pull request #7203 from Lyndon-Li/release-1.12
  - [`ecb8e80f30ac`](https://github.com/openshift/velero/commit/ecb8e80f30acec36dfd1a05823572473f0500c2b) Fix issue #7163.
  - [`ee7b60f7238d`](https://github.com/openshift/velero/commit/ee7b60f7238df454b740ee6981e464f97e6bba38) Merge pull request #7202 from blackpiglet/7163_fix_release_1.12
  - [`33e3c9589b7d`](https://github.com/openshift/velero/commit/33e3c9589b7dceb9ba8fcdc028d69c9f912b2a2f) issue 7244: delete incomplete snapshot automatically for kopia uploader
  - [`5ff8a4f2a36e`](https://github.com/openshift/velero/commit/5ff8a4f2a36e7adce2374bbe7c649e463f63bc77) Issue 7244: delete incomplete snapshot automatically for kopia uploader
  - [`568e5bf04ae0`](https://github.com/openshift/velero/commit/568e5bf04ae0bc14f317fa6a8924216ed92003bf) Merge pull request #7247 from Lyndon-Li/release-1.12
  - [`c3b5b1fadd95`](https://github.com/openshift/velero/commit/c3b5b1fadd95d44546a48a8792a4e80ec244b2ef) Don't fail backup/restore on velero server restart in PhaseWaitingForPluginOperation
  - [`6ff9dfab3338`](https://github.com/openshift/velero/commit/6ff9dfab333869f973060d79adbde97e445ee145) Node agent restart enhancement
  - [`dd2553916eb8`](https://github.com/openshift/velero/commit/dd2553916eb8aa7816c74d38eac39d945ba0c48b) Merge pull request #7266 from qiuming-best/data-mover-recoverability
  - [`1da7f30fba2d`](https://github.com/openshift/velero/commit/1da7f30fba2d2db97ee7d88c5ea797f55a744bf1) Merge branch 'release-1.12' into node-agent-recoverability
  - [`09ff5af20838`](https://github.com/openshift/velero/commit/09ff5af20838b584c83454ddd4daa9111f7ca4f8) Merge pull request #7267 from qiuming-best/node-agent-recoverability
  - [`9a093a7b75a4`](https://github.com/openshift/velero/commit/9a093a7b75a4ef1f2e8b66184cc763a5739ac4ad) Fix intermediate pv delete for data mover
  - [`106e802f1e09`](https://github.com/openshift/velero/commit/106e802f1e09513a7baf25bb1032a029ae2b905d) Merge pull request #7273 from qiuming-best/cp-intermediate-pv-delete
  - [`0722927df25b`](https://github.com/openshift/velero/commit/0722927df25b20dd1bf7860cd09aa0b32efd339a) isue 6928: remove snapshot deletion timeout for PVB
  - [`cf7074f94304`](https://github.com/openshift/velero/commit/cf7074f9430473132c582eb2737a3ecc7e75230e) Merge pull request #7283 from Lyndon-Li/release-1.12
  - [`03bad256b0e5`](https://github.com/openshift/velero/commit/03bad256b0e5646f50352ca2a860e99361c1c6eb) Add v1.12.3 changelog
  - [`5a178b88d1b5`](https://github.com/openshift/velero/commit/5a178b88d1b5c65b288965d1d55f8f346d544851) Merge branch 'release-1.12' into release-1.12
  - [`4d544ac3bbc3`](https://github.com/openshift/velero/commit/4d544ac3bbc39fbaaa30bded6c21ca7b8c17afe8) Merge pull request #7289 from allenxu404/release-1.12
  - [`805ec1d3a6b0`](https://github.com/openshift/velero/commit/805ec1d3a6b02aadfe8e9a08213f3f2a249b25af) Modify changelog for v1.12.3
  - [`684f71306e9c`](https://github.com/openshift/velero/commit/684f71306e9c2fda204a16cb012dc209523cfae1) Merge pull request #7299 from allenxu404/release-1.12
  - [`ce00387ccf85`](https://github.com/openshift/velero/commit/ce00387ccf85f985181c1887efec82f49cba0b5d) Add sleep to avoid AWS snapshot throttle issue
  - [`165cd5e90877`](https://github.com/openshift/velero/commit/165cd5e9087773fc34bf36ac806107121de182b3) Merge pull request #7280 from danfengliu/fix-backup-deletion-snapshot-throttle-issue
  - [`6886ff66439f`](https://github.com/openshift/velero/commit/6886ff66439f22dbb5474ccf3c92d88467f9e762) Merge branch 'release-1.12' into add-desc-markers-1.12-rel
  - [`c3aecbb761ae`](https://github.com/openshift/velero/commit/c3aecbb761aefc1904a50b54e61465bab6f9187d) Merge pull request #7042 from shubham-pampattiwar/add-desc-markers-1.12-rel
  - [`85189a0dc670`](https://github.com/openshift/velero/commit/85189a0dc6708f336163873781ede50276f13350) Create informer per resources to avoid huge memory consumption
  - [`50a12217e451`](https://github.com/openshift/velero/commit/50a12217e451872693e23a7eae198d22b988b0bb) Merge pull request #7327 from ywk253100/240118_informer_1.12
  - [`1cc6f743418c`](https://github.com/openshift/velero/commit/1cc6f743418c2b4959f7c0838ba6afedd69fb597) Make "disable-informer-cache" option false(enabled) by default to keep it consistent with the help message
  - [`cd9b5ed37b75`](https://github.com/openshift/velero/commit/cd9b5ed37b75773117e752515815cc4f2d842683) Merge pull request #7298 from ywk253100/240110_informer_cache
  - [`509ceaafbfbf`](https://github.com/openshift/velero/commit/509ceaafbfbf1b62b3693094759a2efca1306e8e) Specify the Kind explicitly in the API resource
  - [`bd0ea3a648eb`](https://github.com/openshift/velero/commit/bd0ea3a648eb821ca5c1b13126809435e3bce5db) Do not attempt restore resource with no available GVK in cluster (#7322)
  - [`21667a14b482`](https://github.com/openshift/velero/commit/21667a14b48280005742fd9887a8b4825c56f981) Merge pull request #7337 from ywk253100/240122_cherrypick_1.12
  - [`7295609bd6b9`](https://github.com/openshift/velero/commit/7295609bd6b9dc11642a9e543001ecd792ca7105) Log the error got from the discovery helper
  - [`3c379edcd005`](https://github.com/openshift/velero/commit/3c379edcd00531be982157c32377215832763216) Merge pull request #7341 from ywk253100/240122_log_error_1.12
  - [`4d1c20bbab01`](https://github.com/openshift/velero/commit/4d1c20bbab0153382d87c5b972999c19374451fe) Check whether the API resource exists before creating the informer cache
  - [`5f3240396865`](https://github.com/openshift/velero/commit/5f3240396865e2535993eb1c92790ef760340b1b) Merge pull request #7350 from ywk253100/240124_informer_1.12
  - [`e0b437e2e1fa`](https://github.com/openshift/velero/commit/e0b437e2e1fae065cfc6d175b3b299d393efa619) BackupRepositories associated with a BSL are invalidated when BSL is (re-)created. (#7380)
  - [`341d8006afa8`](https://github.com/openshift/velero/commit/341d8006afa82df92dc471724b4bb6518a562ef9) Merge pull request #7397 from kaovilai/restic-recreate-repo-vel1.12
  - [`9e35ecd47a2a`](https://github.com/openshift/velero/commit/9e35ecd47a2a0aa5e3f4a70dd6696998b90d51b3) Bump the Restic's gRPC version in go.mod to fix CVEs.
  - [`d71b298ceb65`](https://github.com/openshift/velero/commit/d71b298ceb651e3ab76a61c75be4d0ded6aeb3ae) Merge pull request #7454 from blackpiglet/bump_grpc_for_restic_in_release-1.12
  - [`a3bb4d294715`](https://github.com/openshift/velero/commit/a3bb4d294715042fa77f557694ed3536bf643fcc) Add changelogs for v1.12.4
  - [`5b07cbb97f0c`](https://github.com/openshift/velero/commit/5b07cbb97f0c9b47868b44d21d1d3acb4276423c) Modify the label used by the restore CLI to filter the PVR.
  - [`dcdc32f16fc6`](https://github.com/openshift/velero/commit/dcdc32f16fc6df9cfa9223eafe5ef229f08de758) Merge branch 'release-1.12' into 7464_fix_release_1.12
  - [`dd5f74d53e7c`](https://github.com/openshift/velero/commit/dd5f74d53e7cf72b262d5f7f611d30d4486ea2dc) Merge pull request #7469 from blackpiglet/7464_fix_release_1.12
  - [`26ca08b1f5bc`](https://github.com/openshift/velero/commit/26ca08b1f5bc60164f3a3ca9d5daecbc989652b0) Merge branch 'vmware-tanzu:release-1.12' into release-1.12
  - [`7d8417b2c587`](https://github.com/openshift/velero/commit/7d8417b2c58792422ed6dd4b4c0cf3848b0beb56) Merge pull request #7466 from allenxu404/release-1.12
  - [`78d4c831686b`](https://github.com/openshift/velero/commit/78d4c831686b1735d1d9dcd28d38683759501f2b) fix backup_controller when credentials to volume snapshot location show error.
  - [`0a67811b8951`](https://github.com/openshift/velero/commit/0a67811b895150b2fefc8ae970f71c8d8d4e7874) add changelog
  - [`77e28f45dcb8`](https://github.com/openshift/velero/commit/77e28f45dcb80742c946e31c7c65362491bfb02f) Dockerfile.ubi/travis local files
  - [`839969b5b033`](https://github.com/openshift/velero/commit/839969b5b033c7fb17f2f133010c004f1750be01) Add BZ + Publish automation to repo (#82)
  - [`0f58fe99ebc3`](https://github.com/openshift/velero/commit/0f58fe99ebc336906cfde81223bede509d84a794) remove dependabot config from fork
  - [`43674f8660d7`](https://github.com/openshift/velero/commit/43674f8660d75f0b2b676db7e32d1caab3069add) Create Makefile.prow
  - [`9d21c9aaa297`](https://github.com/openshift/velero/commit/9d21c9aaa2971c3a77cb9cc85d9b39eaf1b24eef) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`18fb23bbd72f`](https://github.com/openshift/velero/commit/18fb23bbd72f0d516ea0d2a2a5841ab35cc2d55f) build velero-helper binary for datamover pod
  - [`20d5f51f79ef`](https://github.com/openshift/velero/commit/20d5f51f79ef1f350dfff6887f8107269a60d93d) OADP-2989 Fix CVE-2023-45142 otelhttp
  - [`18fadb3e6e15`](https://github.com/openshift/velero/commit/18fadb3e6e1522b2b797caaf51433cbeae47faec) oadp-1.3 version/branch changes
  - [`463f46035b12`](https://github.com/openshift/velero/commit/463f46035b120f2559a09c11eac7b0883fe9e9ee) update version string for velero 1.12.3 (#307)
  - [`1f8e2588a6fe`](https://github.com/openshift/velero/commit/1f8e2588a6feef1a06724eb3d301993ca76da647) Update to ubi9 builder and base images (#308)
  - [`9773390dc246`](https://github.com/openshift/velero/commit/9773390dc2460fff5b7f8fdad864f4231a980080) update version string for velero 1.12.4
  - [`8c404681b283`](https://github.com/openshift/velero/commit/8c404681b283c18e2e2c182ace2e1fd244f182cd) [oadp-1.3] OADP-3654: fix CVE CVE-2024-24786 (#313)
  - [`e32cf0046cbb`](https://github.com/openshift/velero/commit/e32cf0046cbbbe1d609d6f20671da7ee5eb17d7f) Makefile.prow: envtest (#320)
  - [`4b5cf0787f9d`](https://github.com/openshift/velero/commit/4b5cf0787f9d9601e106b138f667402040e72405) oadp-1.3: OADP-4265 Mark InProgress backup/restore as failed upon requeuing (#315)
  - [`e703a2b9627f`](https://github.com/openshift/velero/commit/e703a2b9627f1164e656564b536d0a4c0fc1733f) oadp-1.3: OADP-4265: Reconcile To Fail: Add backup/restore trackers (#324)
  - [`c1d104b76822`](https://github.com/openshift/velero/commit/c1d104b7682255170b00f47bdd97b5d893b89a0e) Use goimports prior to v1.22.0 bump. (#352)
  - [`d9b36849eabd`](https://github.com/openshift/velero/commit/d9b36849eabd58df67a75bbbf20299d7acd616cc) [oadp-1.3] Downstream only: Rework of Makefile and incusion of lint (#346)
  - [`e87df89aab9b`](https://github.com/openshift/velero/commit/e87df89aab9b0eccd39815b1b97783e4bb5b03b5) Remove mutiple single quotes from Velero backup.status.validationErrors field (#351)
  - [`1f897abf42d9`](https://github.com/openshift/velero/commit/1f897abf42d9f5be229682d68e540934293a2c51) Add Backup warning for inclusion of NS managed by ArgoCD (#354)
  - [`42944e9be912`](https://github.com/openshift/velero/commit/42944e9be912b69fd4c92329daf66ac082f19244) Fix OADP-5111: Backups partially fails when backing up all namespaces (#355)
  - [`920e24715dd8`](https://github.com/openshift/velero/commit/920e24715dd8058f608570c4be0f12a583c0fc27) CVE-2025-22869+CVE-2025-22868+CVE-2025-22870 (#366)
  - [`f26ecdb8814c`](https://github.com/openshift/velero/commit/f26ecdb8814c8d9527252ec92da01e8ecf2003c8) DS Owners (#365)
  - [`926f317d8f75`](https://github.com/openshift/velero/commit/926f317d8f7555037225443f0a0b3f0bba78210d) oadp-1.3: Additional go1.23 updates, controller-gen to v0.14.0 (#371)
  - [`9123420f1bea`](https://github.com/openshift/velero/commit/9123420f1bead4fbe67d0d54bd339f05a02e6a03) OADP-5859: CVE-2025-30204 (#372)
  - [`ef94930c57e0`](https://github.com/openshift/velero/commit/ef94930c57e05790bee9e1e8f37d8379a482743b) Red Hat Konflux update oadp-velero-oadp-1-3 (#420)
  - [`c56f18a099f5`](https://github.com/openshift/velero/commit/c56f18a099f59da72289894042ec9ad60e1bed51) Red Hat Konflux update oadp-velero-restic-restore-helper-oadp-1-3 (#419)
  - [`6dbe3b040c8e`](https://github.com/openshift/velero/commit/6dbe3b040c8e0873766cbdf930fd4ea50bdf3a77) add velero release to container tags (#426)
  - [`e315e52ebaff`](https://github.com/openshift/velero/commit/e315e52ebaff1efc3f4e33b6ff926d94857bac97) oadp-1.3: Update Konflux references (#428)
  - [`3ea0764a6e0c`](https://github.com/openshift/velero/commit/3ea0764a6e0c9d65d8211defcdc3e7f4485c4445) Red Hat Konflux purge oadp-velero-restic-restore-helper-oadp-1-3
  - [`a4ae327ad87e`](https://github.com/openshift/velero/commit/a4ae327ad87e67f7a3acab3648f2e2f02df95a30) Merge pull request #448 from openshift/konflux-purge-oadp-velero-restic-restore-helper-oadp-1-3
  - [`8389e60bd61b`](https://github.com/openshift/velero/commit/8389e60bd61b458abe6b19a0cab2ba618d076d78) Red Hat Konflux purge oadp-velero-oadp-1-3 (#447)
  - [`f1fed09c7480`](https://github.com/openshift/velero/commit/f1fed09c748080719d968daed11166ee4cf26bef) oadp-1.3: Prepare for ART Konflux builds
  - [`de5c55b86417`](https://github.com/openshift/velero/commit/de5c55b864173720ddf94fd58e1fc9eb4259dcfc) Merge pull request #451 from rayfordj/konflux/1.3/art
  - [`0d14443f4122`](https://github.com/openshift/velero/commit/0d14443f41228aeb3fbf99a4255df68cec617481) Konflux: ART: Add LABEL(s)
  - [`a6f2c0373600`](https://github.com/openshift/velero/commit/a6f2c0373600f8827fe1ad4103ab32638476355b) Merge pull request #453 from rayfordj/konflux/1-3/add-labels
  - [`1307ab9fe3e9`](https://github.com/openshift/velero/commit/1307ab9fe3e9035a3e856c5266be74e93fee5c34) OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update x/crypto, x/net, grpc, logrus
  - [`6aaa6c1421e3`](https://github.com/openshift/velero/commit/6aaa6c1421e3bd83e48193d026fc987f8ddadc58) Merge pull request #497 from kaovilai/oadp-13-cve
  - [`7730d4a6bdae`](https://github.com/openshift/velero/commit/7730d4a6bdae685c6031240433cea6b60588e762) OADP-7568: Fix unit-test CI: update setup-envtest to use new artifact location
  - [`9171f65293f3`](https://github.com/openshift/velero/commit/9171f65293f3aefb9fa74dd37d0dbcc6af35886f) OADP-7568: Update restic submodule to include goimports + vet fixes
  - [`e9e81790f1c7`](https://github.com/openshift/velero/commit/e9e81790f1c7c12adb00f9996192233ebefee08f) OADP-7568: Bump controller-gen to v0.17.0 for Go 1.25 compatibility
  - [`7727dfdc834c`](https://github.com/openshift/velero/commit/7727dfdc834c9e2e05dbdfad655c01cb85947b62) OADP-7568: Drop -coverprofile to fix covdata error on Go 1.25
  - [`e74e72558340`](https://github.com/openshift/velero/commit/e74e7255834051178f4e31e344d8e8d4ee9f9329) OADP-7568: Replace deprecated kubebuilder downloads with setup-envtest
  - [`5d3147538650`](https://github.com/openshift/velero/commit/5d3147538650070664ba31f3d00e41881d216a00) make update-crd
  - [`cc7f070aec04`](https://github.com/openshift/velero/commit/cc7f070aec049fd7c78b8c8134de512b7f481cce) UPSTREAM: <drop>: Update golangci-lint to v2.5.0, migrate config, auto-fix lint
  - [`6c52a12cd8ab`](https://github.com/openshift/velero/commit/6c52a12cd8ab0236aab5a110b1d69d5c9e31a018) UPSTREAM: <drop>: Fix goimports ordering for stdlib context import
  - [`d403eb3771ec`](https://github.com/openshift/velero/commit/d403eb3771ec04f7289fe0ad27088503b448a662) UPSTREAM: <drop>: Exclude restic submodule from goimports/gofmt verification
  - [`2d75065f4068`](https://github.com/openshift/velero/commit/2d75065f40682d67dcb18551e0101fc14ca586a8) Merge pull request #498 from kaovilai/oadp-13-fix-envtest
  - [`866183b1157b`](https://github.com/openshift/velero/commit/866183b1157bf3bfea90701f78c61ac6464bbbfb) Bump dependencies to fix CVEs
  - [`b08e19abe5ec`](https://github.com/openshift/velero/commit/b08e19abe5ec3ffa95a6d27a774a935808398d5c) Merge pull request #523 from weshayutin/oadp1310cve
  - [`0d1ebb86fc1c`](https://github.com/openshift/velero/commit/0d1ebb86fc1c3d656f2f662c3c11347af68b9e47) Add joeavaikath to OWNERS
  - [`21733ac177a2`](https://github.com/openshift/velero/commit/21733ac177a2ca6742062f5f9b7312b7a39eb13f) Merge pull request #530 from Joeavaikath/owners-add-joeavaikath-oadp-1.3
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3
  - [`0828261ce1d4`](https://github.com/openshift/velero/commit/0828261ce1d44e48f7988e714ff5ef81ad72c9f4) UPSTREAM: <carry>: Fix ApplyRetentionPolicy mock return type
  - [`c77a5530ddc9`](https://github.com/openshift/velero/commit/c77a5530ddc93a51682e52543ea82f193efebd71) UPSTREAM: <carry>: Update kopia dependency to migtools/kopia 1.3
  - [`8f01b731a523`](https://github.com/openshift/velero/commit/8f01b731a5239aaf14b1efd92ba5900e740fbacc) Merge pull request #538 from kaovilai/kopiaCompatBump

## :construction: Wave 5 — Final Dependents (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/5 | — | [2026-07-07](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.3): `cf8bc34e2004` → `5c795608d93a`
  - [`64ce6e306bdc`](https://github.com/openshift/oadp-operator/commit/64ce6e306bdc536dc6076fe2238f75863f2cd2b8) Fix non-constant format string errors in controllers
  - [`169075d11426`](https://github.com/openshift/oadp-operator/commit/169075d114263f19e1f914912638953ef6496de6) Fix non-constant format string errors in e2e tests
  - [`5c795608d93a`](https://github.com/openshift/oadp-operator/commit/5c795608d93ac03d741ef0c7dbc389dac57e9cc8) Merge pull request #2274 from Joeavaikath/fix-non-constant-format-strings
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `21733ac177a2` → `8f01b731a523`
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3
  - [`0828261ce1d4`](https://github.com/openshift/velero/commit/0828261ce1d44e48f7988e714ff5ef81ad72c9f4) UPSTREAM: <carry>: Fix ApplyRetentionPolicy mock return type
  - [`c77a5530ddc9`](https://github.com/openshift/velero/commit/c77a5530ddc93a51682e52543ea82f193efebd71) UPSTREAM: <carry>: Update kopia dependency to migtools/kopia 1.3
  - [`8f01b731a523`](https://github.com/openshift/velero/commit/8f01b731a5239aaf14b1efd92ba5900e740fbacc) Merge pull request #538 from kaovilai/kopiaCompatBump
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.3): `9ea7d9e265c8` → `83febd3dd228`
  - [`42cd86ac3cdc`](https://github.com/migtools/kopia/commit/42cd86ac3cdcf760a20d7f0b0d3d4a00fa88d623) fix issue velero 6391
  - [`d8b5c97197e9`](https://github.com/migtools/kopia/commit/d8b5c97197e98b7523111d746259cc3204ce1b9c) Fix multiple HIGH/CRITICAL CVEs in Go dependencies
  - [`4ff76885a53b`](https://github.com/migtools/kopia/commit/4ff76885a53bab915ed6deb33663bdda42a58c12) update otel cves
  - [`f545fa19b635`](https://github.com/migtools/kopia/commit/f545fa19b63582af154c13889d3209ed63296cf6) remove old tests
  - [`fc93790d4c95`](https://github.com/migtools/kopia/commit/fc93790d4c954715b6a53aba9e5f310128b2be6a) Merge pull request #38 from migtools/remove13tests
  - [`e8a1ecd858b7`](https://github.com/migtools/kopia/commit/e8a1ecd858b7d9222f2facced30330640014568c) Merge pull request #37 from migtools/oadp1310cve1
  - [`1fc67a83d521`](https://github.com/migtools/kopia/commit/1fc67a83d52138315d5bc5df79d50373c303075f) merge upstream/v0.13.0-velero.1 into oadp-1.3
  - [`fa74726b568c`](https://github.com/migtools/kopia/commit/fa74726b568c52580648183762d5eb2aaad4ef4f) build(deps-dev): bump @playwright/test from 1.32.3 to 1.33.0 in /app (#2994)
  - [`d7b6150fb43b`](https://github.com/migtools/kopia/commit/d7b6150fb43b25e484d643de4b92b3659c4a3bc7) build(deps): bump github.com/aws/aws-sdk-go from 1.44.253 to 1.44.254 (#2996)
  - [`28dbaf6e7266`](https://github.com/migtools/kopia/commit/28dbaf6e72662dd33626e4e1e457174392ca1152) build(deps-dev): bump playwright-core from 1.32.3 to 1.33.0 in /app (#2995)
  - [`0a41e2b9efd5`](https://github.com/migtools/kopia/commit/0a41e2b9efd5b807a560533df9cf48558eafeafa) build(deps): bump go.opentelemetry.io/otel from 1.14.0 to 1.15.1 (#3001)
  - [`5c33b73d4acd`](https://github.com/migtools/kopia/commit/5c33b73d4acd536d4cd0dec893d6b64096580eba) build(deps): bump google.golang.org/api from 0.120.0 to 0.121.0 (#3008)
  - [`39cbcf643a78`](https://github.com/migtools/kopia/commit/39cbcf643a787445d047d0324a091b1ab1ede7b6) build(deps): bump github.com/prometheus/client_golang (#3007)
  - [`e4d18532c742`](https://github.com/migtools/kopia/commit/e4d18532c74249368d69395af9585540fb9fd133) build(deps): bump github.com/aws/aws-sdk-go from 1.44.254 to 1.44.256 (#3009)
  - [`92177a542160`](https://github.com/migtools/kopia/commit/92177a542160cf7da8c35ac931d4673ed905664f) chore(ci): disable dependabot and replace with Snyk (#3017)
  - [`d61edc12fd7f`](https://github.com/migtools/kopia/commit/d61edc12fd7f94eff17aff67dc94b6bae0df8a83) docs(site): fixing typo. (#3025)
  - [`6598dd1021a9`](https://github.com/migtools/kopia/commit/6598dd1021a9bed64916b89c6e23839d53cb581b) build(deps): upgrade Azure blob module to latest (#3056)
  - [`0ce38aa3f255`](https://github.com/migtools/kopia/commit/0ce38aa3f2550f47520a083ff30fe27ce7a92c09) chore(ci): exclude docsy theme from snyk (#3065)
  - [`d6f7ba879fdc`](https://github.com/migtools/kopia/commit/d6f7ba879fdca5f0d2495c044e0c74252ed18a29) build(deps): update all golang dependencies (#3066)
  - [`4e79d33cd5fd`](https://github.com/migtools/kopia/commit/4e79d33cd5fd5e5e5f46b9d60605924b3c190b33) build(deps): app/package.json & app/package-lock.json to reduce vulnerabilities (#3075)
  - [`ea6e3b5b9304`](https://github.com/migtools/kopia/commit/ea6e3b5b93040b08cb1da0f1993d4852c7344eb3) build(deps): switch to ubuntu:kinetic in tools/docker/Dockerfile to reduce vulnerabilities (#3076)
  - [`be66e8f5aa82`](https://github.com/migtools/kopia/commit/be66e8f5aa82f678d24f6f17944bd5581a7fd464) chore(site): upgraded site to latest hugo and removed vendored files (#3078)
  - [`a45f23734193`](https://github.com/migtools/kopia/commit/a45f23734193d3654ddd0df1994897cfb75d3b76) docs(site): minor tweaks (#3082)
  - [`8bb19a07351a`](https://github.com/migtools/kopia/commit/8bb19a07351a78d4870af02f7d2bdeeb89c6a8b1) chore(ci): upgraded linter to 1.53.3 (#3079)
  - [`7abab6b70807`](https://github.com/migtools/kopia/commit/7abab6b70807fe9071ccef1cebae393355afe685) chore(ci): bump gotestsum to v1.10.0 (#3083)
  - [`04490ed7eac4`](https://github.com/migtools/kopia/commit/04490ed7eac4c5c8286e7d10519a94b994ae7f7e) test(general): Handle no space left errors in robustness tests (#3043)
  - [`a885097310e8`](https://github.com/migtools/kopia/commit/a885097310e8140fb2893edbf50e050b8e56dc84) chore(ci): fix `npm audit` failure by removing `electron-first-run` and upgrading `electron` and `semver` (#3101)
  - [`0d51d869fa3b`](https://github.com/migtools/kopia/commit/0d51d869fa3b9178221f8856ce04198ab7cffd06) chore(ci): restore dependabot removed in PR3017 (#3102)
  - [`f29b2ac6df0a`](https://github.com/migtools/kopia/commit/f29b2ac6df0a532107e2cede4d53ee44ec8d6ac3) build(deps-dev): bump playwright-core from 1.33.0 to 1.35.1 in /app (#3104)
  - [`3970108c32c3`](https://github.com/migtools/kopia/commit/3970108c32c3c3ef075fffa36f4b0666ca28e824) chore(ci): group dependabot upgrades and switch to weekly (#3103)
  - [`cab3119f4864`](https://github.com/migtools/kopia/commit/cab3119f4864505eaae1ec62a9c8109a7bdc14b8) chore(ci): typo fix (#3118)
  - [`ae4c4184ea64`](https://github.com/migtools/kopia/commit/ae4c4184ea64d146c2cef94614510d87d2921248) feat(repository): Implement retention time extension on S3 buckets using Object Locks (#2179)
  - [`4db6d504474e`](https://github.com/migtools/kopia/commit/4db6d504474e8670cc80aa132b0749e0eca01784) build(deps): bump github.com/stretchr/testify from 1.8.3 to 1.8.4 (#3119)
  - [`3cf3e087e25c`](https://github.com/migtools/kopia/commit/3cf3e087e25ceabb6d745bca685d861852806724) build(deps): bump github.com/klauspost/reedsolomon from 1.11.7 to 1.11.8 (#3117)
  - [`e1651fa9fbb0`](https://github.com/migtools/kopia/commit/e1651fa9fbb0d5554737cdb2038472634b8852d2) build(deps): bump github.com/studio-b12/gowebdav (#3116)
  - [`36b26110f9d7`](https://github.com/migtools/kopia/commit/36b26110f9d796e5ca7675b8d711b03418ff05a5) build(deps): bump the common-golang-dependencies group with 9 updates (#3115)
  - [`ae1c8053bb0e`](https://github.com/migtools/kopia/commit/ae1c8053bb0ec3c94049982b409ef11053f037c2) chore(ci): skip license check for non-dev dependencies since we don't ship those (#3121)
  - [`d8566a3e4cf9`](https://github.com/migtools/kopia/commit/d8566a3e4cf9355d6975b4556e1492e3a7499650) build(deps): bump the kopia-ui-npm-dependencies group in /app with 8 updates (#3120)
  - [`f5ad2e3a1120`](https://github.com/migtools/kopia/commit/f5ad2e3a1120cf7daf4108b19b34a3d318f9d523) chore(general): output `content rewritten bytes` to INFO (#3061)
  - [`d194ecde08e1`](https://github.com/migtools/kopia/commit/d194ecde08e15dd30623a9e89d5647daa3019333) chore(infra): update stale workflow settings (#3124)
  - [`23bf7dc47279`](https://github.com/migtools/kopia/commit/23bf7dc47279636affe0ea92dc419a3e5898c27e) fix(infra): use correct parameter for message in stale action (#3126)
  - [`4d230663703c`](https://github.com/migtools/kopia/commit/4d230663703c3d8a99fbfe922b58d10d02b97ec0) chore(general): cleanup "stale" error naming (#3129)
  - [`89ee99a74c02`](https://github.com/migtools/kopia/commit/89ee99a74c028ee0821382b53c33fa0d65d566f5) docs(site): Add documentation about Ransomware Protection (#2160)
  - [`8995dcdd170c`](https://github.com/migtools/kopia/commit/8995dcdd170c07b72a67d13b819b1302122d3159) build(deps): bump github.com/aws/aws-sdk-go from 1.44.256 to 1.44.298 (#3138)
  - [`ac7797ab180b`](https://github.com/migtools/kopia/commit/ac7797ab180b02d794f65f4991800d29ae85c302) build(deps): bump the common-golang-dependencies group with 6 updates (#3137)
  - [`b37a4e07943f`](https://github.com/migtools/kopia/commit/b37a4e07943f89120f8116d268f4ff379f1ea5f9) Potential fix for TestLogFileMaxTotalSize. (#3140)
  - [`72b87fe4f2d0`](https://github.com/migtools/kopia/commit/72b87fe4f2d08043371696a44c1961075da5cee2) feat(cli): add --override-source parameter to allow overriding source when snapshotting (#3041)
  - [`923acf7b0bf2`](https://github.com/migtools/kopia/commit/923acf7b0bf284442570f68038e8668a30a516f9) style(general): minor followups to #3041 (#3141)
  - [`1f76893be613`](https://github.com/migtools/kopia/commit/1f76893be613bcedd93063aa1d3dcbf22b1b1600) docs(site): fix typo (#3144)
  - [`5b1a68c88bac`](https://github.com/migtools/kopia/commit/5b1a68c88bac38870ee850d889613ce140e20f57) feat(ui): UI updates (Theming support, action fix) (#3145)
  - [`928477aa945b`](https://github.com/migtools/kopia/commit/928477aa945b985fbf1735211de23a8e6c8101e9) refactor(providers): use minio SDK credentials package in S3 STS test (#3148)
  - [`c472c1d7cbb4`](https://github.com/migtools/kopia/commit/c472c1d7cbb4fa0a15978f388e8a3455d37a6145) build(deps): bump the common-golang-dependencies group with 2 updates (#3151)
  - [`cdcc4edc40bc`](https://github.com/migtools/kopia/commit/cdcc4edc40bc9feb80155e5d59d211621c505b19) build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/storage/azblob (#3153)
  - [`f4edf5d701ad`](https://github.com/migtools/kopia/commit/f4edf5d701add92ce96846a695b0cfb9b022506e) build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azcore (#3152)
  - [`ae09db53464e`](https://github.com/migtools/kopia/commit/ae09db53464ef83393eaef9603ecbc86cf430dff) fix: Update instructions to start server in BUILD.md (#3037)
  - [`f94bc5d6f80e`](https://github.com/migtools/kopia/commit/f94bc5d6f80e990bd55d3fe22c706e6adfd3a457) chore(infra): run golangci_lint in Go version from go.mod (#3154)
  - [`f6fdbed37db0`](https://github.com/migtools/kopia/commit/f6fdbed37db093441bcda00d67b6962da9995454) docs(site): Fix ransomware protection section (#3139)
  - [`efff1a405f57`](https://github.com/migtools/kopia/commit/efff1a405f57426762095f09820c753a8d1884ee) build(deps): bump the kopia-ui-npm-dependencies group (#3156)
  - [`47f02078d5b1`](https://github.com/migtools/kopia/commit/47f02078d5b14cf3733da42c76e59203f74712b3) chore(deps): add Azure to common-golang dependabot group (#3155)
  - [`8ec27909f6db`](https://github.com/migtools/kopia/commit/8ec27909f6dbd481d8e68292e81efec7523740e8) test(providers): split providers test workflow (#3158)
  - [`1f6beb4e6676`](https://github.com/migtools/kopia/commit/1f6beb4e6676d04d06584eae25269245f54d2940) test(providers): use target ref in repo checkout (#3159)
  - [`5191eea49a32`](https://github.com/migtools/kopia/commit/5191eea49a3205ea0e0fbb7516c0362663201172) build(deps): bump the common-golang-dependencies group with 1 update (#3160)
  - [`6216c8b75ebf`](https://github.com/migtools/kopia/commit/6216c8b75ebf64e3d85f6236e8725942b6e05fd8) feat(snapshots): added ability to use cron expressions to schedule snapshots (#3149)
  - [`d5a954d573d0`](https://github.com/migtools/kopia/commit/d5a954d573d0264ca16bcdb26d93e830904686eb) fix(cli): preserve error exit code when '--json' output is specified (#3163)
  - [`de94ead19cf9`](https://github.com/migtools/kopia/commit/de94ead19cf9a5e856bf1d7a6b2ad726c1f3eacb) refactor(general): Cleaner error checking in retention tests (#3164)
  - [`8d8dfa053ef2`](https://github.com/migtools/kopia/commit/8d8dfa053ef20f3c5baffa517aa400fa7d957fb5) fix(ci): add test for theme selection (#3157)
  - [`741383266ed7`](https://github.com/migtools/kopia/commit/741383266ed705fea2d99925268195602e0afd6d) fix(deps): have dependabot ignore kopia/htmluibuild updates (#3166)
  - [`79ab20df421c`](https://github.com/migtools/kopia/commit/79ab20df421c55e5bfc0e605c67f4c89b595f1d6) build(deps-dev): bump the kopia-ui-npm-dependencies group (#3167)
  - [`04f4ad7affff`](https://github.com/migtools/kopia/commit/04f4ad7affff95e49e040eed16e6306d506910b0) fix(ci): avoid hung CI jobs while notarizing the kopia app on MacOS  (#3168)
  - [`829a5d6c362f`](https://github.com/migtools/kopia/commit/829a5d6c362f5b279b134d1058e9700f96694c22) fix: upgrade electron-updater from 6.1.1 to 6.1.2 (#3150)
  - [`b30c73ebf49d`](https://github.com/migtools/kopia/commit/b30c73ebf49d9b3b0c11808f7eb0e4894305eba0) fix: upgrade electron-updater from 6.1.2 to 6.1.3 (#3169)
  - [`86e453804b6b`](https://github.com/migtools/kopia/commit/86e453804b6b87e41dddbab69c008329181ea8d1) fix: mac tray icon (#3170)
  - [`908d37d805fd`](https://github.com/migtools/kopia/commit/908d37d805fdf2450e1aae311d1d178f0728991c) build(deps): bump the common-golang-dependencies group with 1 update (#3173)
  - [`e08efd13bffe`](https://github.com/migtools/kopia/commit/e08efd13bffe187036588eed32ca4c96c185f245) chore(ci): fixes for ARM64 runner on AWS (#3179)
  - [`cdbafc86ca20`](https://github.com/migtools/kopia/commit/cdbafc86ca202ff714d8ac34ce83366a3c278d68) feat(cli): new storage config input from file when creating a repo (#2756)
  - [`793ed4d907ae`](https://github.com/migtools/kopia/commit/793ed4d907aebdeee251761c03cc04b29821522d) chore(ci): switched to @electron/notarize (#3175)
  - [`3a50134ae44d`](https://github.com/migtools/kopia/commit/3a50134ae44d2ce2f0f937c1a48f8d08cbfc53c2) build(deps): bump the common-golang-dependencies group with 2 updates (#3186)
  - [`187f9dfc4b92`](https://github.com/migtools/kopia/commit/187f9dfc4b92daebf16aef110f398a7612636aa7) build(deps): bump the kopia-ui-npm-dependencies group (#3188)
  - [`6a4f5d60479f`](https://github.com/migtools/kopia/commit/6a4f5d60479f6e7c22465d2de883d37115a12e71) test(general): add crash consistency test to validate repository consistency when kopia stops abruptly (#3142)
  - [`dfb2dc85a3f6`](https://github.com/migtools/kopia/commit/dfb2dc85a3f649cfe13fbf6a65db54b9b40e4c9e) fix(ui): fixed error counter reported on task level (#3190)
  - [`95e9cadd8b2a`](https://github.com/migtools/kopia/commit/95e9cadd8b2aa4d807164c6cc257a27a31cbb8d0) fix(cli): log cache full when on debug level (#3085)
  - [`fcd4c7497726`](https://github.com/migtools/kopia/commit/fcd4c74977260c9e48225f8a99ba05ef64a3768f) fix(cli): prevent duplicate snapshots when --all and a source path are given (#3067)
  - [`38bb6558e382`](https://github.com/migtools/kopia/commit/38bb6558e382fa8912769549f91a916bdd2b6178) fix(general): change cache full logging frequency & message (#3193)
  - [`2628ad6a4c8f`](https://github.com/migtools/kopia/commit/2628ad6a4c8fd8dee51b8bd0abde5afdbc7163a3) chore(cli): correct typo in blob stats command (#3194)
  - [`25151f77bab5`](https://github.com/migtools/kopia/commit/25151f77bab5b582666bf0e1439e08696575a8ef) Update Dockerfile to install tzdata (#3191)
  - [`c96e97bf2afe`](https://github.com/migtools/kopia/commit/c96e97bf2afec2de1288b1e83d8801b145a58f72) refactor(cli): break down observability.startMetrics() (#3196)
  - [`48fbe7300b49`](https://github.com/migtools/kopia/commit/48fbe7300b49bcc28ab089e4f1bb124a36081079) build(deps): bump github.com/chromedp/chromedp from 0.9.1 to 0.9.2 (#3200)
  - [`36bda1d0157e`](https://github.com/migtools/kopia/commit/36bda1d0157e8235c87b0e95cc9c8c7e4d7f9a9b) build(deps): bump go.uber.org/zap from 1.24.0 to 1.25.0 (#3199)
  - [`799f3a70608f`](https://github.com/migtools/kopia/commit/799f3a70608fb4c4ca216eb798ed5e3609d7bfe7) build(deps): bump the common-golang-dependencies group with 4 updates (#3198)
  - [`04abaccccc99`](https://github.com/migtools/kopia/commit/04abaccccc993381d3ff1877343ec03910587df7) fix(infra): add timeout for make.yml build.Build step (#3202)
  - [`f82404d95497`](https://github.com/migtools/kopia/commit/f82404d954970cac052c8f08b7b0f696ff4f12ee) feat(cli): save observability metric before exiting the process (#3201)
  - [`a4b0d3fdb628`](https://github.com/migtools/kopia/commit/a4b0d3fdb6287fb2e1bf80421123b8622bde3171) docs(site): change wording for storage provider choice (#3206)
  - [`373c19dd12cd`](https://github.com/migtools/kopia/commit/373c19dd12cd110d1f8117cb5dbcfdf7be75d20c) refactor(cli): minor nits for observability flags (#3209)
  - [`6bfb514d91e6`](https://github.com/migtools/kopia/commit/6bfb514d91e6903b043232d58450eeb15d37a0ea) refactor(general): rename cache variable in test (#3211)
  - [`1f480688e1f9`](https://github.com/migtools/kopia/commit/1f480688e1f9c6857e06cd7829679f7f14bfc81f) fix(repository): Storage config blob caching (#3192)
  - [`6d4eb42ea063`](https://github.com/migtools/kopia/commit/6d4eb42ea06302ead79bb2c9080f7d1c203bacbc) build(deps): bump the common-golang-dependencies group with 2 updates (#3221)
  - [`29a8a07c664e`](https://github.com/migtools/kopia/commit/29a8a07c664edf4792eaa39e6b8e2ec8ac457489) build(deps): bump github.com/pkg/sftp from 1.13.5 to 1.13.6 (#3222)
  - [`4791e8b67f0d`](https://github.com/migtools/kopia/commit/4791e8b67f0d1cafdcbf9894aff9f93e1cde997e) feat(providers): support for auth with Azure AD (#3131)
  - [`ae82aa845728`](https://github.com/migtools/kopia/commit/ae82aa845728da5d8c539eeb1f3741365f10d087) test(repository): More precise check for retention in tests (#3220)
  - [`ec0e620099b4`](https://github.com/migtools/kopia/commit/ec0e620099b42f5239c272c6ef2b3cc39cf59e73) feat(providers): improve performance of SFTP uploads (#3235)
  - [`38a851caab93`](https://github.com/migtools/kopia/commit/38a851caab93b57484075574b598549cb89da2dd) docs(site): fix typo "maintence" (#3234)
  - [`ee87e3c05699`](https://github.com/migtools/kopia/commit/ee87e3c05699d8e7e31cce3c6a0671387ed28534) fix(ci): fixed notarization, switched to using API keys (#3236)
  - [`5f0e56c93ed3`](https://github.com/migtools/kopia/commit/5f0e56c93ed3d22bd044024e8781193d320c1fb1) chore(ci): notarization fix (#3237)
  - [`0f68c2797241`](https://github.com/migtools/kopia/commit/0f68c279724113c810149f02d6cce809f11bbe7b) chore(ci): upgraded linter to 1.54.0 (#3239)
  - [`964e05c78bd8`](https://github.com/migtools/kopia/commit/964e05c78bd8ffb3bd71aa57bdc5c8bfb5085f9b) feat(server): add server support for unix domain sockets (#3216)
  - [`c3b3f17ba6dd`](https://github.com/migtools/kopia/commit/c3b3f17ba6dd611d5653e271afc9d8fd81617442) feat(providers): Create IsReadOnly API for blob storage (#3230)
  - [`0d6d6d9bac16`](https://github.com/migtools/kopia/commit/0d6d6d9bac167ee99e1054bc332ba4ac89c2b2a6) refactor(providers): Create default provider that has common functions (#3241)
  - [`06d37e1c6140`](https://github.com/migtools/kopia/commit/06d37e1c6140199e216c78c3495277d276493d6c) fix(repository): skip epoch compaction and advancement on read-only storage (#3225)
  - [`3bd41198ff84`](https://github.com/migtools/kopia/commit/3bd41198ff841bf7e1ef0e8f76a5f79aa39d4e6c) build(deps): bump github.com/google/uuid from 1.3.0 to 1.3.1 (#3243)
  - [`6e2f2fbd4dd8`](https://github.com/migtools/kopia/commit/6e2f2fbd4dd8a1c5406c8534172cb371091b25f5) build(deps): bump the common-golang-dependencies group with 4 updates (#3242)
  - [`2679492712e8`](https://github.com/migtools/kopia/commit/2679492712e8f86599c89b54f89c21eed7e9447d) fix(repository): Disable manifest manager compaction when in read-only mode (#3226)
  - [`ac5040abdb62`](https://github.com/migtools/kopia/commit/ac5040abdb626b65f6005adf8fb7e82194a2402e) Add options struct to test helper (#3244)
  - [`ad2a284af63d`](https://github.com/migtools/kopia/commit/ad2a284af63d1c529095b3dc9dd03bad651885a4) chore(ci): reenable check-locks after the fix was merged upstream (#3245)
  - [`996b31776a1d`](https://github.com/migtools/kopia/commit/996b31776a1d09dd14ae2062373299b010af6b78) feat(repository): allow configuring auto compaction count (#3240)
  - [`486c0ff8e9d0`](https://github.com/migtools/kopia/commit/486c0ff8e9d02b48c71dc26cc0119a9559c60034) fix(general): add checklocks annotation (#3247)
  - [`46b4cab31357`](https://github.com/migtools/kopia/commit/46b4cab31357e08b94b010f2dc59abb45f05d15e) feat(providers): allow other GCS OAuth2.0 credential types (#3064)
  - [`686b99b4ee65`](https://github.com/migtools/kopia/commit/686b99b4ee657ca7a3776b5be420d9e0a9c05c05) chore(ci): add page with workflow status badges for quick reference (#3248)
  - [`7e516b03e646`](https://github.com/migtools/kopia/commit/7e516b03e646c5d4815fc9550355bb4e9650ac74) feat(repository): added hard size limit to the on-disk cache (#3238)
  - [`3bb15f886c93`](https://github.com/migtools/kopia/commit/3bb15f886c93a9532badf6cf2cb3383b981d9eb4) chore(ci): add govulncheck step to lint workflow (#3252)
  - [`93218241a6d3`](https://github.com/migtools/kopia/commit/93218241a6d37c68e688e78235b5094e1fb46056) chore(general): remove unnecessary //nolint directives (#3256)
  - [`15570a85441c`](https://github.com/migtools/kopia/commit/15570a85441c7dd6e09bb3a15b1600a86cd64774) test(general): fixed TestOnNthCompletion test flake, which was 1-5/10000 runs (#3263)
  - [`c62cf87612ba`](https://github.com/migtools/kopia/commit/c62cf87612ba5a47437940d68052e370f0afa921) build(deps-dev): bump the kopia-ui-npm-dependencies group (#3261)
  - [`38bdfb59f20e`](https://github.com/migtools/kopia/commit/38bdfb59f20e6b6999e1881f54ba33986fd5aeb8) feat(server): fixed server logging file & console (#3262)
  - [`5dc264ac6014`](https://github.com/migtools/kopia/commit/5dc264ac601496314867a9d32e222448ebadbda0) feat(repository): apply retention policies server-side (#3249)
  - [`34b8b76eded6`](https://github.com/migtools/kopia/commit/34b8b76eded6410c2f6a3006be73798b8fac4a7a) chore(ci): added exponential back-off to gettool (#3267)
  - [`8728f134f79b`](https://github.com/migtools/kopia/commit/8728f134f79b039fc938c74cd600c1bc048cce54) build(deps): bump github.com/hanwen/go-fuse/v2 from 2.3.0 to 2.4.0 (#3270)
  - [`ce8d79138fe3`](https://github.com/migtools/kopia/commit/ce8d79138fe3a7bde208af02ab41019995187ca9) feat(cli): added '--otlp-trace' flag that replaces Jaeger tracing with OTLP over gRPC (#3264)
  - [`e53868256f0d`](https://github.com/migtools/kopia/commit/e53868256f0d277d1ec5c43244b3aeb7d4aead0d) feat(ui): imported latest UI changes (#3272)
  - [`b27d318bb93a`](https://github.com/migtools/kopia/commit/b27d318bb93a6932c48dedb474f106ccb60d9156) build(deps): bump the common-golang-dependencies group with 4 updates (#3273)
  - [`ac8d7378be47`](https://github.com/migtools/kopia/commit/ac8d7378be47ae38f5f4a6f4570204d0126c402c) build(deps): bump github.com/google/fswalker from 0.3.0 to 0.3.2 (#3268)
  - [`bf4e0346ee47`](https://github.com/migtools/kopia/commit/bf4e0346ee47774777aaf0c1c81e7ddf716a7f1d) build(deps): bump actions/checkout from 3 to 4 (#3271)
  - [`0c31d8a6ee59`](https://github.com/migtools/kopia/commit/0c31d8a6ee5953226eabb1512d3ac7cba0714bbe) chore(ci): add OSSF Scorecard workflow (#3260)
  - [`739f14e89f10`](https://github.com/migtools/kopia/commit/739f14e89f107a65281c5d3b24d383f5ae562fdf) fix(cli): added output to indicate completion of snapshot verification (#3275)
  - [`771c00da9846`](https://github.com/migtools/kopia/commit/771c00da9846353abecb85e76fe49a48fb86fbec) chore(ci): upgrade rclone to 1.63.1 (#3278)
  - [`f26d38d37aa8`](https://github.com/migtools/kopia/commit/f26d38d37aa8b115286630cb7d6fac940d1587a5) chore(ci): upgrade golang to 1.21 (#3277)
  - [`e9fd6e4b5c65`](https://github.com/migtools/kopia/commit/e9fd6e4b5c6552fe095f0ff7f8e44b96e54eaeb2) chore(ci): always use latest patch version of Go (#3280)
  - [`db847ed10dcc`](https://github.com/migtools/kopia/commit/db847ed10dccff4b96dfd4566ff3da38c81740eb) chore(ci): use 'with.go-version-file' in actions/setup-go (#3282)
  - [`d67309885cca`](https://github.com/migtools/kopia/commit/d67309885ccadadff9ddc068c48ad492054d8f28) fix(providers): fixed list/get caching with rclone providers (#3284)
  - [`1201ec95c513`](https://github.com/migtools/kopia/commit/1201ec95c5134cd72fa9646704123ff4f4097fa2) docs(site): Add LVM example for actions (#3286)
  - [`0376c3ad86b3`](https://github.com/migtools/kopia/commit/0376c3ad86b3089c3442975ddbcd1d3b6ae079a3) feat(server): Add socket-activation support (#3283)
  - [`93f5bf2e2c06`](https://github.com/migtools/kopia/commit/93f5bf2e2c063497ddaeb876b95ac69603426e7d) feat(ui): Allow specifying whether local or all snapshots are shown by default in the UI (#3289)
  - [`aae898f3acc7`](https://github.com/migtools/kopia/commit/aae898f3acc7c453d5d4611a6230ffbc177607d6) feat(server): introduced generic scheduler (#3293)
  - [`b9a4c0278d40`](https://github.com/migtools/kopia/commit/b9a4c0278d4083e7d99e68ad046588251e9ed419) chore(ci): switched back to LTS version of Ubuntu for Docker image (#3295)
  - [`f9dc2f3147be`](https://github.com/migtools/kopia/commit/f9dc2f3147becd2da24824995ec5445d0fc12dcb) build(deps): bump actions/checkout from 3.1.0 to 4.0.0 (#3290)
  - [`e8d41f6c0411`](https://github.com/migtools/kopia/commit/e8d41f6c04113b0c4ec7d621d19137be15d4be8a) build(deps): bump github/codeql-action from 2.2.4 to 2.21.5 (#3292)
  - [`1634d16cb6db`](https://github.com/migtools/kopia/commit/1634d16cb6dbfcaf02ae739275e9bd61d1e919a0) build(deps): bump ossf/scorecard-action from 2.1.2 to 2.2.0 (#3291)
  - [`ed4d3d485404`](https://github.com/migtools/kopia/commit/ed4d3d485404ba7ee278cab2128cacca1fdec0b3) chore(deps): use commit id for GH action versions (#3298)
  - [`e3b1c7725e9f`](https://github.com/migtools/kopia/commit/e3b1c7725e9f36def5259bd3fea758d0ef08ab1d) fix(repository): removed useless log (#3299)
  - [`96747da803e3`](https://github.com/migtools/kopia/commit/96747da803e313b2c4f222120e7a846a5c102d7e) feat(server): reduce server refreshes of the repository  (#3265)
  - [`dba8af150e95`](https://github.com/migtools/kopia/commit/dba8af150e95f5e8d5569010d84ad442433af88d) chore(ci): upgraded UI (#3305)
  - [`b088ade8625a`](https://github.com/migtools/kopia/commit/b088ade8625aea9366611d2be6948c36f55e760c) feat(kopiaui): Retain window size and location after close (#3302)
  - [`ba7ac3c5c938`](https://github.com/migtools/kopia/commit/ba7ac3c5c9384a906ed619bf08cdfe97b75d8a6d) fix(kopiaui): fixed opening file browser for mounted directories (#3307)
  - [`7f97191acb3e`](https://github.com/migtools/kopia/commit/7f97191acb3e0522ff65a128a5e9fb7bfb53d92c) fix(ui): changed default tab to Snapshots (#3308)
  - [`460fcbf5e731`](https://github.com/migtools/kopia/commit/460fcbf5e731ae4397914099f23cec86b80d2b10) chore(ci): auto-delete old RPM and DEB packages (#3310)
  - [`315b61467731`](https://github.com/migtools/kopia/commit/315b61467731101af3b756395adca907164cdcf9) fix(ui): fixed dark mode via https://github.com/kopia/htmlui/pull/191 (#3314)
  - [`9a221ce6f689`](https://github.com/migtools/kopia/commit/9a221ce6f689f4c8b6de9dafe85a6c376f2b19ff) feat(cli): Added option to allow running missed snapshots on Kopia start (#3311)
  - [`eb23d2494643`](https://github.com/migtools/kopia/commit/eb23d2494643eb65b9e8368536a8c1ad6c1833c7) fix(kopiaui): Workaround for wrong window bounds in multi display environments (#3315)
  - [`fc75981ed64e`](https://github.com/migtools/kopia/commit/fc75981ed64e51f8c293655d5139c9d514823625) CVE-2025-22869+CVE-2025-22868+CVE-2025-22870
  - [`17d7214fd526`](https://github.com/migtools/kopia/commit/17d7214fd5262027a72341522a3aa5cab908efb7) OADP-5855: fix CVE-2025-30204
  - [`fbbe8d9329e7`](https://github.com/migtools/kopia/commit/fbbe8d9329e7eeaf22ca12547814c0f96a18262c) remove old tests
  - [`8ef38546f566`](https://github.com/migtools/kopia/commit/8ef38546f56640d5118fcb71655a0eaf0880ba32) Fix multiple HIGH/CRITICAL CVEs in Go dependencies
  - [`aea45a970ffc`](https://github.com/migtools/kopia/commit/aea45a970ffccad0297163bbfd535ed806932d64) update otel cves
  - [`16dffe28016f`](https://github.com/migtools/kopia/commit/16dffe28016f9fb43e3e13a58562f348bec2f784) UPSTREAM: <drop>: Updating go modules
  - [`83febd3dd228`](https://github.com/migtools/kopia/commit/83febd3dd228f65432ddcced4327d43c11483811) Merge pull request #33 from oadp-rebasebot/rebase-bot-oadp-1.3
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `21733ac177a2` → `8f01b731a523`
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3
  - [`0828261ce1d4`](https://github.com/openshift/velero/commit/0828261ce1d44e48f7988e714ff5ef81ad72c9f4) UPSTREAM: <carry>: Fix ApplyRetentionPolicy mock return type
  - [`c77a5530ddc9`](https://github.com/openshift/velero/commit/c77a5530ddc93a51682e52543ea82f193efebd71) UPSTREAM: <carry>: Update kopia dependency to migtools/kopia 1.3
  - [`8f01b731a523`](https://github.com/openshift/velero/commit/8f01b731a5239aaf14b1efd92ba5900e740fbacc) Merge pull request #538 from kaovilai/kopiaCompatBump

---

<details>
<summary>Column legend</summary>

| Column | Description |
| --- | --- |
| **Component** | Repository name (links to rebase PRs) |
| **Upstream** | Upstream repo and branch/tag being rebased from |
| **Rebase CI** | Prow rebasebot job status badge (links to job history) |
| **PR** | Open rebase PR from oadp-rebasebot (links to PR) |
| **Rebase** | Rebase config + rebasebot scratch branch ready |
| **Go** | Go version detected in the repo |
| **CI** | CI operator config exists in openshift/release |
| **Deps** | Internal OADP dependency sync status |
| **Quay** | Upstream [quay.io](https://quay.io/organization/konveyor) image tag + [bundle/image-references](https://github.com/openshift/oadp-operator) entry |
| **Konflux** | Build pipeline: `konflux.Dockerfile` + [ocp-build-data](https://github.com/openshift-eng/ocp-build-data) config |

</details>
