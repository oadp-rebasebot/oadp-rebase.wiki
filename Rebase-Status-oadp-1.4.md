# OADP Rebase Status: oadp-1.4

_Generated 2026-07-02 09:58 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**1/12 repos ready (8%)** | 19 errors | 2 warnings

### :construction: Velero Tag Alignment

6/7 repos at or after `v1.14.0` (`2fc6300f2239`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`2a19a7bf1ac3`](https://github.com/openshift/velero/commit/2a19a7bf1ac3) | :x: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`58873ca30add`](https://github.com/openshift/velero/commit/58873ca30add) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452) | :white_check_mark: |


## :construction: Wave 1 — Independent Dependencies (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

**kopia**
- :x: no rebase config for migtools/kopia on branch oadp-1.4
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/kopia (inferred, no config)

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-07-02)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-07-02)

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | — | ❌ | [1.23.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | ❌ | ✅ | ❌ | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-4) | — | ❌ | ⚠️ N/A | — | ✅ | — | — |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | [2026-07-02](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | [#149](https://github.com/openshift/velero-plugin-for-aws/pull/149) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | ✅ | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | [#151](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/151) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | [#147](https://github.com/openshift/velero-plugin-for-gcp/pull/147) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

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
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/oadp-operator

**velero-plugin-for-aws**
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

**velero-plugin-for-gcp**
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

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-4) | [#357](https://github.com/migtools/oadp-non-admin/pull/357) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-non-admin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/3 | [2026-07-02](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | ❌ |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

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
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2a19a7bf1ac3` → `d2360cc9d557`
  - [`dcf760d5f19e`](https://github.com/openshift/velero/commit/dcf760d5f19e44e83839b19b7c7a5f56ff386dc3) issue 7648:avoid snapshot leak on expose failure
  - [`ab57112347af`](https://github.com/openshift/velero/commit/ab57112347afa45246aefa7b5f8f92035d82b75c) Merge pull request #7654 from blackpiglet/fix_push_action
  - [`3c377bc3ec5d`](https://github.com/openshift/velero/commit/3c377bc3ec5dcda7820086a94cb14b61e0789f3a) Merge pull request #7630 from reasonerjt/restore-vol-info
  - [`59eeec268be0`](https://github.com/openshift/velero/commit/59eeec268be06fe0820f917056b95b801226c2e6) Update CSI document. Remove the CSI plugin verifier.
  - [`43aa89256b98`](https://github.com/openshift/velero/commit/43aa89256b981e9341efc316d9e40028abbdd540) Merge pull request #7656 from blackpiglet/csi_doc_change
  - [`c888f51817c7`](https://github.com/openshift/velero/commit/c888f51817c776df67f1ed18974fdee70ba4c192) Merge pull request #7662 from Lyndon-Li/issue-fix-7648
  - [`30995bcbd29f`](https://github.com/openshift/velero/commit/30995bcbd29f7a50de498ceb4112ecdd4999f9b4) Add more UT for the CSI plugins.
  - [`d3cc42d577e6`](https://github.com/openshift/velero/commit/d3cc42d577e62c2d676f7c86d7690a0115c095d7) Change the timeout handling code due to third-party package change
  - [`1b3fe95980ba`](https://github.com/openshift/velero/commit/1b3fe95980ba17c25b8af249be6093abb417be97) Bump up golang to v1.22
  - [`74e355f3c89a`](https://github.com/openshift/velero/commit/74e355f3c89a882228d467bd03bae56151c21467) Merge pull request #7661 from blackpiglet/merge_csi_ut
  - [`d0350960b6bb`](https://github.com/openshift/velero/commit/d0350960b6bbba3679fbaa4208ce612092213d12) Fix some comments
  - [`f3295ccf080a`](https://github.com/openshift/velero/commit/f3295ccf080aebec26830d3d8ee84402c9eebb37) Merge pull request #7666 from reasonerjt/bumpup-to-go1.22-new
  - [`f5e2552c5a68`](https://github.com/openshift/velero/commit/f5e2552c5a686e3b3b8875feeac601d4ab2c9b87) Add maintenance job doc
  - [`8754e2760857`](https://github.com/openshift/velero/commit/8754e27608571fddcb6303d7c2a9b3e6c2266694) Merge pull request #7678 from eveneast/main
  - [`0e5536370ff9`](https://github.com/openshift/velero/commit/0e5536370ff9628bf6cc28fd14f8b93df93f9e4c) Merge pull request #7655 from qiuming-best/v1.14-doc
  - [`28552258ae28`](https://github.com/openshift/velero/commit/28552258ae28a6ae46ba6dd7311652922fbc39d7) Wait for results of restore exec hook executions in Finalizing phase instead of InProgress phase
  - [`40b0683dfc01`](https://github.com/openshift/velero/commit/40b0683dfc01fcf2d2793ee57d1cdf5b659fb714) Use specific credential rather than the credential chain for Azure
  - [`facfb9552fb2`](https://github.com/openshift/velero/commit/facfb9552fb24d041be05c8344d2b2e49aefbd3d) migrating to sdk/resourcemanager/**/arm** from services/**/mgmt/** (#7596)
  - [`61706ee2eacd`](https://github.com/openshift/velero/commit/61706ee2eacd7cc89f0e7fb60c9dfbc369ed0b2b) Bump actions/upload-artifact from 2 to 4
  - [`08d0c01f752d`](https://github.com/openshift/velero/commit/08d0c01f752d3a7d4b41c47bea51984daf30a563) Bump kentaro-m/auto-assign-action from 1.1.1 to 2.0.0
  - [`cff5b65ce735`](https://github.com/openshift/velero/commit/cff5b65ce73589e02bfa6021fcd3bbb7b03cd6be) Bump codecov/codecov-action from 2 to 4
  - [`5023f5ae26c0`](https://github.com/openshift/velero/commit/5023f5ae26c02f74306e5680d8ff05a748742232) Bump docker/setup-qemu-action from 1 to 3
  - [`61ca69891f20`](https://github.com/openshift/velero/commit/61ca69891f202e7694b0cef6f1c4b3d30bb97daf) Bump necojackarc/auto-request-review from 0.7.0 to 0.13.0
  - [`aa494e8c6f40`](https://github.com/openshift/velero/commit/aa494e8c6f401e8dcc55c0505e0721e97d4b6a58) Document plugin release plans as part of roadmap/milestone #6629
  - [`6e5b43859121`](https://github.com/openshift/velero/commit/6e5b438591214dcd47698799426f1358f6b056ca) Merge pull request #7685 from vmware-tanzu/dependabot/github_actions/necojackarc/auto-request-review-0.13.0
  - [`d9651ab882a9`](https://github.com/openshift/velero/commit/d9651ab882a944e384c3d0d81a3b083a49e397c4) Merge pull request #7683 from vmware-tanzu/dependabot/github_actions/codecov/codecov-action-4
  - [`1de2bfe31028`](https://github.com/openshift/velero/commit/1de2bfe310283d7433732a8208a208ab215005c2) Merge pull request #7682 from vmware-tanzu/dependabot/github_actions/kentaro-m/auto-assign-action-2.0.0
  - [`d8e34197542d`](https://github.com/openshift/velero/commit/d8e34197542d88adbc1edc10796e577dc1e9564c) Merge pull request #7681 from vmware-tanzu/dependabot/github_actions/actions/upload-artifact-4
  - [`557ed915f3fc`](https://github.com/openshift/velero/commit/557ed915f3fc4b17da035442515a7de062642554) Merge pull request #7684 from vmware-tanzu/dependabot/github_actions/docker/setup-qemu-action-3
  - [`bc29471ed6e9`](https://github.com/openshift/velero/commit/bc29471ed6e94eda2129a7a070080b4f11b420de) Merge pull request #7619 from allenxu404/post_restore_hook_enhancement
  - [`2197cab3dbf1`](https://github.com/openshift/velero/commit/2197cab3dbf1038b7afe363284d7b9e18c9300dc) Display CSI snapshot restores in restore describe
  - [`498a239e5bd3`](https://github.com/openshift/velero/commit/498a239e5bd336990cc15dc4d0021a8c769fa685) Modify hook docs for clarity on displaying hook execution results (#7679)
  - [`45b1b8705567`](https://github.com/openshift/velero/commit/45b1b8705567d1bb751433311fb1d0974d1bade7) pin kopia to 0.17.0
  - [`224fc61987a1`](https://github.com/openshift/velero/commit/224fc61987a1839cac39f96fe3e75004189aaac4) Merge pull request #7680 from ywk253100/240415_azure
  - [`b46fc6b4c7e5`](https://github.com/openshift/velero/commit/b46fc6b4c7e5ca86e8c57490490a87d4de064a3b) Merge pull request #7692 from Lyndon-Li/pin-kopia-0.17.0
  - [`f04fbbcc41d1`](https://github.com/openshift/velero/commit/f04fbbcc41d1e5c5802699c6f1efc964431248f6) Merge pull request #7687 from reasonerjt/restore-desc-vol-info
  - [`f1f0c8e5a79b`](https://github.com/openshift/velero/commit/f1f0c8e5a79b5970665f16c42d626e2c682b95c9) Add size for DataMovement.
  - [`2eeaf4d55eae`](https://github.com/openshift/velero/commit/2eeaf4d55eae94dba165ce3213f018777432972f) Modify namespace filter logic for backup with label selector.
  - [`a0fb7398cfeb`](https://github.com/openshift/velero/commit/a0fb7398cfeb5c4bc22e0c429fadc18046085bdc) Merge makefile for e2e perf test
  - [`884bcbec9839`](https://github.com/openshift/velero/commit/884bcbec9839601639eb7f7c31d87faf94abadd0) Fix the typecheck error reported by the lint GitHub action.
  - [`22b94654a440`](https://github.com/openshift/velero/commit/22b94654a440027dbcccea469aecc306e6064367) Merge pull request #7686 from kaovilai/release-plan-plugin
  - [`a01ef11c92f1`](https://github.com/openshift/velero/commit/a01ef11c92f18c6136a9b40ef4f23d51de1e369c) Fix CVEs reported in GitHub security.
  - [`776efc4460f2`](https://github.com/openshift/velero/commit/776efc4460f26b6b4fec8f7e9505d68e126ab55d) issue 7712: don't append nil error for BatchForget of restic path
  - [`9be2cdb6fee4`](https://github.com/openshift/velero/commit/9be2cdb6fee4d2f13e54af5088c0d5bade66f326) Merge pull request #7711 from blackpiglet/resolve_security_alert_202404
  - [`d6a7319ff96f`](https://github.com/openshift/velero/commit/d6a7319ff96f7002ec9095158d99dea83e47aea4) Merge pull request #7713 from Lyndon-Li/issue-fix-7712
  - [`a3bd26acd930`](https://github.com/openshift/velero/commit/a3bd26acd930320c013fefd8e85af713a40a7107) Remove CSI plugin in E2E test
  - [`9d66438c1f37`](https://github.com/openshift/velero/commit/9d66438c1f3798f72f552ae0a573d09fff2bcf5b) Merge pull request #7710 from danfengliu/rm-csi-plugin
  - [`5f9c53af6e1b`](https://github.com/openshift/velero/commit/5f9c53af6e1be34ec909e73cb3026581d48dc271) Merge pull request #7697 from blackpiglet/backup_volumeinfo_cli_update
  - [`da2267fa3d9b`](https://github.com/openshift/velero/commit/da2267fa3d9b34adb5e3e5d7c53db26054869902) Bump up the version of KinD and k8s in github actions
  - [`01f25db1b494`](https://github.com/openshift/velero/commit/01f25db1b494941018c2d82bbe345c91371dc5d5) Bump jpmcb/prow-github-actions from 1.1.2 to 1.1.3
  - [`2c9ff8b6d196`](https://github.com/openshift/velero/commit/2c9ff8b6d196bf3b740df3beed769668d31eb414) Bump actions/stale from 6.0.1 to 9.0.0
  - [`8c7f7590026a`](https://github.com/openshift/velero/commit/8c7f7590026a494345a93b0b9c91d3e516fedc8c) Bump github/codeql-action from 2 to 3
  - [`eed655dddd0c`](https://github.com/openshift/velero/commit/eed655dddd0cdda3796d05e02e87a035fc827174) Bump actions/checkout from 2 to 4
  - [`6550fc94bca7`](https://github.com/openshift/velero/commit/6550fc94bca7014b087cd0858d5c8ec08b448bda) Bump cirrus-actions/rebase from 1.3.1 to 1.8
  - [`8a3f2f41e461`](https://github.com/openshift/velero/commit/8a3f2f41e46134a455236d303ee084d87464d43d) Fix 1.14 nightly issues
  - [`cc3f32410c11`](https://github.com/openshift/velero/commit/cc3f32410c119ffa017671a04dbcc63d551cae4e) Merge pull request #7720 from vmware-tanzu/dependabot/github_actions/jpmcb/prow-github-actions-1.1.3
  - [`9e84926bf1e3`](https://github.com/openshift/velero/commit/9e84926bf1e3cd800ad93ebe20679dbfda45a302) Merge pull request #7722 from vmware-tanzu/dependabot/github_actions/github/codeql-action-3
  - [`7a72fe3be06a`](https://github.com/openshift/velero/commit/7a72fe3be06a8f95e0b72b9f51abdadb16e8688d) Merge pull request #7721 from vmware-tanzu/dependabot/github_actions/actions/stale-9.0.0
  - [`e7a9d2e45704`](https://github.com/openshift/velero/commit/e7a9d2e4570467c706ccfca7d44e0cc35530bc1d) Merge pull request #7723 from vmware-tanzu/dependabot/github_actions/actions/checkout-4
  - [`7fd365c29d23`](https://github.com/openshift/velero/commit/7fd365c29d2324af6a4b8d3829618c8fc287a0eb) Merge pull request #7724 from vmware-tanzu/dependabot/github_actions/cirrus-actions/rebase-1.8
  - [`d16003695a2e`](https://github.com/openshift/velero/commit/d16003695a2e7df91a922f3df32a994123b476f4) Merge pull request #7702 from reasonerjt/update-kind-k8s
  - [`e718a1325d03`](https://github.com/openshift/velero/commit/e718a1325d03dba58e5f07b52f089499fe2b6a19) Merge pull request #7727 from danfengliu/fix-1.14-nightly-issues
  - [`8d2bef2486db`](https://github.com/openshift/velero/commit/8d2bef2486db8a4d2c253dc684a4ad8c49e4d7c8) Extend Volume Policies feature to support more actions
  - [`01a2d952ac49`](https://github.com/openshift/velero/commit/01a2d952ac4944b17017174bb810929efea2bddd) Merge pull request #7664 from shubham-pampattiwar/vol-policy-extension-impl
  - [`c894b4bff128`](https://github.com/openshift/velero/commit/c894b4bff128bd6d6da210ecb07bda5885638b98) Update hackmd link for community meeting notes
  - [`159a49f0b2b9`](https://github.com/openshift/velero/commit/159a49f0b2b93d54e18c37ff8782147cc28bd091) Merge pull request #7733 from yanji09/update-hackmd-link-for-community-meeting-notes
  - [`bffe4f9f56ba`](https://github.com/openshift/velero/commit/bffe4f9f56ba16230441f1f16231ae48f4f80866) Add Schedule.spec.pause to docs
  - [`6f7807cb5298`](https://github.com/openshift/velero/commit/6f7807cb52986eac392cb90450461e9838eebc52) Merge pull request #7740 from kaovilai/schedule-docs-pause
  - [`5eae54276224`](https://github.com/openshift/velero/commit/5eae54276224f83c5b0996157b187067a475d934) Fix maintenance job launched immediately after prune error
  - [`82fc557bd112`](https://github.com/openshift/velero/commit/82fc557bd112ae492506798cf58693a7c6998cc3) Add checkpoint of VSC for data movement migration test
  - [`a798182d61d4`](https://github.com/openshift/velero/commit/a798182d61d4ca5a82cab37ffbd7b325ef8b7c09) Merge pull request #7590 from danfengliu/add-vsc-checkpoint-for-migration-test
  - [`8f78aaa5f67b`](https://github.com/openshift/velero/commit/8f78aaa5f67b65bea966c8d1ef78117165e22d63) Merge pull request #7745 from qiuming-best/maintenance-job-fix
  - [`516d06c7d1c1`](https://github.com/openshift/velero/commit/516d06c7d1c104a441b326ca9e3dce2e21f54897) Bump actions/cache from 2 to 4
  - [`4d48273a2496`](https://github.com/openshift/velero/commit/4d48273a24969b748b6c2c68f376928053188102) Bump golangci/golangci-lint-action from 4 to 5 (#7756)
  - [`e1bef5b6c271`](https://github.com/openshift/velero/commit/e1bef5b6c271ab89bb6ff004124a87a482820d6b) Add existingResourcePolicy restore CR validation to controller.
  - [`a90c0a420b5a`](https://github.com/openshift/velero/commit/a90c0a420b5a5ee4d8f45fd1658359849c7e6fe9) fix `/kind changelog-not-required`
  - [`0a5c6db2b901`](https://github.com/openshift/velero/commit/0a5c6db2b901871ba19ae96dd274dff2183686ba) issue 7535: don't skip must have resources for label selector
  - [`55f47c801ad7`](https://github.com/openshift/velero/commit/55f47c801ad77a687c170ec41f2c59b8dff22445) Merge branch 'main' into issue-fix-7535
  - [`dda6c1f37bbf`](https://github.com/openshift/velero/commit/dda6c1f37bbf9476f5506c58a415fff20cec2cf9) Merge pull request #7769 from mmorel-35/kind/changelog-not-required
  - [`e91d9b906c4f`](https://github.com/openshift/velero/commit/e91d9b906c4f65c40532332ce573a6d1f71b76cb) Maintenance job should not be launched if the repo already has a running one
  - [`3cbf2eb4e257`](https://github.com/openshift/velero/commit/3cbf2eb4e257c01443b8f619ebb917fcc6a10b8d) Merge pull request #7752 from qiuming-best/maintenance-job-start-fix
  - [`61c4d7b14858`](https://github.com/openshift/velero/commit/61c4d7b14858d8002e4d480b40a155e6143fdb5d) Add checkpoint for FS backup deletion test
  - [`43d1568be630`](https://github.com/openshift/velero/commit/43d1568be6305f8644d28fbf6053def94582d48e) Merge pull request #7621 from danfengliu/add-checkpoint-in-fs-backup-deletion
  - [`0d85a647b5a4`](https://github.com/openshift/velero/commit/0d85a647b5a4d3b812d3669056eff3a0f539e282) Merge pull request #7772 from Lyndon-Li/issue-fix-7535
  - [`a628cb525f22`](https://github.com/openshift/velero/commit/a628cb525f2234b7388f1cb5b5b2046ae44f03cd) Add E2E test for parallel files upload and download
  - [`3650337fffb5`](https://github.com/openshift/velero/commit/3650337fffb531a747f1f7a62d029c8b36414050) split labels configurations add more prow commands
  - [`b8a48c0ef870`](https://github.com/openshift/velero/commit/b8a48c0ef870e2b927612cd62f4f0f6d41be5acc) Merge pull request #7691 from qiuming-best/e2e-parallel-upload-download
  - [`7563a453fb96`](https://github.com/openshift/velero/commit/7563a453fb962382c7b1c456ddb2a6645cdd9493) Merge pull request #7701 from qiuming-best/merge-makefile
  - [`2c6853b6e898`](https://github.com/openshift/velero/commit/2c6853b6e898b2609f67d481d0a24b7c7bb98408) Surface errors when waiting for backupRepository
  - [`f7c024418373`](https://github.com/openshift/velero/commit/f7c0244183733d074ac14abe0d5c2bd84efda924) Merge pull request #7776 from mmorel-35/kind/changelog-not-required
  - [`14e98b89add4`](https://github.com/openshift/velero/commit/14e98b89add4d9d5f65eabcec23e043fd4a0e050) Migrate from github.com/Azure/azure-storage-blob-go to github.com/Azure/azure-sdk-for-go/sdk/storage/azblob
  - [`173f70479673`](https://github.com/openshift/velero/commit/173f70479673f9880464f5a5d52e443beddd09e9) golangci-lint(noctx): fix test files
  - [`3c937d42dd73`](https://github.com/openshift/velero/commit/3c937d42dd7343558620ae35b61d6746557b1e78) ignore .git dir when formatting
  - [`85495eef48f3`](https://github.com/openshift/velero/commit/85495eef48f31e55baa73a9bb44e2c121120a263) Fix makefile param issue
  - [`1ca1178f765a`](https://github.com/openshift/velero/commit/1ca1178f765a6fecf13b1a1e45e4ea93d334451f) Merge pull request #7788 from danfengliu/fix-makefile-param-issue
  - [`3c37c843f832`](https://github.com/openshift/velero/commit/3c37c843f8324367e95379156a687fe40ed9fc08) Merge pull request #7591 from mmorel-35/noctx
  - [`ef8f3b5cb8fb`](https://github.com/openshift/velero/commit/ef8f3b5cb8fb4669e9167f0beed27d484ecfd33d) Modify the wrong ConfigMap name in v1.13 node-agent-concurrency document.
  - [`23135d0d21d9`](https://github.com/openshift/velero/commit/23135d0d21d9ed5e8afbb9bea9d0c7a815b14b11) Merge pull request #7790 from blackpiglet/modify_nodeagent_cocurrency
  - [`0b5f10efbeff`](https://github.com/openshift/velero/commit/0b5f10efbeffd1b07d13d6e01265e8e9cb961837) Merge pull request #7598 from mmorel-35/azure-storage-blob-go
  - [`7e19cdbcc6af`](https://github.com/openshift/velero/commit/7e19cdbcc6af2d37897580605208b0de4831b3c0) Merge pull request #7757 from kaovilai/addExistingResourcePolicyRestoreCRValidation
  - [`93216e4a3a29`](https://github.com/openshift/velero/commit/93216e4a3a296e6be63635018077785516083a7d) Bump golangci/golangci-lint-action from 5 to 6 (#7791)
  - [`27392d34114d`](https://github.com/openshift/velero/commit/27392d34114dd3e7b0162c0d7df753d84ac4aa53) Support more PROW commands. (#7784)
  - [`bc1e88cb2744`](https://github.com/openshift/velero/commit/bc1e88cb2744eaeb185387b9e173fe54a469d1b5) rename golangci-lint config file and use golangci-lint-action to lint
  - [`6c2b66b480f1`](https://github.com/openshift/velero/commit/6c2b66b480f1f58e08f62c8a0e8ae820a9cd02c6) Modify the wrong ConfigMap name in v1.13 node-agent-concurrency document. (#7715)
  - [`cdd5a4fdba19`](https://github.com/openshift/velero/commit/cdd5a4fdba19b14edf1c68b8f71f5e31a4eb45de) Merge pull request #7755 from vmware-tanzu/dependabot/github_actions/actions/cache-4
  - [`a0b7382e5af6`](https://github.com/openshift/velero/commit/a0b7382e5af6ede660f732d7f232e34def09e468) Merge pull request #7595 from mmorel-35/golangci-lint-config
  - [`65a831ed6756`](https://github.com/openshift/velero/commit/65a831ed675665ea2ccf4b371e4dad3cac351636) Merge pull request #7762 from kaovilai/waitBackupRepoErrsVerbose
  - [`291d55f154e1`](https://github.com/openshift/velero/commit/291d55f154e1ad92f8e713b000942860b0e6068b) Bump the E2E upgrade and migration test version.
  - [`f65418824395`](https://github.com/openshift/velero/commit/f654188243950d129d001783e58af5af7a1fbd8c) Merge pull request #7802 from blackpiglet/bump_e2e_migration_and_update_test_version
  - [`8b6c89cd4e79`](https://github.com/openshift/velero/commit/8b6c89cd4e796b2f965cea999945824288132cc0) Fix backup log to show error string, not index
  - [`059effce9783`](https://github.com/openshift/velero/commit/059effce9783b7573dcbc57de2df70359a540467) Add change log 7805
  - [`1ffb6a9d66f8`](https://github.com/openshift/velero/commit/1ffb6a9d66f8eee61dfd26ec0ea594d183b2b503) Update the doc upgrade-to-1.14
  - [`b4b0b9d9c8f4`](https://github.com/openshift/velero/commit/b4b0b9d9c8f4d35e7a1462c2131a56efcbb141e0) Merge pull request #7807 from reasonerjt/upgrade-doc-114
  - [`270666775050`](https://github.com/openshift/velero/commit/270666775050baba259a942c736c773b68ef133b) add documentation for extension of volume policy feature
  - [`5943d385c1f6`](https://github.com/openshift/velero/commit/5943d385c1f6cfda2ecfea44ccaaf0f5c11ebb9f) Merge pull request #7779 from shubham-pampattiwar/vol-policy-extension-docs
  - [`49eab81807e3`](https://github.com/openshift/velero/commit/49eab81807e3d263210ce0210c9c5120d928077c) Merge pull request #7805 from piny940/fix-backuplog-error
  - [`a91d2cb03673`](https://github.com/openshift/velero/commit/a91d2cb036738263d416463d7cc13ac63915d92f) Modify the volume helper logic.
  - [`0e7fb402cd64`](https://github.com/openshift/velero/commit/0e7fb402cd64b4b3344f838922621e3dcdd2d789) Merge pull request #7794 from blackpiglet/modify_volume_helper
  - [`349c8f26c62b`](https://github.com/openshift/velero/commit/349c8f26c62bec5973bbf03aca826dc8833268ef) Update README and move the implemented Designs for v1.14
  - [`2276f3e7df97`](https://github.com/openshift/velero/commit/2276f3e7df97e1ea314ac105d8e74bce4c0d72c1) User doc for v1.14
  - [`62c7fef82742`](https://github.com/openshift/velero/commit/62c7fef8274260f6e5349197058666f01e12a60a) Merge pull request #7814 from reasonerjt/update-reamde-v114
  - [`05a6354bc827`](https://github.com/openshift/velero/commit/05a6354bc8273b4d43331744b99978de32cd3276) Merge pull request #7816 from reasonerjt/doc-for-v114-new
  - [`8c9410cff1a8`](https://github.com/openshift/velero/commit/8c9410cff1a8e7b4aaad7e017487d6b8692a60d6) Fix minor issue in doc for v1.14
  - [`9ac9e0d7b30c`](https://github.com/openshift/velero/commit/9ac9e0d7b30c277e269a9816670284603d052e6c) Merge pull request #7819 from reasonerjt/fix-doc-v114
  - [`bd68bb4936c4`](https://github.com/openshift/velero/commit/bd68bb4936c4ce4dea15bc2d8e705956188f4031) Update changelog for v1.14
  - [`aae7bb00e4c6`](https://github.com/openshift/velero/commit/aae7bb00e4c651ed4da54def111c8e81dc1be1f1) Merge pull request #7820 from reasonerjt/changelog-v114
  - [`892fa79051e7`](https://github.com/openshift/velero/commit/892fa79051e78300ae86686b620778fc46042d5a) Fix the problems found by codespell
  - [`7d22548d7a7c`](https://github.com/openshift/velero/commit/7d22548d7a7ceb3f66355c2935f0381b86c024d7) Merge pull request #7824 from reasonerjt/fix-codespell-1.14
  - [`74966d0e2c1f`](https://github.com/openshift/velero/commit/74966d0e2c1f8244c4b542de089b38acca244096) Pin the version of Golang and base image
  - [`9164bc95a403`](https://github.com/openshift/velero/commit/9164bc95a40362534cc934ca1e101536df021621) Merge pull request #7821 from reasonerjt/pin-image-1.14
  - [`1f1ccab94814`](https://github.com/openshift/velero/commit/1f1ccab948149560a2b08e772bd2277471818c3a) Fix issue in "git status" in goreleaser.sh
  - [`952f713b3bf7`](https://github.com/openshift/velero/commit/952f713b3bf79d3c7f2ae4170efdf09818c9dad1) Merge pull request #7830 from reasonerjt/fix-git-release-issue-1.14
  - [`54d5dabdda46`](https://github.com/openshift/velero/commit/54d5dabdda462d45d73c2f0c4a5214779b61c555) avoid unnecessary repo connect for maintenance
  - [`ce16acb12ebc`](https://github.com/openshift/velero/commit/ce16acb12ebcb98ba3653eb3c4829e7e8908f9dc) Merge pull request #7847 from Lyndon-Li/release-1.14
  - [`f6367ca39631`](https://github.com/openshift/velero/commit/f6367ca3963105969b9744442efa4045685fa26d) Use PVC to track the CSI snapshot in restore
  - [`21366795d147`](https://github.com/openshift/velero/commit/21366795d147348b66a31a9e905de202222c9492) Merge pull request #7852 from reasonerjt/fix-7849-1.14
  - [`f61c8b90424c`](https://github.com/openshift/velero/commit/f61c8b90424ccda0b27481c58dd6927b05967374) Add checks for csisnapshot for vol_info population
  - [`a65005996a8a`](https://github.com/openshift/velero/commit/a65005996a8a03fd087d5901b4bb02d191e107bd) Update release note of 1.14
  - [`bf778c7d214a`](https://github.com/openshift/velero/commit/bf778c7d214aaa5936e28f1d969fc127e3211d85) Merge pull request #7875 from reasonerjt/fix-restore-crash-1.14
  - [`d20bd165a922`](https://github.com/openshift/velero/commit/d20bd165a922760af87c476cf40e5a3d29bc8c19) Skip parallel files upload and download test for Restic case.
  - [`08fea6e99449`](https://github.com/openshift/velero/commit/08fea6e994496e94c37afb5a167f4de2cadaf38f) Merge branch 'release-1.14' into update-release-note-1.14
  - [`0d3657240ad6`](https://github.com/openshift/velero/commit/0d3657240ad6e35640f301b3e722cbc27e080bdd) Merge pull request #7876 from reasonerjt/update-release-note-1.14
  - [`200f16e539e2`](https://github.com/openshift/velero/commit/200f16e539e2a3d1116f40e41e0461abcda61156) Merge branch 'release-1.14' into update_e2e_for_1_14
  - [`2fc6300f2239`](https://github.com/openshift/velero/commit/2fc6300f2239f250b40b0488c35feae59520f2d3) Merge pull request #7860 from blackpiglet/update_e2e_for_1_14
  - [`d21d41382964`](https://github.com/openshift/velero/commit/d21d4138296443eae202a53df9c24b396f34e06e) Don't consider unschedulable pods unrecoverable
  - [`583cd8b2e96a`](https://github.com/openshift/velero/commit/583cd8b2e96ae669fa6a44eb8c491c64ec7b2571) Merge pull request #7926 from sseago/unschedulable-backport
  - [`4056a969a94d`](https://github.com/openshift/velero/commit/4056a969a94d360be8886db68fbb16a7157e1e1a) issue 7904:and limitation clarification for change PVC selected-node feature
  - [`5c413ec3a923`](https://github.com/openshift/velero/commit/5c413ec3a9231dae7bad34f1ff3d24be01079a7d) Merge pull request #7949 from Lyndon-Li/release-1.14
  - [`1fd959d75210`](https://github.com/openshift/velero/commit/1fd959d75210434a72c299206f0ea4a2ade1ca71) Expose the VolumeHelper to third-party plugins.
  - [`77b3c8f10dc7`](https://github.com/openshift/velero/commit/77b3c8f10dc75077bf76038e511ba655ae72d458) Merge pull request #7944 from blackpiglet/7818_fix
  - [`dcf4e1f10b39`](https://github.com/openshift/velero/commit/dcf4e1f10b39eb5813018ebfd31fa88246a0991f) Check whether the volume's source is PVC before fetching its PV.
  - [`163ee42067f1`](https://github.com/openshift/velero/commit/163ee42067f107060943bac315bf37ec0072a054) Merge pull request #7976 from blackpiglet/7929_1.14_fix
  - [`57377f9d698c`](https://github.com/openshift/velero/commit/57377f9d698c4741a7173f593d72a3af0dd92b7a) Check whether the namespaces specified in namespace filter exist.
  - [`80a5b51c2e49`](https://github.com/openshift/velero/commit/80a5b51c2e494faa874ce6fc28ce2a45dfa6c5a5) Merge pull request #7998 from blackpiglet/7928_fix_1.14
  - [`1c7412db85c3`](https://github.com/openshift/velero/commit/1c7412db85c3b7b60619d0b40203087857f2c134) Reset VolumeSnapshotRef in Backup Sync Flow (#8004)
  - [`7cb5b960190a`](https://github.com/openshift/velero/commit/7cb5b960190a7cb4cc490b3e5b0f72bf222a7f0f) Skip PV patch step in Restoe workflow for WaitForFirstConsumer VolumeBindingMode Pending state PVCs (#7953)
  - [`0c38aa26bc51`](https://github.com/openshift/velero/commit/0c38aa26bc51afdfd953b8257004c6c527cc36c1) Merge pull request #8006 from shubham-pampattiwar/skip-pv-patch-wffc-1.14
  - [`386fbb1ea6d0`](https://github.com/openshift/velero/commit/386fbb1ea6d087ff35ff38aa60a4a67054d3cdf4) Reuse existing plugin manager for get/put volume info
  - [`54df263094fd`](https://github.com/openshift/velero/commit/54df263094fd2de2b69763330c5a83d44af78126) fix linter check error (#8014)
  - [`89a536382b00`](https://github.com/openshift/velero/commit/89a536382b00733160299a0d56ea76bcb63660a7) update changelog filename
  - [`6ae34a13aa91`](https://github.com/openshift/velero/commit/6ae34a13aa911add248d8bb662d1c63d29ed5ef7) Merge pull request #8016 from sseago/plugin-leak-1.14
  - [`fea63167bc23`](https://github.com/openshift/velero/commit/fea63167bc2317c64e4ceadcdb1e5487fa794dc3) Expose PVPatchMaximumDuration timeout for custom configuration
  - [`ebafe12cb017`](https://github.com/openshift/velero/commit/ebafe12cb01731ff22c80b2e56d1fe5d7d1ee290) Merge pull request #8035 from shubham-pampattiwar/expose-pv-patch-max-timeout-rel-1.14
  - [`3dde08643512`](https://github.com/openshift/velero/commit/3dde08643512ba854037dbb416c20ee85d58e232) Avoid wrapping failed PVB status with empty message.
  - [`76a3ecc99939`](https://github.com/openshift/velero/commit/76a3ecc99939f723d62c168a9374019f6a766414) Add changelog file.
  - [`cd601cafdf5d`](https://github.com/openshift/velero/commit/cd601cafdf5d62633e252b13853b79a57138ab61) Merge pull request #8037 from mrnold/pod-volume-message-7857-1.14
  - [`fb146cd2ddb9`](https://github.com/openshift/velero/commit/fb146cd2ddb98e04d6a9424e3bb2ad29aa6c2045) Bump base image and golang version to fix CVEs.
  - [`69d950ed7795`](https://github.com/openshift/velero/commit/69d950ed77951cb403c1ba82e76707014fc8b130) Merge pull request #8118 from blackpiglet/fix_cve_for_1.14
  - [`6ae158211398`](https://github.com/openshift/velero/commit/6ae1582113987eb662c5e35fb5885b93a7d4d61a) change log for 1.14.1
  - [`8afe3cea8b70`](https://github.com/openshift/velero/commit/8afe3cea8b7058f7baaf447b9fb407312c40d2da) Merge pull request #8124 from Lyndon-Li/release-1.14
  - [`8cb1a3ec68a2`](https://github.com/openshift/velero/commit/8cb1a3ec68a242d42e2dd54575b65927d813e1cc) Ping golang/distroless image to latest version (#6679)
  - [`cc001aa7b6a3`](https://github.com/openshift/velero/commit/cc001aa7b6a3aa529fa102f8b5e2ccf052d1df14) skip subresource in resource discovery (#6688)
  - [`5dfeb19c12c3`](https://github.com/openshift/velero/commit/5dfeb19c12c39301fa11f3688cedfa12f4a2e579) fix issue 6753
  - [`029d9b9817d5`](https://github.com/openshift/velero/commit/029d9b9817d5b3e6c223af16364d3b9ff15f3ca1) Update restore controller logic for restore deletion (#6761)
  - [`f2243043c585`](https://github.com/openshift/velero/commit/f2243043c5856b6a2fba6fdf30dc7ef0214a08ff) Fix #6752: add namespace exclude check.
  - [`68c58e00694e`](https://github.com/openshift/velero/commit/68c58e00694e9a36370b9be6923bd2beb809b13a) add csi snapshot data movement doc
  - [`86a2c9df99f3`](https://github.com/openshift/velero/commit/86a2c9df99f38c36f2fd550825bb4f8c3eeaad50) Modify changelogs for v1.12
  - [`ac9758fab0ee`](https://github.com/openshift/velero/commit/ac9758fab0ee197177169551aae5862171b803bb) issue 6786:always delete VSC regardless of the deletion policy
  - [`12dd2a59d020`](https://github.com/openshift/velero/commit/12dd2a59d020db8f734e120a451ee3702d0a9a16) issue: move plugin depdending podvolume functions to util pkg
  - [`31ba24151b70`](https://github.com/openshift/velero/commit/31ba24151b70d6eb119035f66fb6bb97d2857519) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`48cdded8a534`](https://github.com/openshift/velero/commit/48cdded8a5347d03dc8dacad13264c13a2c2c436) changelog
  - [`4acec0088e2d`](https://github.com/openshift/velero/commit/4acec0088e2de35d516ae5a9079cc497f6191ce5) Add support for block volumes (#6680) (#6897)
  - [`b6364ea785ec`](https://github.com/openshift/velero/commit/b6364ea785ec0d7ccfacd5f33df1fa256afbe208) Replace the base image with paketobuildpacks image
  - [`647d43ab8f5e`](https://github.com/openshift/velero/commit/647d43ab8f5ed5fe7e4187c6fb0c86810eaff55d) issue 6734: spread backup pod evenly
  - [`73cbe46c8846`](https://github.com/openshift/velero/commit/73cbe46c8846beb027b0d020d69584a2a526bd96) Add doc links for new features to release note
  - [`9465a9ad0f05`](https://github.com/openshift/velero/commit/9465a9ad0f0520f5c93a63857756703b1dc47c2e) fix issue 6647
  - [`56a9e0e91e71`](https://github.com/openshift/velero/commit/56a9e0e91e71502dc674dbbe4ce957e8d9d4776c) Perf improvements for existing resource restore
  - [`2ae4383fc2a6`](https://github.com/openshift/velero/commit/2ae4383fc2a62cfa28fae5b599e4c2f9cabc6340) issue #6807: Retry failed create when using generateName
  - [`8e5f13d648f5`](https://github.com/openshift/velero/commit/8e5f13d648f553794e6614fada8a5a9c34de9e44) Import auth provider plugins
  - [`61ba2f6d33a6`](https://github.com/openshift/velero/commit/61ba2f6d33a61efd4e3c31181f4e5e09c54d0cc9) Add v1.12.1 changelog
  - [`0071ebc373fd`](https://github.com/openshift/velero/commit/0071ebc373fd47148a998cfd7a091a2d11afca5c) Make Windows build skip BlockMode code.
  - [`6e495bc294a9`](https://github.com/openshift/velero/commit/6e495bc294a952544cfb6c6b14d5915c27ea8749) udmrepo use region specified in BSL when s3URL is empty
  - [`d606a279d10d`](https://github.com/openshift/velero/commit/d606a279d10d797d331bd1c3d0308b0179ae2a14) Change v1.12.1 changelog
  - [`7bb84b74fc7d`](https://github.com/openshift/velero/commit/7bb84b74fc7d5317ef4008c4c1b5e6ac42c1da92) Dockerfile.ubi/travis local files
  - [`d40bf5661cb0`](https://github.com/openshift/velero/commit/d40bf5661cb07c20fdd69a7412faa66ecec4c1f9) Add BZ + Publish automation to repo (#82)
  - [`7d4bba27b2d6`](https://github.com/openshift/velero/commit/7d4bba27b2d6227b6fbff9511940d5467a96d361) remove dependabot config from fork
  - [`a006139985af`](https://github.com/openshift/velero/commit/a006139985af130fdd9e82da4eeb07de11b3b127) Create Makefile.prow
  - [`a1d010381cac`](https://github.com/openshift/velero/commit/a1d010381cac24b0d1f2eb3d09fe5a9a26984cf4) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`57c1c432010d`](https://github.com/openshift/velero/commit/57c1c432010d80c02f4b5d63e51cecb2d5bde6be) build velero-helper binary for datamover pod
  - [`b4cf71a1ba16`](https://github.com/openshift/velero/commit/b4cf71a1ba1690c6129714ba1eb7cf0574838545) restore: Use warning when Create IsAlreadyExist and Get error
  - [`75782a2421fb`](https://github.com/openshift/velero/commit/75782a2421fb784da943a45be7ae61b903789373) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`1de7b360dc2f`](https://github.com/openshift/velero/commit/1de7b360dc2fde6da9a1dea86b78f3d5ee89549e) use ubi9-latest to build
  - [`752c4ed3e223`](https://github.com/openshift/velero/commit/752c4ed3e223c5065300656adc47d91d235d6d12) OADP-4225: add tzdata to Dockerfile.ubi
  - [`2f7bdbbdd815`](https://github.com/openshift/velero/commit/2f7bdbbdd815537a8d548d17c0b0418e62b93afd) release-string for 1.14.0 (#318)
  - [`228f908e6a16`](https://github.com/openshift/velero/commit/228f908e6a16c415d13a371abdcce5b28b20036f) fix: CI
  - [`37b8584bcfa2`](https://github.com/openshift/velero/commit/37b8584bcfa20053546796e6232ac56f866593db) oadp-1.4: OADP-3227: Reconcile to fail on restore stuck in-progress (#330)
  - [`2fd0758bda43`](https://github.com/openshift/velero/commit/2fd0758bda43e8c369a6f93f12adb16697b23cbc) fix: ARM images (#332) (#335)
  - [`fef5b37d4841`](https://github.com/openshift/velero/commit/fef5b37d48413214bb067f52afb1718a1116d528) OADP-4640: Downstream only to allow override kopia default algorithms (#334)
  - [`81ccae969157`](https://github.com/openshift/velero/commit/81ccae9691573d97bfe6474206a292f71494c3a3) add missing unit test for kopia hashing algo (#337)
  - [`9ac863aaa452`](https://github.com/openshift/velero/commit/9ac863aaa452bf0e49ebd3f79b5391b57f41239c) Downgrade golang from 1.22.6 to 1.22.5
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
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/openshift-velero-plugin

## :construction: Wave 5 — Final Dependents (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/6 | [2026-07-02](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `9feb5ea03c9d` → `c6f44732952f`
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
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `1f70992d2ebe` → `3b709ad463d9`
  - [`4f06d71a97b7`](https://github.com/migtools/kopia/commit/4f06d71a97b7fec994cc87171796acbe8aa8c667) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`8cb74ddf8617`](https://github.com/migtools/kopia/commit/8cb74ddf8617538dde0df13967860063a237ebc5) Merge pull request #12 from kaovilai/oadp-1.4-go1.25.8
  - [`f3b4bb08f65c`](https://github.com/migtools/kopia/commit/f3b4bb08f65c64490feebd4144343755c90a23b8) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`3b709ad463d9`](https://github.com/migtools/kopia/commit/3b709ad463d9d98645a6a6eae87bc3c791686797) Merge pull request #31 from migtools/oadp1410cve
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.4): `7b382e57f35f` → `739af56b30cb`
  - [`1fa6eaaa88da`](https://github.com/openshift/restic/commit/1fa6eaaa88da02757c4e407d59e58ca9a46f51f2) fix 18 CVE's :/
  - [`739af56b30cb`](https://github.com/openshift/restic/commit/739af56b30cb46a4431d43f45439866b836ad92b) Merge pull request #53 from weshayutin/oadp14cve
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
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/oadp-must-gather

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
