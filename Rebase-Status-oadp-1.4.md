# OADP Rebase Status: oadp-1.4

_Generated 2026-07-07 20:55 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/12 repos ready (33%)** | 12 errors | 3 warnings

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


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | ⚠️ 10 | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

**kopia**
- :chart_with_downwards_trend: `github.com/Azure/azure-sdk-for-go/sdk/azcore`: `v1.7.1` → `v1.11.1`
- :chart_with_downwards_trend: `github.com/Azure/azure-sdk-for-go/sdk/azidentity`: `v1.3.1` → `v1.5.2`
- :chart_with_downwards_trend: `github.com/alecthomas/kingpin/v2`: `v2.3.2` → `v2.4.0`
- :chart_with_downwards_trend: `github.com/google/fswalker`: `v0.3.2` → `v0.3.3`
- :chart_with_downwards_trend: `github.com/prometheus/common`: `v0.44.0` → `v0.52.3`
- :chart_with_downwards_trend: `github.com/hanwen/go-fuse/v2`: `v2.4.0` → `v2.5.1`
- :chart_with_downwards_trend: `github.com/Azure/azure-sdk-for-go/sdk/storage/azblob`: `v1.1.0` → `v1.3.2`
- :chart_with_downwards_trend: `github.com/gorilla/mux`: `v1.8.0` → `v1.8.1`
- :chart_with_downwards_trend: `go.uber.org/zap`: `v1.25.0` → `v1.27.0`
- :chart_with_downwards_trend: `github.com/prometheus/client_golang`: `v1.16.0` → `v1.19.0`
- :warning: 10 direct deps downgraded vs upstream

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-07-07)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-07-07)

## :construction: Wave 3 — Plugins and Operator (2/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | — | ❌ | [1.23.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | ❌ | ✅ | ✅ | ❌ | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-4) | — | ❌ | ⚠️ N/A | — | ✅ | — | — | — |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | [#2277](https://github.com/openshift/oadp-operator/pull/2277) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | — | [2026-07-07](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | ✅ | — | [2026-07-07](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | [#151](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/151) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-07-07](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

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
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `e07d5b7de567` → `e16b6993d3fe`
  - [`4f06d71a97b7`](https://github.com/migtools/kopia/commit/4f06d71a97b7fec994cc87171796acbe8aa8c667) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`8cb74ddf8617`](https://github.com/migtools/kopia/commit/8cb74ddf8617538dde0df13967860063a237ebc5) Merge pull request #12 from kaovilai/oadp-1.4-go1.25.8
  - [`f3b4bb08f65c`](https://github.com/migtools/kopia/commit/f3b4bb08f65c64490feebd4144343755c90a23b8) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`3b709ad463d9`](https://github.com/migtools/kopia/commit/3b709ad463d9d98645a6a6eae87bc3c791686797) Merge pull request #31 from migtools/oadp1410cve
  - [`ec89f128b47e`](https://github.com/migtools/kopia/commit/ec89f128b47e435f4259a31158774e5077b88f3c) merge upstream/v0.17.0-velero.1 into oadp-1.4
  - [`2893c3487a9a`](https://github.com/migtools/kopia/commit/2893c3487a9a008057bc32f157eb2abfab8fc366) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`e59ab22cced4`](https://github.com/migtools/kopia/commit/e59ab22cced46d8bc70fcd46d1314758943e6462) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`9cad90910e44`](https://github.com/migtools/kopia/commit/9cad90910e44e508f3dd14ac47d949676be314fa) UPSTREAM: <drop>: Updating go modules
  - [`e16b6993d3fe`](https://github.com/migtools/kopia/commit/e16b6993d3fefaccb3482bc8a9bc7074562b1761) Merge pull request #39 from oadp-rebasebot/rebase-bot-oadp-1.4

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
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-4) | [#357](https://github.com/migtools/oadp-non-admin/pull/357) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.4) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-non-admin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/3 | — | [2026-07-07](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | ❌ |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | — | [2026-07-07](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `ab5b96fecb7d` → `dbc2eda2a8c8`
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
  - [`ee23fb1df283`](https://github.com/openshift/oadp-operator/commit/ee23fb1df28336bf5325192a1f427ad6cc9f9009) Bump CSV metadata to v1.4.11
  - [`dbc2eda2a8c8`](https://github.com/openshift/oadp-operator/commit/dbc2eda2a8c88f5ac392cd44615a3ecbb9cd77f7) Merge pull request #2281 from Joeavaikath/bump-csv-1.4.11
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
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `e07d5b7de567` → `e16b6993d3fe`
  - [`4f06d71a97b7`](https://github.com/migtools/kopia/commit/4f06d71a97b7fec994cc87171796acbe8aa8c667) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`8cb74ddf8617`](https://github.com/migtools/kopia/commit/8cb74ddf8617538dde0df13967860063a237ebc5) Merge pull request #12 from kaovilai/oadp-1.4-go1.25.8
  - [`f3b4bb08f65c`](https://github.com/migtools/kopia/commit/f3b4bb08f65c64490feebd4144343755c90a23b8) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`3b709ad463d9`](https://github.com/migtools/kopia/commit/3b709ad463d9d98645a6a6eae87bc3c791686797) Merge pull request #31 from migtools/oadp1410cve
  - [`ec89f128b47e`](https://github.com/migtools/kopia/commit/ec89f128b47e435f4259a31158774e5077b88f3c) merge upstream/v0.17.0-velero.1 into oadp-1.4
  - [`2893c3487a9a`](https://github.com/migtools/kopia/commit/2893c3487a9a008057bc32f157eb2abfab8fc366) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`e59ab22cced4`](https://github.com/migtools/kopia/commit/e59ab22cced46d8bc70fcd46d1314758943e6462) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`9cad90910e44`](https://github.com/migtools/kopia/commit/9cad90910e44e508f3dd14ac47d949676be314fa) UPSTREAM: <drop>: Updating go modules
  - [`e16b6993d3fe`](https://github.com/migtools/kopia/commit/e16b6993d3fefaccb3482bc8a9bc7074562b1761) Merge pull request #39 from oadp-rebasebot/rebase-bot-oadp-1.4
- :x: no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.4/images
- :warning: not in image-references; add entry to https://github.com/openshift/oadp-operator/blob/oadp-1.4/bundle/image-references

**openshift-velero-plugin**
- :x: branch rebase-bot-oadp-1.4 not found in oadp-rebasebot/openshift-velero-plugin

## :construction: Wave 5 — Final Dependents (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/6 | — | [2026-07-07](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `c6f44732952f` → `dbc2eda2a8c8`
  - [`ee23fb1df283`](https://github.com/openshift/oadp-operator/commit/ee23fb1df28336bf5325192a1f427ad6cc9f9009) Bump CSV metadata to v1.4.11
  - [`dbc2eda2a8c8`](https://github.com/openshift/oadp-operator/commit/dbc2eda2a8c88f5ac392cd44615a3ecbb9cd77f7) Merge pull request #2281 from Joeavaikath/bump-csv-1.4.11
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `e07d5b7de567` → `e16b6993d3fe`
  - [`4f06d71a97b7`](https://github.com/migtools/kopia/commit/4f06d71a97b7fec994cc87171796acbe8aa8c667) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`8cb74ddf8617`](https://github.com/migtools/kopia/commit/8cb74ddf8617538dde0df13967860063a237ebc5) Merge pull request #12 from kaovilai/oadp-1.4-go1.25.8
  - [`f3b4bb08f65c`](https://github.com/migtools/kopia/commit/f3b4bb08f65c64490feebd4144343755c90a23b8) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`3b709ad463d9`](https://github.com/migtools/kopia/commit/3b709ad463d9d98645a6a6eae87bc3c791686797) Merge pull request #31 from migtools/oadp1410cve
  - [`ec89f128b47e`](https://github.com/migtools/kopia/commit/ec89f128b47e435f4259a31158774e5077b88f3c) merge upstream/v0.17.0-velero.1 into oadp-1.4
  - [`2893c3487a9a`](https://github.com/migtools/kopia/commit/2893c3487a9a008057bc32f157eb2abfab8fc366) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`e59ab22cced4`](https://github.com/migtools/kopia/commit/e59ab22cced46d8bc70fcd46d1314758943e6462) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`9cad90910e44`](https://github.com/migtools/kopia/commit/9cad90910e44e508f3dd14ac47d949676be314fa) UPSTREAM: <drop>: Updating go modules
  - [`e16b6993d3fe`](https://github.com/migtools/kopia/commit/e16b6993d3fefaccb3482bc8a9bc7074562b1761) Merge pull request #39 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `3b709ad463d9` → `e16b6993d3fe`
  - [`c68a5451291a`](https://github.com/migtools/kopia/commit/c68a5451291a90c21d41a9c18b7ead8642bdf9d2) build(deps-dev): bump electron from 26.1.0 to 26.2.1 in /app (#3320)
  - [`ce15e98a4b5a`](https://github.com/migtools/kopia/commit/ce15e98a4b5a5049d506d78d6bc59c1bab8b0ab0) build(deps): bump github/codeql-action from 2.21.5 to 2.21.7 (#3325)
  - [`ba7f8c857127`](https://github.com/migtools/kopia/commit/ba7f8c857127d39aa1e63e693f670e92de5a2e37) build(deps): bump the common-golang-dependencies group with 9 updates (#3327)
  - [`ac2dc9f48dd2`](https://github.com/migtools/kopia/commit/ac2dc9f48dd22343caf488b686ae5cd5ee29051d) build(deps): bump github.com/klauspost/compress from 1.16.7 to 1.17.0 (#3329)
  - [`0ec2f5767fa8`](https://github.com/migtools/kopia/commit/0ec2f5767fa87f31a24b3489d5f29922c98bcea9) build(deps): bump go.uber.org/zap from 1.25.0 to 1.26.0 (#3328)
  - [`edfa9ee194a6`](https://github.com/migtools/kopia/commit/edfa9ee194a6b31522e5fd0368f50b69ded9efe5) build(deps): bump docker/setup-qemu-action from 2 to 3 (#3324)
  - [`0f608ff18c29`](https://github.com/migtools/kopia/commit/0f608ff18c2907b525f20b74e664d02e5ff8f0e9) test(cli): Attempt to fix socket-activated tests (#3318)
  - [`749ff2ed1ebf`](https://github.com/migtools/kopia/commit/749ff2ed1ebf74c3097c560e8a4a85b4aff04221) docs(site): Add description of title-checker when submitting a PR (#3331)
  - [`062e3277f652`](https://github.com/migtools/kopia/commit/062e3277f6526c97776d65b57c1e06632dc55e05) test(snapshots): Name policy tests to make debugging easier (#3332)
  - [`bcb07da5f372`](https://github.com/migtools/kopia/commit/bcb07da5f372fc8b268a94d75389a7790ccc6972) fix(cli): Convert --run-missed from bool to Enum (#3337)
  - [`814738c74e7d`](https://github.com/migtools/kopia/commit/814738c74e7dcf02dbcea676c857e690afd57d7c) set --run-missed default to True (#3330)
  - [`e653ec0a020c`](https://github.com/migtools/kopia/commit/e653ec0a020ce7e15420e760b88705d694c7790d) refactor(repository): Move encryption into a common package in preparation to handle secrets (#3351)
  - [`1d0f31f32e56`](https://github.com/migtools/kopia/commit/1d0f31f32e565ac4f652bc86ec5a22062cabcdf1) fix(kopiaui): Fix missing window when external displays are detached (#3336)
  - [`baf220feb323`](https://github.com/migtools/kopia/commit/baf220feb323054cd4653affa0341d44d1185d15) build(deps): bump actions/checkout from 4.0.0 to 4.1.0 (#3354)
  - [`b621ef8e264a`](https://github.com/migtools/kopia/commit/b621ef8e264af07af258d0c0957463fee814ed3c) build(deps): bump the common-golang-dependencies group with 2 updates (#3353)
  - [`8e23bc7c66ae`](https://github.com/migtools/kopia/commit/8e23bc7c66aea0af24d70b7ddefe64d3a3a45cc0) build(deps): bump github/codeql-action from 2.21.7 to 2.21.8 (#3355)
  - [`b0181162b65f`](https://github.com/migtools/kopia/commit/b0181162b65f275b24f9288316c6664ee709c4e5) fix(cli): Fixing help text when editing policies externally (#3357)
  - [`0318b824f9aa`](https://github.com/migtools/kopia/commit/0318b824f9aa3d9365961f00ae16f742d9678b24) refactor(snapshots): Minor reorder of defer funcs for streaming files (#3364)
  - [`8f68dcf1cb3f`](https://github.com/migtools/kopia/commit/8f68dcf1cb3fb60497088c1466f309c81b8b5c62) build(deps): bump github/codeql-action from 2.21.8 to 2.21.9 (#3369)
  - [`5a167ff6b391`](https://github.com/migtools/kopia/commit/5a167ff6b3915ce7a3bfa9152f7801d43166a428) build(deps): bump the common-golang-dependencies group with 3 updates (#3370)
  - [`45c1f0950f5f`](https://github.com/migtools/kopia/commit/45c1f0950f5fd983b38b9282f08a5d52f4cdfefe) build(deps): bump the kopia-ui-npm-dependencies group (#3366)
  - [`66027721e061`](https://github.com/migtools/kopia/commit/66027721e061814264e24dcdbeb5c79e2e002ad5) feat(server): improve scheduler algorithm to run missed snapshots  (#3323)
  - [`c8d1b221e2c9`](https://github.com/migtools/kopia/commit/c8d1b221e2c93bbb81c9d7a3f09dabbcd684931e) refactor(repository): added fs.DirectoryIterator (#3365)
  - [`1508acc02d30`](https://github.com/migtools/kopia/commit/1508acc02d300f9850044b4e6d1467822a064df8) build(deps): bump the common-golang-dependencies group with 8 updates (#3376)
  - [`d9f34cb65c12`](https://github.com/migtools/kopia/commit/d9f34cb65c12c93110da7a33ed2ad0480e6666c4) build(deps): bump github/codeql-action from 2.21.9 to 2.22.1 (#3377)
  - [`dccf6126fcf5`](https://github.com/migtools/kopia/commit/dccf6126fcf56e17223418cc9bfa649e2132f1cf) build(deps): bump ossf/scorecard-action from 2.2.0 to 2.3.0 (#3378)
  - [`cd71f7f0c725`](https://github.com/migtools/kopia/commit/cd71f7f0c725ef655511db5ed04276146d39f205) build(deps): bump golang.org/x/net from 0.16.0 to 0.17.0 (#3382)
  - [`89b5748b317b`](https://github.com/migtools/kopia/commit/89b5748b317b9dc4fc5147d934e97ea9cf6a0f07) docs(site): Improve "Repositories" formatting & spelling mistakes (#3384)
  - [`7ee30b76bbc9`](https://github.com/migtools/kopia/commit/7ee30b76bbc9aae333f2a80ad573d042a3bb3f67) fix(repository): fixed handling of content.Info (#3356)
  - [`8735474d2e38`](https://github.com/migtools/kopia/commit/8735474d2e382fc465a7e54ca8217eb60649f463) build(deps): bump github.com/chromedp/chromedp from 0.9.2 to 0.9.3 (#3391)
  - [`3eff91a49b88`](https://github.com/migtools/kopia/commit/3eff91a49b88b2087396b7d571125bad0df8fc17) fix(ui): Fixing colors in dark theme (#3392)
  - [`dd1ebb11cfdb`](https://github.com/migtools/kopia/commit/dd1ebb11cfdb7902a2b87106dfeea038858bafb5) fix(ui): fixed hint text visibility in dark mode (#3393)
  - [`e855d4d7bd2e`](https://github.com/migtools/kopia/commit/e855d4d7bd2e4dfdf2ce81d1121a278f38a84383) build(deps): bump github.com/klauspost/compress from 1.17.0 to 1.17.2 (#3401)
  - [`65d23411da17`](https://github.com/migtools/kopia/commit/65d23411da1786be445512d6b5557c93a7097094) build(deps): bump ossf/scorecard-action from 2.3.0 to 2.3.1 (#3403)
  - [`052e7fc29bd5`](https://github.com/migtools/kopia/commit/052e7fc29bd545441c74359bcce53226c770931e) build(deps): bump github/codeql-action from 2.22.1 to 2.22.4 (#3404)
  - [`1ea14a04e653`](https://github.com/migtools/kopia/commit/1ea14a04e653ac9a09ced3ffd0e4ff888fb6da35) build(deps): bump the common-golang-dependencies group with 5 updates (#3402)
  - [`174f6141e133`](https://github.com/migtools/kopia/commit/174f6141e133f487e54ba4cdede830636368aec2) feat(repository): Add support for Azure `DeleteBlob` operations where immutability protection is on (#3394)
  - [`923897ae570e`](https://github.com/migtools/kopia/commit/923897ae570e05e26ab79b781593f7928d411f30) build(deps): bump github.com/google/uuid from 1.3.1 to 1.4.0 (#3419)
  - [`50cc5a169013`](https://github.com/migtools/kopia/commit/50cc5a169013e60fb63fbf853779fdd2520e5fce) build(deps): bump github/codeql-action from 2.22.4 to 2.22.5 (#3420)
  - [`ca98ce617ba5`](https://github.com/migtools/kopia/commit/ca98ce617ba58b3c16188ae5d92075ac1d590b5a) build(deps): bump actions/checkout from 4.1.0 to 4.1.1 (#3421)
  - [`bdc3314d5fab`](https://github.com/migtools/kopia/commit/bdc3314d5fab3080223ae2a94ed5145b6b68db94) build(deps): bump the common-golang-dependencies group with 2 updates (#3422)
  - [`fde0dfd3d390`](https://github.com/migtools/kopia/commit/fde0dfd3d390eba062e06607ce81a9b575350a6d) fix(cli): Don't return error when parameters unchanged (#3411)
  - [`77bac549c86a`](https://github.com/migtools/kopia/commit/77bac549c86a9b391e9ad6058d5bac7983f550c3) fix(vss): add missing -File for powershell vss script policy setup (#3424)
  - [`983fb6534c11`](https://github.com/migtools/kopia/commit/983fb6534c111088b9d69a646b23a219c360aaf7) build(deps): bump the kopia-ui-npm-dependencies group (#3425)
  - [`e6037b399020`](https://github.com/migtools/kopia/commit/e6037b399020bb31cf780b377764a97a297d2ce4) build(deps): bump github.com/fatih/color from 1.15.0 to 1.16.0 (#3434)
  - [`7ebb697f8383`](https://github.com/migtools/kopia/commit/7ebb697f8383e7d7f5e16667b448c9e49dac3b0f) build(deps): bump the common-golang-dependencies group with 6 updates (#3437)
  - [`c120de8d1688`](https://github.com/migtools/kopia/commit/c120de8d1688a9f357bf1bd475053b4c6adfdb51) build(deps): bump github.com/gorilla/mux from 1.8.0 to 1.8.1 (#3436)
  - [`f57f2f7369ca`](https://github.com/migtools/kopia/commit/f57f2f7369ca47ff1e63edf745e94593fb39125d) build(deps): bump the common-golang-dependencies group with 6 updates (#3447)
  - [`e9f5150fe4e3`](https://github.com/migtools/kopia/commit/e9f5150fe4e3c1ecac5e094a91aa3659b51518ed) docs(providers): fix documentation for S3 permissions (#3451)
  - [`93ad6052ba78`](https://github.com/migtools/kopia/commit/93ad6052ba78d10fe6f45f8665a894b06ea80f23) build(deps): bump github.com/klauspost/compress from 1.17.2 to 1.17.3 (#3456)
  - [`f6e4b46dcf65`](https://github.com/migtools/kopia/commit/f6e4b46dcf65cf65a5039347097360bd41687332) build(deps): bump github.com/alecthomas/kingpin/v2 from 2.3.2 to 2.4.0 (#3457)
  - [`b848478af1e3`](https://github.com/migtools/kopia/commit/b848478af1e3634bb889855721c374f50e48ac45) build(deps): bump github/codeql-action from 2.22.5 to 2.22.7 (#3458)
  - [`f3a621dbf80d`](https://github.com/migtools/kopia/commit/f3a621dbf80d44bac9d62eb954e6da164b4f9291) bug(test): Fixup error output when server startup fails in robustness test  (#3462)
  - [`9471d282977a`](https://github.com/migtools/kopia/commit/9471d282977ab79ac536eea6ba022d723416286d) build(deps): bump the common-golang-dependencies group with 4 updates (#3455)
  - [`ae72724046b8`](https://github.com/migtools/kopia/commit/ae72724046b8f4f79e022b8e72333550d9b3f9e9) build(deps): bump the common-golang-dependencies group with 4 updates (#3469)
  - [`d2a42e4e77d4`](https://github.com/migtools/kopia/commit/d2a42e4e77d40e24a47061c10005d044b2e7c75e) build(deps): bump github/codeql-action from 2.22.7 to 2.22.8 (#3470)
  - [`6d16aa9c5a72`](https://github.com/migtools/kopia/commit/6d16aa9c5a72d9f90339cc5128f697563d11404c) feat(cli): A: Add ability to dump pprof data to logs ... (#3454)
  - [`fd55f5498dee`](https://github.com/migtools/kopia/commit/fd55f5498dee75c2c0c172255c28600100602a23) chore(general): correct spelling
  - [`8eee29a14971`](https://github.com/migtools/kopia/commit/8eee29a149710e5c0e07909072ecea7c303a3290) test(providers): add variables for Azure immutability testing (#3471)
  - [`d4a380f7c115`](https://github.com/migtools/kopia/commit/d4a380f7c115af60cde86eeb77cffa8441ec78b8) feat(repository): Add Azure PIT support (#3407)
  - [`0d60d8e8478b`](https://github.com/migtools/kopia/commit/0d60d8e8478bcb65795c296c23123ebe7447c6b4) feat(providers): Add `ExtendBlobRetention` support for Azure (#3405)
  - [`936ed137ff4d`](https://github.com/migtools/kopia/commit/936ed137ff4d2012e07159aac746366508c98d30) feat(providers): support for Azure immutability protection (#3412)
  - [`b85b0b854b25`](https://github.com/migtools/kopia/commit/b85b0b854b25f2538bd9492896f7962627ec891a) build(deps): bump the kopia-ui-npm-dependencies group (#3480)
  - [`fa24dfc7054f`](https://github.com/migtools/kopia/commit/fa24dfc7054fd3d7de7e00db4013351812a266e1) chore(general): cleanup nits (#3481)
  - [`cc9d27fe3f0d`](https://github.com/migtools/kopia/commit/cc9d27fe3f0d3a628ebb9bb756c4206454e50c84) docs(site): Fix typo (#3487)
  - [`7989a9359608`](https://github.com/migtools/kopia/commit/7989a93596080c9681b564fdd579af107f90bfef) build(deps): bump the common-golang-dependencies group with 1 update (#3485)
  - [`578f19b27324`](https://github.com/migtools/kopia/commit/578f19b273249e82d24bd8dd94047f31c5c28bcb) build(deps): bump github.com/klauspost/compress from 1.17.3 to 1.17.4 (#3486)
  - [`6f7d95310334`](https://github.com/migtools/kopia/commit/6f7d95310334db7c41c81f9fe0b05ab9e86b26bb) build(deps): bump the common-golang-dependencies group with 1 update (#3491)
  - [`337c60180188`](https://github.com/migtools/kopia/commit/337c601801883c931aaeffaae2cfd08ae3b3fbcc) chore(deps): upgrade google/fswalker (#3494)
  - [`92e4f165d730`](https://github.com/migtools/kopia/commit/92e4f165d7309e6562d41f13e66230d8d0422c34) refactor(general): minor cleanups (#3495)
  - [`4fba7883e11a`](https://github.com/migtools/kopia/commit/4fba7883e11aba3641582bea01f1262349eb58fb) chore(deps): upgrade actions/stale and pin to v9.0.0 (#3496)
  - [`cc8417f9464e`](https://github.com/migtools/kopia/commit/cc8417f9464e9b500c1afc4a3aa7a462270a0914) chore(deps): group GHA dependabot updates (#3499)
  - [`458b9f88c2f2`](https://github.com/migtools/kopia/commit/458b9f88c2f22b5c48ad2b48df7272ba0f5ebc4c) build(deps): bump the common-golang-dependencies group with 1 update (#3501)
  - [`683e93e36ff4`](https://github.com/migtools/kopia/commit/683e93e36ff4946431c281ec2120e2f39cb2314e) chore(deps): fix GHA dependabot group (#3504)
  - [`89d0c5e6aeec`](https://github.com/migtools/kopia/commit/89d0c5e6aeecb19201b129113c6eb4dc2cd62051) build(deps): bump the github-actions group with 2 updates (#3506)
  - [`6cc3a633ae73`](https://github.com/migtools/kopia/commit/6cc3a633ae735279c004894668ae86318e5aacb4) build(deps): bump the common-golang-dependencies group with 1 update (#3505)
  - [`ab8680c9975e`](https://github.com/migtools/kopia/commit/ab8680c9975e18066b6ad38038881ee2e599c18b) refactor(general): minor cleanups related to index managers (#3518)
  - [`a447f34e243f`](https://github.com/migtools/kopia/commit/a447f34e243fb1555446ceebf42f1ec874d7d836) test(general): fix race in TestIndexEpochManager_NoCompactionInReadOnly (#3517)
  - [`7bfe8cb6db5b`](https://github.com/migtools/kopia/commit/7bfe8cb6db5bda75ede84ac983feb24db6ea79bd) fix(cli): print errors during processing in red (#3514)
  - [`a6b49ee7d7ce`](https://github.com/migtools/kopia/commit/a6b49ee7d7ce5909f8fc5f8a964cb932e3c8764f) build(deps): bump the common-golang-dependencies group with 6 updates (#3522)
  - [`8460db309184`](https://github.com/migtools/kopia/commit/8460db309184dc3bd2c5325eab46484c29694d94) build(deps): bump github.com/klauspost/reedsolomon from 1.11.8 to 1.12.0 (#3523)
  - [`8f9a5ad2b88d`](https://github.com/migtools/kopia/commit/8f9a5ad2b88dc46fa73dcda7b1c9bfe07df12975) build(site): upgrade Go version to 1.21 in Netlify (#3527)
  - [`a258e95cf951`](https://github.com/migtools/kopia/commit/a258e95cf951a604d2c79a23d64deef4e98231d9) build(deps): bump dawidd6/action-homebrew-bump-formula (#3526)
  - [`276f302d2c5c`](https://github.com/migtools/kopia/commit/276f302d2c5ccb87763d04a0eb2b55f448eedceb) build(deps): bump the github-actions group with 3 updates (#3525)
  - [`725b8e935abc`](https://github.com/migtools/kopia/commit/725b8e935abc048d64b59c487b0ea5aab71a83c5) build(deps): downgrade GHA actions/upload-artifact (#3529)
  - [`ef803b218539`](https://github.com/migtools/kopia/commit/ef803b218539a6216cb859fcd3a25038f4c92605) nit: simplify block (#3528)
  - [`871e2e008235`](https://github.com/migtools/kopia/commit/871e2e0082352ccf04d74e0f8566e8bd93fdb17c) test(general): use require.Eventually to ensure test stops (#3530)
  - [`006475213bad`](https://github.com/migtools/kopia/commit/006475213bad73a0e2f09533d95ab1b4a917e621) chore(deps): upgrade actions/upload-artifact for compatible workflows (#3531)
  - [`c5733b0b4877`](https://github.com/migtools/kopia/commit/c5733b0b4877fc48e801dddf8e9f773f3aaa130e) chore(ci): upgrade workflows to work with actions/{upload,download}-artifact@v4 (#3532)
  - [`7a0a68ecc169`](https://github.com/migtools/kopia/commit/7a0a68ecc1692d7cfcb571c025059f7a5bcd0b66) chore(ci): upgrade gotestsum to 1.11.0 (#3534)
  - [`fc640a98e491`](https://github.com/migtools/kopia/commit/fc640a98e4914e1da9fff6be1931ebfd767d3ee3) fix(providers): change versioning check for Azure storage (#3520)
  - [`bb8b33a2892f`](https://github.com/migtools/kopia/commit/bb8b33a2892fbd8885d39610f0946fc13f953abe) fix(general): Delete duplicates in time of day array within policies (#3484)
  - [`3b0e10b60008`](https://github.com/migtools/kopia/commit/3b0e10b600080aeffc4c454ec1de1266a4825916) test(general): add TestSortAndDedupeTimesOfDay (#3535)
  - [`ddec1d950123`](https://github.com/migtools/kopia/commit/ddec1d950123792f8ce2b96750d007888aac6769) build(deps): bump github.com/tg123/go-htpasswd from 1.2.1 to 1.2.2 (#3538)
  - [`f58239e29cfe`](https://github.com/migtools/kopia/commit/f58239e29cfeb1a1bc30e8c210356ff6cbd66559) build(deps): bump the common-golang-dependencies group with 1 update (#3537)
  - [`aafcee3ecc68`](https://github.com/migtools/kopia/commit/aafcee3ecc681bb235ec40f2baa325b85274ef59) build(deps): bump the github-actions group with 1 update (#3536)
  - [`a934629c55f5`](https://github.com/migtools/kopia/commit/a934629c55f5a04a1496b58708bf44df1f7b6690) chore(site): build site with any patch version of Go 1.21 (#3545)
  - [`0d7ee4199a4d`](https://github.com/migtools/kopia/commit/0d7ee4199a4dc6c90f5ea3d6097a916f98806e8b) build(deps): bump the common-golang-dependencies group with 6 updates (#3559)
  - [`e389d9275ef1`](https://github.com/migtools/kopia/commit/e389d9275ef178dd8fa1e140d9c0985cddb0f9b4) build(deps): bump the github-actions group with 1 update (#3558)
  - [`ddcf7b51ccfd`](https://github.com/migtools/kopia/commit/ddcf7b51ccfd71f27d5694b90906b607f61826b0) feat(ui): Add the ability to change font-sizes (#3515)
  - [`c56d3303834a`](https://github.com/migtools/kopia/commit/c56d3303834a205274e5253e1a5ffa2511d49f11) feat(cli): handle SIGTERM (#3562)
  - [`682054613c3f`](https://github.com/migtools/kopia/commit/682054613c3f370d87b8bb0907b2ba951c433f70) build(deps): bump the common-golang-dependencies group with 2 updates (#3571)
  - [`3681218c2bae`](https://github.com/migtools/kopia/commit/3681218c2bae990332e196be67db143b28768a4b) build(deps): bump the github-actions group with 2 updates (#3570)
  - [`299dd2c288ad`](https://github.com/migtools/kopia/commit/299dd2c288ad5c107840062cc30e318e6e9ef9fb) build(deps): bump the common-golang-dependencies group with 4 updates (#3575)
  - [`1329e10afdcb`](https://github.com/migtools/kopia/commit/1329e10afdcb35ceb015a40808a322f888ddef49) build(deps): bump the github-actions group with 3 updates (#3576)
  - [`1d6f852cd653`](https://github.com/migtools/kopia/commit/1d6f852cd6534f4bea978cbdc85c583803d79f77) fix(cli): Ensure scrubber checks all fields recursively for sensitive tags (#3589)
  - [`14d24d2b4ebf`](https://github.com/migtools/kopia/commit/14d24d2b4ebfe782e3c01a3621ecde38222f8a45) build(deps): bump the kopia-ui-npm-dependencies group (#3548)
  - [`37f3779c9380`](https://github.com/migtools/kopia/commit/37f3779c938015429ea4cefdde234146f5531840) docs(site): fix typo (#3577)
  - [`7b89fe173c79`](https://github.com/migtools/kopia/commit/7b89fe173c799d0d1eef0b57a5f096143342cf0f) Removed summary in command section (#3590)
  - [`7e370285f1f7`](https://github.com/migtools/kopia/commit/7e370285f1f719fd29db9c287a5cc1a3b0bb5558) build(deps): bump the common-golang-dependencies group with 3 updates (#3595)
  - [`2cced4c078ce`](https://github.com/migtools/kopia/commit/2cced4c078ceb3771f8ce4f5a1bdfbde182971f1) build(deps): bump github.com/google/uuid from 1.5.0 to 1.6.0 (#3596)
  - [`a3015b2e7354`](https://github.com/migtools/kopia/commit/a3015b2e7354bd87bd5fe4686548978656d948eb) build(deps): bump github.com/klauspost/compress from 1.17.4 to 1.17.5 (#3597)
  - [`2db465b33794`](https://github.com/migtools/kopia/commit/2db465b33794eb3f7ff2c33a9ca6a471f91298d3) build(deps): bump the github-actions group with 2 updates (#3593)
  - [`37da48b64154`](https://github.com/migtools/kopia/commit/37da48b641543763dcb4f4f5885b98f8deeaacc9) build(deps): bump codecov/codecov-action from 3.1.4 to 3.1.5 (#3594)
  - [`c478141bbf3d`](https://github.com/migtools/kopia/commit/c478141bbf3ddf36b7b237fafca91d69dc0aaeef) refactor(repository): refactor internal/repolog package to support writing metrics in the future (#3610)
  - [`a8e4d5060083`](https://github.com/migtools/kopia/commit/a8e4d5060083bb8962bc1c2623fef1317d852445) build(deps): upgraded linter to v1.55.2, fixed warnings (#3611)
  - [`3fed19305177`](https://github.com/migtools/kopia/commit/3fed193051772a9154ff39db7479a3a7c281d694) fix(ci): fixed HTMLUI E2E test by switching to macOS runner (#3613)
  - [`f62ef5170014`](https://github.com/migtools/kopia/commit/f62ef51700149d387a657ddbc3899be2e6300a7b) feat(snapshots): Implement volume shadow copy support on Windows (#3543)
  - [`b057b0b99a57`](https://github.com/migtools/kopia/commit/b057b0b99a5703e7fb75a97058dff1eae7221a97) Update _index.md: old link redirects to sales page (#3616)
  - [`cb455c699a04`](https://github.com/migtools/kopia/commit/cb455c699a04e54cb47e25a676d7d65063ce883e) fix(snapshots): Fixup for #3624.  Shadow copy seems to extend time for snapshots. (#3625)
  - [`b77ee25a00d6`](https://github.com/migtools/kopia/commit/b77ee25a00d6fa332ca3175c0d63cb6d23e72087) build(deps): bump the github-actions group with 3 updates (#3619)
  - [`89266ac8c689`](https://github.com/migtools/kopia/commit/89266ac8c689e3d10febb465a951ee7e0f90dc6c) build(deps): bump codecov/codecov-action from 3.1.5 to 4.0.1 (#3620)
  - [`11048e70f964`](https://github.com/migtools/kopia/commit/11048e70f96433e4a860becf79ac5d4bb70f67b8) build(deps): bump the common-golang-dependencies group with 5 updates (#3630)
  - [`84c619680f16`](https://github.com/migtools/kopia/commit/84c619680f16ba76b82a7483fa5e65decc7363fd) build(deps): bump github.com/klauspost/compress from 1.17.5 to 1.17.6 (#3622)
  - [`20dd2300ba97`](https://github.com/migtools/kopia/commit/20dd2300ba971ac5e089a5bc6e61c4911eb131d2) build(deps): bump github.com/chromedp/chromedp from 0.9.3 to 0.9.5 (#3623)
  - [`769d5f3a507c`](https://github.com/migtools/kopia/commit/769d5f3a507c12c0c167b8d3041308a7922e6c37) fix(ci): fix shadow-copy test (#3629)
  - [`ea339bfcbff9`](https://github.com/migtools/kopia/commit/ea339bfcbff9a59dcfd606e408baa0f8f02c3c4f) Group Kopia Repository Server v0.8 usage notes under separate heading (#3626)
  - [`1c9c41016a41`](https://github.com/migtools/kopia/commit/1c9c41016a414cb9eb21ad6eeebe1f6d334048cf) build(deps): bump github.com/klauspost/reedsolomon from 1.12.0 to 1.12.1 (#3598)
  - [`ed9d0c281e15`](https://github.com/migtools/kopia/commit/ed9d0c281e15fe879e420b31e72fe452d745fef9) refactor(cli): miscellaneous code simplifications (#3607)
  - [`4bec8e9bf823`](https://github.com/migtools/kopia/commit/4bec8e9bf82341c582afbcf4e321bc1b42a6a1f2) refactor(cli): server shutdown (#3608)
  - [`cd776d85349c`](https://github.com/migtools/kopia/commit/cd776d85349c400f015747aa334d0bedad74a7f9) refactor(cli): minor cleanups in server start (#3637)
  - [`25437ae5f236`](https://github.com/migtools/kopia/commit/25437ae5f236c9a63b654b4d64f8b3e56354c36d) docs(site): improvements related to spelling and structure (#3618)
  - [`a8580cb8c028`](https://github.com/migtools/kopia/commit/a8580cb8c02831bb65660dcf0199264466604628) build(deps): bump the common-golang-dependencies group with 12 updates (#3644)
  - [`1892a9f1d975`](https://github.com/migtools/kopia/commit/1892a9f1d9752d86e39d1fff76c702689bb95d3f) refactor(general): move index cleanup out to refreshAttempt (#3603)
  - [`06ff37fa635e`](https://github.com/migtools/kopia/commit/06ff37fa635ed658e14e5ea126d89a8af2ccbb66) refactor(general): allow disabling writes on index index loads (#3645)
  - [`d1359036711c`](https://github.com/migtools/kopia/commit/d1359036711c983a4fa920b19985774a5e49fa41) build(deps): bump the common-golang-dependencies group with 5 updates (#3659)
  - [`f5698b129d57`](https://github.com/migtools/kopia/commit/f5698b129d57cfa5b23975bc3ea95e9cf7f88a80) build(deps): bump the github-actions group with 1 update (#3661)
  - [`60f0ebf9daab`](https://github.com/migtools/kopia/commit/60f0ebf9daab20f673b1bc59c29c238843669947) build(deps): bump github.com/hanwen/go-fuse/v2 from 2.4.0 to 2.5.0 (#3660)
  - [`c09bd898ae3c`](https://github.com/migtools/kopia/commit/c09bd898ae3cc780e4c81707d5e196f950ade198) build(deps): bump dawidd6/action-homebrew-bump-formula (#3662)
  - [`524ffaf4b8ad`](https://github.com/migtools/kopia/commit/524ffaf4b8adc754d3ca42fb0f774c179cb1ba2b) refactor(repository): added context to potentially blocking repository methods (#3654)
  - [`a726f11a0403`](https://github.com/migtools/kopia/commit/a726f11a04031c9c7f7e8470c18948c776be04a2) feat(cli): 1a: PPROF extensions: PEM dump (#3665)
  - [`9a3f027edda7`](https://github.com/migtools/kopia/commit/9a3f027edda7b37dbca7920a4a3c95c958996744) refactor(general): remove unused context.Context field (#3664)
  - [`ca2230f9c656`](https://github.com/migtools/kopia/commit/ca2230f9c656f5d838f9531893eb76013a3aa4c8) docs(site): Add Azure ransomware protection section (#3398)
  - [`c6536dfdaf79`](https://github.com/migtools/kopia/commit/c6536dfdaf792bf3dbac73165d492f89a04bc19e) fix(kopiaui): Add timeout in pollOnce https.request equal to poll interval (#3055)
  - [`d0fc1e03c44d`](https://github.com/migtools/kopia/commit/d0fc1e03c44dcaa16fb003ffc79035897a57b060) fix(server): do not make blocking calls inside server status API (#3666)
  - [`58ea857f14e2`](https://github.com/migtools/kopia/commit/58ea857f14e28b2ade8a437de45c3ea4973ce58b) rename env var (#3669)
  - [`8d9e8d580e71`](https://github.com/migtools/kopia/commit/8d9e8d580e71948cbe72b33378c0b89fbf003f7b) test(general): fix TestIndexEpochManager_CompactionAlwaysFails (#3677)
  - [`55999bdf31fc`](https://github.com/migtools/kopia/commit/55999bdf31fcab5e660e51602da75d8b5c76c030) build(deps): bump github.com/klauspost/compress from 1.17.6 to 1.17.7 (#3686)
  - [`8082f59f17dc`](https://github.com/migtools/kopia/commit/8082f59f17dcae922e20a0e31d0a58d095d67766) build(deps): bump golang/govulncheck-action from 1.0.1 to 1.0.2 (#3684)
  - [`d20a965fb1c8`](https://github.com/migtools/kopia/commit/d20a965fb1c82117c2bde6a9706cc23dd02400dc) build(deps): bump go.uber.org/zap from 1.26.0 to 1.27.0 (#3687)
  - [`b2b75dc89994`](https://github.com/migtools/kopia/commit/b2b75dc899944c5d75837595aab4070a243902ca) build(deps): bump the github-actions group with 2 updates (#3682)
  - [`d034a3768208`](https://github.com/migtools/kopia/commit/d034a3768208da238d276ea33817eae3929fae20) feat(cli): 1B: PPROF extensions: load profile config (#3668)
  - [`525299e9a21b`](https://github.com/migtools/kopia/commit/525299e9a21bc75db99ad709e59c0b1d760ee076) docs(site): added docker pulls badge (#3692)
  - [`592bb67aed63`](https://github.com/migtools/kopia/commit/592bb67aed634c64f7b341d52ff433c2357a6468) docs(site): added download counter badge (#3693)
  - [`7ba27e2605de`](https://github.com/migtools/kopia/commit/7ba27e2605dec7f51edeb5145330bd45f6fc1c2a) build(deps): bump codecov/codecov-action from 4.0.1 to 4.1.0 (#3683)
  - [`3e21bb597373`](https://github.com/migtools/kopia/commit/3e21bb5973734c4cc5d4c63708f9031f55480f90) feat(repository): added metrics timeseries computation (#3678)
  - [`ea649d23d37c`](https://github.com/migtools/kopia/commit/ea649d23d37ce110aee88dd5c908d8296d2f9d7d) build(deps): bump github.com/stretchr/testify from 1.8.4 to 1.9.0 (#3700)
  - [`0eee6444337f`](https://github.com/migtools/kopia/commit/0eee6444337fc9786f22bb33717120dc2f534578) build(deps): bump the github-actions group with 2 updates (#3702)
  - [`2d32b9168f07`](https://github.com/migtools/kopia/commit/2d32b9168f07296b6c0e617515af7775e779015a) build(deps): bump the docker group with 1 update (#3703)
  - [`679d10b0a750`](https://github.com/migtools/kopia/commit/679d10b0a750cf805a367e93fcbb26981329047b) build(deps): bump app-builder-lib and electron-builder in /app (#3699)
  - [`ba54dc3db237`](https://github.com/migtools/kopia/commit/ba54dc3db2379bf81dba9a4439eabed81e25ce80) build(deps): upgrade Prometheus and reacted to breaking change (#3705)
  - [`c7e2645ef189`](https://github.com/migtools/kopia/commit/c7e2645ef1892701aadd73d8cd7a242e6a4bcf9f) build(deps): bump the common-golang-dependencies group with 16 updates (#3706)
  - [`44f5767fb188`](https://github.com/migtools/kopia/commit/44f5767fb18807a9bb121688d76da4ead22f7431) build(deps): bump the kopia-ui-npm-dependencies group in /app with 10 updates (#3704)
  - [`c07fb8b14fc8`](https://github.com/migtools/kopia/commit/c07fb8b14fc805bc4e4827f87d4f5138c5376626) test(general): Increase timeout to check for generated TLS cert (#3696)
  - [`9a689d4318da`](https://github.com/migtools/kopia/commit/9a689d4318da2d6221734f4e1f520f391ef5f88e) fix(deps): upgrade google.golang.org/protobuf to v1.33.0 (#3710)
  - [`be49fcd42b7f`](https://github.com/migtools/kopia/commit/be49fcd42b7fea6befddb66815e7f60299e202bb) refactor(general): add epoch.Manager.MaybeAdvanceEpoch helper (#3709)
  - [`f5efb670b986`](https://github.com/migtools/kopia/commit/f5efb670b986a123b86999447abf65eb41742512) fix(server): Return internal server errors for Content Get errors (#3713)
  - [`70ae6a2c81f9`](https://github.com/migtools/kopia/commit/70ae6a2c81f9105eab532142c070181b0d9158c5) chore(ci): install apple notarization key before build (#3715)
  - [`29cd545c33d6`](https://github.com/migtools/kopia/commit/29cd545c33d6db74b495285eb286e10ddb9feb06) chore(ci): upgrade linter to 1.56.2 (#3714)
  - [`64ea89d3243c`](https://github.com/migtools/kopia/commit/64ea89d3243c4702d3efd094c113cdc33a540274) build(deps): bump github.com/golang/protobuf from 1.5.3 to 1.5.4 (#3719)
  - [`1fe504e11023`](https://github.com/migtools/kopia/commit/1fe504e1102349ff440e428c8879b769723d8ba9) build(deps): bump the common-golang-dependencies group with 5 updates (#3718)
  - [`fb8d9c3bf861`](https://github.com/migtools/kopia/commit/fb8d9c3bf8610fc526f7a4a92a25b2ac14e323b4) chore(deps): removed direct deprecated protobuf dependency (#3720)
  - [`e34771061108`](https://github.com/migtools/kopia/commit/e34771061108bd2e5f9937380869a90172e5c50e) nit: fix comment (#3722)
  - [`e143c71e6df6`](https://github.com/migtools/kopia/commit/e143c71e6df6f8360903fdc9c68a6a25996f553d) refactor(general): add epoch.getKeyRange helper (#3721)
  - [`4a06623eb65c`](https://github.com/migtools/kopia/commit/4a06623eb65c37a6052aa05ef359c64335699731) refactor(general): add clarification comment (#3723)
  - [`ddcdfdb55a91`](https://github.com/migtools/kopia/commit/ddcdfdb55a91d70823297bcf20a6f1c778d23cc5) changes for switching key derivation (#3725)
  - [`8c081add53be`](https://github.com/migtools/kopia/commit/8c081add53be63849220656e353b7bc9b1843015) chore(server): Disable legacy API by default (#3730)
  - [`8647f712996a`](https://github.com/migtools/kopia/commit/8647f712996aebc03c645ea4951491da905a4947) fix(cli): Output error msg returned by API server payload when possible (#3724)
  - [`4ea6cf98d120`](https://github.com/migtools/kopia/commit/4ea6cf98d1201fa9a480773b27f9100c21062340) update min salt size to 16 (#3732)
  - [`2606423f7657`](https://github.com/migtools/kopia/commit/2606423f76574d46ebaa652aeb3591ce8fbe14e3) build(deps): bump the common-golang-dependencies group with 1 update (#3740)
  - [`6a72b6fb8100`](https://github.com/migtools/kopia/commit/6a72b6fb8100f98e6684408a473cdc0407d1a549) build(deps): bump github.com/zalando/go-keyring from 0.2.3 to 0.2.4 (#3741)
  - [`8866464b8b3f`](https://github.com/migtools/kopia/commit/8866464b8b3fb6853cb6c75ec8a5588f96f57ac0) build(deps): bump the github-actions group with 2 updates (#3738)
  - [`128ef76b1389`](https://github.com/migtools/kopia/commit/128ef76b1389759bd9055893051169f03591b3c8) build(deps): bump the docker group with 1 update (#3739)
  - [`316356a0318f`](https://github.com/migtools/kopia/commit/316356a0318fb4db740718154fb29e71932a51d8) refactor(general): closedIntRange (#3735)
  - [`6236ff7fba09`](https://github.com/migtools/kopia/commit/6236ff7fba09c2643f4653396e777db0344d747f) refactor(general): add epoch.Manager.MaybeCompactSingleEpoch (#3728)
  - [`f8352275baaa`](https://github.com/migtools/kopia/commit/f8352275baaa8ab5b3ce2332823cdf6a5db6072d) refactor(general): add epoch.Manager.CleanupMarkers (#3726)
  - [`9c99b8aa832f`](https://github.com/migtools/kopia/commit/9c99b8aa832f148027e9afbcdd61a04e84988ed1) Wrap error instead of clobbering it (#3743)
  - [`fdb6d3c09737`](https://github.com/migtools/kopia/commit/fdb6d3c09737bb53efaea08f28b630938d05b398) refactor(general): add epoch.Manager.MaybeGenerateRangeCheckpoint (#3727)
  - [`488901740dde`](https://github.com/migtools/kopia/commit/488901740dde3966697135ad094c3930fe14bb1c) refactor(general): rename var to hasEpochManager for clarity (#3744)
  - [`4f1c994c39ff`](https://github.com/migtools/kopia/commit/4f1c994c39ff76270f71c5b3dcec774df8b3c4e5) feat(ui): upgraded htmlui to the latest version (#3748)
  - [`b5888e54b9eb`](https://github.com/migtools/kopia/commit/b5888e54b9ebadba083b141c9b57cb60dd2d1174) build(deps): bump the common-golang-dependencies group with 2 updates (#3751)
  - [`b9a633faadfc`](https://github.com/migtools/kopia/commit/b9a633faadfc0e99d57089adc38da715e9683783) build(deps): bump the github-actions group with 1 update (#3752)
  - [`7278f570e2a6`](https://github.com/migtools/kopia/commit/7278f570e2a68f93fc475644500d2be2b6e2ac7f) chore(ci): upgraded linter to 1.57.1 (#3753)
  - [`3da0473219bf`](https://github.com/migtools/kopia/commit/3da0473219bf466a8d0a4b7eb5a3b0e634ea1766) fix(cli): restore objects with I prefix fails (#3062)
  - [`08a593b63388`](https://github.com/migtools/kopia/commit/08a593b6338813de7c4bf3987b75abb9a222a61c) refactor(general): perform index compaction during repo maintenance (#3651)
  - [`522209369cea`](https://github.com/migtools/kopia/commit/522209369cea558b3f7f7b24991d46986499047b) refactor(test): explicitly advance epoch in TestMaybeCompactSingleEpoch_CompactionError (#3755)
  - [`e600c15b6bc1`](https://github.com/migtools/kopia/commit/e600c15b6bc1a4751431f9f80c3f88a80395d922) fix(general): disable writes on index loads (#3646)
  - [`a4260e018566`](https://github.com/migtools/kopia/commit/a4260e018566d3c3e5061490ad8d4d54604f2d3d) fix(providers): Reduce memory allocation (gc thrash) (#3695)
  - [`aea6076ea982`](https://github.com/migtools/kopia/commit/aea6076ea9822798631e6b5a8f5989f1a7545618) build(deps): bump github.com/hanwen/go-fuse/v2 from 2.5.0 to 2.5.1 (#3763)
  - [`ffbe096e8724`](https://github.com/migtools/kopia/commit/ffbe096e8724b8f92aa72f1e0604fe53fa9d4452) build(deps): bump codecov/codecov-action from 4.1.0 to 4.1.1 (#3762)
  - [`49ddb144d3cb`](https://github.com/migtools/kopia/commit/49ddb144d3cb8bf40a8f05c217b41c37f6c0b7ca) build(deps): bump the common-golang-dependencies group with 3 updates (#3764)
  - [`a67a09c2be48`](https://github.com/migtools/kopia/commit/a67a09c2be488c02f0366b023bfaf41da280bb50) build(deps): bump the kopia-ui-npm-dependencies group (#3765)
  - [`5120313c5e9e`](https://github.com/migtools/kopia/commit/5120313c5e9ee09b44428ad1054f1753c048cce2) refactor(deps): migrate from `github.com/Azure/azure-storage-blob-go` to `github.com/Azure/azure-sdk-for-go/sdk/storage/azblob` (#3760)
  - [`2ecf8c948814`](https://github.com/migtools/kopia/commit/2ecf8c9488149ad61b44103804eb378897034237) fix(providers): check for ContainerAlreadyExists in Azure test (#3767)
  - [`5c85ca6bb087`](https://github.com/migtools/kopia/commit/5c85ca6bb087781eb3ea4044ffd87f0c00530c0a) refactor(deps): migrate from `go.uber.org/multierr` to standard `errors` (#3761)
  - [`e29232663546`](https://github.com/migtools/kopia/commit/e292326635462379cbcb95d8e908b2fed30e1e0a) build(deps): bump the common-golang-dependencies group with 11 updates (#3777)
  - [`c522444f1d1f`](https://github.com/migtools/kopia/commit/c522444f1d1f0904c00f9cf05f27c928e744e639) build(deps): bump github.com/google/fswalker (#3778)
  - [`299417902594`](https://github.com/migtools/kopia/commit/299417902594022a91ee4fce379d8f29b1cba7ad) comment fixes (#3775)
  - [`bbbf65de8c7d`](https://github.com/migtools/kopia/commit/bbbf65de8c7d11cc19fdb1a2293c1ec574e6baa1) feat(repository): big reduction in memory usage during decompression (#3780)
  - [`fe7a418a5b23`](https://github.com/migtools/kopia/commit/fe7a418a5b2371a9e4de724f38fdb187bdd60984) feat(cli): added decompression benchmark (#3773)
  - [`e7d39ccc7c43`](https://github.com/migtools/kopia/commit/e7d39ccc7c4354376e876d6d956b08cde68fa36e) feat(ui): upgraded htmlui to the latest version (#3781)
  - [`db5d868b5f07`](https://github.com/migtools/kopia/commit/db5d868b5f079dd99ddf1bd0414079f768b224d2) feat(ui): Add language support for kopiaUI (#3768)
  - [`67f87a54501a`](https://github.com/migtools/kopia/commit/67f87a54501ace52bc8215e2ac6225d6d2154d26) chore(general): fix function names in comment (#3786)
  - [`09415e0c7d31`](https://github.com/migtools/kopia/commit/09415e0c7d31b5be82ad57d8b1801aa269de726b) chore(ci): upgraded to go 1.22 (#3746)
  - [`54cdfd3728d8`](https://github.com/migtools/kopia/commit/54cdfd3728d8d77fe1f19df3c17757d2f0b3a504) build(deps): bump the common-golang-dependencies group with 7 updates (#3789)
  - [`9b453cb776be`](https://github.com/migtools/kopia/commit/9b453cb776be645e3e7478a7ca8cf8fd93a04fe4) build(deps): bump github/codeql-action in the github-actions group (#3790)
  - [`062b806041bb`](https://github.com/migtools/kopia/commit/062b806041bb6c76748eff5b4bd7fb8c76d1d8e8) build(deps): bump docker/setup-buildx-action in the docker group (#3791)
  - [`879d434b4f96`](https://github.com/migtools/kopia/commit/879d434b4f967a6f82ac74c1cc06bf18e68470a5) build(deps): bump codecov/codecov-action from 4.1.1 to 4.2.0 (#3792)
  - [`8c5e8dd90e0a`](https://github.com/migtools/kopia/commit/8c5e8dd90e0adc4ac1685090c7aa14c32a0fc814) build(deps-dev): bump tar from 6.2.0 to 6.2.1 in /app (#3794)
  - [`123927d57319`](https://github.com/migtools/kopia/commit/123927d573193875cac788924bcb739b74ee0cad) fix(server): fixed deadlock between server and scheduler during shutdown (#3782)
  - [`5fa39fe5eb63`](https://github.com/migtools/kopia/commit/5fa39fe5eb6347cada69c4839fcaea7e6e97a6fe) feat(general): User_profile_add_set cli changes (#3770)
  - [`43d3982b217c`](https://github.com/migtools/kopia/commit/43d3982b217c0fa1e64766838cac680152ad17ca) refactor(general): avoid wrapping known-to-be-nil error (#3797)
  - [`b55d5b474ca8`](https://github.com/migtools/kopia/commit/b55d5b474ca84cc4b3917b721b3e486f85339076) refactor(repository): refactored internal index read API to reduce memory allocations (#3754)
  - [`d4b50cffafd6`](https://github.com/migtools/kopia/commit/d4b50cffafd6872e0ed51f484f0e09abc57036e5) build(deps): bump the common-golang-dependencies group with 2 updates (#3801)
  - [`57039f115e28`](https://github.com/migtools/kopia/commit/57039f115e287dc5d3cfea610d2063d885f9f572) build(deps): bump github/codeql-action in the github-actions group (#3803)
  - [`89c8eb47af2e`](https://github.com/migtools/kopia/commit/89c8eb47af2e1d5c1d14fe299a0cf7eaac095abf) build(deps): bump github.com/klauspost/compress from 1.17.7 to 1.17.8 (#3802)
  - [`192233d114cc`](https://github.com/migtools/kopia/commit/192233d114cc4e730ba6f3f5804c9c5c143bcf07) add allow-index-write-on-load to open options
  - [`e07d5b7de567`](https://github.com/migtools/kopia/commit/e07d5b7de567108ab4406b39d661e48124974f62) Add a new function to create the Azure backend storage with the provided client
  - [`ec89f128b47e`](https://github.com/migtools/kopia/commit/ec89f128b47e435f4259a31158774e5077b88f3c) merge upstream/v0.17.0-velero.1 into oadp-1.4
  - [`2893c3487a9a`](https://github.com/migtools/kopia/commit/2893c3487a9a008057bc32f157eb2abfab8fc366) fix(deps): OADP-7565,OADP-7569,OADP-7572: bump Go toolchain to 1.25.8 and update dependencies
  - [`e59ab22cced4`](https://github.com/migtools/kopia/commit/e59ab22cced46d8bc70fcd46d1314758943e6462) fix(deps): remediate HIGH/CRITICAL CVEs in Go dependencies
  - [`9cad90910e44`](https://github.com/migtools/kopia/commit/9cad90910e44e508f3dd14ac47d949676be314fa) UPSTREAM: <drop>: Updating go modules
  - [`e16b6993d3fe`](https://github.com/migtools/kopia/commit/e16b6993d3fefaccb3482bc8a9bc7074562b1761) Merge pull request #39 from oadp-rebasebot/rebase-bot-oadp-1.4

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
