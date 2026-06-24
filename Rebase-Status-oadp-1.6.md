# OADP Rebase Status: oadp-1.6

_Generated 2026-06-24 03:36 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/18 repos ready (22%)** | 14 errors

## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.5](https://github.com/filebrowser/filebrowser/tree/v2.63.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-06-24](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-06-24](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.1](https://github.com/velero-io/velero/tree/v1.18.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | [2026-06-24](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | [#66](https://github.com/migtools/kubevirt-velero-plugin/pull/66) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | [#278](https://github.com/openshift/hypershift-oadp-plugin/pull/278) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [#2251](https://github.com/openshift/oadp-operator/pull/2251) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | [2026-06-24](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [#138](https://github.com/openshift/velero-plugin-for-aws/pull/138) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [#60](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/60) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [#137](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/137) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [#133](https://github.com/openshift/velero-plugin-for-gcp/pull/133) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [#352](https://github.com/migtools/oadp-non-admin/pull/352) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 1/2 | [2026-06-24](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | [#409](https://github.com/openshift/openshift-velero-plugin/pull/409) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [#85](https://github.com/migtools/kubevirt-datamover-controller/pull/85) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [#85](https://github.com/migtools/oadp-vm-file-restore/pull/85) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | [2026-06-24](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-06-24)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-06-24)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-06-24)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [#108](https://github.com/openshift/oadp-must-gather/pull/108) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/6 | [2026-06-24](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [#207](https://github.com/migtools/oadp-cli/pull/207) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | [2026-06-24](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [#21](https://github.com/migtools/kubevirt-datamover-plugin/pull/21) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 1/2 | [2026-06-24](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `606412a71c73` → `6080c9a58ddd`
  - [`76bf1fda57e6`](https://github.com/migtools/oadp-non-admin/commit/76bf1fda57e60e2e0ec9cc65f9da1a1546c61d0d) UPSTREAM: <drop>: Updating go modules
  - [`6080c9a58ddd`](https://github.com/migtools/oadp-non-admin/commit/6080c9a58ddda981563eb0a0c445c159f6f0738f) Merge pull request #351 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `9ac30ad009f5` → `157bce88a195`
  - [`157bce88a195`](https://github.com/openshift/oadp-operator/commit/157bce88a19556ba0370cbc1e82bb93a923644a7) update oadp builds to oadp-1.6.1 (#2250)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `56ba9c6f9c7f` → `3da6a7a30d21`
  - [`eff14edff68a`](https://github.com/openshift/velero/commit/eff14edff68aa2ecd81fc2430ad8a5afd612a5d2) Perf improvements for existing resource restore
  - [`9d8d2992b809`](https://github.com/openshift/velero/commit/9d8d2992b8099e97a1c553ab7b5c56afb87ca32a) issue #6807: Retry failed create when using generateName
  - [`5ffbd2181725`](https://github.com/openshift/velero/commit/5ffbd2181725851f57516f226157fe16aea2d3ef) Import auth provider plugins
  - [`f97e681bcd76`](https://github.com/openshift/velero/commit/f97e681bcd760cc5ae3e9b4b2e569cb6a0b489de) Add v1.12.1 changelog
  - [`67e0f28e4015`](https://github.com/openshift/velero/commit/67e0f28e4015d7cd15fecf59dc4e44ed89815170) Make Windows build skip BlockMode code.
  - [`f86554a664e4`](https://github.com/openshift/velero/commit/f86554a664e4b89409e14b8721fc509ca2a88eef) udmrepo use region specified in BSL when s3URL is empty
  - [`ff7f263e3aea`](https://github.com/openshift/velero/commit/ff7f263e3aeafa1135168e7cbb9a3444610a2d0a) Change v1.12.1 changelog
  - [`8356f0490656`](https://github.com/openshift/velero/commit/8356f049065665c5336fcbbec89b053d31f25ba8) Dockerfile.ubi/travis local files
  - [`1a51d611ddaf`](https://github.com/openshift/velero/commit/1a51d611ddafac1207f4a7cf6dc4d9f3c51b8855) Add BZ + Publish automation to repo (#82)
  - [`c49f4879407a`](https://github.com/openshift/velero/commit/c49f4879407a6241c7a92742b22e48d401713aca) remove dependabot config from fork
  - [`bc62c560b22c`](https://github.com/openshift/velero/commit/bc62c560b22c7eb1719fbe8df7cf6c4390323038) Create Makefile.prow
  - [`3e4508546149`](https://github.com/openshift/velero/commit/3e4508546149fbab30cf5f16617a66567fae0a8b) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`f252eca77a8f`](https://github.com/openshift/velero/commit/f252eca77a8fab18642c8e59ed712aa5acd47c28) build velero-helper binary for datamover pod
  - [`c57832222f15`](https://github.com/openshift/velero/commit/c57832222f15e84d7e97014e4d878cf38e5e57ca) restore: Use warning when Create IsAlreadyExist and Get error
  - [`fed56b8f9e6b`](https://github.com/openshift/velero/commit/fed56b8f9e6bcf52ce42fa71b05a7af636109a05) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`030476b5a4aa`](https://github.com/openshift/velero/commit/030476b5a4aae592aea12059eeea381827a38d2a) use ubi9-latest to build
  - [`98c5ab0fe123`](https://github.com/openshift/velero/commit/98c5ab0fe123dc363611f770c7c4949ae5b8ca3f) OADP-4225: add tzdata to Dockerfile.ubi
  - [`c233529683f3`](https://github.com/openshift/velero/commit/c233529683f3bf060295edcdf04daccdcbf09d39) fix: CI (#316)
  - [`2c4473517c95`](https://github.com/openshift/velero/commit/2c4473517c95abc90b6ca08441765e3e8e125fd3) fix: ARM images (#332)
  - [`92ee6a8c299b`](https://github.com/openshift/velero/commit/92ee6a8c299b2bd301c19719c8a5dc28c65724d9) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`a0b4bb7f7e73`](https://github.com/openshift/velero/commit/a0b4bb7f7e731c2fb2ff592a7161bfd20cd80b17) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`661fb1c280b5`](https://github.com/openshift/velero/commit/661fb1c280b5388fdb67fdcddbbb1b52ebdcca81) Downstream only: Rework of Makefile and incusion of lint
  - [`12dcd53c00b2`](https://github.com/openshift/velero/commit/12dcd53c00b2708de2f8ebbf04c9e4ed511909e3) Downstream only - fix lint error in downtream change (#343)
  - [`3514205ab2bc`](https://github.com/openshift/velero/commit/3514205ab2bcd603c91e60f2465a290319fec7c1) run oadp-operator e2e test from the velero repo (#353)
  - [`ca18cbcfa008`](https://github.com/openshift/velero/commit/ca18cbcfa00820fae0159f18ef26e94bd3bacaec) DS Owners
  - [`1dd9e0ad8437`](https://github.com/openshift/velero/commit/1dd9e0ad8437d5ee1acd352a184ec7582b5fc789) updated controller-gen version
  - [`864979596d25`](https://github.com/openshift/velero/commit/864979596d255d054b490f59c983b3485df656fc) Include velero-restore-helper binary in velero image (#374)
  - [`f4215a9ba57e`](https://github.com/openshift/velero/commit/f4215a9ba57ec9345fe2430767578bd0754f742d) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`05479cab1ed4`](https://github.com/openshift/velero/commit/05479cab1ed460e5e74aafd194c07777f7e6530a) UPSTREAM: <drop>: Updating go modules
  - [`6f7a4fedbaf9`](https://github.com/openshift/velero/commit/6f7a4fedbaf9d8405f7a0e6018abb0a5a9e0406f) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`1f9ebc115deb`](https://github.com/openshift/velero/commit/1f9ebc115deb0c69fc050f82f3577fddfc2133a9) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`2a3f60120c4f`](https://github.com/openshift/velero/commit/2a3f60120c4f99409d8e0f0d29005d8c086ee055) UPSTREAM: <drop>: Updating go modules
  - [`062c4c1f4a8c`](https://github.com/openshift/velero/commit/062c4c1f4a8caa0e1f5e597b961db277cd223e76) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`085b6413eda6`](https://github.com/openshift/velero/commit/085b6413eda63c9af255e650f58a01c3c493b6e2) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`59120602df97`](https://github.com/openshift/velero/commit/59120602df976459de1401d57afa9671e3bceec9) add konflux.Dockerfile to oadp-1.6
  - [`4b28768135fd`](https://github.com/openshift/velero/commit/4b28768135fde8fc0af4c5d65af247331115cbd8) update velero version to 1.18.0
  - [`39754533824c`](https://github.com/openshift/velero/commit/39754533824c391463d940e5f9494d26f7cbad0b) UPSTREAM: <drop>: Fix malformed unicode characters in filenames
  - [`f884645ad528`](https://github.com/openshift/velero/commit/f884645ad528bcfa355503fec282bf670135814c) UPSTREAM: <drop>: Updating go modules
  - [`ea34d4d90057`](https://github.com/openshift/velero/commit/ea34d4d900570574678bbdb38389da25b52988ee) Merge pull request #496 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`77945d91762b`](https://github.com/openshift/velero/commit/77945d91762b48cb2786330f97478488bdc7ca38) [release-1.18] Add CI check for invalid characters in file paths (#9691)
  - [`4c91959f235b`](https://github.com/openshift/velero/commit/4c91959f235b3fc156e571feab03304669d37862) Backport PR #9693 and #9700 to Release-1.18 (#9731)
  - [`8f81ac101c97`](https://github.com/openshift/velero/commit/8f81ac101c974ebbc4f1a982a2164028212ded23) Fix wildcard expansion when includes is empty and excludes has wildcards (#9684)
  - [`640a33c8d482`](https://github.com/openshift/velero/commit/640a33c8d4821fa09496a06f325400818705db32) Merge pull request #9743 from Joeavaikath/cherrypick-9684
  - [`780f5518a511`](https://github.com/openshift/velero/commit/780f5518a511bfcdb92be3491f5098703ad67f99) Fix CVEs for v1.18.1
  - [`4a1f63331db9`](https://github.com/openshift/velero/commit/4a1f63331db92a80daed7476d80a84d7c2dbfb1d) Merge pull request #9748 from blackpiglet/1.18/1.18.1_cves
  - [`80cd737447de`](https://github.com/openshift/velero/commit/80cd737447de121070d094ccdbe8d8c008df051f) changelog for 1.18.1
  - [`c3b4ef518cc4`](https://github.com/openshift/velero/commit/c3b4ef518cc49438ffd12a93c1dac61b75e8e813) Merge pull request #9752 from Lyndon-Li/release-1.18
  - [`5c8d117ac156`](https://github.com/openshift/velero/commit/5c8d117ac156319bb21695047f2e80e420e54096) add concurrency limit to go-releaser
  - [`a43cd11060e5`](https://github.com/openshift/velero/commit/a43cd11060e5c06a1a4fd626d3dbee1adb19e4c0) Merge pull request #9756 from Lyndon-Li/release-1.18
  - [`ff706b0e9450`](https://github.com/openshift/velero/commit/ff706b0e94501ee06e7a7eaf272c58b72524017c) fix go-releaser upload error
  - [`32880613b9d3`](https://github.com/openshift/velero/commit/32880613b9d37912b03489a7dd845a7c99cfa794) Merge pull request #9758 from Lyndon-Li/release-1.18
  - [`a906ab3066f3`](https://github.com/openshift/velero/commit/a906ab3066f346c95f91053c2a39304d3d892026) Set permissions to the actions
  - [`552848c28635`](https://github.com/openshift/velero/commit/552848c28635090ae5fb2182fde08262b1a2f56f) Fix error in auto-request-review action
  - [`1005067c7b56`](https://github.com/openshift/velero/commit/1005067c7b5623ae2729c45fa71fa34559146eb1) Merge pull request #9755 from reasonerjt/cp-gitaction-fix-1.18
  - [`614674babafb`](https://github.com/openshift/velero/commit/614674babafb99173cd90bb6904eb960c9c2d4dc) fix docker hub push error
  - [`7832e3a2f026`](https://github.com/openshift/velero/commit/7832e3a2f026a30143c0d0a86c0571c3ed453592) Merge branch 'release-1.18' into release-1.18
  - [`7590359d7b48`](https://github.com/openshift/velero/commit/7590359d7b4856ef177d869f8909029a9a307de1) Merge pull request #9764 from Lyndon-Li/release-1.18
  - [`1c121619dbff`](https://github.com/openshift/velero/commit/1c121619dbfff1cfec01fd40b954e6ce95d1b90b) Bump Golang version for the Windows Dockerfile.
  - [`bd42e3633a72`](https://github.com/openshift/velero/commit/bd42e3633a723043d99e5e96b819149c62cbb44c) Merge pull request #9766 from blackpiglet/xj014661/1.18/update_windows_dockerfile
  - [`a7597dbf864f`](https://github.com/openshift/velero/commit/a7597dbf864fbcccce83d22a6af07d624a59147b) merge upstream/v1.18.1-rc.1 into oadp-1.6
  - [`85f6fe5765da`](https://github.com/openshift/velero/commit/85f6fe5765dab8a325d2fccc9308d876c7c07da9) skip subresource in resource discovery (#6688)
  - [`00d60e6c998f`](https://github.com/openshift/velero/commit/00d60e6c998f05f66bec5063531fe559f688cd82) fix issue 6753
  - [`4fc11d8002cf`](https://github.com/openshift/velero/commit/4fc11d8002cfa3599756ac7ee57324bca98a872c) Update restore controller logic for restore deletion (#6761)
  - [`ddc5b72b36a8`](https://github.com/openshift/velero/commit/ddc5b72b36a8f502f7a1498ac8d9cca6cab4d5b4) Fix #6752: add namespace exclude check.
  - [`8a744aa55012`](https://github.com/openshift/velero/commit/8a744aa550128f82ff5d0b2fc9db7f982ebf3a51) add csi snapshot data movement doc
  - [`5ae8851b0fd7`](https://github.com/openshift/velero/commit/5ae8851b0fd7c3adbfc520e0cf63bbaecbb495c4) Modify changelogs for v1.12
  - [`4b3a077d6f28`](https://github.com/openshift/velero/commit/4b3a077d6f28bbb35f0b0acdcf2251c731c6e82b) issue 6786:always delete VSC regardless of the deletion policy
  - [`f2f5cff7331e`](https://github.com/openshift/velero/commit/f2f5cff7331e1213b1668a0acc7c5173bfe41c7a) issue: move plugin depdending podvolume functions to util pkg
  - [`689a4429b33a`](https://github.com/openshift/velero/commit/689a4429b33ad99d4117bd8112be3b80194a4fd0) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`cd4178ed5bc4`](https://github.com/openshift/velero/commit/cd4178ed5bc47c16433653e6891338b1c21de847) changelog
  - [`5fa6c9756386`](https://github.com/openshift/velero/commit/5fa6c9756386239e4b9e5dfed99ba3d8c5ccd821) Add support for block volumes (#6680) (#6897)
  - [`05b45176be2e`](https://github.com/openshift/velero/commit/05b45176be2ef240f1759f25318f777fe415b6d1) Replace the base image with paketobuildpacks image
  - [`a2bf44b8ac55`](https://github.com/openshift/velero/commit/a2bf44b8ac55d63d08c03e957565172878e47e5e) issue 6734: spread backup pod evenly
  - [`7763408ab1fa`](https://github.com/openshift/velero/commit/7763408ab1fa3e53ea60d911393f7a55e411b042) Add doc links for new features to release note
  - [`e59db61a7786`](https://github.com/openshift/velero/commit/e59db61a7786a5ff713a8b650c471abbe1aa5835) fix issue 6647
  - [`811824c474ae`](https://github.com/openshift/velero/commit/811824c474ae9267798bf075bf211414f4f021a6) Perf improvements for existing resource restore
  - [`605ae2db4fb1`](https://github.com/openshift/velero/commit/605ae2db4fb12b499644f52de54f1268c402f2be) issue #6807: Retry failed create when using generateName
  - [`718e734cfa97`](https://github.com/openshift/velero/commit/718e734cfa975833b409c10826128fdb8d8e629e) Import auth provider plugins
  - [`47d0598259b5`](https://github.com/openshift/velero/commit/47d0598259b598c1cc5c11da79438fa023a16d71) Add v1.12.1 changelog
  - [`c40ce3738e16`](https://github.com/openshift/velero/commit/c40ce3738e16acad3882ffddca816ff909968edc) Make Windows build skip BlockMode code.
  - [`709f1ba4f827`](https://github.com/openshift/velero/commit/709f1ba4f82758ba38b618c81daaf660b131c43f) udmrepo use region specified in BSL when s3URL is empty
  - [`b2b1d00a92fd`](https://github.com/openshift/velero/commit/b2b1d00a92fd67ac4136328bc665594d977d8890) Change v1.12.1 changelog
  - [`255c328dedd1`](https://github.com/openshift/velero/commit/255c328dedd125d964015954d31487018f000f80) Dockerfile.ubi/travis local files
  - [`421295b1fd1f`](https://github.com/openshift/velero/commit/421295b1fd1f75396ae09bfa879dd3e5a4508024) Add BZ + Publish automation to repo (#82)
  - [`eec43c08b8c9`](https://github.com/openshift/velero/commit/eec43c08b8c9ec1ea3b333d1f24dec5273813feb) remove dependabot config from fork
  - [`14d71719eef6`](https://github.com/openshift/velero/commit/14d71719eef6696aa7f26ea67689e4494af2cc94) Create Makefile.prow
  - [`45c5c95cc88b`](https://github.com/openshift/velero/commit/45c5c95cc88bbbddeaf7a52e96b2643b0c576f9d) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`8bb5f0d337e5`](https://github.com/openshift/velero/commit/8bb5f0d337e592a653d91b7deb1d5f114ae10769) build velero-helper binary for datamover pod
  - [`a1423e98d4a8`](https://github.com/openshift/velero/commit/a1423e98d4a83d12307a90ee4e08d80933c059e5) restore: Use warning when Create IsAlreadyExist and Get error
  - [`3c4b258b1288`](https://github.com/openshift/velero/commit/3c4b258b128886b9dcd0c884727fe384a32b3438) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c2e4da6aa224`](https://github.com/openshift/velero/commit/c2e4da6aa224974ca794364df1b9a42623367976) use ubi9-latest to build
  - [`096f98bab081`](https://github.com/openshift/velero/commit/096f98bab08133711c0124fe90331e2431200751) OADP-4225: add tzdata to Dockerfile.ubi
  - [`260791f26ca0`](https://github.com/openshift/velero/commit/260791f26ca094e87f9ec26ed22b00fa1d541e31) fix: CI (#316)
  - [`ebf9a8040a1a`](https://github.com/openshift/velero/commit/ebf9a8040a1a15a777594e5e504f932452ff9db0) fix: ARM images (#332)
  - [`5182cc15198c`](https://github.com/openshift/velero/commit/5182cc15198c99e75c37e143910b435fb752c3cb) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`59f190120346`](https://github.com/openshift/velero/commit/59f190120346724acc5d06348fd58d492588fbb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`964707ed0348`](https://github.com/openshift/velero/commit/964707ed0348d2f3dedc16fa8e32b9c7c91a6a45) Downstream only: Rework of Makefile and incusion of lint
  - [`a01dc2182518`](https://github.com/openshift/velero/commit/a01dc2182518b72c98954ceb71b4afb99f3c945e) Downstream only - fix lint error in downtream change (#343)
  - [`7b813e2431a6`](https://github.com/openshift/velero/commit/7b813e2431a6eb01f6166032150eab49320e4925) run oadp-operator e2e test from the velero repo (#353)
  - [`9edfd8fabf17`](https://github.com/openshift/velero/commit/9edfd8fabf1729b410248f23a5d80183209673c2) DS Owners
  - [`88838f630b6e`](https://github.com/openshift/velero/commit/88838f630b6e369e7849ca7d44d323acd242389e) updated controller-gen version
  - [`cc24c49b0954`](https://github.com/openshift/velero/commit/cc24c49b0954141c4898479f42c1427497839c4e) Include velero-restore-helper binary in velero image (#374)
  - [`cae775976552`](https://github.com/openshift/velero/commit/cae775976552fa564877604b24a11d1950203096) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`7f5b150a1f51`](https://github.com/openshift/velero/commit/7f5b150a1f51f56aea008d2aed3557dedfe3a45a) UPSTREAM: <drop>: Updating go modules
  - [`d4d86737ff35`](https://github.com/openshift/velero/commit/d4d86737ff35b95ef513ab6aeea1f4cead3c52a2) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`f419aa266a26`](https://github.com/openshift/velero/commit/f419aa266a26218673cc20e490380601cb4a43bb) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`97532ab515fb`](https://github.com/openshift/velero/commit/97532ab515fb85fafafd7bd7d7a1c602c4159699) UPSTREAM: <drop>: Updating go modules
  - [`96beb758623b`](https://github.com/openshift/velero/commit/96beb758623bdec696014706849fba2d19c9f153) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`ec84d50a24f7`](https://github.com/openshift/velero/commit/ec84d50a24f70827ba34520e424786fdc23a6f6b) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4a2bc54ee4d2`](https://github.com/openshift/velero/commit/4a2bc54ee4d230b1b02f0ce977ff71c2f52ea996) add konflux.Dockerfile to oadp-1.6
  - [`df65c59035c7`](https://github.com/openshift/velero/commit/df65c59035c7869d80acfe73f48f10a29a55f506) update velero version to 1.18.0
  - [`d9a9c9045d7b`](https://github.com/openshift/velero/commit/d9a9c9045d7b957d241696ee92fece19737f2b48) UPSTREAM: <drop>: Updating go modules
  - [`06548221a6cb`](https://github.com/openshift/velero/commit/06548221a6cbe45a9cf656300821300e09669369) UPSTREAM: <drop>: Updating go modules
  - [`8ec246fd598f`](https://github.com/openshift/velero/commit/8ec246fd598f2ce65b2a4bfef7fb272448de1f50) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`5908f62089a3`](https://github.com/openshift/velero/commit/5908f62089a3dbbf51094d3bb6f646ce2ee49482) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8373027be9ec`](https://github.com/openshift/velero/commit/8373027be9ec89c448b0eac0e63705d66aeb210a) Merge pull request #503 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`d245d3b0d562`](https://github.com/openshift/velero/commit/d245d3b0d562aaf26235dc756ac23ad2bd0def34) Bump golang.net/x/net to 0.51.0 to fix CVE-2026-27141
  - [`383c796386cf`](https://github.com/openshift/velero/commit/383c796386cf6fb840b1d8a45ec124f1091124de) Merge pull request #9774 from blackpiglet/xj014661/1.18/CVE-2026-27141
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
  - [`cc3f2d419ef6`](https://github.com/openshift/velero/commit/cc3f2d419ef6821a832fc49adb7e0f87727c463e) merge upstream/v1.18.1-rc.2 into oadp-1.6
  - [`7482783755aa`](https://github.com/openshift/velero/commit/7482783755aa1fe81f853e502dba1b4b20b4edb4) skip subresource in resource discovery (#6688)
  - [`b066270ba517`](https://github.com/openshift/velero/commit/b066270ba517e2888526483bcdd7b0eb50ddfa02) fix issue 6753
  - [`c4252507a061`](https://github.com/openshift/velero/commit/c4252507a061bcf6f25e2c7bc9e586dbe6728b35) Update restore controller logic for restore deletion (#6761)
  - [`c19bf39a9fca`](https://github.com/openshift/velero/commit/c19bf39a9fca75ebb873e03186ad86c72578229a) Fix #6752: add namespace exclude check.
  - [`083d1a134ec4`](https://github.com/openshift/velero/commit/083d1a134ec41c8eeb105f565b09fe208b19edb7) add csi snapshot data movement doc
  - [`cd1acc2fe0d5`](https://github.com/openshift/velero/commit/cd1acc2fe0d5d278449e8d35cd3a3d378b0c214e) Modify changelogs for v1.12
  - [`ff5deb319b8e`](https://github.com/openshift/velero/commit/ff5deb319b8ec1fcce509fdd66bfadb381fb641f) issue 6786:always delete VSC regardless of the deletion policy
  - [`b36b2f1e1cb0`](https://github.com/openshift/velero/commit/b36b2f1e1cb0b3a5536c0cbf0f314f19dc8898d2) issue: move plugin depdending podvolume functions to util pkg
  - [`8f93574de224`](https://github.com/openshift/velero/commit/8f93574de2241f2daafe911caeee76ef50d5dc4e) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`70a2e1a5dcb2`](https://github.com/openshift/velero/commit/70a2e1a5dcb246625a8d5338cda29d67cb5f9603) changelog
  - [`5f4b36f6f606`](https://github.com/openshift/velero/commit/5f4b36f6f6068cb6e03639c05990deabd7c79b2e) Add support for block volumes (#6680) (#6897)
  - [`7ff69a833eab`](https://github.com/openshift/velero/commit/7ff69a833eab00d191de30d88c78913f70bd0c22) Replace the base image with paketobuildpacks image
  - [`62090cc316a7`](https://github.com/openshift/velero/commit/62090cc316a78990053d8e07091b6600a2394666) issue 6734: spread backup pod evenly
  - [`eef0e7492a29`](https://github.com/openshift/velero/commit/eef0e7492a2912a54b9b2ab2c6dbef427d3c9878) Add doc links for new features to release note
  - [`43243df828c4`](https://github.com/openshift/velero/commit/43243df828c47366251c12a2621fbbaef32c19ed) fix issue 6647
  - [`0f29db18db0d`](https://github.com/openshift/velero/commit/0f29db18db0d993427b0118b7c16ec1af433025a) Perf improvements for existing resource restore
  - [`b9cc69e3691c`](https://github.com/openshift/velero/commit/b9cc69e3691cc10c6a0257435b17294df843e555) issue #6807: Retry failed create when using generateName
  - [`055bebaccb79`](https://github.com/openshift/velero/commit/055bebaccb79b808206206f414e6d9a8a9d71bca) Import auth provider plugins
  - [`03a0ec1368e1`](https://github.com/openshift/velero/commit/03a0ec1368e1cf4244bd9f35f34da5a5a703246b) Add v1.12.1 changelog
  - [`766f70de6768`](https://github.com/openshift/velero/commit/766f70de67682399ce38ae5859cf0172fee0c7a3) Make Windows build skip BlockMode code.
  - [`1c9942679ada`](https://github.com/openshift/velero/commit/1c9942679ada784e24feb4c95221478db81ef30c) udmrepo use region specified in BSL when s3URL is empty
  - [`fd3cc2d632c8`](https://github.com/openshift/velero/commit/fd3cc2d632c82806514d53662a4457890e9b9f02) Change v1.12.1 changelog
  - [`be6b1ea4de39`](https://github.com/openshift/velero/commit/be6b1ea4de395858cfb357e47d8de0607d84cb99) Dockerfile.ubi/travis local files
  - [`715477b59724`](https://github.com/openshift/velero/commit/715477b59724b7af855bcd0cf67d754fb1d3eab0) Add BZ + Publish automation to repo (#82)
  - [`f140d4fbf74f`](https://github.com/openshift/velero/commit/f140d4fbf74f5a3ca3c19f71d3856e5797e6decd) remove dependabot config from fork
  - [`9c5e20f8b64d`](https://github.com/openshift/velero/commit/9c5e20f8b64df43698175be53c81e0b13fa4e316) Create Makefile.prow
  - [`6e9bc2218dce`](https://github.com/openshift/velero/commit/6e9bc2218dcec3d9ac8621f632b5b66c621ab1dc) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`de8f84adce37`](https://github.com/openshift/velero/commit/de8f84adce375c18cc3487467187d2e5857bab21) build velero-helper binary for datamover pod
  - [`a63ac5e10409`](https://github.com/openshift/velero/commit/a63ac5e10409bf33161f918c1f7b4f81892346bc) restore: Use warning when Create IsAlreadyExist and Get error
  - [`4d95c4f2969c`](https://github.com/openshift/velero/commit/4d95c4f2969cb7007473b1c5e3f1ce30074bf6f0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c37b37d9dbdb`](https://github.com/openshift/velero/commit/c37b37d9dbdb5f0c7136a516c5f94ce1fe4d9f43) use ubi9-latest to build
  - [`5c6d68e996f0`](https://github.com/openshift/velero/commit/5c6d68e996f0d058189f667d05a9598d42904dd2) OADP-4225: add tzdata to Dockerfile.ubi
  - [`ba10bf57d93d`](https://github.com/openshift/velero/commit/ba10bf57d93d46fbd3c9596ec79042f0a40f5f74) fix: CI (#316)
  - [`17858ee18a87`](https://github.com/openshift/velero/commit/17858ee18a870ca0b330c215cbfd060844060964) fix: ARM images (#332)
  - [`a80a81dd9d39`](https://github.com/openshift/velero/commit/a80a81dd9d3998e4d9319d3ae06b4441e0968e11) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`763f89b43ab0`](https://github.com/openshift/velero/commit/763f89b43ab084a7415ee870afeb4357185a0644) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`de2abbe6601d`](https://github.com/openshift/velero/commit/de2abbe6601dbe4d0c019eb42ddc232c120ba3e5) Downstream only: Rework of Makefile and incusion of lint
  - [`b7dbf9d73d39`](https://github.com/openshift/velero/commit/b7dbf9d73d391ca99b211fc2dcc0b4b36e70c39b) Downstream only - fix lint error in downtream change (#343)
  - [`116cc72f34c3`](https://github.com/openshift/velero/commit/116cc72f34c323c47c33ffa07efef104d9b699ad) run oadp-operator e2e test from the velero repo (#353)
  - [`639df8619613`](https://github.com/openshift/velero/commit/639df86196136b7fdd9106f7e6df7e895ff923b1) DS Owners
  - [`ff614dcb7916`](https://github.com/openshift/velero/commit/ff614dcb79162b0fb8f6938a6a162ebaf850cd98) updated controller-gen version
  - [`ee5bc2f8316f`](https://github.com/openshift/velero/commit/ee5bc2f8316fd97cb137d3a8e5c7a54ecaae2b11) Include velero-restore-helper binary in velero image (#374)
  - [`95fbd1ee979d`](https://github.com/openshift/velero/commit/95fbd1ee979dce01c75f99ffcc185bb7bdb19a89) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`8415dec71f7f`](https://github.com/openshift/velero/commit/8415dec71f7fcd856c4bc23d042bf0c105ff2f8f) UPSTREAM: <drop>: Updating go modules
  - [`877a469fd7de`](https://github.com/openshift/velero/commit/877a469fd7de1f896632aae92c7f62263d9026ad) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`59035748ccea`](https://github.com/openshift/velero/commit/59035748ccea1c1ba437abec86a51da5d11237c1) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`3bb55c014a9c`](https://github.com/openshift/velero/commit/3bb55c014a9cbaa01f14b1cd3ec750b96abe9c8e) UPSTREAM: <drop>: Updating go modules
  - [`d733c6d18d3a`](https://github.com/openshift/velero/commit/d733c6d18d3a620362eac068525b4ac9f998179b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a6ecadab6a91`](https://github.com/openshift/velero/commit/a6ecadab6a913e7b5d5ef01ea50dd9dba5f4216d) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ef887b17f1eb`](https://github.com/openshift/velero/commit/ef887b17f1eb4c867c872a40fbce75efba7137b0) add konflux.Dockerfile to oadp-1.6
  - [`e09032578354`](https://github.com/openshift/velero/commit/e090325783546cb63ec6e8bfb7dac34672a084f6) update velero version to 1.18.0
  - [`b5bf18bb8105`](https://github.com/openshift/velero/commit/b5bf18bb81055a44cb7daacc2bac9252c3cd3f8d) UPSTREAM: <drop>: Updating go modules
  - [`8a00505f9414`](https://github.com/openshift/velero/commit/8a00505f941458247b0f5299dbdf151df70cc2bc) UPSTREAM: <drop>: Updating go modules
  - [`a898ef631dcc`](https://github.com/openshift/velero/commit/a898ef631dcc578b7dccd1130091c427956a550b) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ad3688a0fb21`](https://github.com/openshift/velero/commit/ad3688a0fb2188aee698f7af23fa27b94fb0462a) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8f2bdc6c9cff`](https://github.com/openshift/velero/commit/8f2bdc6c9cff9fda09a213b02e6cedaab4827a24) UPSTREAM: <drop>: Updating go modules
  - [`1507da80091a`](https://github.com/openshift/velero/commit/1507da80091ac56e2c91211eed3b2244661e6a76) Merge pull request #504 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`26ef8fa7df68`](https://github.com/openshift/velero/commit/26ef8fa7df68dfa9ab8aa4669b8ac47340b0c510) Modify the E2E version comparison logic. (#9787)
  - [`a8588c0c9f03`](https://github.com/openshift/velero/commit/a8588c0c9f038dc4f362f463d5979c3c4e1acec0) merge upstream/v1.18.1 into oadp-1.6
  - [`3eec75c51319`](https://github.com/openshift/velero/commit/3eec75c5131934ca59effa22795bfa2214e4af9e) skip subresource in resource discovery (#6688)
  - [`ec96b2eead05`](https://github.com/openshift/velero/commit/ec96b2eead05a1ba88ba2348f79a0078ffb48299) fix issue 6753
  - [`ea2b00bba430`](https://github.com/openshift/velero/commit/ea2b00bba4309e3f37ac187b77536bb7370246fc) Update restore controller logic for restore deletion (#6761)
  - [`2937c70c8ad2`](https://github.com/openshift/velero/commit/2937c70c8ad241779fd5a4d8be899d36de3a1b88) Fix #6752: add namespace exclude check.
  - [`ae012752b725`](https://github.com/openshift/velero/commit/ae012752b7254c207bdc0381c3c5b3490671d6d0) add csi snapshot data movement doc
  - [`da006f569b6c`](https://github.com/openshift/velero/commit/da006f569b6c63373716fc971ec3964773de7b79) Modify changelogs for v1.12
  - [`30a5be5774ae`](https://github.com/openshift/velero/commit/30a5be5774aef1d742f8971c44901334ad3a6511) issue 6786:always delete VSC regardless of the deletion policy
  - [`e42238824cb7`](https://github.com/openshift/velero/commit/e42238824cb7d30aaa41521b92b4e9cd4e47f55e) issue: move plugin depdending podvolume functions to util pkg
  - [`32e4d62186ed`](https://github.com/openshift/velero/commit/32e4d62186edf419fe6f51802e89a654f3babe24) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`147a269a2e8f`](https://github.com/openshift/velero/commit/147a269a2e8fe56a74aaf1ecf80d34ecad6b98d8) changelog
  - [`972b5f22060c`](https://github.com/openshift/velero/commit/972b5f22060c9b477018828a07ce40b5804bb16c) Add support for block volumes (#6680) (#6897)
  - [`e9995fb96040`](https://github.com/openshift/velero/commit/e9995fb960409293e174e2a492f719904af5f784) Replace the base image with paketobuildpacks image
  - [`9bb8fd3782ac`](https://github.com/openshift/velero/commit/9bb8fd3782ac21337ff27bfc3e4db64fbfed3a02) issue 6734: spread backup pod evenly
  - [`4e286732c915`](https://github.com/openshift/velero/commit/4e286732c9155c9dffddbb96bcfac3951d4793f1) Add doc links for new features to release note
  - [`7c20b79ee740`](https://github.com/openshift/velero/commit/7c20b79ee74092e1012f2fcf5d251595cce11749) fix issue 6647
  - [`e49b4e14ffad`](https://github.com/openshift/velero/commit/e49b4e14ffad6ae445e519455aa391ec1c6e2873) Perf improvements for existing resource restore
  - [`00983ee76b6d`](https://github.com/openshift/velero/commit/00983ee76b6d827a0126f3750e7f598f79890810) issue #6807: Retry failed create when using generateName
  - [`5a325fac9613`](https://github.com/openshift/velero/commit/5a325fac9613dadeac280a9d08af617ad8c7e298) Import auth provider plugins
  - [`030e17ff4ec8`](https://github.com/openshift/velero/commit/030e17ff4ec8f8051fdefeffa6b8bdf42a744b8a) Add v1.12.1 changelog
  - [`43519bdf5027`](https://github.com/openshift/velero/commit/43519bdf5027f53201c1f56bd3363006d8deb1cb) Make Windows build skip BlockMode code.
  - [`80b42865ccaa`](https://github.com/openshift/velero/commit/80b42865ccaa59142746db7fd17b3a87098f9ccc) udmrepo use region specified in BSL when s3URL is empty
  - [`1556d2b7b983`](https://github.com/openshift/velero/commit/1556d2b7b9836f9cb99e48ed79fa984ee2a73b5c) Change v1.12.1 changelog
  - [`329bc8679ae4`](https://github.com/openshift/velero/commit/329bc8679ae400053c31bbef89cfe0adee94dfcd) Dockerfile.ubi/travis local files
  - [`059c27e57653`](https://github.com/openshift/velero/commit/059c27e57653c1210a401e928df1bda2c650ecc8) Add BZ + Publish automation to repo (#82)
  - [`b764920725c4`](https://github.com/openshift/velero/commit/b764920725c4a3fb199ad6123633e80229fd4b68) remove dependabot config from fork
  - [`6f7721fc2b00`](https://github.com/openshift/velero/commit/6f7721fc2b0045954ed4e5e47e9450a3b6d90dae) Create Makefile.prow
  - [`a8d1d39e49de`](https://github.com/openshift/velero/commit/a8d1d39e49dec17e642640f102b41e1f8f9c6c51) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`364ea115b738`](https://github.com/openshift/velero/commit/364ea115b738012565e4e7c9f5dac9154ae25146) build velero-helper binary for datamover pod
  - [`6093056fb301`](https://github.com/openshift/velero/commit/6093056fb3013899d62c8057eee23cdd3bed11ab) restore: Use warning when Create IsAlreadyExist and Get error
  - [`f0b258012ef0`](https://github.com/openshift/velero/commit/f0b258012ef0bf50394f54fe3172b4acbc5b0b32) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`a98e2d090580`](https://github.com/openshift/velero/commit/a98e2d0905808b7554417d091b57d1da6af0d935) use ubi9-latest to build
  - [`2d4e39466882`](https://github.com/openshift/velero/commit/2d4e394668829965d021773b0bb55d6a9aff0595) OADP-4225: add tzdata to Dockerfile.ubi
  - [`bf275bf3e8f4`](https://github.com/openshift/velero/commit/bf275bf3e8f41ae414d1977badae93e16fd7dfae) fix: CI (#316)
  - [`d414c5fb69c1`](https://github.com/openshift/velero/commit/d414c5fb69c16a2689573ef16730fc49a7b9e826) fix: ARM images (#332)
  - [`b3731e93f646`](https://github.com/openshift/velero/commit/b3731e93f64672fd9f533436ecc47053364d6c1f) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`89cb2eb07f08`](https://github.com/openshift/velero/commit/89cb2eb07f082e14f0578b83a998d6c0b05eede3) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`35e3116cf845`](https://github.com/openshift/velero/commit/35e3116cf84540a75f090f754b688322711b0476) Downstream only: Rework of Makefile and incusion of lint
  - [`f1508cfc9a8e`](https://github.com/openshift/velero/commit/f1508cfc9a8eb86632e78247b0ec2cfe54b073f0) Downstream only - fix lint error in downtream change (#343)
  - [`c517d0736fc3`](https://github.com/openshift/velero/commit/c517d0736fc3d732e988038226504fc68a289550) run oadp-operator e2e test from the velero repo (#353)
  - [`888650638f4d`](https://github.com/openshift/velero/commit/888650638f4dcc3c8b167767f90ce54525b7dfbe) DS Owners
  - [`0f1cc6eaa976`](https://github.com/openshift/velero/commit/0f1cc6eaa976b8dd9505a921bc860d8be5c16e26) updated controller-gen version
  - [`843d9ba8f0d3`](https://github.com/openshift/velero/commit/843d9ba8f0d3b097af1227020235c42f65831588) Include velero-restore-helper binary in velero image (#374)
  - [`54fccdbdf51b`](https://github.com/openshift/velero/commit/54fccdbdf51be2bc451f07bf25fa1cb386ebf380) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`281509f3173b`](https://github.com/openshift/velero/commit/281509f3173bcacfe6c4a70efb3b14281ddbf349) UPSTREAM: <drop>: Updating go modules
  - [`4ec06fb7b795`](https://github.com/openshift/velero/commit/4ec06fb7b79546c6a0f10ea56fdaa21897ab7af9) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`d7cb281b175e`](https://github.com/openshift/velero/commit/d7cb281b175e68f306501a60b415a091283cd6ee) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`e302c2cd485c`](https://github.com/openshift/velero/commit/e302c2cd485ceb20cf5e8cacf4d4d04e64d17e5d) UPSTREAM: <drop>: Updating go modules
  - [`5b1edd20114b`](https://github.com/openshift/velero/commit/5b1edd20114bf47545c9279f61af643d1e023602) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`85e07a34a221`](https://github.com/openshift/velero/commit/85e07a34a221e9c68fabcb38c3e20d8ef2b63984) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0d627af1e86a`](https://github.com/openshift/velero/commit/0d627af1e86a0767a2041b7ca0a7b83d299808c5) add konflux.Dockerfile to oadp-1.6
  - [`5bb46f1de876`](https://github.com/openshift/velero/commit/5bb46f1de8765b0780326095164c1f7c370d57fb) update velero version to 1.18.0
  - [`df890a099fe2`](https://github.com/openshift/velero/commit/df890a099fe2f99b3773d9009e2d044760bd0a00) UPSTREAM: <drop>: Updating go modules
  - [`f7c4fe29acd6`](https://github.com/openshift/velero/commit/f7c4fe29acd6fe33d32b863f1b9f34909bb56d87) UPSTREAM: <drop>: Updating go modules
  - [`9adc84ca6065`](https://github.com/openshift/velero/commit/9adc84ca6065e72b5b9ae5a6c3b39cbbd0a48d31) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`fde241fed4d7`](https://github.com/openshift/velero/commit/fde241fed4d7e1f24bed69290c79f1541cd69fac) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`f949e7eaf121`](https://github.com/openshift/velero/commit/f949e7eaf1210c354cbbe56c6a2a7d5197c19726) UPSTREAM: <drop>: Updating go modules
  - [`22fe9f39da21`](https://github.com/openshift/velero/commit/22fe9f39da215f2a3428b0be3006f29ab9adcdb1) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`922c12bc425f`](https://github.com/openshift/velero/commit/922c12bc425fb68ce5b0f527a42e472bd8752d32) Merge pull request #506 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`1193835217f1`](https://github.com/openshift/velero/commit/1193835217f1f35172cd0fed78d4fe0cf785e82c) Fix CSI snapshot rate limiter context deadline errors
  - [`8ef26317c1b0`](https://github.com/openshift/velero/commit/8ef26317c1b098321dc6bca0b557675fc2a2391f) Merge pull request #509 from PrasadJoshi12/fix-csi-rate-limiter-deadline
  - [`f05783aff94a`](https://github.com/openshift/velero/commit/f05783aff94ab4b8fcd70421034145b8e286e6d2) Fix backup performance regression with includedNamespaces ["*"]
  - [`af1b4409d3db`](https://github.com/openshift/velero/commit/af1b4409d3db7af73397cc4101708b2a87fa507d) Merge pull request #512 from shubham-pampattiwar/cherry-pick-wildcard-perf-fix-oadp-1.6
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.6): `35c7b5331189` → `6accd09859c7`
  - [`6e205d2a7dd7`](https://github.com/openshift/restic/commit/6e205d2a7dd7fa8cf9eb78faa66064d33b8b1d3c) CVE fixes from velero
  - [`8c4c3fbfe03e`](https://github.com/openshift/restic/commit/8c4c3fbfe03e831fe1e81bb8ec486aae94bfeabb) Merge pull request #42 from sseago/go-mod-cve
  - [`d786ac74151b`](https://github.com/openshift/restic/commit/d786ac74151b0918cd480a58c58e00af3e2dcfd4) fix CVE-2026-33186
  - [`6accd09859c7`](https://github.com/openshift/restic/commit/6accd09859c7bbb21309ff244750f43d3500ef05) Merge pull request #52 from openshift-cherrypick-robot/cherry-pick-51-to-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `20bfabbfc7a0` → `ca18637542e2`
  - [`228c7ea50f50`](https://github.com/migtools/kopia/commit/228c7ea50f500db950fbfddb6c885256d5469240) build(deps): bump github.com/mocktools/go-smtp-mock/v2 (#4647)
  - [`4af09ff2d6d0`](https://github.com/migtools/kopia/commit/4af09ff2d6d00cc88cdd7599851cfd72e8419695) feat(ui): upgraded htmlui to the latest version (#4648)
  - [`81539eee8f51`](https://github.com/migtools/kopia/commit/81539eee8f514ea2082e355e75aab75c6d9bb04e) chore(ci): include date-time in temp dir name used for tests (#4651)
  - [`e5e64e936e8c`](https://github.com/migtools/kopia/commit/e5e64e936e8ccdc98181ae7593a738ecfd765328) fix(cli): fix path printed by "kopia snapshot fix" commands (#4638)
  - [`206a5fb161d2`](https://github.com/migtools/kopia/commit/206a5fb161d28e6226747c359824c957b128d3b0) nit: continue in loop and reduce indentation (#4623)
  - [`e1d065aee1d7`](https://github.com/migtools/kopia/commit/e1d065aee1d7a6ba8ca50671c499303920b7aae5) refactor(general): misc cleanups (#4652)
  - [`cbc541b7b0d8`](https://github.com/migtools/kopia/commit/cbc541b7b0d8644243190f5c8fd21282c0209aff) feat(ui): upgraded htmlui to the latest version (#4654)
  - [`77de86576238`](https://github.com/migtools/kopia/commit/77de86576238b938c3d56960160b0cb6077e46cf) chore(ci): upgrade Go toolchain to 1.23.10 (#4656)
  - [`265cbd8c491a`](https://github.com/migtools/kopia/commit/265cbd8c491a9e4d5c5db92cc1e83dd50289bdb2) chore(ci): pin actions (#4657)
  - [`f44da2eec04d`](https://github.com/migtools/kopia/commit/f44da2eec04dc41d783b0892e6af40594d9ed9ba) build(deps): bump the common-golang-dependencies group with 7 updates (#4660)
  - [`19d92613a6bc`](https://github.com/migtools/kopia/commit/19d92613a6bcb8ef3596559ce74c63f7bd3bc03f) chore(general): typos (#4659)
  - [`b4aba48173ad`](https://github.com/migtools/kopia/commit/b4aba48173ad9a17b6b37a8e42f411080e5de26e) build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azidentity (#4662)
  - [`01335949d83a`](https://github.com/migtools/kopia/commit/01335949d83a033ed01b29e1dd019b4379d7fb0d) build(deps): bump github/codeql-action in the github-actions group (#4664)
  - [`735adfcf85ec`](https://github.com/migtools/kopia/commit/735adfcf85eca24eac50367f8e142930507c16b8) refactor(general): small misc. cleanups (#4666)
  - [`519d9d18eb92`](https://github.com/migtools/kopia/commit/519d9d18eb92ae746947c7c6bf86cbf96a66cf28) build(deps): bump the common-golang-dependencies group with 2 updates (#4671)
  - [`059c5159fe06`](https://github.com/migtools/kopia/commit/059c5159fe06ddd84adf04b83e5bb7a9b64a76f6) build(deps): bump github.com/hanwen/go-fuse/v2 from 2.7.2 to 2.8.0 (#4672)
  - [`42a81e09b0b4`](https://github.com/migtools/kopia/commit/42a81e09b0b4a42e945c0e9b050ce04fe7c2a5f8) chore(ci): upgrade to Go 1.24 (#4675)
  - [`3633c1ce80c8`](https://github.com/migtools/kopia/commit/3633c1ce80c81acd196932ea689db52ae8a13468) build(deps): bump the common-golang-dependencies group with 2 updates (#4676)
  - [`126395f292c1`](https://github.com/migtools/kopia/commit/126395f292c116d04e33a3ceb98322c9c3327161) refactor(general): migrate to `crypto/{hkdf,pbkdf2,sha3}` (#4678)
  - [`a86804b43737`](https://github.com/migtools/kopia/commit/a86804b43737cda5026d027b7d4982b0f4d57cb8) build(deps): bump github.com/prometheus/common (#4687)
  - [`1ead4a4ff813`](https://github.com/migtools/kopia/commit/1ead4a4ff8130ae667894e858bd35ce2dc141829) build(deps): bump github.com/chromedp/chromedp from 0.13.6 to 0.13.7 (#4688)
  - [`4256e87d567c`](https://github.com/migtools/kopia/commit/4256e87d567c286f64a7e8af1cbaf3337eb75089) fix(server): fix snapshot scheduling in the event of machine goes to sleep (#4682)
  - [`b2b051417faa`](https://github.com/migtools/kopia/commit/b2b051417faa18538df2cec2314c515bb5b4cb46) Add JSON output flag for snapshot verify (#4644)
  - [`ed304e6c1233`](https://github.com/migtools/kopia/commit/ed304e6c1233c94758310752e55bef9d7a1423d6) feat(snapshots): Add periodic JSON progress output to snapshot verify (#4645)
  - [`dd78dc61abbf`](https://github.com/migtools/kopia/commit/dd78dc61abbfe070cf3bb51e82df4b0c9438d1b8) fix(general): migrate remnant piece to crypto/hkdf (#4691)
  - [`a8fc80f47c98`](https://github.com/migtools/kopia/commit/a8fc80f47c9875076b1eaaa9ba0a2248a6b5c98d) feat(cli): add --disable-file-logging to suppress log file output (#4686)
  - [`53a2fb3bd865`](https://github.com/migtools/kopia/commit/53a2fb3bd865e018d1f1780033660baba1d118bc) build(deps): bump google.golang.org/api (#4698)
  - [`8c1be794e9f4`](https://github.com/migtools/kopia/commit/8c1be794e9f497d5e97ba02db1328bd1865230ee) build(deps): bump github.com/mocktools/go-smtp-mock/v2 (#4697)
  - [`b74460d02028`](https://github.com/migtools/kopia/commit/b74460d0202839d11eaf0bd2977427fae2fe51ac) build(deps): bump the telemetry-dependencies group with 4 updates (#4699)
  - [`627714f1f933`](https://github.com/migtools/kopia/commit/627714f1f93306a63f84dd5a1b55b3ee5bcc1e69) build(deps): bump dawidd6/action-homebrew-bump-formula from 4 to 5 (#4703)
  - [`098a9e405c01`](https://github.com/migtools/kopia/commit/098a9e405c01d2cd5b908b7a8d3cc6c201e18abe) build(deps): bump docker/setup-buildx-action in the docker group (#4702)
  - [`b87eac51b169`](https://github.com/migtools/kopia/commit/b87eac51b169c46b70e9009bd11c4cc485bc2897) build(deps): bump github/codeql-action in the github-actions group (#4701)
  - [`89d1bbc7437b`](https://github.com/migtools/kopia/commit/89d1bbc7437b19c7bca778b97bc704f56c5ed52a) chore(general): minor cleanups (#4704)
  - [`fc7a3c36b439`](https://github.com/migtools/kopia/commit/fc7a3c36b439feda1f813ca739d6d46ae35c3b03) fix(general): use snapshot end time as tie breaker for equal start time (#4705)
  - [`347adbfff155`](https://github.com/migtools/kopia/commit/347adbfff155a5cf285bfb8c1443dd6717b632d1) fix(general): add {peta,exa}byte prefixes (#4707)
  - [`f40fe882548c`](https://github.com/migtools/kopia/commit/f40fe882548ce30f61a3c82e626898feb665c7b1) feat(cli): human-readable sizes for kopia ls (#4696)
  - [`ae8d7c3ed408`](https://github.com/migtools/kopia/commit/ae8d7c3ed4086cdb4902f79c7099c65c35bbf2a4) refactor(general): use require to cleanup snapshot tests (#4708)
  - [`b6ad91dcd3e8`](https://github.com/migtools/kopia/commit/b6ad91dcd3e8de28346a55b3ad72dbe8c2024edf) refactor(general): rename variable to `humanReadable` for consistency (#4709)
  - [`4acd9f3c2d1d`](https://github.com/migtools/kopia/commit/4acd9f3c2d1d4ca46065c6b53e926ad56fa957c4) build(deps): bump google.golang.org/api (#4715)
  - [`a90d113050ab`](https://github.com/migtools/kopia/commit/a90d113050abd6fbb7d5c3bc4cddc099664dcfa7) fix(providers): add tags in azure.Options (#4716)
  - [`b460be1d19cd`](https://github.com/migtools/kopia/commit/b460be1d19cd0bfca15931dbe27ad815002fba12) build(deps): bump the common-golang-dependencies group with 9 updates (#4718)
  - [`61841a51cc8f`](https://github.com/migtools/kopia/commit/61841a51cc8fde7e106db9823e6ddd62afacd377) feat(general): check for clock skew on write session creation (#4719)
  - [`261911a37e16`](https://github.com/migtools/kopia/commit/261911a37e16bf877b6f2a1a6fa82dcab2d98d26) refactor(general): cleanup clock bounds check (#4720)
  - [`9c4503d55d16`](https://github.com/migtools/kopia/commit/9c4503d55d166b1091148126fc252b83ae2bc34d) refactor(providers): add omitempty JSON tags in azure.Options (#4721)
  - [`ddea6872e626`](https://github.com/migtools/kopia/commit/ddea6872e6260319d5ae61ba7c8fe6281911b9f6) fix(provider): add JSON field name tag to azure.Options.ClientCert (#4723)
  - [`35089a48949e`](https://github.com/migtools/kopia/commit/35089a48949e47e37874c4dd9377ed0b57a7437c) feat(restore): added support for deleting extra files in restore path (#4725)
  - [`692c1f465ba3`](https://github.com/migtools/kopia/commit/692c1f465ba32b277ab72b7beadaa6761d2a9c88) refactor(providers): rename `Options.ClientCertificate` for clarity (#4724)
  - [`3a38279bcd7a`](https://github.com/migtools/kopia/commit/3a38279bcd7ace79369fc657b4b5d968d4b5b2f2) fix(providers): Azure client cert env var (#4726)
  - [`3ae1c0e22564`](https://github.com/migtools/kopia/commit/3ae1c0e22564a017fb747a701b25827ef6b79245) feat(providers): Azure Federated Identity support (#4728)
  - [`0733cb4d2a73`](https://github.com/migtools/kopia/commit/0733cb4d2a731dbb92d927f66230694e014f4df2) fix(server): fixed scheduling bug (#4732)
  - [`5eaa13d15d00`](https://github.com/migtools/kopia/commit/5eaa13d15d001b324de335d9ae1f5c1a21c762a5) Add a new function to create the Azure backend storage with the provided client
  - [`3ea24d208777`](https://github.com/migtools/kopia/commit/3ea24d20877768ce90fb7e99ad3cd1390c135f8d) Merge pull request #27 from Lyndon-Li/v0.21.1-velero-patch
  - [`3f71e014bee9`](https://github.com/migtools/kopia/commit/3f71e014bee9d2f8cc7a573742ea1423a4742cb7) build(deps-dev): bump form-data from 4.0.2 to 4.0.4 in /app (#4735)
  - [`1843ebc5b644`](https://github.com/migtools/kopia/commit/1843ebc5b644a9d41ef439b70ad5cadfd8ee79b5) build(deps): bump github/codeql-action in the github-actions group (#4748)
  - [`4011555a3fdf`](https://github.com/migtools/kopia/commit/4011555a3fdf6aafe06267c57a056a009f668245) build(deps): bump the common-golang-dependencies group with 5 updates (#4745)
  - [`841b1fd08827`](https://github.com/migtools/kopia/commit/841b1fd088274a0b2608df7d8f4f1e7876ba6614) fix(snapshots): Append path separator to Shadow Copy root directory on Windows (#3891)
  - [`a07e70ea41fc`](https://github.com/migtools/kopia/commit/a07e70ea41fce06f30bfcb5cc75ae8d6300b7181) build(deps): bump github.com/prometheus/client_golang (#4751)
  - [`c149d933dba0`](https://github.com/migtools/kopia/commit/c149d933dba05587b4190cf0c105e60999d60d56) build(deps): bump the common-golang-dependencies group with 2 updates (#4749)
  - [`e13415438caa`](https://github.com/migtools/kopia/commit/e13415438caa212de7a01a01fdcf4d68c9a2cf01) build(deps): bump github.com/klauspost/reedsolomon from 1.12.4 to 1.12.5 (#4752)
  - [`4c85d32b22d6`](https://github.com/migtools/kopia/commit/4c85d32b22d6ad80d35319bc031e7534c95e7e35) build(deps): bump github.com/chromedp/chromedp from 0.13.7 to 0.14.0 (#4750)
  - [`3273e2f69ca9`](https://github.com/migtools/kopia/commit/3273e2f69ca94495a6231dbf1c085d36d5ccdbb7) build(deps-dev): bump tmp from 0.2.3 to 0.2.4 in /app (#4754)
  - [`77f2e5581f95`](https://github.com/migtools/kopia/commit/77f2e5581f95e416c1c3dc550d4fe25ef243275b) feat(ui): added locale to UIPreferences (#4741)
  - [`df4c9a7cc43b`](https://github.com/migtools/kopia/commit/df4c9a7cc43b9f2a537b13f6f7cd46f98d76f98f) build(deps): bump github.com/chromedp/chromedp from 0.14.0 to 0.14.1 (#4760)
  - [`011405cd2a08`](https://github.com/migtools/kopia/commit/011405cd2a08435be61c9bd4d2684f01501aa81e) build(deps): bump the common-golang-dependencies group with 9 updates (#4759)
  - [`e888fc7a1602`](https://github.com/migtools/kopia/commit/e888fc7a16024af75b77b7c1e143ed95652f3357) build(deps): bump the github-actions group with 2 updates (#4758)
  - [`a2c8376118da`](https://github.com/migtools/kopia/commit/a2c8376118da3b7180ee10f19d03a6a16d88bb5f) feat(ui): upgraded htmlui to the latest version (#4762)
  - [`27a6d6828dd1`](https://github.com/migtools/kopia/commit/27a6d6828dd1455eca525fe8fb186036ab49dd49) merge upstream/v0.21.1-velero-patch into oadp-dev
  - [`848859b500ac`](https://github.com/migtools/kopia/commit/848859b500acd95d6dfc0bdb97acdedeaac6dc29) Merge pull request #9 from oadp-rebasebot/oadp-dev
  - [`de85a5572d10`](https://github.com/migtools/kopia/commit/de85a5572d10d0cde9b471d6aea38f53abff6e10) docs(site): Add Windows winget installation (#4669)
  - [`70032f849803`](https://github.com/migtools/kopia/commit/70032f8498034fcd8ac1d3b16c11b4c68d71eced) refactor(cli): remove deprecated no-op flags (#4764)
  - [`6142059575b0`](https://github.com/migtools/kopia/commit/6142059575b0661b32801c4e5f7de3d3447e21ee) refactor(cli): reword message for dangerous commands (#4765)
  - [`194acc15e57c`](https://github.com/migtools/kopia/commit/194acc15e57c3340d023bd26a125b169e79a6763) refactor(cli): deprecate dangerous repo repair sub-command (#4766)
  - [`c7678a24cd09`](https://github.com/migtools/kopia/commit/c7678a24cd0903192e6487957448085fde6fa67a) fix(cli): additional safeguard dangerous commands (#4767)
  - [`f9fcf2b34474`](https://github.com/migtools/kopia/commit/f9fcf2b3447414473616cf067c965116c5c95bf3) build(deps): bump google.golang.org/api (#4770)
  - [`9a42e9b8a5d2`](https://github.com/migtools/kopia/commit/9a42e9b8a5d25ab230e1dc0060167dd90851366a) refactor(general): miscellaneous cleanups (#4774)
  - [`c2f5c65199b3`](https://github.com/migtools/kopia/commit/c2f5c65199b3476ba678b1bcb9e406f38951c3bb) refactor(general): cleanup VSS trailer handling (#4776)
  - [`998f061c0a78`](https://github.com/migtools/kopia/commit/998f061c0a780f0f6ccb7d6aec057ad5d44f6bbc) build(deps): bump brace-expansion in /app (#4771)
  - [`3c148b4394d0`](https://github.com/migtools/kopia/commit/3c148b4394d0b5510588d73bfe9d75953a6ff529) feat(storage): add user-agent string in Azure storage provider (#4777)
  - [`9becb25483ed`](https://github.com/migtools/kopia/commit/9becb25483ed7dd97dcf73f46588f51134886b4a) test(providers): fix azure.TestUserAgent (#4780)
  - [`1f5a923aa88a`](https://github.com/migtools/kopia/commit/1f5a923aa88af7b3e1d12b18559f7873b9612e58) test(providers): make `azure.TestUserAgent` more robust (#4781)
  - [`ed3825e98f9e`](https://github.com/migtools/kopia/commit/ed3825e98f9e3783b0e0825ed84658c9cbfc2f25) build(deps): bump github.com/stretchr/testify from 1.10.0 to 1.11.0 (#4786)
  - [`04e9a6b02b5f`](https://github.com/migtools/kopia/commit/04e9a6b02b5f29e61324efe1cf6cd60b614016b2) build(deps): bump github.com/stretchr/testify from 1.11.0 to 1.11.1 (#4795)
  - [`dbbc2501c7cd`](https://github.com/migtools/kopia/commit/dbbc2501c7cd251faae91347072261018da00edd) build(deps): bump github.com/coreos/go-systemd/v22 from 22.5.0 to 22.6.0 (#4785)
  - [`20673ebf2538`](https://github.com/migtools/kopia/commit/20673ebf2538d4dd550e9874298f01580d7fd9e2) build(deps): bump the telemetry-dependencies group with 4 updates (#4796)
  - [`2ec61352b323`](https://github.com/migtools/kopia/commit/2ec61352b32380f42af25273378628275d1458a3) build(deps): bump codecov/codecov-action from 5.4.3 to 5.5.0 (#4794)
  - [`15f76e07a691`](https://github.com/migtools/kopia/commit/15f76e07a6918b6f9dd54ffc9f7be715779dd3e9) build(deps): bump the github-actions group with 3 updates (#4793)
  - [`24af54e55efc`](https://github.com/migtools/kopia/commit/24af54e55efc60c1051c954cfd4a112f33b0d59b) refactor(cil): rename flag to --dangerous-commands (#4773)
  - [`9de51b5e8287`](https://github.com/migtools/kopia/commit/9de51b5e8287a65f2449851d7fceb688ce8a38c8) build(deps): bump the common-golang-dependencies group across 1 directory with 10 updates (#4805)
  - [`d487b89c3c97`](https://github.com/migtools/kopia/commit/d487b89c3c97025becdcf6a3179fd67365b91637) build(deps): bump the telemetry-dependencies group with 2 updates (#4802)
  - [`f5c688a60f49`](https://github.com/migtools/kopia/commit/f5c688a60f492c47cce547678843178b0ccedd75) build(deps): bump github.com/studio-b12/gowebdav from 0.10.0 to 0.11.0 (#4804)
  - [`be44e7c98a7f`](https://github.com/migtools/kopia/commit/be44e7c98a7f2008c1b9814e9cda3bad754d4f0c) chore(ci): upgrade Go toolchain to 1.24.7 (#4807)
  - [`c13d8f939800`](https://github.com/migtools/kopia/commit/c13d8f939800968e40ea2ff4cdff585e85333a9e) build(deps-dev): bump electron from 36.3.2 to 36.8.1 in /app (#4800)
  - [`4ccfe53f0151`](https://github.com/migtools/kopia/commit/4ccfe53f0151db42a6590070fbfcd99feb7cdcfd) build(deps): bump github.com/hashicorp/cronexpr from 1.1.2 to 1.1.3 (#4803)
  - [`24d959d0cd38`](https://github.com/migtools/kopia/commit/24d959d0cd38ff8a0c860b0405f4e1bee4aa6757) build(deps): bump codecov/codecov-action from 5.5.0 to 5.5.1 (#4811)
  - [`9460091bb977`](https://github.com/migtools/kopia/commit/9460091bb97751b955acdd9546fd5a69c0217c35) build(deps): bump the common-golang-dependencies group with 2 updates (#4809)
  - [`238d5657f5bf`](https://github.com/migtools/kopia/commit/238d5657f5bf15308de42f978965838ff8105c03) feat(ui): upgraded htmlui to the latest version (#4806)
  - [`99705cc1c383`](https://github.com/migtools/kopia/commit/99705cc1c38334e7008bfd108ef3e676bc8b9995) build(deps): bump the github-actions group with 3 updates (#4810)
  - [`ec563097a137`](https://github.com/migtools/kopia/commit/ec563097a1375356ba330d33b230cb600186b043) chore(ci): cleanup parameters for `actions/setup-go` (#4813)
  - [`7f6ab935a0fb`](https://github.com/migtools/kopia/commit/7f6ab935a0fbf152ed5dd1fab95466f56fe56add) build(deps): bump google.golang.org/grpc (#4814)
  - [`afe9c45109d2`](https://github.com/migtools/kopia/commit/afe9c45109d28fe3d02abaafd156658235085c71) refactor(general): use testify in `content_formatter_test.go` (#4775)
  - [`9c5fe07ac163`](https://github.com/migtools/kopia/commit/9c5fe07ac16315c2e6a0ccf7471e189b25ef73a9) build(deps): bump the common-golang-dependencies group with 2 updates (#4823)
  - [`b418315245ba`](https://github.com/migtools/kopia/commit/b418315245ba2627bf2dc75d8629c5fcc7185b31) feat(ui): upgraded htmlui to the latest version (#4824)
  - [`516029719db5`](https://github.com/migtools/kopia/commit/516029719db5866125c972cb3d0a7f13aceffe0c) fix(docs): correct terminology (#4829)
  - [`fb7ecee53482`](https://github.com/migtools/kopia/commit/fb7ecee534828c753c3fb3da2f853508f1ff1fc0) refactor(general): move `content verify` functionality to the `content` package (#4827)
  - [`b22e97b38ce5`](https://github.com/migtools/kopia/commit/b22e97b38ce599735e083caa5e9a18d3b5e6d375) remove overriding repository format via env variable (#4826)
  - [`490fa4b5b34f`](https://github.com/migtools/kopia/commit/490fa4b5b34fcfe4f7018ab9a0994f811eda9889) feat(cli): extend stats for content verification (#4830)
  - [`1feeb00f06ff`](https://github.com/migtools/kopia/commit/1feeb00f06ff099608fbe19059068636f43d49b7) build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azidentity (#4833)
  - [`aaae7e800464`](https://github.com/migtools/kopia/commit/aaae7e8004647c5d7383873cfe31227cb0adbe96) fix(cli): enable quick maintenance by default on repo creation (#4840)
  - [`3f03531303df`](https://github.com/migtools/kopia/commit/3f03531303df2bb954dc9dcc25a43e12ea2860d3) feat(general): content-to-pack consistency checks in maintenance (#4832)
  - [`a96be32959ff`](https://github.com/migtools/kopia/commit/a96be32959ff1ac4157b3c80c19337a6b5c4d3c5) test(general): stop background workers when test fails (#4841)
  - [`6e5c8ef4e7ba`](https://github.com/migtools/kopia/commit/6e5c8ef4e7ba5452fcfa8f91736f4046f51c94c1) chore(general): minor cleanups (#4842)
  - [`739653f57b25`](https://github.com/migtools/kopia/commit/739653f57b250f3568d056b9bbb617499fa65124) chore(general): set packID when creating the map entry (#4843)
  - [`e1e0423b8a56`](https://github.com/migtools/kopia/commit/e1e0423b8a567c2a36f9248c474c77df5cca2f84) refactor(general): increase number of retained maintenance run info (#4846)
  - [`0f7253eb66fb`](https://github.com/migtools/kopia/commit/0f7253eb66fb3f12afc90bb0b3969575a08a1950) feat(general): rewrote content logs to always be JSON-based and reorganized log structure (#4822)
  - [`a0a4a7ba180e`](https://github.com/migtools/kopia/commit/a0a4a7ba180e9c12fd11e7f75c61e9ac40d3fe9f) refactor(cli): ensure auto-maintenance errors are propagated (#4851)
  - [`6650223291f1`](https://github.com/migtools/kopia/commit/6650223291f18f982e6c1292d4b872d2c0ecb2a0) refactor(general): cleanup observabilityFlags (#4852)
  - [`60dfb4f01c50`](https://github.com/migtools/kopia/commit/60dfb4f01c50e85eb6622b2feb0d38e517cab362) build(deps): bump the common-golang-dependencies group with 2 updates (#4855)
  - [`3853ecf81f0e`](https://github.com/migtools/kopia/commit/3853ecf81f0eda550e31cd4a1cea59f1f2c2df00) chore(general): remove unused pproflogging package (#4850)
  - [`d5878a8b8776`](https://github.com/migtools/kopia/commit/d5878a8b87760d5e48b40a1ceb49817b1198deb5) build(deps): bump ossf/scorecard-action from 2.4.2 to 2.4.3 (#4858)
  - [`36508f94be9f`](https://github.com/migtools/kopia/commit/36508f94be9f8fab02b252175d3051d4cc458824) test(general): fix endurance test failures (#4859)
  - [`c6115fa4dd1c`](https://github.com/migtools/kopia/commit/c6115fa4dd1c739f168d263c95091667cf519dc9) test(general): expand triggers for endurance tests (#4860)
  - [`0765bcaa9580`](https://github.com/migtools/kopia/commit/0765bcaa9580adf18e4ac6ade43560f68be505fd) chore(ci): run endurance test every 6 hours (#4861)
  - [`89cd4e547d61`](https://github.com/migtools/kopia/commit/89cd4e547d615f3e1eaf031a430e9dcfed14fb05) build(deps): bump the github-actions group with 2 updates (#4857)
  - [`d8c87a356431`](https://github.com/migtools/kopia/commit/d8c87a356431734a637c4675396dac1509616b81) build(deps): bump the common-golang-dependencies group with 3 updates (#4869)
  - [`8b0dca07a52c`](https://github.com/migtools/kopia/commit/8b0dca07a52cbd37dce025ea02acf22030415669) build(deps): upgrade Go to 1.24.8 (#4870)
  - [`ebaf88b93705`](https://github.com/migtools/kopia/commit/ebaf88b93705089e5ab024956d354586a848a5ea) build(deps): bump the common-golang-dependencies group with 3 updates (#4872)
  - [`7c5e320c5fa8`](https://github.com/migtools/kopia/commit/7c5e320c5fa849fd0dd419d23cdb8f30ded4083b) build(deps): bump github.com/prometheus/common (#4873)
  - [`9d65629d6a74`](https://github.com/migtools/kopia/commit/9d65629d6a74683c91866999c586ddf4e98fabca) build(deps): bump github.com/chromedp/chromedp from 0.14.1 to 0.14.2 (#4874)
  - [`52f1b4727cce`](https://github.com/migtools/kopia/commit/52f1b4727cce4130fa8cf6a521fe69a2dca8e6e1) build(deps): bump the common-golang-dependencies group with 7 updates (#4880)
  - [`2070cd73fdfc`](https://github.com/migtools/kopia/commit/2070cd73fdfc6fc613dd915c8970d91810f3e974) build(deps): bump github.com/gofrs/flock from 0.12.1 to 0.13.0 (#4881)
  - [`8465e456935f`](https://github.com/migtools/kopia/commit/8465e456935fdb768042dc104fcbc02503d214e9) deps(go): upgrade Go to 1.24.9 (#4883)
  - [`3563fdd7fdc9`](https://github.com/migtools/kopia/commit/3563fdd7fdc974a6ee98ca96e858cd18e48f96ba) fix(cli): make --progress flag visible and use it in sync-to command (#3542) (#4877)
  - [`baf41ba46ebe`](https://github.com/migtools/kopia/commit/baf41ba46ebed7f4c20a5d4877de08f27b3a0a25) build(deps): bump github.com/klauspost/compress from 1.18.0 to 1.18.1 (#4893)
  - [`0613478f613e`](https://github.com/migtools/kopia/commit/0613478f613ec55a90cfd0ef50544a16567da2e8) build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/storage/azblob (#4892)
  - [`657db9706bc1`](https://github.com/migtools/kopia/commit/657db9706bc1111859bd3d7831ed6c1f44917eed) feat(general): interfaces and structures for maintenance stats (#4890)
  - [`b6da922e3af1`](https://github.com/migtools/kopia/commit/b6da922e3af1d3d421782a0fe1432040dba1330a) fix(general): address linter warnings (#4897)
  - [`11765d696c75`](https://github.com/migtools/kopia/commit/11765d696c75dccb2baefe6fcd4bef531cc6e2ff) feat(general): reduce number of open file descriptors for indexes on Unix (#4866)
  - [`af62386ecd8c`](https://github.com/migtools/kopia/commit/af62386ecd8cbafb60516cb75a8115f4bd29ddc6) chore(general): modernize min/max (#4898)
  - [`4683d37874f5`](https://github.com/migtools/kopia/commit/4683d37874f5fc36d43d214d67c013837dcca79a) feat(ui): upgraded htmlui to the latest version (#4899)
  - [`6472bf386d87`](https://github.com/migtools/kopia/commit/6472bf386d879660cea4a40456e92afcf9ef0cec) feat(ui): upgraded htmlui to the latest version (#4902)
  - [`995e7fd89371`](https://github.com/migtools/kopia/commit/995e7fd8937107892755dd0a6abf86eb825e1dac) refactor(general): modernize (#4903)
  - [`c5cd3c5651c9`](https://github.com/migtools/kopia/commit/c5cd3c5651c92d32042a91733df0dca4092c8c73) refactor(general): modernize bloop (#4904)
  - [`4cbd7026a64b`](https://github.com/migtools/kopia/commit/4cbd7026a64b6ed00038aa9744997b1c001aff36) refactor(general): leverage maps.Clone (#4905)
  - [`bab11c181dc8`](https://github.com/migtools/kopia/commit/bab11c181dc843753088ddc124ceffcbfc1bf5d3) nit: remove unused constant (#4906)
  - [`5bc467e2ca67`](https://github.com/migtools/kopia/commit/5bc467e2ca67c47ecd80b7e7bc7c22fb4f203eed) refactor(general): `omitzero` JSON tag (#4907)
  - [`d8519ab9fa86`](https://github.com/migtools/kopia/commit/d8519ab9fa8688caa00f9fc59fb568ca68b1ffbe) refactor(test): run cases as sub-tests (#4912)
  - [`22f091964471`](https://github.com/migtools/kopia/commit/22f0919644710923f78f5c369469e482cbbcc342) refactor(general): simplify construction of error messages (#4913)
  - [`e3e4e09bc83b`](https://github.com/migtools/kopia/commit/e3e4e09bc83b63483e36a33af0f95f99d6a4a451) feat(general): add stats to maintenance run - CleanupMarkers (#4900)
  - [`25b1492d6578`](https://github.com/migtools/kopia/commit/25b1492d6578dfe2c7a64c0ab973323181b5c076) fix(general): field and variable names (#4911)
  - [`727fea08016f`](https://github.com/migtools/kopia/commit/727fea08016f43ef08c2977c28471360ac6a5325) feat(general): add maintenance phase stats - CleanupSupersededIndexes (#4916)
  - [`c3dc18f7e56d`](https://github.com/migtools/kopia/commit/c3dc18f7e56dbb1ce1a18a11eb1ef85e7c85e828) fix typo (#4920)
  - [`6743bfb8c7be`](https://github.com/migtools/kopia/commit/6743bfb8c7be0a82770b1920b9832f26ad539bce) build(deps): bump github.com/pkg/sftp from 1.13.9 to 1.13.10 (#4921)
  - [`20aae8b60012`](https://github.com/migtools/kopia/commit/20aae8b60012b277a65d1bb5c1fda2ba6107e101) build(deps): bump github.com/hanwen/go-fuse/v2 from 2.8.0 to 2.9.0 (#4922)
  - [`47a43c7ce6d9`](https://github.com/migtools/kopia/commit/47a43c7ce6d94ef5091530683d3d67c77c8e3fe6) build(deps): bump google.golang.org/api (#4923)
  - [`930793c75498`](https://github.com/migtools/kopia/commit/930793c754987a4a7c62dd928236d2152176aa97) feat(general) maintenance stats for generate range checkpoint (#4924)
  - [`736ee451b9f8`](https://github.com/migtools/kopia/commit/736ee451b9f89a58ae3f26e9f61ab171c143288c) refactor(general): rename GenerateRangeCheckpointStats fields (#4925)
  - [`2b2efeb0317a`](https://github.com/migtools/kopia/commit/2b2efeb0317a924151223d930649cee693380255) refactor(general): fix return value order to match return names (#4926)
  - [`5ca49e8eb49a`](https://github.com/migtools/kopia/commit/5ca49e8eb49ae54e8f503a0103fd091a56c751d4) refactor(general): lastSettledEpochNumber() helper (#4927)
  - [`356930b1a991`](https://github.com/migtools/kopia/commit/356930b1a9914f50a64c5c6a2699a09fdb135f22) refactor(general): simplify function and generics signatures (#4930)
  - [`9cdba57783e6`](https://github.com/migtools/kopia/commit/9cdba57783e6a5b127259c1cf45ff00fc8db6411) chore(ci): add linter config for `gofumpt` (#4929)
  - [`4150cf933b8c`](https://github.com/migtools/kopia/commit/4150cf933b8c7372ae1294d04f0c3d6f4dd7e36b) refactor(general): index.maxContentLengths (#4932)
  - [`a51c71004cc7`](https://github.com/migtools/kopia/commit/a51c71004cc7a1962b63fa3f2c71ee087d54677c) chore(ci): add copilot instructions (#4933)
  - [`020092d973d6`](https://github.com/migtools/kopia/commit/020092d973d670bcc0b03bb39adcb211955f5df4) refactor(general): improve randRead helper (#4934)
  - [`eacee60d1933`](https://github.com/migtools/kopia/commit/eacee60d1933ff09562e46c3f4dddb0981ec942f) chore(ci): update copilot instructions for reviews (#4935)
  - [`763e88d177d2`](https://github.com/migtools/kopia/commit/763e88d177d2ce872cc95c62a2bf08827b346181) refactor(general): buildinfo helpers (#4936)
  - [`934529038d6e`](https://github.com/migtools/kopia/commit/934529038d6e26d8a978e5f91f49764760cfde95) refactor(general): diskCommitedContentIndexCache (#4939)
  - [`ed7ef85a2d80`](https://github.com/migtools/kopia/commit/ed7ef85a2d800ca26cb0c4185717bc49a5fd8d63) feat(general): add stats to maintenance run - AdvanceEpoch (#4937)
  - [`069018adca88`](https://github.com/migtools/kopia/commit/069018adca8850843f392548e0058c0f73025a0c) refactor(general): use explicit return values (#4940)
  - [`b130e77e3bb2`](https://github.com/migtools/kopia/commit/b130e77e3bb277da86a28922d43cb09f6265bbdf) build(deps): bump the github-actions group with 5 updates (#4945)
  - [`29ee7b18ea30`](https://github.com/migtools/kopia/commit/29ee7b18ea300e1adef005738813684050c721d3) compact single epoch stats (#4941)
  - [`952058a74443`](https://github.com/migtools/kopia/commit/952058a74443fee06911bb46b3c82439bb37811f) refactor(general): fix field names in CompactSingleEpochStats (#4947)
  - [`99738c8f4f21`](https://github.com/migtools/kopia/commit/99738c8f4f211c49038b4278e9398f13bfb91e97) build(deps): bump the common-golang-dependencies group with 2 updates (#4950)
  - [`4ab8ecc34174`](https://github.com/migtools/kopia/commit/4ab8ecc341745b26ace7ccd0b9d72ccade67c134) build(deps): bump github.com/prometheus/common (#4951)
  - [`83bd4d45dad6`](https://github.com/migtools/kopia/commit/83bd4d45dad6c932dbb80bd230f31a7f0075a865) feat(general): maintenance stats for drop deleted contents and compact indexes (#4948)
  - [`f1ad16529444`](https://github.com/migtools/kopia/commit/f1ad165294441077c127f750905f549fdefcdecb) feat(ui): upgraded htmlui to the latest version (#4954)
  - [`db48fad95edc`](https://github.com/migtools/kopia/commit/db48fad95edcc9592f4c9ad6a1887c2839008b00) feat(general): maintenance stats for delete unreferenced packs phase (#4955)
  - [`f400ec603776`](https://github.com/migtools/kopia/commit/f400ec6037760d8b66ba3b3e48cc20636513c846) deps(build): upgrade Go to 1.24.10 (#4957)
  - [`af38dfc69d02`](https://github.com/migtools/kopia/commit/af38dfc69d02241118bf7473252ca76c842cddde) feat(general) maintenance stats for blob retention extension (#4956)
  - [`16b88cb3056a`](https://github.com/migtools/kopia/commit/16b88cb3056ab7455ebdcdefa0af7d1450de3c46) refactor(general): fix field names in ExtendBlobRetentionStats (#4958)
  - [`c7ea2c6e09ca`](https://github.com/migtools/kopia/commit/c7ea2c6e09ca52f6a49f3fb535e7be608445e47c) refactor(general): consistent use "pack" where possible (#4952)
  - [`3446837bedfd`](https://github.com/migtools/kopia/commit/3446837bedfd93daa0018eb4defc9f5abd2cf078) feat(general): maintenance stats for clean up logs phase (#4959)
  - [`1961ed4dc3a0`](https://github.com/migtools/kopia/commit/1961ed4dc3a0db7cb4429fe66d556e75a126d370) refactor(general): `extendBlobRetentionTime` (#4960)
  - [`3b7f193c2918`](https://github.com/migtools/kopia/commit/3b7f193c29184dc4d25689655fb3d74a39a47511) feature(general): maintenance stats for rewrite contents phase (#4961)
  - [`b0f99ccb7f1a`](https://github.com/migtools/kopia/commit/b0f99ccb7f1a4a9ffadefa3668cdf6ec00568cd3) refactor(general): remove dry run option for blob retention ext (#4962)
  - [`499aec5e66d8`](https://github.com/migtools/kopia/commit/499aec5e66d87abbda2be98bb1a9692e980842f6) refactor(general): leverage `stats.CountSum` in maintenance stats (#4963)
  - [`36608d28a553`](https://github.com/migtools/kopia/commit/36608d28a553aff71792e57f9355b7bf1f2e425e) build(deps): bump the common-golang-dependencies group with 7 updates (#4970)
  - [`7114e991c6a3`](https://github.com/migtools/kopia/commit/7114e991c6a3b59294a60ece8e0ab073b9d490e3) feat(general): add stats to maintenance run - SnapshotGC (#4964)
  - [`557940c5241f`](https://github.com/migtools/kopia/commit/557940c5241f0ebdf0e50bf883f040fad15c2612) chore(ci): upgrade to golangci-lint v2.5.0 (#4931)
  - [`9931d1d03c68`](https://github.com/migtools/kopia/commit/9931d1d03c68ab0c43ebfbe57065b81ccc5a09f4) fix(test): use safer t.Setenv (#4974)
  - [`19af93f2b1b3`](https://github.com/migtools/kopia/commit/19af93f2b1b3a325f6c9221f1bcba2baa2c28cd9) refactor(ci): enable wsl_v5:return linter (#4975)
  - [`657fda216adc`](https://github.com/migtools/kopia/commit/657fda216adc67b1da98e488bf5938a9dd97b065) chore(ci): upgrade to golangci-lint 2.6.1 (#4973)
  - [`9c1aec59e483`](https://github.com/migtools/kopia/commit/9c1aec59e483ecbcbc71f4a6c7426fdcfdbb31f0) docs(site): fix CLI command docs (#4979)
  - [`c32775f8f277`](https://github.com/migtools/kopia/commit/c32775f8f277d4436efd4962fcbe2bc4b15c4071) chore(ci): require Go 1.24 to build site (#4980)
  - [`033b4b1d5ed8`](https://github.com/migtools/kopia/commit/033b4b1d5ed88a353b0594c12a46807197fef728) refactor(general): omitzero JSON tag in policy structs (#4910)
  - [`06845c750b33`](https://github.com/migtools/kopia/commit/06845c750b3377c71bb2b652c86f699f961957c9) chore(ci): enable modernize:omitzero linter setting (#4981)
  - [`157c80e5e749`](https://github.com/migtools/kopia/commit/157c80e5e7491c27e4469a3ce190fe6c20f728ab) feat(snapshots): Flush after restoring each file (#4825)
  - [`80eda18f996d`](https://github.com/migtools/kopia/commit/80eda18f996d1ea6716dcc8753ae10c604fec83f) chore(ci): enable wsl_v5:err linter (#4928)
  - [`bb20d9e11a23`](https://github.com/migtools/kopia/commit/bb20d9e11a23488cd44d9630243990098d484a26) chore(ci): enable `wsl_v5:{assign,expr}` linter settings (#4982)
  - [`b7f811cfc932`](https://github.com/migtools/kopia/commit/b7f811cfc93217c1f9612b3f702e11d78b557039) chore(ci): build kopia with `-trimpath` (#4983)
  - [`c3c971a785d5`](https://github.com/migtools/kopia/commit/c3c971a785d58768fd96d5031908e480e743de1b) feat(general): fix display errors for maintenance stats (#4984)
  - [`c60ebebb17ac`](https://github.com/migtools/kopia/commit/c60ebebb17ac4656df51cbe4f442ed8b990b43ec) chore(ci): make socket activation test more robust (#4985)
  - [`0875010b1ee9`](https://github.com/migtools/kopia/commit/0875010b1ee9b6b712a64572aca4fcf99876a476) chore(general): fix typos (#4986)
  - [`3619aacb4638`](https://github.com/migtools/kopia/commit/3619aacb46383a7f8054df3fd21995e59c7745c8) chore(ci): remove `GOEXPERIMENT=coverageredesign`  (#4988)
  - [`6f1cb9251895`](https://github.com/migtools/kopia/commit/6f1cb925189526331674e218c2c0972c9cb635e0) build(deps): bump js-yaml from 4.1.0 to 4.1.1 in /app (#4991)
  - [`56061316b959`](https://github.com/migtools/kopia/commit/56061316b95906dc41fc1e909ce3ce3178380fe0) feat(ui): upgraded htmlui to the latest version (#4992)
  - [`db4b89bc3db1`](https://github.com/migtools/kopia/commit/db4b89bc3db1de195cdb4ba935bcbc988b50a51a) fix(cli): potential overflow in integer conversion (#4993)
  - [`f1127b228edb`](https://github.com/migtools/kopia/commit/f1127b228edb6328fd2b2d217e15eae73f824081) chore(general): check bounds for memory allocation (#4995)
  - [`0b0e75f75f8a`](https://github.com/migtools/kopia/commit/0b0e75f75f8a79a8c803dde0c8163189bae9c568) chore(general): check for nil before de-refencing field (#4996)
  - [`070c15b88810`](https://github.com/migtools/kopia/commit/070c15b88810dbc690f101dac68c1bace55749de) chore(general): avoid wrapping always-nil error (#4997)
  - [`70f8d678d02e`](https://github.com/migtools/kopia/commit/70f8d678d02e7d87d14bc0a7d80628edf277e218) fix(general): handle errors closing writable descriptors (#4998)
  - [`1aaf433cdc12`](https://github.com/migtools/kopia/commit/1aaf433cdc121e499ffad2f278ef7b373c07c2f1) build(deps): use stdlib `context` package (#5001)
  - [`7db061ee71d1`](https://github.com/migtools/kopia/commit/7db061ee71d13cd2404b0968abfaa3b527db45c1) build(deps): Go 1.25 (#4987)
  - [`7581c443b07a`](https://github.com/migtools/kopia/commit/7581c443b07ab43a1f044c4a00bac9799ada752b) build(deps): bump the common-golang-dependencies group across 1 directory with 8 updates (#5000)
  - [`67ba03ac4639`](https://github.com/migtools/kopia/commit/67ba03ac46391c3455ae120e1d8955ca6e207acb) fix(general): prevent writing outside of installation target directory (#5003)
  - [`3b2f44f3f1f6`](https://github.com/migtools/kopia/commit/3b2f44f3f1f61c3232b81f4fa3698242000510e2) refactor(general): leverage testing.T.Context in testlogging (#5008)
  - [`7586b21b1f57`](https://github.com/migtools/kopia/commit/7586b21b1f578bb171c0134affa9b90227d341b6) chore(general): use contexts in tests (#5009)
  - [`297673b4c42b`](https://github.com/migtools/kopia/commit/297673b4c42b99d0a559b5efb2e561bcd9611bc9) chore(ci): cleanup `TestKopiaRunner` (#5010)
  - [`e42fb02d1e39`](https://github.com/migtools/kopia/commit/e42fb02d1e390b9287ddc223102b00e413a0dca4) feat(ui): upgraded htmlui to the latest version (#5011)
  - [`7b64425ab1f6`](https://github.com/migtools/kopia/commit/7b64425ab1f663d2e683222a7459f3216c45dbdf) chore(ci): pass context in helpers for running docker (#5012)
  - [`3d4cd24117b0`](https://github.com/migtools/kopia/commit/3d4cd24117b0e8ea04555762c3c43323088de046) refactor(general): make `purpose` a `string` parameter (#5015)
  - [`c048f656d70f`](https://github.com/migtools/kopia/commit/c048f656d70f0c82d17d4d236a76495263356d6f) build(deps): bump golang.org/x/crypto from 0.44.0 to 0.45.0 (#5017)
  - [`ea1bdb154181`](https://github.com/migtools/kopia/commit/ea1bdb1541812262b2af6dc841102cb174c4a845) chore(ci): enable noctx linter (#4972)
  - [`b723b8e9e4c9`](https://github.com/migtools/kopia/commit/b723b8e9e4c92e3f19429598261ed4040412c566) fix(app): serialize empty `Manifest.Stats` field (#5029)
  - [`366af4d18f06`](https://github.com/migtools/kopia/commit/366af4d18f06cdc186839ab768036e20047077aa) build(deps): bump github.com/prometheus/common (#5032)
  - [`d36f64f0b3fe`](https://github.com/migtools/kopia/commit/d36f64f0b3fed81344e05027faf998314d31ffdc) build(deps): bump go.uber.org/zap from 1.27.0 to 1.27.1 (#5033)
  - [`4937b661f62d`](https://github.com/migtools/kopia/commit/4937b661f62d736e551a1615dd2ac928cbaaf7cf) feat(ui): upgraded htmlui to the latest version (#5034)
  - [`4526f031bf19`](https://github.com/migtools/kopia/commit/4526f031bf196c91cd874f5b5cf658ed434e7279) fix(ui): revert omitzero changes (#5035)
  - [`b9e5279d766b`](https://github.com/migtools/kopia/commit/b9e5279d766be353dcd9307206a3eebb3d299966) chore(ci): make PR title options consistent with chlog (#5036)
  - [`e1e1e0d80763`](https://github.com/migtools/kopia/commit/e1e1e0d80763a8266e11bf712e854a13281e31fc) fix(providers): allow S3 versioned tests cleanup to succeed (#5038)
  - [`e456f78fa2d1`](https://github.com/migtools/kopia/commit/e456f78fa2d15b102988eee1025a2451eeaa3ebf) fix(providers): execute rclone with non-cancelling context (#5040)
  - [`39fb62970fb8`](https://github.com/migtools/kopia/commit/39fb62970fb8026ea65f851b278437a3deb11bab) refactor(cli): refactor diagnosis flags (#5026)
  - [`c8c461559568`](https://github.com/migtools/kopia/commit/c8c461559568e5781471d96222864cac1c3f9d4f) feat(snapshots): localfs support for passing options (#5044)
  - [`d81ac7bb7f99`](https://github.com/migtools/kopia/commit/d81ac7bb7f9993e2fbcedeca498bc83d633abeac) chore(ci): remove ineffective omitempty tags (#5037)
  - [`fc34f3a359da`](https://github.com/migtools/kopia/commit/fc34f3a359da4fe94912fb1ea806d7b5417187ae) build(deps): bump github.com/klauspost/compress from 1.18.1 to 1.18.2 (#5052)
  - [`79445da5cb7b`](https://github.com/migtools/kopia/commit/79445da5cb7b9639c8f0977513aa20f700ba80d6) build(deps): bump the github-actions group with 4 updates (#5053)
  - [`0f8d3abbba29`](https://github.com/migtools/kopia/commit/0f8d3abbba297824bd0dee37e035b99c23210adc) build(deps): bump github.com/klauspost/reedsolomon from 1.12.5 to 1.12.6 (#5051)
  - [`154bf5689922`](https://github.com/migtools/kopia/commit/154bf56899228e5c95fb3176b9c6901bbe4ca97b) build(deps): bump docker/setup-qemu-action in the docker group (#5054)
  - [`6e7cb5990ec6`](https://github.com/migtools/kopia/commit/6e7cb5990ec6605abccce95f11d659a33a0e5457) Add a new function to create the Azure backend storage with the provided client
  - [`d946b1e75197`](https://github.com/migtools/kopia/commit/d946b1e751970b74e70cc64e6fa3eaaac591817f) Merge pull request #29 from Lyndon-Li/v0.22.3-velero-patch
  - [`5e6d45833961`](https://github.com/migtools/kopia/commit/5e6d45833961940f2ba069a999a535188ad01524) merge upstream/v0.22.3-velero-patch into oadp-dev
  - [`b68c22afd36d`](https://github.com/migtools/kopia/commit/b68c22afd36d13ed0a1bc89334ab4b0ae6e948b3) Merge pull request #11 from oadp-rebasebot/rebase-bot-oadp-dev
  - [`e956361f2ad0`](https://github.com/migtools/kopia/commit/e956361f2ad0339bbfcfe04ca84d25903565ea11) UPSTREAM: <carry>: Add OWNERS file
  - [`3681b698aef3`](https://github.com/migtools/kopia/commit/3681b698aef3e3c04ffbc8d243f5d55e99d11658) UPSTREAM: <carry>: Disable irrelevant upstream GitHub Actions workflows
  - [`e3200bdc5675`](https://github.com/migtools/kopia/commit/e3200bdc56755fcb33439694f23a96402174327c) UPSTREAM: <carry>: Update lint and test workflows for downstream
  - [`ce83aa03fd49`](https://github.com/migtools/kopia/commit/ce83aa03fd496ab2bf00f8ca8b255ec21075064d) Merge pull request #16 from migtools/add-owners-oadp-1.6
  - [`5c8593af160b`](https://github.com/migtools/kopia/commit/5c8593af160bc1977d437f038e11a5df38762456) Merge pull request #19 from mpryc/disable-irrelevant-ci-1.6
  - [`648b69b64bb1`](https://github.com/migtools/kopia/commit/648b69b64bb1dcc6c470a9f42cbe529cc0838d5e) UPSTREAM: <drop>: Updating go modules
  - [`45763479a2d7`](https://github.com/migtools/kopia/commit/45763479a2d7a7aa8b9fdaabddfb51be86735f79) Merge pull request #20 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`ad37d2588ea2`](https://github.com/migtools/kopia/commit/ad37d2588ea2ee33e63f04da325e0d86043a917b) fix: bump google.golang.org/grpc to v1.79.3 to address CVE-2026-33186
  - [`ca18637542e2`](https://github.com/migtools/kopia/commit/ca18637542e2216c0a3a5f36d1f1df1a63950e27) Merge pull request #24 from migtools/cve-grpc-oadp-1.6

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `96b4ac0f79d4` → `6080c9a58ddd`
  - [`45fbb15d79ae`](https://github.com/migtools/oadp-non-admin/commit/45fbb15d79aeb6aee6f5269b440463c1dc53a5be) UPSTREAM: <drop>: Updating go modules
  - [`606412a71c73`](https://github.com/migtools/oadp-non-admin/commit/606412a71c73b5e1d668afd76fd229c126f66615) Merge pull request #349 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`76bf1fda57e6`](https://github.com/migtools/oadp-non-admin/commit/76bf1fda57e60e2e0ec9cc65f9da1a1546c61d0d) UPSTREAM: <drop>: Updating go modules
  - [`6080c9a58ddd`](https://github.com/migtools/oadp-non-admin/commit/6080c9a58ddda981563eb0a0c445c159f6f0738f) Merge pull request #351 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `fca7205015b4` → `157bce88a195`
  - [`91e7c2f06ec2`](https://github.com/openshift/oadp-operator/commit/91e7c2f06ec24051bb816ec980d0f05018705db1) remove must-gather from operator repo
  - [`9ac30ad009f5`](https://github.com/openshift/oadp-operator/commit/9ac30ad009f5c050a8ed21846bfc7aab0b96ee00) Merge pull request #2244 from weshayutin/nuke_must_gather16
  - [`157bce88a195`](https://github.com/openshift/oadp-operator/commit/157bce88a19556ba0370cbc1e82bb93a923644a7) update oadp builds to oadp-1.6.1 (#2250)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `3da6a7a30d21`
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6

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
