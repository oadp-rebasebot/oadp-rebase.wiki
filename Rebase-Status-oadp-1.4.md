# OADP Rebase Status: oadp-1.4

_Generated 2026-10-22 08:55 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/11 repos ready (18%)** | 9 errors

### :white_check_mark: Velero Tag Alignment

All 9 repos pinned at or after `v1.14.0` (`2fc6300f2239`)

Latest `openshift/velero` commit: `7491cae435d3`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`95f0016887d9`](https://github.com/openshift/velero/commit/95f0016887d9) | :white_check_mark: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: | :x: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`95f0016887d9`](https://github.com/openshift/velero/commit/95f0016887d9) | :white_check_mark: | :x: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`2945c62545ba`](https://github.com/openshift/velero/commit/2945c62545ba) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`95f0016887d9`](https://github.com/openshift/velero/commit/95f0016887d9) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`95f0016887d9`](https://github.com/openshift/velero/commit/95f0016887d9) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`95f0016887d9`](https://github.com/openshift/velero/commit/95f0016887d9) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`95f0016887d9`](https://github.com/openshift/velero/commit/95f0016887d9) | :white_check_mark: | :x: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-10-22](https://quay.io/repository/konveyor/velero?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-10-22)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-10-22)

## :construction: Wave 3 — Plugins and Operator (0/6)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | [#105](https://github.com/migtools/kubevirt-velero-plugin/pull/105) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-10-22](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | [#2511](https://github.com/openshift/oadp-operator/pull/2511) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | — | [2026-10-22](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | [#189](https://github.com/openshift/velero-plugin-for-aws/pull/189) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-10-22](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | [#133](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/133) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-10-22](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | [#192](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/192) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-10-22](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | [#192](https://github.com/openshift/velero-plugin-for-gcp/pull/192) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-10-22](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `95f0016887d9` → `7491cae435d3`
  - [`b54e967e4768`](https://github.com/openshift/velero/commit/b54e967e47684a2ce7225976c9b7f367a99c7114) Bump golangci-lint from v2.5.0 to v2.14.0
  - [`e8ae318d05cc`](https://github.com/openshift/velero/commit/e8ae318d05ccc1ba8d0d83cacbdd4d6817e215e7) Add akarol and PrasadJoshi12 to OWNERS
  - [`b7c72078ead2`](https://github.com/openshift/velero/commit/b7c72078ead296bd7a34824494b417bd3345291a) Merge pull request #595 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`5674777677b5`](https://github.com/openshift/velero/commit/5674777677b58280161ca5ad599f54f176d19916) Merge pull request #591 from redhat-chai-bot/fix/bump-golangci-lint-v2.14.0
  - [`818ad76339ad`](https://github.com/openshift/velero/commit/818ad76339ad277c28ea298c9575c695c5324196) UPSTREAM: <drop>: Updating go modules
  - [`2c758fba3f5c`](https://github.com/openshift/velero/commit/2c758fba3f5c053cffdbbe32d804d76c9ae51bed) UPSTREAM: <drop>: update restic @ b8772004f (branch oadp-1.4)
  - [`7491cae435d3`](https://github.com/openshift/velero/commit/7491cae435d3e2dcc356b1fdebcb10ef5734678f) Merge pull request #599 from oadp-rebasebot/rebase-bot-oadp-1.4

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `95f0016887d9` → `7491cae435d3`
  - [`b54e967e4768`](https://github.com/openshift/velero/commit/b54e967e47684a2ce7225976c9b7f367a99c7114) Bump golangci-lint from v2.5.0 to v2.14.0
  - [`e8ae318d05cc`](https://github.com/openshift/velero/commit/e8ae318d05ccc1ba8d0d83cacbdd4d6817e215e7) Add akarol and PrasadJoshi12 to OWNERS
  - [`b7c72078ead2`](https://github.com/openshift/velero/commit/b7c72078ead296bd7a34824494b417bd3345291a) Merge pull request #595 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`5674777677b5`](https://github.com/openshift/velero/commit/5674777677b58280161ca5ad599f54f176d19916) Merge pull request #591 from redhat-chai-bot/fix/bump-golangci-lint-v2.14.0
  - [`818ad76339ad`](https://github.com/openshift/velero/commit/818ad76339ad277c28ea298c9575c695c5324196) UPSTREAM: <drop>: Updating go modules
  - [`2c758fba3f5c`](https://github.com/openshift/velero/commit/2c758fba3f5c053cffdbbe32d804d76c9ae51bed) UPSTREAM: <drop>: update restic @ b8772004f (branch oadp-1.4)
  - [`7491cae435d3`](https://github.com/openshift/velero/commit/7491cae435d3e2dcc356b1fdebcb10ef5734678f) Merge pull request #599 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `32202dc3afcd` → `cac232fd9119`
  - [`d50a59dcb177`](https://github.com/migtools/kopia/commit/d50a59dcb1773d36a8b7752ad82ef2f0de541887) ci: disable upstream-only license-check and code-coverage workflows
  - [`79289ad3a4f0`](https://github.com/migtools/kopia/commit/79289ad3a4f01c390b26115a042454accbb42058) fix(test): repair internal/epoch test build broken by Go 1.25.8 bump
  - [`cac232fd9119`](https://github.com/migtools/kopia/commit/cac232fd9119a5de442b874f39e0a3b08719adf1) Merge pull request #63 from migtools/ci/disable-upstream-workflows-1.4

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `95f0016887d9` → `7491cae435d3`
  - [`b54e967e4768`](https://github.com/openshift/velero/commit/b54e967e47684a2ce7225976c9b7f367a99c7114) Bump golangci-lint from v2.5.0 to v2.14.0
  - [`e8ae318d05cc`](https://github.com/openshift/velero/commit/e8ae318d05ccc1ba8d0d83cacbdd4d6817e215e7) Add akarol and PrasadJoshi12 to OWNERS
  - [`b7c72078ead2`](https://github.com/openshift/velero/commit/b7c72078ead296bd7a34824494b417bd3345291a) Merge pull request #595 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`5674777677b5`](https://github.com/openshift/velero/commit/5674777677b58280161ca5ad599f54f176d19916) Merge pull request #591 from redhat-chai-bot/fix/bump-golangci-lint-v2.14.0
  - [`818ad76339ad`](https://github.com/openshift/velero/commit/818ad76339ad277c28ea298c9575c695c5324196) UPSTREAM: <drop>: Updating go modules
  - [`2c758fba3f5c`](https://github.com/openshift/velero/commit/2c758fba3f5c053cffdbbe32d804d76c9ae51bed) UPSTREAM: <drop>: update restic @ b8772004f (branch oadp-1.4)
  - [`7491cae435d3`](https://github.com/openshift/velero/commit/7491cae435d3e2dcc356b1fdebcb10ef5734678f) Merge pull request #599 from oadp-rebasebot/rebase-bot-oadp-1.4

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `95f0016887d9` → `7491cae435d3`
  - [`b54e967e4768`](https://github.com/openshift/velero/commit/b54e967e47684a2ce7225976c9b7f367a99c7114) Bump golangci-lint from v2.5.0 to v2.14.0
  - [`e8ae318d05cc`](https://github.com/openshift/velero/commit/e8ae318d05ccc1ba8d0d83cacbdd4d6817e215e7) Add akarol and PrasadJoshi12 to OWNERS
  - [`b7c72078ead2`](https://github.com/openshift/velero/commit/b7c72078ead296bd7a34824494b417bd3345291a) Merge pull request #595 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`5674777677b5`](https://github.com/openshift/velero/commit/5674777677b58280161ca5ad599f54f176d19916) Merge pull request #591 from redhat-chai-bot/fix/bump-golangci-lint-v2.14.0
  - [`818ad76339ad`](https://github.com/openshift/velero/commit/818ad76339ad277c28ea298c9575c695c5324196) UPSTREAM: <drop>: Updating go modules
  - [`2c758fba3f5c`](https://github.com/openshift/velero/commit/2c758fba3f5c053cffdbbe32d804d76c9ae51bed) UPSTREAM: <drop>: update restic @ b8772004f (branch oadp-1.4)
  - [`7491cae435d3`](https://github.com/openshift/velero/commit/7491cae435d3e2dcc356b1fdebcb10ef5734678f) Merge pull request #599 from oadp-rebasebot/rebase-bot-oadp-1.4

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `95f0016887d9` → `7491cae435d3`
  - [`b54e967e4768`](https://github.com/openshift/velero/commit/b54e967e47684a2ce7225976c9b7f367a99c7114) Bump golangci-lint from v2.5.0 to v2.14.0
  - [`e8ae318d05cc`](https://github.com/openshift/velero/commit/e8ae318d05ccc1ba8d0d83cacbdd4d6817e215e7) Add akarol and PrasadJoshi12 to OWNERS
  - [`b7c72078ead2`](https://github.com/openshift/velero/commit/b7c72078ead296bd7a34824494b417bd3345291a) Merge pull request #595 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`5674777677b5`](https://github.com/openshift/velero/commit/5674777677b58280161ca5ad599f54f176d19916) Merge pull request #591 from redhat-chai-bot/fix/bump-golangci-lint-v2.14.0
  - [`818ad76339ad`](https://github.com/openshift/velero/commit/818ad76339ad277c28ea298c9575c695c5324196) UPSTREAM: <drop>: Updating go modules
  - [`2c758fba3f5c`](https://github.com/openshift/velero/commit/2c758fba3f5c053cffdbbe32d804d76c9ae51bed) UPSTREAM: <drop>: update restic @ b8772004f (branch oadp-1.4)
  - [`7491cae435d3`](https://github.com/openshift/velero/commit/7491cae435d3e2dcc356b1fdebcb10ef5734678f) Merge pull request #599 from oadp-rebasebot/rebase-bot-oadp-1.4

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `95f0016887d9` → `7491cae435d3`
  - [`b54e967e4768`](https://github.com/openshift/velero/commit/b54e967e47684a2ce7225976c9b7f367a99c7114) Bump golangci-lint from v2.5.0 to v2.14.0
  - [`e8ae318d05cc`](https://github.com/openshift/velero/commit/e8ae318d05ccc1ba8d0d83cacbdd4d6817e215e7) Add akarol and PrasadJoshi12 to OWNERS
  - [`b7c72078ead2`](https://github.com/openshift/velero/commit/b7c72078ead296bd7a34824494b417bd3345291a) Merge pull request #595 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`5674777677b5`](https://github.com/openshift/velero/commit/5674777677b58280161ca5ad599f54f176d19916) Merge pull request #591 from redhat-chai-bot/fix/bump-golangci-lint-v2.14.0
  - [`818ad76339ad`](https://github.com/openshift/velero/commit/818ad76339ad277c28ea298c9575c695c5324196) UPSTREAM: <drop>: Updating go modules
  - [`2c758fba3f5c`](https://github.com/openshift/velero/commit/2c758fba3f5c053cffdbbe32d804d76c9ae51bed) UPSTREAM: <drop>: update restic @ b8772004f (branch oadp-1.4)
  - [`7491cae435d3`](https://github.com/openshift/velero/commit/7491cae435d3e2dcc356b1fdebcb10ef5734678f) Merge pull request #599 from oadp-rebasebot/rebase-bot-oadp-1.4

## :construction: Wave 4 — Downstream Controllers (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.4) | — | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-10-22](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `7491cae435d3`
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

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | — | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/6 | — | [2026-10-22](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.4) | — | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/2 | — | [2026-10-22](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.4): `9744818c8909` → `3fa72d585120`
  - [`d6d25ac40ab4`](https://github.com/openshift/oadp-operator/commit/d6d25ac40ab4fcf158623a909e6b59b4dd5ab92d) Make controller-gen/kustomize/golangci-lint version checks reliable
  - [`af5468b0883c`](https://github.com/openshift/oadp-operator/commit/af5468b0883c730044aa99a6d913a6b0338bda2c) Fix envtest arch-check to test exit code 126 specifically
  - [`ef5af152ac28`](https://github.com/openshift/oadp-operator/commit/ef5af152ac289836e24c57d3f74493ef174cea93) Extend arch-check to controller-gen/kustomize/golangci-lint too
  - [`0c97089c9b99`](https://github.com/openshift/oadp-operator/commit/0c97089c9b99fc433a85a002691d2496b88fe63f) Fix a real crash: exit-126 arch check aborts under -e in modern Make
  - [`999e0fba8c84`](https://github.com/openshift/oadp-operator/commit/999e0fba8c84f1a8a8fa4e189844085c886e1493) Fix ENVTESTPATH arch decided at Makefile-parse time on cold bin/
  - [`ceed7ca78bfc`](https://github.com/openshift/oadp-operator/commit/ceed7ca78bfc99a2298bde274d1afbf3ae7de7f9) Revert "Fix ENVTESTPATH arch decided at Makefile-parse time on cold bin/"
  - [`d3ca37d75c0d`](https://github.com/openshift/oadp-operator/commit/d3ca37d75c0da71081c566c7a17b79bd07786a11) Rewrite comments to describe current design, not review history
  - [`346de1f3dd57`](https://github.com/openshift/oadp-operator/commit/346de1f3dd57421e6677e224d6c1f27d8500f648) [OADP-8700] Guard NodeAgent.ExtraArgs access against nil when using restic config
  - [`a5a8583315c2`](https://github.com/openshift/oadp-operator/commit/a5a8583315c2e5d80f138b3a179ddb0ce3d007bf) Merge pull request #2394 from PrasadJoshi12/fix-8700
  - [`ceb152b754b5`](https://github.com/openshift/oadp-operator/commit/ceb152b754b569647bf0788169ca621b0e50eed7) Add --ginkgo.junit-report flag to oadp-1.4 test-e2e target
  - [`431ca46e0000`](https://github.com/openshift/oadp-operator/commit/431ca46e00006d42be0484fa58c6d894673f5032) Merge pull request #2411 from kaovilai/issue-2410-oadp-1.4-junit-report
  - [`c0b5d8408adc`](https://github.com/openshift/oadp-operator/commit/c0b5d8408adc2e2a673af9945abbb396d854c054) Merge pull request #2368 from kaovilai/fix-tool-version-check-oadp-1.4
  - [`da4f1cc07c66`](https://github.com/openshift/oadp-operator/commit/da4f1cc07c667117635f31fef38e32b30c334a89) oadp-1.5: OADP-6765: feat(bsl): concatenate all CA certificates from BSLs and include system defaults (#1969)
  - [`71b3622580b4`](https://github.com/openshift/oadp-operator/commit/71b3622580b4d4dc21e10a9c9afd8637b6533da6) fix: include missing bsl.go changes from original PR
  - [`f7f0c7bb1bdb`](https://github.com/openshift/oadp-operator/commit/f7f0c7bb1bdb1bafc10839899ae896d6880abf32) fix: align DPA namespace with CloudStorage namespace in test
  - [`6b45016621e3`](https://github.com/openshift/oadp-operator/commit/6b45016621e359b5aa606def944a5dea9b4c17d5) OADP-8835: fix CA cert ConfigMap creation in processCACertForBSLs
  - [`9a0d51616944`](https://github.com/openshift/oadp-operator/commit/9a0d5161694446605d6e7668234dbcee7116c22a) OADP-8835: add DPA owner reference on velero-ca-bundle ConfigMap
  - [`3aabcf069ded`](https://github.com/openshift/oadp-operator/commit/3aabcf069ded9b04414d2bc82f1f358883cc0f6f) Merge pull request #2466 from redhat-chai-bot/cherry-pick-1969-to-oadp-1.4
  - [`08a8c60a8aa4`](https://github.com/openshift/oadp-operator/commit/08a8c60a8aa43ad29ecb571226efc9f39d001798) Bump CSV metadata to v1.4.12
  - [`6afedcfdfc49`](https://github.com/openshift/oadp-operator/commit/6afedcfdfc497abb43b6923e05bdf05e57a1af76) Merge pull request #2480 from akarol/bump-csv-1.4.12
  - [`72fb1abe0266`](https://github.com/openshift/oadp-operator/commit/72fb1abe02667c4dade65b0532e150add6916766) docs: update version-update.md examples to 1.4.12
  - [`fcfdbf928ccb`](https://github.com/openshift/oadp-operator/commit/fcfdbf928ccbb15673370ca547c668d5bbeaaa2c) Merge pull request #2483 from akarol/update-version-doc-1.4.12
  - [`767412e5a965`](https://github.com/openshift/oadp-operator/commit/767412e5a9652d8b3ecb109e1964824808c14257) UPSTREAM: <drop>: Updating go modules
  - [`9d0f6adbaba3`](https://github.com/openshift/oadp-operator/commit/9d0f6adbaba32eefb2a24be2bba1f1fb5896185d) Fix BSL count race condition in multi-BSL e2e test
  - [`55ecc95af821`](https://github.com/openshift/oadp-operator/commit/55ecc95af82194da1b819eb9df5ec14a45fd3125) Merge pull request #2497 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`75dc5ec164f1`](https://github.com/openshift/oadp-operator/commit/75dc5ec164f14fd63e78acd7f617c9e72b595930) Merge pull request #2498 from redhat-chai-bot/fix/bsl-count-race-oadp-1.4
  - [`e0f1824382b8`](https://github.com/openshift/oadp-operator/commit/e0f1824382b8a1a1ededa4f10b22ff653bfba4ff) fix: add nil guard for BSL LastValidationTime in BSLsAreUpdated
  - [`52c395d9fc6f`](https://github.com/openshift/oadp-operator/commit/52c395d9fc6f9b649e22f407c28e3904742b3ecb) Merge pull request #2500 from redhat-chai-bot/fix/bsl-nil-lastvalidationtime
  - [`faddcc87e1b6`](https://github.com/openshift/oadp-operator/commit/faddcc87e1b6b8eb5fdaa91055dd699be315d0e7) fix(e2e): increase BSL availability timeout in three-BSLs test
  - [`53b43073addf`](https://github.com/openshift/oadp-operator/commit/53b43073addff2d937c8f6be7777dbbc8cb2badc) Merge pull request #2485 from redhat-chai-bot/fix/ci-bsl-timeout
  - [`0ea502e4c6d7`](https://github.com/openshift/oadp-operator/commit/0ea502e4c6d7e3147ea7565572583c1526e921aa) Add akarol and PrasadJoshi12 to OWNERS
  - [`922d1ebd9e4a`](https://github.com/openshift/oadp-operator/commit/922d1ebd9e4ac53bcb6c94783935452210e2f3d3) UPSTREAM: <drop>: Updating go modules
  - [`77210e17d66f`](https://github.com/openshift/oadp-operator/commit/77210e17d66f72209729a5d64797fa84a10e17f0) Merge pull request #2505 from redhat-chai-bot/add-akarol-owners-oadp-1.4
  - [`3fa72d585120`](https://github.com/openshift/oadp-operator/commit/3fa72d585120e9001adb2b862a3907db4c43a26c) Merge pull request #2509 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `7491cae435d3`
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
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `8c9b4fe2502c` → `cac232fd9119`
  - [`cadf48e89453`](https://github.com/migtools/kopia/commit/cadf48e89453b18694e7744beeb3d283c22ceeb9) Fix 10 CVEs
  - [`5df37bbf94f9`](https://github.com/migtools/kopia/commit/5df37bbf94f9f3af22a8aaa9aa7471fe5d342197) Merge pull request #57 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261013-1
  - [`41f157b1cf6d`](https://github.com/migtools/kopia/commit/41f157b1cf6d67c5f84b76a02997c255adf9a1bd) Fix 1 CVEs
  - [`32202dc3afcd`](https://github.com/migtools/kopia/commit/32202dc3afcde63d2885c42905273c7b294ad391) Merge pull request #59 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261021-1
  - [`d50a59dcb177`](https://github.com/migtools/kopia/commit/d50a59dcb1773d36a8b7752ad82ef2f0de541887) ci: disable upstream-only license-check and code-coverage workflows
  - [`79289ad3a4f0`](https://github.com/migtools/kopia/commit/79289ad3a4f01c390b26115a042454accbb42058) fix(test): repair internal/epoch test build broken by Go 1.25.8 bump
  - [`cac232fd9119`](https://github.com/migtools/kopia/commit/cac232fd9119a5de442b874f39e0a3b08719adf1) Merge pull request #63 from migtools/ci/disable-upstream-workflows-1.4
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.4): `739af56b30cb` → `b8772004fb30`
  - [`07e7ea541c0d`](https://github.com/openshift/restic/commit/07e7ea541c0d0866eed29b712b2fe9ca51355d6c) Fix 7 CVEs
  - [`4c28891344ef`](https://github.com/openshift/restic/commit/4c28891344efe989d8f9a47542e9e380eecc3dd6) Merge pull request #72 from oadp-rebasebot/cve-fix/restic/oadp-1.4/20261013-1
  - [`ed9f8b0a54ce`](https://github.com/openshift/restic/commit/ed9f8b0a54ce73829f7ef9edda3afc3a69f5353a) Fix 1 CVEs
  - [`044cd2daff89`](https://github.com/openshift/restic/commit/044cd2daff89c1901d1e990a8d0e96b95d0989be) Merge pull request #73 from oadp-rebasebot/cve-fix/restic/oadp-1.4/20261021-1
  - [`67b242932841`](https://github.com/openshift/restic/commit/67b24293284139fb99fe90655de0d0dfc5d18cae) ci: disable upstream tests workflow
  - [`b8772004fb30`](https://github.com/openshift/restic/commit/b8772004fb302428fcdc34b2291d9386b3223fad) Merge pull request #74 from kaovilai/ci/disable-tests-workflow-oadp-1.4
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `7491cae435d3`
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
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `8c9b4fe2502c` → `cac232fd9119`
  - [`cadf48e89453`](https://github.com/migtools/kopia/commit/cadf48e89453b18694e7744beeb3d283c22ceeb9) Fix 10 CVEs
  - [`5df37bbf94f9`](https://github.com/migtools/kopia/commit/5df37bbf94f9f3af22a8aaa9aa7471fe5d342197) Merge pull request #57 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261013-1
  - [`41f157b1cf6d`](https://github.com/migtools/kopia/commit/41f157b1cf6d67c5f84b76a02997c255adf9a1bd) Fix 1 CVEs
  - [`32202dc3afcd`](https://github.com/migtools/kopia/commit/32202dc3afcde63d2885c42905273c7b294ad391) Merge pull request #59 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261021-1
  - [`d50a59dcb177`](https://github.com/migtools/kopia/commit/d50a59dcb1773d36a8b7752ad82ef2f0de541887) ci: disable upstream-only license-check and code-coverage workflows
  - [`79289ad3a4f0`](https://github.com/migtools/kopia/commit/79289ad3a4f01c390b26115a042454accbb42058) fix(test): repair internal/epoch test build broken by Go 1.25.8 bump
  - [`cac232fd9119`](https://github.com/migtools/kopia/commit/cac232fd9119a5de442b874f39e0a3b08719adf1) Merge pull request #63 from migtools/ci/disable-upstream-workflows-1.4

**oadp-cli**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `2945c62545ba` → `7491cae435d3`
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
