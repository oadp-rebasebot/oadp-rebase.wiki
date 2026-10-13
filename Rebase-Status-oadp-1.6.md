# OADP Rebase Status: oadp-1.6

_Generated 2026-10-13 20:30 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/18 repos ready (22%)** | 14 errors

### :white_check_mark: Velero Tag Alignment

All 14 repos pinned at or after `v1.18.4` (`4ee1e79a7aed`)

Latest `openshift/velero` commit: `c15f70524d0e`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`0e0b11d9e114`](https://github.com/openshift/velero/commit/0e0b11d9e114) | :white_check_mark: | :x: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ✅ | — | [rhel_9_golang_1.25](https://github.com/migtools/kopia/blob/oadp-1.6/konflux.Dockerfile) |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.23](https://github.com/filebrowser/filebrowser/tree/v2.63.23) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-10-13](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-10-13](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.4](https://github.com/velero-io/velero/tree/v1.18.4) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-10-13](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | [#98](https://github.com/migtools/kubevirt-velero-plugin/pull/98) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-10-13](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | [#323](https://github.com/openshift/hypershift-oadp-plugin/pull/323) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-10-13](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [#2487](https://github.com/openshift/oadp-operator/pull/2487) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | — | [2026-10-13](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.4](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.4) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [#179](https://github.com/openshift/velero-plugin-for-aws/pull/179) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-10-13](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [#122](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/122) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-10-13](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.4](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.4) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [#180](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/180) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-10-13](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.4](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.4) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [#180](https://github.com/openshift/velero-plugin-for-gcp/pull/180) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-10-13](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `c880aae06643` → `47fc4a34751a`
  - [`6c3ccc1d2fb5`](https://github.com/migtools/kopia/commit/6c3ccc1d2fb55baf549b7231c6ad21c32e4bf132) Fix 1 CVEs
  - [`0d13c1428fef`](https://github.com/migtools/kopia/commit/0d13c1428fef7040e8080b0d010e635aab769a9e) Fix CI failures from Go 1.26 toolchain bump
  - [`47fc4a34751a`](https://github.com/migtools/kopia/commit/47fc4a34751afa89d0fa4fcb8282288335ff2f7f) Merge pull request #56 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261012-1

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 1/2 | — | [2026-10-13](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/2 | — | [2026-10-13](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-10-13](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-10-13](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-10-13)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-10-13)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-10-13)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 2/6 | — | [2026-10-13](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 2/4 | — | [2026-10-13](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 1/2 | — | [2026-10-13](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.6): `32bd46f3e62e` → `616512f2dee8`
  - [`755049f281a8`](https://github.com/openshift/restic/commit/755049f281a835f875aee5ade2e3326202e109eb) Fix 1 CVEs
  - [`616512f2dee8`](https://github.com/openshift/restic/commit/616512f2dee8ec76a1e08bbd016fb1e893aaf834) Merge pull request #71 from oadp-rebasebot/cve-fix/restic/oadp-1.6/20261012-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `c880aae06643` → `47fc4a34751a`
  - [`6c3ccc1d2fb5`](https://github.com/migtools/kopia/commit/6c3ccc1d2fb55baf549b7231c6ad21c32e4bf132) Fix 1 CVEs
  - [`0d13c1428fef`](https://github.com/migtools/kopia/commit/0d13c1428fef7040e8080b0d010e635aab769a9e) Fix CI failures from Go 1.26 toolchain bump
  - [`47fc4a34751a`](https://github.com/migtools/kopia/commit/47fc4a34751afa89d0fa4fcb8282288335ff2f7f) Merge pull request #56 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261012-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-cli**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `c880aae06643` → `47fc4a34751a`
  - [`6c3ccc1d2fb5`](https://github.com/migtools/kopia/commit/6c3ccc1d2fb55baf549b7231c6ad21c32e4bf132) Fix 1 CVEs
  - [`0d13c1428fef`](https://github.com/migtools/kopia/commit/0d13c1428fef7040e8080b0d010e635aab769a9e) Fix CI failures from Go 1.26 toolchain bump
  - [`47fc4a34751a`](https://github.com/migtools/kopia/commit/47fc4a34751afa89d0fa4fcb8282288335ff2f7f) Merge pull request #56 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261012-1

**kubevirt-datamover-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `0e0b11d9e114` → `c15f70524d0e`
  - [`fccb995b11c6`](https://github.com/openshift/velero/commit/fccb995b11c6517977d75544636cfc839acecde1) UPSTREAM: <drop>: Updating go modules
  - [`97b138afe7d1`](https://github.com/openshift/velero/commit/97b138afe7d180a15cc871ab562a27907403dd0d) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e2aefa4dac2dd4e82be162879aec4) Merge pull request #589 from oadp-rebasebot/rebase-bot-oadp-1.6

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
