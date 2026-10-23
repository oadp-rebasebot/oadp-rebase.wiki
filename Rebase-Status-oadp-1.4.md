# OADP Rebase Status: oadp-1.4

_Generated 2026-10-23 15:52 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**10/11 repos ready (90%)** | 1 errors

### :white_check_mark: Velero Tag Alignment

All 9 repos pinned at or after `v1.14.0` (`2fc6300f2239`)

Latest `openshift/velero` commit: `872792ffd31c`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :white_check_mark: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-10-23](https://quay.io/repository/konveyor/velero?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-10-23)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-10-23)

## :white_check_mark: Wave 3 — Plugins and Operator (6/6)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | ✅ | [2026-10-23](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-10-23](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | ✅ | [2026-10-23](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | — | [2026-10-23](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | ✅ | [2026-10-23](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-10-23](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

## :white_check_mark: Wave 4 — Downstream Controllers (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 3/3 | — | [2026-10-23](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

## :construction: Wave 5 — Final Dependents (1/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 6/6 | — | [2026-10-23](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | [#285](https://github.com/migtools/oadp-cli/pull/285) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.4) | — | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/2 | — | [2026-10-23](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-cli/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-cli**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `872792ffd31c`
  - [`cc9a73d54913`](https://github.com/openshift/velero/commit/cc9a73d549132b5499cf40efc3a3cc3bd2cf419e) Merge pull request #10001 from shubham-pampattiwar/fix/skip-workflows-on-forks
  - [`4afd95eb159a`](https://github.com/openshift/velero/commit/4afd95eb159a0bc8941e5bd1f7de102d59233cc6) Merge pull request #566 from kaovilai/workflow-skip-on-forks-oadp-1.4
  - [`e1d6013aa4fc`](https://github.com/openshift/velero/commit/e1d6013aa4fcfa91328c9662200b3d0d080d9ed2) UPSTREAM: <drop>: Updating go modules
  - [`4f27d3bb6ea3`](https://github.com/openshift/velero/commit/4f27d3bb6ea32a830e8967b1dc3e1e6743882569) UPSTREAM: <drop>: update restic @ 4c2889134 (branch oadp-1.4)
  - [`bef922f7e95b`](https://github.com/openshift/velero/commit/bef922f7e95b1d931b1302ab2cdd36f61d66e97b) Bump build-image Go version to 1.26-bookworm
  - [`0f4599ae5b01`](https://github.com/openshift/velero/commit/0f4599ae5b01afd925c60e77882fdd9cee439e1c) Bump golangci-lint to v2.13.0 for Go 1.26
  - [`9ae751a59a17`](https://github.com/openshift/velero/commit/9ae751a59a1702ee849265826cdf2bfa25b418a7) Disable goconst and govet inline for golangci-lint v2.13.0
  - [`d2fac79988fc`](https://github.com/openshift/velero/commit/d2fac79988fce49f3b4c13617a331e732b625a44) Pin Bitnami MinIO source for kind E2E tests
  - [`8ee6993b52f5`](https://github.com/openshift/velero/commit/8ee6993b52f5e50f6bd32d89c8638f4d83aeb579) Merge pull request #590 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`b54e967e4768`](https://github.com/openshift/velero/commit/b54e967e47684a2ce7225976c9b7f367a99c7114) Bump golangci-lint from v2.5.0 to v2.14.0
  - [`e8ae318d05cc`](https://github.com/openshift/velero/commit/e8ae318d05ccc1ba8d0d83cacbdd4d6817e215e7) Add akarol and PrasadJoshi12 to OWNERS
  - [`de248f968a37`](https://github.com/openshift/velero/commit/de248f968a3779ce6d4e896bbe93c249573f69d3) UPSTREAM: <drop>: Updating go modules
  - [`0194193122b2`](https://github.com/openshift/velero/commit/0194193122b221188369810ea4b49b3383e64f7a) UPSTREAM: <drop>: update restic @ 044cd2daf (branch oadp-1.4)
  - [`95f0016887d9`](https://github.com/openshift/velero/commit/95f0016887d978d028c1391b8a59985c77638b08) Merge pull request #598 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`b7c72078ead2`](https://github.com/openshift/velero/commit/b7c72078ead296bd7a34824494b417bd3345291a) Merge pull request #595 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`5674777677b5`](https://github.com/openshift/velero/commit/5674777677b58280161ca5ad599f54f176d19916) Merge pull request #591 from redhat-chai-bot/fix/bump-golangci-lint-v2.14.0
  - [`818ad76339ad`](https://github.com/openshift/velero/commit/818ad76339ad277c28ea298c9575c695c5324196) UPSTREAM: <drop>: Updating go modules
  - [`2c758fba3f5c`](https://github.com/openshift/velero/commit/2c758fba3f5c053cffdbbe32d804d76c9ae51bed) UPSTREAM: <drop>: update restic @ b8772004f (branch oadp-1.4)
  - [`7491cae435d3`](https://github.com/openshift/velero/commit/7491cae435d3e2dcc356b1fdebcb10ef5734678f) Merge pull request #599 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`910b48b82fd0`](https://github.com/openshift/velero/commit/910b48b82fd00f37aa522c6bf8ac49047e552635) UPSTREAM: <carry>: add GetLevel() to logrusAdapter to satisfy hclog.Logger interface
  - [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31cfa933ea9696115f4a251cf667e78) Merge pull request #602 from openshift/carry/add-get-level-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `8c9b4fe2502c` → `cac232fd9119`
  - [`cadf48e89453`](https://github.com/migtools/kopia/commit/cadf48e89453b18694e7744beeb3d283c22ceeb9) Fix 10 CVEs
  - [`5df37bbf94f9`](https://github.com/migtools/kopia/commit/5df37bbf94f9f3af22a8aaa9aa7471fe5d342197) Merge pull request #57 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261013-1
  - [`41f157b1cf6d`](https://github.com/migtools/kopia/commit/41f157b1cf6d67c5f84b76a02997c255adf9a1bd) Fix 1 CVEs
  - [`32202dc3afcd`](https://github.com/migtools/kopia/commit/32202dc3afcde63d2885c42905273c7b294ad391) Merge pull request #59 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261021-1
  - [`d50a59dcb177`](https://github.com/migtools/kopia/commit/d50a59dcb1773d36a8b7752ad82ef2f0de541887) ci: disable upstream-only license-check and code-coverage workflows
  - [`79289ad3a4f0`](https://github.com/migtools/kopia/commit/79289ad3a4f01c390b26115a042454accbb42058) fix(test): repair internal/epoch test build broken by Go 1.25.8 bump
  - [`cac232fd9119`](https://github.com/migtools/kopia/commit/cac232fd9119a5de442b874f39e0a3b08719adf1) Merge pull request #63 from migtools/ci/disable-upstream-workflows-1.4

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
