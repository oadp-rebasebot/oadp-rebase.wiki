# OADP Rebase Status: oadp-1.4

_Generated 2026-07-06 18:44 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**3/12 repos ready (25%)** | 14 errors | 2 warnings

### :white_check_mark: Velero Tag Alignment

All 7 repos pinned at or after `v1.14.0` (`2fc6300f2239`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`58873ca30add`](https://github.com/openshift/velero/commit/58873ca30add) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452) | :white_check_mark: |


## :construction: Wave 1 — Independent Dependencies (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | — | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

**kopia**
- :x: no rebase config for migtools/kopia on branch oadp-1.4
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/kopia (inferred, no config)

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-07-06)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-07-06)

## :construction: Wave 3 — Plugins and Operator (2/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | — | ❌ | [1.23.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | ❌ | ✅ | ✅ | ❌ | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-4) | — | ❌ | ⚠️ N/A | — | ✅ | — | — | — |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | [#2277](https://github.com/openshift/oadp-operator/pull/2277) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | — | [2026-07-06](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | ✅ | — | [2026-07-06](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | [#151](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/151) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :package: [kubevirt-velero-plugin](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags): missing `:oadp-1.4`
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/kubevirt-velero-plugin
- :x: no ci-operator config for branch oadp-1.4 in openshift/release
- :x: no images found with tag oadp-1.4 on quay.io; push upstream images

**hypershift-oadp-plugin**
- :x: no rebase config for openshift/hypershift-oadp-plugin on branch oadp-1.4
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/hypershift-oadp-plugin (inferred, no config)
- :warning: go.mod not found on branch

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `9ac863aaa452` → `d2360cc9d557`
  - [`c45cbbde49ba`](https://github.com/openshift/velero/commit/c45cbbde49bad00818b4f9ff25a3528360144ac4) Downstream only - fix lint error in downtream change (#344)
  - [`f6e6228725cc`](https://github.com/openshift/velero/commit/f6e6228725cc2e963d1554c14afa7057f098e984) Downstream only: Rework of Makefile and incusion of lint (#345)
  - [`53575df4b708`](https://github.com/openshift/velero/commit/53575df4b70810ff30112de21683ec54d3e054b4) Always create DataUpload configmap in restore namespace (#358)
  - [`c0afe2638c12`](https://github.com/openshift/velero/commit/c0afe2638c1271fb4eb11b2d9bd69b3f8061d547) DS Owners
  - [`c5c53295a32b`](https://github.com/openshift/velero/commit/c5c53295a32b1d86e58835851a0e992fee1dd694) CVE-2025-22869+CVE-2025-22868+CVE-2025-22870
  - [`16f0bf6a4e8c`](https://github.com/openshift/velero/commit/16f0bf6a4e8cc0b444ff39ed714a69c950f9977a) OADP-5860: CVE-2025-30204
  - [`874388bd3e34`](https://github.com/openshift/velero/commit/874388bd3e34bbcfe955f624b8e3579d959132fc) add CVE-2024-45337 CVE-2024-45338
  - [`0042ae8f1419`](https://github.com/openshift/velero/commit/0042ae8f1419c0f33af49c287dfbf353a40cb93d) Merge pull request #367 from kaovilai/openshift-oadp-1.4-CVE-2025-22869+CVE-2025-22868+CVE-2025-22870
  - [`3f23e87e77f1`](https://github.com/openshift/velero/commit/3f23e87e77f16db5b93790d172920ebc08fe7030) Merge branch 'oadp-1.4' into CVE-2025-30204
  - [`806fb2048d24`](https://github.com/openshift/velero/commit/806fb2048d24e0cc856fb4c2d3abc81d9ce16497) Merge pull request #376 from weshayutin/CVE-2025-30204
  - [`084d22362472`](https://github.com/openshift/velero/commit/084d22362472ebdcbad823df016f3c9525665bed) Merge pull request #364 from openshift-cherrypick-robot/cherry-pick-326-to-oadp-1.4
  - [`4b5aabed9c4f`](https://github.com/openshift/velero/commit/4b5aabed9c4f770f3acfac4ec23e3f161fa258ce) Red Hat Konflux update oadp-velero-restic-restore-helper-oadp-1-4 (#405)
  - [`5507c1de8cd5`](https://github.com/openshift/velero/commit/5507c1de8cd57948d3444fe8756b20ee22b0514c) Red Hat Konflux update oadp-velero-oadp-1-4 (#404)
  - [`e86d6937bf61`](https://github.com/openshift/velero/commit/e86d6937bf61cdbe50f55846d128b46535de439f) chore(deps): update konflux references (#412)
  - [`491ec1984f79`](https://github.com/openshift/velero/commit/491ec1984f79e4d309e5e19a1d7496a9d2fd6559) add velero release to the velero container tags (#425)
  - [`c11c5705fb48`](https://github.com/openshift/velero/commit/c11c5705fb4813c98b669c87953365eac02580fe) oadp-1.4: Update Konflux references (#429)
  - [`880fa9d9e396`](https://github.com/openshift/velero/commit/880fa9d9e396195c8678d8f062a426a65eea5667) Red Hat Konflux purge oadp-velero-restic-restore-helper-oadp-1-4 (#446)
  - [`f6f472c04f79`](https://github.com/openshift/velero/commit/f6f472c04f795ea7484b01646af1f9471d70b687) Red Hat Konflux purge oadp-velero-oadp-1-4 (#445)
  - [`58873ca30add`](https://github.com/openshift/velero/commit/58873ca30add4789ff65dfdc022d768db577fb86) oadp-1.4: Prepare for ART Konflux builds (#450)
  - [`da75585fd484`](https://github.com/openshift/velero/commit/da75585fd484c32e63b1fbb57f47c39e6314a767) Konflux: ART: Add LABEL(s)
  - [`260d38ab5897`](https://github.com/openshift/velero/commit/260d38ab5897d9aab6595d558001817ea0dfee81) Merge pull request #454 from rayfordj/konflux/1-4/add-labels
  - [`bf911069e1fb`](https://github.com/openshift/velero/commit/bf911069e1fbc8dc0999d01a4327f7b327c622cb) Fix CVEs: bump Go to 1.25.8 and update x/crypto, x/net
  - [`cdaeeebaf53a`](https://github.com/openshift/velero/commit/cdaeeebaf53abf2a6658fd9053955aa238ac958b) Merge pull request #485 from kaovilai/fix-cves-oadp-1.4
  - [`1e2f97884033`](https://github.com/openshift/velero/commit/1e2f97884033507876e9d0aadcdb2c653ee97683) UPSTREAM: <drop>: Drop coverprofile, update golangci-lint to v2.5.0, fix envtest
  - [`c27edc4e1465`](https://github.com/openshift/velero/commit/c27edc4e1465e6a463de1cfac0fbd9de94145c8a) UPSTREAM: <drop>: Migrate golangci config to v2, auto-fix lint issues
  - [`8b2d9a89c173`](https://github.com/openshift/velero/commit/8b2d9a89c173db1bfd6f3d794cd9f57b8b1913ef) UPSTREAM: <drop>: Fix non-constant format string in Logf, exclude restic from goimports
  - [`3306fe8992e0`](https://github.com/openshift/velero/commit/3306fe8992e023c7541a27cbacfb2db26cd9ec9e) Merge pull request #500 from kaovilai/drop-coverprofile-update-lint-envtest-oadp-1.4
  - [`7d8f9d407bf2`](https://github.com/openshift/velero/commit/7d8f9d407bf224b35db1b5a7e8d140c78e285a3e) [oadp-1.4] Optimize VSC handle readiness polling for VSS backups (cp from upstream 1.18) (#502)
  - [`6d2dbbbb9615`](https://github.com/openshift/velero/commit/6d2dbbbb96151c71dfa5e4fbd1b48c2849b740ea) Fix CSI snapshot rate limiter context deadline errors
  - [`ea5de9549ff4`](https://github.com/openshift/velero/commit/ea5de9549ff4e8643c9ad206f3de204c7cf4fa14) Merge pull request #511 from openshift-cherrypick-robot/cherry-pick-510-to-oadp-1.4
  - [`ae239287647e`](https://github.com/openshift/velero/commit/ae239287647e94f402dee609fd4be01183d37fe8) Upgrade Go module dependencies to address the following CVEs:
  - [`3499c26e8a92`](https://github.com/openshift/velero/commit/3499c26e8a92ded58e2c626fcb9ec72b1e1a333f) Merge pull request #522 from weshayutin/oadp1410cve
  - [`a8d6fe49fd74`](https://github.com/openshift/velero/commit/a8d6fe49fd74d87e3fc1129922067da888aa93e0) Add joeavaikath to OWNERS
  - [`71b0dd2a5f11`](https://github.com/openshift/velero/commit/71b0dd2a5f11ebf46991b8d72d8d67c0b3870520) Merge pull request #531 from Joeavaikath/owners-add-joeavaikath-oadp-1.4
  - [`65579e783fd3`](https://github.com/openshift/velero/commit/65579e783fd3b69e5f5177f1659e88e246353cbb) UPSTREAM: <carry>: fix context leak in backupper_test.go
  - [`d5ec4d68b067`](https://github.com/openshift/velero/commit/d5ec4d68b067daa8d92e0fd30cc22be84d0412e0) Merge pull request #535 from Joeavaikath/fix-context-cancel-vet
  - [`6b601ec06ff4`](https://github.com/openshift/velero/commit/6b601ec06ff4cb4436d55296804307e95dce9bd1) UPSTREAM: <drop>: Updating go modules
  - [`bcd303bee7fb`](https://github.com/openshift/velero/commit/bcd303bee7fbf8341d671e0dfd68a8402a1447a1) UPSTREAM: <drop>: update restic @ 739af56b3 (branch oadp-1.4)
  - [`02e76233ddfa`](https://github.com/openshift/velero/commit/02e76233ddfa326638c849d9da15e36c902277c8) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557c3007c5cd888e679f0c8c3ece646) Merge pull request #536 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `e07d5b7de567` → `3b709ad463d9`
  - [`4f06d71a97b7`](https://github.com/migtools/kopia/commit/4f06d71a97b7fec994cc87171796acbe8aa8c667) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`8cb74ddf8617`](https://github.com/migtools/kopia/commit/8cb74ddf8617538dde0df13967860063a237ebc5) Merge pull request #12 from kaovilai/oadp-1.4-go1.25.8
  - [`f3b4bb08f65c`](https://github.com/migtools/kopia/commit/f3b4bb08f65c64490feebd4144343755c90a23b8) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`3b709ad463d9`](https://github.com/migtools/kopia/commit/3b709ad463d9d98645a6a6eae87bc3c791686797) Merge pull request #31 from migtools/oadp1410cve

**velero-plugin-for-legacy-aws**
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/velero-plugin-for-legacy-aws

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `9ac863aaa452` → `d2360cc9d557`
  - [`c45cbbde49ba`](https://github.com/openshift/velero/commit/c45cbbde49bad00818b4f9ff25a3528360144ac4) Downstream only - fix lint error in downtream change (#344)
  - [`f6e6228725cc`](https://github.com/openshift/velero/commit/f6e6228725cc2e963d1554c14afa7057f098e984) Downstream only: Rework of Makefile and incusion of lint (#345)
  - [`53575df4b708`](https://github.com/openshift/velero/commit/53575df4b70810ff30112de21683ec54d3e054b4) Always create DataUpload configmap in restore namespace (#358)
  - [`c0afe2638c12`](https://github.com/openshift/velero/commit/c0afe2638c1271fb4eb11b2d9bd69b3f8061d547) DS Owners
  - [`c5c53295a32b`](https://github.com/openshift/velero/commit/c5c53295a32b1d86e58835851a0e992fee1dd694) CVE-2025-22869+CVE-2025-22868+CVE-2025-22870
  - [`16f0bf6a4e8c`](https://github.com/openshift/velero/commit/16f0bf6a4e8cc0b444ff39ed714a69c950f9977a) OADP-5860: CVE-2025-30204
  - [`874388bd3e34`](https://github.com/openshift/velero/commit/874388bd3e34bbcfe955f624b8e3579d959132fc) add CVE-2024-45337 CVE-2024-45338
  - [`0042ae8f1419`](https://github.com/openshift/velero/commit/0042ae8f1419c0f33af49c287dfbf353a40cb93d) Merge pull request #367 from kaovilai/openshift-oadp-1.4-CVE-2025-22869+CVE-2025-22868+CVE-2025-22870
  - [`3f23e87e77f1`](https://github.com/openshift/velero/commit/3f23e87e77f16db5b93790d172920ebc08fe7030) Merge branch 'oadp-1.4' into CVE-2025-30204
  - [`806fb2048d24`](https://github.com/openshift/velero/commit/806fb2048d24e0cc856fb4c2d3abc81d9ce16497) Merge pull request #376 from weshayutin/CVE-2025-30204
  - [`084d22362472`](https://github.com/openshift/velero/commit/084d22362472ebdcbad823df016f3c9525665bed) Merge pull request #364 from openshift-cherrypick-robot/cherry-pick-326-to-oadp-1.4
  - [`4b5aabed9c4f`](https://github.com/openshift/velero/commit/4b5aabed9c4f770f3acfac4ec23e3f161fa258ce) Red Hat Konflux update oadp-velero-restic-restore-helper-oadp-1-4 (#405)
  - [`5507c1de8cd5`](https://github.com/openshift/velero/commit/5507c1de8cd57948d3444fe8756b20ee22b0514c) Red Hat Konflux update oadp-velero-oadp-1-4 (#404)
  - [`e86d6937bf61`](https://github.com/openshift/velero/commit/e86d6937bf61cdbe50f55846d128b46535de439f) chore(deps): update konflux references (#412)
  - [`491ec1984f79`](https://github.com/openshift/velero/commit/491ec1984f79e4d309e5e19a1d7496a9d2fd6559) add velero release to the velero container tags (#425)
  - [`c11c5705fb48`](https://github.com/openshift/velero/commit/c11c5705fb4813c98b669c87953365eac02580fe) oadp-1.4: Update Konflux references (#429)
  - [`880fa9d9e396`](https://github.com/openshift/velero/commit/880fa9d9e396195c8678d8f062a426a65eea5667) Red Hat Konflux purge oadp-velero-restic-restore-helper-oadp-1-4 (#446)
  - [`f6f472c04f79`](https://github.com/openshift/velero/commit/f6f472c04f795ea7484b01646af1f9471d70b687) Red Hat Konflux purge oadp-velero-oadp-1-4 (#445)
  - [`58873ca30add`](https://github.com/openshift/velero/commit/58873ca30add4789ff65dfdc022d768db577fb86) oadp-1.4: Prepare for ART Konflux builds (#450)
  - [`da75585fd484`](https://github.com/openshift/velero/commit/da75585fd484c32e63b1fbb57f47c39e6314a767) Konflux: ART: Add LABEL(s)
  - [`260d38ab5897`](https://github.com/openshift/velero/commit/260d38ab5897d9aab6595d558001817ea0dfee81) Merge pull request #454 from rayfordj/konflux/1-4/add-labels
  - [`bf911069e1fb`](https://github.com/openshift/velero/commit/bf911069e1fbc8dc0999d01a4327f7b327c622cb) Fix CVEs: bump Go to 1.25.8 and update x/crypto, x/net
  - [`cdaeeebaf53a`](https://github.com/openshift/velero/commit/cdaeeebaf53abf2a6658fd9053955aa238ac958b) Merge pull request #485 from kaovilai/fix-cves-oadp-1.4
  - [`1e2f97884033`](https://github.com/openshift/velero/commit/1e2f97884033507876e9d0aadcdb2c653ee97683) UPSTREAM: <drop>: Drop coverprofile, update golangci-lint to v2.5.0, fix envtest
  - [`c27edc4e1465`](https://github.com/openshift/velero/commit/c27edc4e1465e6a463de1cfac0fbd9de94145c8a) UPSTREAM: <drop>: Migrate golangci config to v2, auto-fix lint issues
  - [`8b2d9a89c173`](https://github.com/openshift/velero/commit/8b2d9a89c173db1bfd6f3d794cd9f57b8b1913ef) UPSTREAM: <drop>: Fix non-constant format string in Logf, exclude restic from goimports
  - [`3306fe8992e0`](https://github.com/openshift/velero/commit/3306fe8992e023c7541a27cbacfb2db26cd9ec9e) Merge pull request #500 from kaovilai/drop-coverprofile-update-lint-envtest-oadp-1.4
  - [`7d8f9d407bf2`](https://github.com/openshift/velero/commit/7d8f9d407bf224b35db1b5a7e8d140c78e285a3e) [oadp-1.4] Optimize VSC handle readiness polling for VSS backups (cp from upstream 1.18) (#502)
  - [`6d2dbbbb9615`](https://github.com/openshift/velero/commit/6d2dbbbb96151c71dfa5e4fbd1b48c2849b740ea) Fix CSI snapshot rate limiter context deadline errors
  - [`ea5de9549ff4`](https://github.com/openshift/velero/commit/ea5de9549ff4e8643c9ad206f3de204c7cf4fa14) Merge pull request #511 from openshift-cherrypick-robot/cherry-pick-510-to-oadp-1.4
  - [`ae239287647e`](https://github.com/openshift/velero/commit/ae239287647e94f402dee609fd4be01183d37fe8) Upgrade Go module dependencies to address the following CVEs:
  - [`3499c26e8a92`](https://github.com/openshift/velero/commit/3499c26e8a92ded58e2c626fcb9ec72b1e1a333f) Merge pull request #522 from weshayutin/oadp1410cve
  - [`a8d6fe49fd74`](https://github.com/openshift/velero/commit/a8d6fe49fd74d87e3fc1129922067da888aa93e0) Add joeavaikath to OWNERS
  - [`71b0dd2a5f11`](https://github.com/openshift/velero/commit/71b0dd2a5f11ebf46991b8d72d8d67c0b3870520) Merge pull request #531 from Joeavaikath/owners-add-joeavaikath-oadp-1.4
  - [`65579e783fd3`](https://github.com/openshift/velero/commit/65579e783fd3b69e5f5177f1659e88e246353cbb) UPSTREAM: <carry>: fix context leak in backupper_test.go
  - [`d5ec4d68b067`](https://github.com/openshift/velero/commit/d5ec4d68b067daa8d92e0fd30cc22be84d0412e0) Merge pull request #535 from Joeavaikath/fix-context-cancel-vet
  - [`6b601ec06ff4`](https://github.com/openshift/velero/commit/6b601ec06ff4cb4436d55296804307e95dce9bd1) UPSTREAM: <drop>: Updating go modules
  - [`bcd303bee7fb`](https://github.com/openshift/velero/commit/bcd303bee7fbf8341d671e0dfd68a8402a1447a1) UPSTREAM: <drop>: update restic @ 739af56b3 (branch oadp-1.4)
  - [`02e76233ddfa`](https://github.com/openshift/velero/commit/02e76233ddfa326638c849d9da15e36c902277c8) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557c3007c5cd888e679f0c8c3ece646) Merge pull request #536 from oadp-rebasebot/rebase-bot-oadp-1.4

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-4) | [#357](https://github.com/migtools/oadp-non-admin/pull/357) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-non-admin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/3 | — | [2026-07-06](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | ❌ |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | — | [2026-07-06](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `ab5b96fecb7d` → `c6f44732952f`
  - [`5bde5c683906`](https://github.com/openshift/oadp-operator/commit/5bde5c6839065659c4b7267a7a6deb8ed24f266a) [oadp-1.3] fix: Update operator CSV for version 1.3.0 (#1226)
  - [`e8ee8c54fcb9`](https://github.com/openshift/oadp-operator/commit/e8ee8c54fcb9820599d3849f05734acff54af115) [oadp-1.3] fix: Refactor and removal of duplications in E2E tests (#1230)
  - [`123992df009b`](https://github.com/openshift/oadp-operator/commit/123992df009bae062b979bcc1ece5e3bce91ce80) fix: README 1.3 CI links (#1248)
  - [`05f9cd741bc4`](https://github.com/openshift/oadp-operator/commit/05f9cd741bc4b1cb2aff42855289d6fc6a8a2b41) velero dep update for 1.12.3 rebase (#1279)
  - [`3c1d6cd9ef8a`](https://github.com/openshift/oadp-operator/commit/3c1d6cd9ef8a975d17c66368545f1dc8525ab4f5) [oadp-1.3] OADP-3165: Update default restore resource priorities (#1285)
  - [`facfbb9ec956`](https://github.com/openshift/oadp-operator/commit/facfbb9ec956d1fb6ef82adb8412af3846782760) [oadp-1.3] OADP-2866: Add DPA support for default-volumes-to-fs-backup and snapshot-move-data (#1282)
  - [`385ca5510f9a`](https://github.com/openshift/oadp-operator/commit/385ca5510f9a75bc1ec6df747e302538187c16fd) Fix DPA reconcile on empty BSL secret name and key (#1286)
  - [`452467684eb3`](https://github.com/openshift/oadp-operator/commit/452467684eb3e9f825740ebb1f43793b43ee6199) [oadp-1.3] OADP-3326: Add DPA support for disable-informer-cache velero config flag (#1299)
  - [`e696d72678ab`](https://github.com/openshift/oadp-operator/commit/e696d72678ab1d27ac6a35958cd1518ba8b344e2) [oadp-1.3] Add flake attempts to the flaky tests and include known flakes pattern detection (#1297)
  - [`5a1da235594f`](https://github.com/openshift/oadp-operator/commit/5a1da235594f8161ecff90a2b6ca1147b6d2046d) OADP-3041: Update fs-backup-timeout in DPA args to match velero (#1292)
  - [`8f833057ec0e`](https://github.com/openshift/oadp-operator/commit/8f833057ec0eed624431feaa7740eff3c9338708) update velero version number in go.mod to 1.12.3 (#1305)
  - [`7478ab2e2207`](https://github.com/openshift/oadp-operator/commit/7478ab2e220731ac2dafeaf8df1b7d6ed6477a8c) fix: Unbreak unsupportedOverrides field in DPA (#1293)
  - [`04fd8379f314`](https://github.com/openshift/oadp-operator/commit/04fd8379f314212553fa2515aa5391eb81b1d389) Use full URI as the mongodb container image path. (#1320)
  - [`d4e196952816`](https://github.com/openshift/oadp-operator/commit/d4e196952816c8255091ca76f418fb088045d45b) [oadp-1.3] OADP-3495: mark FIPS compliant flag to true in operator (#1319)
  - [`1174f0409c7e`](https://github.com/openshift/oadp-operator/commit/1174f0409c7e16aba89dd344904261a0cbd6e642) [oadp-1.3] OADP-3379: fix wrong descriptions on time fields (#1324)
  - [`209b2b309d77`](https://github.com/openshift/oadp-operator/commit/209b2b309d7734ba9d2b39bffc78d173748e8172) [oadp-1.3] Fix OADP-3044: DPA doesnt report missing region error on adding profile: default (#1301)
  - [`58f334a06002`](https://github.com/openshift/oadp-operator/commit/58f334a0600251233de4ff1b43191220a5fd874d) Use more reliable way for checking if DB is alive from sample app. (#1321)
  - [`178eff5e17a6`](https://github.com/openshift/oadp-operator/commit/178eff5e17a66c1c621825a343c2cf764d40b3a2) Use pre-built containers for the Mongo Sample app (#1322)
  - [`96a7763d286c`](https://github.com/openshift/oadp-operator/commit/96a7763d286cc38d580c902eb5f2beb25b43c5f8) fix: Refactor no default BSL code validation (#1312)
  - [`4cc916434560`](https://github.com/openshift/oadp-operator/commit/4cc9164345602185cfce2ea0940ae65fd6c8427b) OADP-3486: Fix garbage collection frequency description (#1331)
  - [`20ee26313ee4`](https://github.com/openshift/oadp-operator/commit/20ee26313ee4f89bd59d8ca6331fa1b954b09995) Must-gather, Store PIDs of all the subprocesses (#1334)
  - [`bbb8d106197e`](https://github.com/openshift/oadp-operator/commit/bbb8d106197e4e7c026601fbb4b8ee6590921b95) [oadp-1.3] OADP-3229: must-gather collect CRDs (#1335)
  - [`e91ed0937d79`](https://github.com/openshift/oadp-operator/commit/e91ed0937d799ceebe390250603acd72e829f5a7) OADP-2866: change snapshotMoveData to defaultSnapshotMoveData (#1313) (#1338)
  - [`ba708342f9b5`](https://github.com/openshift/oadp-operator/commit/ba708342f9b508a6eb1b8ceb0a17bc2f3d9b1aed) [oadp-1.3] OADP-3189: do not remove labels from OADP namespace (#1339)
  - [`3990f483f4ac`](https://github.com/openshift/oadp-operator/commit/3990f483f4ac97bf6cc21d3133f54546a2cbde20) OADP-3055: Add more keywords, categories and change maintainers to group e-mail (#1329)
  - [`14121493e008`](https://github.com/openshift/oadp-operator/commit/14121493e008cc8097804542b689ac0ef9d2e1a6) BSL/VSL validation code cleanup (#1342)
  - [`35a02558a44c`](https://github.com/openshift/oadp-operator/commit/35a02558a44c1dbaaa3d0ce21778ceabb7d7b23a) Fix OADP-3228: Controller Manager lease duration too short for SNO (#1264) (#1344)
  - [`cb209f47333c`](https://github.com/openshift/oadp-operator/commit/cb209f47333c16705b5025433ded530ab841ca39) [oadp-1.3] OADP-3038: correct error when region cannot be auto discovered by velero (#1340)
  - [`d19a99307548`](https://github.com/openshift/oadp-operator/commit/d19a99307548e2068fbc455bc4cfc9cefbfba53b) [oadp-1.3] OADP-3586: Update to ubi9 builder and base images (#1346)
  - [`5bc96828bf53`](https://github.com/openshift/oadp-operator/commit/5bc96828bf535bc876ae1734532c4e2fb974f3ba) crd and go.mod updates for velero 1.12.4 (#1349)
  - [`a5e04ed0eb50`](https://github.com/openshift/oadp-operator/commit/a5e04ed0eb509bdd804ad76d49e7915bb5f5105a) fix: E2E subscription test (#1354) (#1356)
  - [`6ab7c22a99f7`](https://github.com/openshift/oadp-operator/commit/6ab7c22a99f7dc1ba9c06696c4b58e973047aeb5) [oadp-1.3] fix: Unbreak must-gather Dockerfile (#1360)
  - [`1cdbaad1b997`](https://github.com/openshift/oadp-operator/commit/1cdbaad1b9970e7d5951c246d038462e9760eae7) OADP-3652: fix CVE CVE-2024-24786 (#1367)
  - [`d038d95f97c1`](https://github.com/openshift/oadp-operator/commit/d038d95f97c12aa7150ba66850ff154b6943101e) fix: run go mod tidy (#1373)
  - [`827214f9140b`](https://github.com/openshift/oadp-operator/commit/827214f9140b032e2c460827afd44451b8a2fa4a) fix: CI unit test (envtest version) (#1376)
  - [`902257d4c591`](https://github.com/openshift/oadp-operator/commit/902257d4c59184cb439f61fc2450ea66fd24afd5) OADP-3821: Update restore order for cluster resources of ACM (#1380)
  - [`e22e87b7f40d`](https://github.com/openshift/oadp-operator/commit/e22e87b7f40d6e5b3d479787e770a30ebbff3d10) OADP-4137: updated for velero 1.14 (#1398)
  - [`dce032bb960e`](https://github.com/openshift/oadp-operator/commit/dce032bb960e05c21e02fc7e476e5c7370df91ae) remove restartPolicy for OCP 4.16 (#1403)
  - [`3c3301050116`](https://github.com/openshift/oadp-operator/commit/3c33010501164a12ab1a16fd2f71357a59165bed) Remove Velero-plugin-for-csi from operator csv (#1407)
  - [`719b20ca3993`](https://github.com/openshift/oadp-operator/commit/719b20ca3993542815132000f3aa7b81c7efe5ba) [oadp-1.4] bundle createdAt sed for macOS (#1405)
  - [`f69196058f0b`](https://github.com/openshift/oadp-operator/commit/f69196058f0b0ae15cf2fb98742e6a7d6c68b019) fix MakeFile 391, permissions for rm (#1410)
  - [`dc915bdc01a9`](https://github.com/openshift/oadp-operator/commit/dc915bdc01a91fc746d5f13bc6ca014f29e89e41) [oadp-1.4] OADP-4213: Backport VM E2E tests to OADP-1.4. (#1408)
  - [`e164cc64276b`](https://github.com/openshift/oadp-operator/commit/e164cc64276ba8734ecfd5f673859e58944e9f6b) CVE-2023-45288, update x/net (#1418)
  - [`4ab1d896d4e3`](https://github.com/openshift/oadp-operator/commit/4ab1d896d4e30a2ea054bb090d1a87885667786c) [oadp-1.4] Fix OADP-4274: Backups failing for S3 compatible storage providers due to AWS SDK upgrade (#1424)
  - [`28e11f907905`](https://github.com/openshift/oadp-operator/commit/28e11f90790597e0fb63d1a437d574fe030bf6bc) fix: restic removal message (#1412) (#1427)
  - [`dcfadb2c7db9`](https://github.com/openshift/oadp-operator/commit/dcfadb2c7db9dd0f5f249e218b2c4fc032c60878) velero 1.14.0 rebase (#1429)
  - [`50b7c91d6ad4`](https://github.com/openshift/oadp-operator/commit/50b7c91d6ad4ca1733acf2c56decb137c93bae67) Search package manifest for stable channel. (#1443)
  - [`80d924fd22df`](https://github.com/openshift/oadp-operator/commit/80d924fd22df67fc217636df44f29253f4c4d819) up kubevirt to 0.7 (#1444)
  - [`fee1b1f82083`](https://github.com/openshift/oadp-operator/commit/fee1b1f82083dd6632f6696d982037a72f54d48a) [oadp-1.4] fix: make catalog-test-upgrade command (#1445)
  - [`8e60d32eeeba`](https://github.com/openshift/oadp-operator/commit/8e60d32eeeba9c4914fad2b94119a7f50abfb338) fix: README CI periodic links (#1438)
  - [`9b2ed6246441`](https://github.com/openshift/oadp-operator/commit/9b2ed62464414045eb05c04c69e2e53a0a2f0e6b) fix: simplify E2E code (#1447) (#1449)
  - [`90f4cff2a737`](https://github.com/openshift/oadp-operator/commit/90f4cff2a737d17b1444e635bda1046f35b95738) [oadp-1.4] Add Design for the unsupported arguments for the OADP (#1458)
  - [`d3dd03b1e4fd`](https://github.com/openshift/oadp-operator/commit/d3dd03b1e4fd4e647a28e1d66867670fb5e44507) Fix OADP-3960: Split labels avoiding label key exceed allowed 63 chars (#1392) (#1406)
  - [`242ed34f5adf`](https://github.com/openshift/oadp-operator/commit/242ed34f5adff8367442e205c460fc2ab139c190) OADP-3504: imagePullPolicy based on image having or not digest (#1397) (#1461)
  - [`53e8d2bcda2f`](https://github.com/openshift/oadp-operator/commit/53e8d2bcda2f67a37193c92b159a254bb94ce729) [oadp-1.4] Implementation function for unsupported args. (#1462)
  - [`3a5cd53cdc01`](https://github.com/openshift/oadp-operator/commit/3a5cd53cdc01da5b79ebeb587aaaafd3719ea9f2) Include unsupported args for the server verlero subcommand. (#1466)
  - [`21ec2485ecea`](https://github.com/openshift/oadp-operator/commit/21ec2485ecea17eb746a1effdab3db1c8a318fb1) [oadp-1.4] Fix OADP-4110:Unsupported Node-Agent Server args (#1468)
  - [`2019df45d02a`](https://github.com/openshift/oadp-operator/commit/2019df45d02aa474725bb239e5d7479ae3b950c4) velero upstream rebase for release-1.14 (#1474)
  - [`d8ca83597cfe`](https://github.com/openshift/oadp-operator/commit/d8ca83597cfe6f69f93336fd8898683ee1941a8f) [oadp-1.4] OADP-4290: Add flake for snapshot creation to ignore error list  (#1476)
  - [`bd3acb032e8a`](https://github.com/openshift/oadp-operator/commit/bd3acb032e8aaf2f37b836392edaf3840b651790) CI: backport single test for powered-off CirrOS VM (#1475)
  - [`841dc8903c81`](https://github.com/openshift/oadp-operator/commit/841dc8903c817489d11f2e63dde6481ec8ba1646) [oadp-1.4] fix: automate upgrade tests (#1451)
  - [`c2fc4b8d2119`](https://github.com/openshift/oadp-operator/commit/c2fc4b8d21199057cf8d0d8bcb7690ca477a0bbb) OADP-4172: override imagePullPolicy (#1448) (#1480)
  - [`1db303edc753`](https://github.com/openshift/oadp-operator/commit/1db303edc753347f3fb87ee03c68f3d58b6c4368) Velero 1.14 rebase Aug 1 2024 (#1481)
  - [`69e8fcd074a9`](https://github.com/openshift/oadp-operator/commit/69e8fcd074a9169cfcc85f60e8005842ad134c7d) OADP-4076: Add qps and burst to DPA (#1395) (#1483)
  - [`65265d84bb91`](https://github.com/openshift/oadp-operator/commit/65265d84bb9167010a109b700f910b0fd052ddef) [oadp-1.4] fix: make deploy-olm on ARM clusters (#1485)
  - [`f0ee96012bd8`](https://github.com/openshift/oadp-operator/commit/f0ee96012bd8181335fe5046d40bfb5d1410678b) Fix OADP-4623: OpenShift on IBMCloud setup for OADP (#1482) (#1490)
  - [`59157e8e8ec1`](https://github.com/openshift/oadp-operator/commit/59157e8e8ec10c89f6df66500f6066491dd65dba) fix: read ephemeral-storage in code (#1477) (#1491)
  - [`b134880815a3`](https://github.com/openshift/oadp-operator/commit/b134880815a3cc72a4a4a9db486de1dbcb17aa7e) OADP-4291 oadp-1.4 Add no-pod/immediate bind VM tests. (#1488)
  - [`7e49dccab110`](https://github.com/openshift/oadp-operator/commit/7e49dccab110ae67364ff5253a45f6a306b53afb) Remove VM test that's expected to fail. (#1496)
  - [`a924ad9e837c`](https://github.com/openshift/oadp-operator/commit/a924ad9e837ccd8186aff142b694ef562553d012) velero rebase oadp-1.4 Aug 22 2024 (#1501)
  - [`a54ec1e83019`](https://github.com/openshift/oadp-operator/commit/a54ec1e830191d35e9653bc67ca243497b9aaccd) Add periodic VM test status. (#1506)
  - [`ca71b1289553`](https://github.com/openshift/oadp-operator/commit/ca71b1289553711f42c998cf85d5a562b91ac2eb) [OADP-1.4] Bump up CirrOS image size for PSI (#1510)
  - [`473ee3e16a9d`](https://github.com/openshift/oadp-operator/commit/473ee3e16a9df9d708c121195fdec9d898ca116a) OADP-4819: Add OKE as valid-subscription (#1513)
  - [`581d04ffcfe5`](https://github.com/openshift/oadp-operator/commit/581d04ffcfe57e2beb94aee62a13803cdf858bc9) OADP-3052: Fix VSL secret data validation (#1516)
  - [`cf0e2764a144`](https://github.com/openshift/oadp-operator/commit/cf0e2764a144d6cd4ee5f5c5bde875c9e10b80f3) Add support for VSL name and labels (#1523) (#1545)
  - [`114a053e2cf0`](https://github.com/openshift/oadp-operator/commit/114a053e2cf0b591516cc00dae72ebdfce908140) OADP-3562: Fix controller panic on secret key-value parsing (#1529) (#1549)
  - [`4d30f1082bb3`](https://github.com/openshift/oadp-operator/commit/4d30f1082bb38d4e378283033380131a4fd878ab) OADP-3050: Remove unwanted BSL/VSLs on create/edit DPA (#1525) (#1548)
  - [`8a5dba281722`](https://github.com/openshift/oadp-operator/commit/8a5dba2817220f485e73c303303265e8a63525c5) OADP-4935: Default permission for Secrets (#1539) (#1561)
  - [`11ab518219ce`](https://github.com/openshift/oadp-operator/commit/11ab518219cefdcdad28257b00ba3f1bcf31e680) Add support for legacy aws plugin (#1565) (#1570)
  - [`d7cb5732aa2f`](https://github.com/openshift/oadp-operator/commit/d7cb5732aa2f3c1256908de6645b33192ba6ffa1) Add legacy-aws default plugin reconcile e2e test. (#1568) (#1573)
  - [`df668597a941`](https://github.com/openshift/oadp-operator/commit/df668597a94162f2c9ee4b8cc4ac35442d9845ff) fix OADP-5044 and other VSL validation errors (#1559) (#1602)
  - [`b6fe707849e0`](https://github.com/openshift/oadp-operator/commit/b6fe707849e0b11de33f0d262c954e6119ab33da) OADP-5095 Always add STS SA token to velero/nodeagent (#1604)
  - [`1a98a1479f76`](https://github.com/openshift/oadp-operator/commit/1a98a1479f76e2ad7c6a4e13aa2b7413708be495) oadp-1.4: Fixes segmentation fault Container cross compile on macOS (#1606)
  - [`350060cb0d98`](https://github.com/openshift/oadp-operator/commit/350060cb0d98174ac38a92cc458fb3040e3f9f9a) Create or update CredentialsRequests to prevent oudated roleArn (#1614)
  - [`a6605a59891a`](https://github.com/openshift/oadp-operator/commit/a6605a59891a8c8c34760c6603c8bd191c2b31cb) OADP-5470: skip VSL secret data check on credentialsFile (#1617)
  - [`a7dd2d73de15`](https://github.com/openshift/oadp-operator/commit/a7dd2d73de15f65d306252af6522daeb3609e800) OADP-5858: CVE-2025-30204 (#1691)
  - [`6d871184bfdc`](https://github.com/openshift/oadp-operator/commit/6d871184bfdcdc8cf14b12619edbd40f91cd3a64) Fix multiple CVE's (#1693)
  - [`6e3c1a996ba7`](https://github.com/openshift/oadp-operator/commit/6e3c1a996ba755fd3eb730de28a6ca5af9a97f42) fix: must-gather backport for 1.4 (#1734)
  - [`67b5af1b742c`](https://github.com/openshift/oadp-operator/commit/67b5af1b742cd7b6f498b91bf22afeffde1ff156) Red Hat Konflux update oadp-operator-oadp-1-4 (#1793)
  - [`cadbd34e2ab1`](https://github.com/openshift/oadp-operator/commit/cadbd34e2ab15507e12e312fe3195d9112625b45) Red Hat Konflux update oadp-must-gather-oadp-1-4 (#1794)
  - [`27e0a94cb1f8`](https://github.com/openshift/oadp-operator/commit/27e0a94cb1f8f2b5861670e4f32d5869c86b1ff9) chore(deps): update konflux references (#1805)
  - [`008d7ec0125b`](https://github.com/openshift/oadp-operator/commit/008d7ec0125b02637dfae11c870c03cf0a3d1696) Red Hat Konflux purge oadp-must-gather-oadp-1-4 (#1838)
  - [`b1af3d4db0a6`](https://github.com/openshift/oadp-operator/commit/b1af3d4db0a6f65768ec1261c9722d40969970ad) Red Hat Konflux update oadp-bundle-oadp-1-4 (#1851)
  - [`3559b90a3dd9`](https://github.com/openshift/oadp-operator/commit/3559b90a3dd9bbf27ca406d76fa9be929315e4a2) Konflux: test nudge (#1854)
  - [`9feb5ea03c9d`](https://github.com/openshift/oadp-operator/commit/9feb5ea03c9d6fa5f9206b4684c4debd7d631a4b) chore(deps): update oadp-operator-oadp-1-4 to 1c699e4 (#1855)
  - [`5570de14e5b6`](https://github.com/openshift/oadp-operator/commit/5570de14e5b6ede0dc48b040ac2cb3fc2a1236a6) chore(deps): update oadp-must-gather-oadp-1-4 to 65c8bef (#1857)
  - [`a9200f6afc9b`](https://github.com/openshift/oadp-operator/commit/a9200f6afc9b83b7c4d3cd36d51bb21565e2ad73) chore(deps): update oadp-must-gather-oadp-1-4 to c6682d6 (#1865)
  - [`156888d436cb`](https://github.com/openshift/oadp-operator/commit/156888d436cb55cffd1e0ad5e572325ee2070e92) chore(deps): update oadp-openshift-velero-plugin-oadp-1-4 to c957c68 (#1869)
  - [`f655b67e8f9d`](https://github.com/openshift/oadp-operator/commit/f655b67e8f9d8329c0655ba2547de177ae3e0f74) chore(deps): update oadp-velero-plugin-for-gcp-oadp-1-4 to 7ef2b80 (#1874)
  - [`1623aa8e1792`](https://github.com/openshift/oadp-operator/commit/1623aa8e1792d24fc25ae49d536e668dc3dca4b2) chore(deps): update oadp-velero-plugin-for-microsoft-azure-oadp-1-4 to df0e0ba (#1876)
  - [`98919a37d117`](https://github.com/openshift/oadp-operator/commit/98919a37d117d504b27af7383f281418c22e0610) chore(deps): update oadp-velero-plugin-for-legacy-aws-oadp-1-4 to f7a4255 (#1877)
  - [`7754a8cce41b`](https://github.com/openshift/oadp-operator/commit/7754a8cce41bb5783acc6d14b04354b10ae19b06) chore(deps): update oadp-velero-plugin-for-aws-oadp-1-4 to 2d9e336 (#1883)
  - [`45b73bcbb5b5`](https://github.com/openshift/oadp-operator/commit/45b73bcbb5b528eedca26b98a45fe97c11268c37) chore(deps): update oadp-velero-restic-restore-helper-oadp-1-4 to acbb3c3 (#1884)
  - [`4580f89b9a36`](https://github.com/openshift/oadp-operator/commit/4580f89b9a362bbba014c928863b0bf2b1965e3f) chore(deps): update oadp-velero-oadp-1-4 to 41d9a62 (#1885)
  - [`1e89c1511d6a`](https://github.com/openshift/oadp-operator/commit/1e89c1511d6aa408279fe47e15a6a945b35d4ab0) chore(deps): update oadp-must-gather-oadp-1-4 to 5225510 (#1879)
  - [`04ef535d8ff8`](https://github.com/openshift/oadp-operator/commit/04ef535d8ff835246868c5cc9a42a8169235854d) chore(deps): update oadp-kubevirt-velero-plugin-oadp-1-4 to a6575d4 (#1871)
  - [`73243417f3cb`](https://github.com/openshift/oadp-operator/commit/73243417f3cbb373460891012c29ce90534a1f79) oadp-1.4: Update konflux refernces (#1891)
  - [`59a8707f06c5`](https://github.com/openshift/oadp-operator/commit/59a8707f06c56f7ab932553fab7b5fea24b368c1) chore(deps): update oadp-openshift-velero-plugin-oadp-1-4 to 0e395d9 (#1905)
  - [`1501c76e3be6`](https://github.com/openshift/oadp-operator/commit/1501c76e3be6a2efac8aa5884b504d6ef9a02776) oadp-1.4: feat: add support for Hypershift plugin in OADP 1.4 (#1915)
  - [`7f0fd06312f2`](https://github.com/openshift/oadp-operator/commit/7f0fd06312f2ff48e142a1b952f7992a780131c8) OADP-1.4: Remove the git submodules from the must-gather dir (#1931)
  - [`34941d112dd2`](https://github.com/openshift/oadp-operator/commit/34941d112dd2ad86a3bf29b6155d545ee5d0129a) OADP-1.4: ensure tool versions are visible and installed correctly (#1932)
  - [`04f9e2dcfb14`](https://github.com/openshift/oadp-operator/commit/04f9e2dcfb142089e24cf962e9868dce51ccf65f) Hypershift e2e tests for OADP-1.4 (#1924)
  - [`3a76b3deeed6`](https://github.com/openshift/oadp-operator/commit/3a76b3deeed646ce5a03f5ed4d2c743a9a3f90e2) Red Hat Konflux purge oadp-operator-oadp-1-4 (#1948)
  - [`4aea27f54d93`](https://github.com/openshift/oadp-operator/commit/4aea27f54d93f8ae480635ad5c4c382dd40fee9f) Red Hat Konflux purge oadp-bundle-oadp-1-4 (#1947)
  - [`8a129028c0b1`](https://github.com/openshift/oadp-operator/commit/8a129028c0b1f6ba53e3d21d4bcca5b01edad5c7) oadp-1.4: Prepare for ART Konflux builds (#1959)
  - [`22099d5de26b`](https://github.com/openshift/oadp-operator/commit/22099d5de26b3cb4c430597ac0636d4941215a86) Konflux: 1.4: ART updates (#1966)
  - [`a4f20fd47483`](https://github.com/openshift/oadp-operator/commit/a4f20fd474834a69eebdcd2eeece58231e54dec2) Konflux: ART: Add LABEL(s) (#1982)
  - [`18b59ed1a646`](https://github.com/openshift/oadp-operator/commit/18b59ed1a646a734356e56402589ba50d9faa66c) Bump 1.4.6 -> 1.4.7 (#1995)
  - [`00a4e1ec7c82`](https://github.com/openshift/oadp-operator/commit/00a4e1ec7c82e0c0b13c09d99d5a68365eeadd88) [oadp-1.4]update mongo templates to match oadp-dev (#2027)
  - [`7c52c3baea5a`](https://github.com/openshift/oadp-operator/commit/7c52c3baea5a8801cdbd9b2f87236711f75ad174) [OADP-1.4] DC workaround only if found (#2032)
  - [`b8859715a7dd`](https://github.com/openshift/oadp-operator/commit/b8859715a7dd47452c7682b97bce2ba3f8310956) oadp-1.4:Fix S3 bucket region unit tests by adding mocking support (#2076)
  - [`d7cfcf5ecd42`](https://github.com/openshift/oadp-operator/commit/d7cfcf5ecd426b207ff9ee5cddd210f9acfb4d42) z version bump for CGO and CVE (#2075)
  - [`2f6d66059e93`](https://github.com/openshift/oadp-operator/commit/2f6d66059e932dbf747714ba7ae40f31fde2180c) Fix IBU delay on SNO by waiting for CRDs and disabling leader election (#2082) (#2086)
  - [`f7afa3022383`](https://github.com/openshift/oadp-operator/commit/f7afa302238324ea9692f13688fe55f9c4f544c3) oadp-1.4.9 is the current 1.4 version (#2100)
  - [`4874ce52fea8`](https://github.com/openshift/oadp-operator/commit/4874ce52fea815f4f980c8bd6fe15e35a033ded2) OADP-7565,OADP-7569,OADP-7572: Bump Go toolchain to 1.25.8 and fix x/* CVEs
  - [`0ca34fb409d1`](https://github.com/openshift/oadp-operator/commit/0ca34fb409d19d4d4c2b018e6529fda6496de6ae) Merge pull request #2122 from kaovilai/cve-fix-oadp-1.4
  - [`f380bc9102b5`](https://github.com/openshift/oadp-operator/commit/f380bc9102b55bebbf6392379b4ccd7fb68f64fa) OADP-7882: add dpa config to disable early csi polling interval
  - [`52eb0569c237`](https://github.com/openshift/oadp-operator/commit/52eb0569c2370e5fae17edc7092644033927d720) Merge pull request #2187 from sseago/fast-polling-1.4
  - [`d16de0671947`](https://github.com/openshift/oadp-operator/commit/d16de06719479b138fe2a3ff234b756cfa02c760) start building oadp-1.4.10
  - [`73cbfd025a59`](https://github.com/openshift/oadp-operator/commit/73cbfd025a597af80e0c0bde3455643d8c711b67) Merge pull request #2200 from weshayutin/oadp-1.4.10
  - [`f157d93d574b`](https://github.com/openshift/oadp-operator/commit/f157d93d574b63d553e3501cb1d97aad2fb79fee) [oadp-1.4]  disable early frequent polling by default (#2227)
  - [`20e4a05df070`](https://github.com/openshift/oadp-operator/commit/20e4a05df070580d0c9fa85b8859b2aa8fe42795) remove hypershift from oadp-1.4
  - [`bcfc6e1d28cb`](https://github.com/openshift/oadp-operator/commit/bcfc6e1d28cb8d8e775da0f7e551dfdd1befe40c) fix unit tests
  - [`a7e6343c6a3a`](https://github.com/openshift/oadp-operator/commit/a7e6343c6a3a2d8e89686db1bc45b6ea957616b7) remove test artifacts for hypershift
  - [`1220762fdf43`](https://github.com/openshift/oadp-operator/commit/1220762fdf43c828fb5556cb2e5ffacea048bea3) Merge pull request #2235 from weshayutin/oadp14-hypershift
  - [`c10a22a15a36`](https://github.com/openshift/oadp-operator/commit/c10a22a15a3696fd83d607cda185bf6818e8d61f) remove must-gather from operator repo (#2245)
  - [`6e9b9a318b4b`](https://github.com/openshift/oadp-operator/commit/6e9b9a318b4bf29d5816474c0eba47740d3991ad) Add joeavaikath to OWNERS
  - [`86d0d3045e26`](https://github.com/openshift/oadp-operator/commit/86d0d3045e26bd8ae9408f89c73bac501b957c68) Merge pull request #2269 from Joeavaikath/owners-add-joeavaikath-oadp-1.4
  - [`5ef1f8628469`](https://github.com/openshift/oadp-operator/commit/5ef1f8628469356dc292b2f30ce9c4a5b8f9ca8b) Remove duplicate legacy controller-gen variable and target
  - [`c6f44732952f`](https://github.com/openshift/oadp-operator/commit/c6f44732952fd0ad564418cbc0b6473caba09ab6) Merge pull request #2276 from Joeavaikath/remove-legacy-controller-gen-oadp-1.4
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `58873ca30add` → `d2360cc9d557`
  - [`da75585fd484`](https://github.com/openshift/velero/commit/da75585fd484c32e63b1fbb57f47c39e6314a767) Konflux: ART: Add LABEL(s)
  - [`260d38ab5897`](https://github.com/openshift/velero/commit/260d38ab5897d9aab6595d558001817ea0dfee81) Merge pull request #454 from rayfordj/konflux/1-4/add-labels
  - [`bf911069e1fb`](https://github.com/openshift/velero/commit/bf911069e1fbc8dc0999d01a4327f7b327c622cb) Fix CVEs: bump Go to 1.25.8 and update x/crypto, x/net
  - [`cdaeeebaf53a`](https://github.com/openshift/velero/commit/cdaeeebaf53abf2a6658fd9053955aa238ac958b) Merge pull request #485 from kaovilai/fix-cves-oadp-1.4
  - [`1e2f97884033`](https://github.com/openshift/velero/commit/1e2f97884033507876e9d0aadcdb2c653ee97683) UPSTREAM: <drop>: Drop coverprofile, update golangci-lint to v2.5.0, fix envtest
  - [`c27edc4e1465`](https://github.com/openshift/velero/commit/c27edc4e1465e6a463de1cfac0fbd9de94145c8a) UPSTREAM: <drop>: Migrate golangci config to v2, auto-fix lint issues
  - [`8b2d9a89c173`](https://github.com/openshift/velero/commit/8b2d9a89c173db1bfd6f3d794cd9f57b8b1913ef) UPSTREAM: <drop>: Fix non-constant format string in Logf, exclude restic from goimports
  - [`3306fe8992e0`](https://github.com/openshift/velero/commit/3306fe8992e023c7541a27cbacfb2db26cd9ec9e) Merge pull request #500 from kaovilai/drop-coverprofile-update-lint-envtest-oadp-1.4
  - [`7d8f9d407bf2`](https://github.com/openshift/velero/commit/7d8f9d407bf224b35db1b5a7e8d140c78e285a3e) [oadp-1.4] Optimize VSC handle readiness polling for VSS backups (cp from upstream 1.18) (#502)
  - [`6d2dbbbb9615`](https://github.com/openshift/velero/commit/6d2dbbbb96151c71dfa5e4fbd1b48c2849b740ea) Fix CSI snapshot rate limiter context deadline errors
  - [`ea5de9549ff4`](https://github.com/openshift/velero/commit/ea5de9549ff4e8643c9ad206f3de204c7cf4fa14) Merge pull request #511 from openshift-cherrypick-robot/cherry-pick-510-to-oadp-1.4
  - [`ae239287647e`](https://github.com/openshift/velero/commit/ae239287647e94f402dee609fd4be01183d37fe8) Upgrade Go module dependencies to address the following CVEs:
  - [`3499c26e8a92`](https://github.com/openshift/velero/commit/3499c26e8a92ded58e2c626fcb9ec72b1e1a333f) Merge pull request #522 from weshayutin/oadp1410cve
  - [`a8d6fe49fd74`](https://github.com/openshift/velero/commit/a8d6fe49fd74d87e3fc1129922067da888aa93e0) Add joeavaikath to OWNERS
  - [`71b0dd2a5f11`](https://github.com/openshift/velero/commit/71b0dd2a5f11ebf46991b8d72d8d67c0b3870520) Merge pull request #531 from Joeavaikath/owners-add-joeavaikath-oadp-1.4
  - [`65579e783fd3`](https://github.com/openshift/velero/commit/65579e783fd3b69e5f5177f1659e88e246353cbb) UPSTREAM: <carry>: fix context leak in backupper_test.go
  - [`d5ec4d68b067`](https://github.com/openshift/velero/commit/d5ec4d68b067daa8d92e0fd30cc22be84d0412e0) Merge pull request #535 from Joeavaikath/fix-context-cancel-vet
  - [`6b601ec06ff4`](https://github.com/openshift/velero/commit/6b601ec06ff4cb4436d55296804307e95dce9bd1) UPSTREAM: <drop>: Updating go modules
  - [`bcd303bee7fb`](https://github.com/openshift/velero/commit/bcd303bee7fbf8341d671e0dfd68a8402a1447a1) UPSTREAM: <drop>: update restic @ 739af56b3 (branch oadp-1.4)
  - [`02e76233ddfa`](https://github.com/openshift/velero/commit/02e76233ddfa326638c849d9da15e36c902277c8) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`d2360cc9d557`](https://github.com/openshift/velero/commit/d2360cc9d557c3007c5cd888e679f0c8c3ece646) Merge pull request #536 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `e07d5b7de567` → `3b709ad463d9`
  - [`4f06d71a97b7`](https://github.com/migtools/kopia/commit/4f06d71a97b7fec994cc87171796acbe8aa8c667) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`8cb74ddf8617`](https://github.com/migtools/kopia/commit/8cb74ddf8617538dde0df13967860063a237ebc5) Merge pull request #12 from kaovilai/oadp-1.4-go1.25.8
  - [`f3b4bb08f65c`](https://github.com/migtools/kopia/commit/f3b4bb08f65c64490feebd4144343755c90a23b8) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`3b709ad463d9`](https://github.com/migtools/kopia/commit/3b709ad463d9d98645a6a6eae87bc3c791686797) Merge pull request #31 from migtools/oadp1410cve
- :x: no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.4/images
- :warning: not in image-references; add entry to https://github.com/openshift/oadp-operator/blob/oadp-1.4/bundle/image-references

**openshift-velero-plugin**
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/openshift-velero-plugin

## :construction: Wave 5 — Final Dependents (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 5/6 | — | [2026-07-06](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `e07d5b7de567` → `3b709ad463d9`
  - [`4f06d71a97b7`](https://github.com/migtools/kopia/commit/4f06d71a97b7fec994cc87171796acbe8aa8c667) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`8cb74ddf8617`](https://github.com/migtools/kopia/commit/8cb74ddf8617538dde0df13967860063a237ebc5) Merge pull request #12 from kaovilai/oadp-1.4-go1.25.8
  - [`f3b4bb08f65c`](https://github.com/migtools/kopia/commit/f3b4bb08f65c64490feebd4144343755c90a23b8) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`3b709ad463d9`](https://github.com/migtools/kopia/commit/3b709ad463d9d98645a6a6eae87bc3c791686797) Merge pull request #31 from migtools/oadp1410cve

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
