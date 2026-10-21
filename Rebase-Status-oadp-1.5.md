# OADP Rebase Status: oadp-1.5

_Generated 2026-10-21 19:02 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/13 repos ready (15%)** | 12 errors

### :white_check_mark: Velero Tag Alignment

All 11 repos pinned at or after `v1.16.2` (`a60808256d36`)

Latest `openshift/velero` commit: `31d41dff6dc7`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`3fd503971caa`](https://github.com/openshift/velero/commit/3fd503971caa) | :white_check_mark: | :x: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.19.0-velero.1](https://github.com/project-velero/kopia/tree/v0.19.0-velero.1) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.5/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.16.2](https://github.com/velero-io/velero/tree/v1.16.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-10-21](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.5/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [release-v0.8](https://github.com/kubevirt/kubevirt-velero-plugin/tree/release-v0.8) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.5) | diverged | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-10-21](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.5) | — | [1.25.0 (tc 1.25.8)](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-10-21](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/1 | — | [2026-10-21](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-10-21](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-10-21](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-10-21](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-10-21](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
- :x: upstream https://github.com/kubevirt/kubevirt-velero-plugin:release-v0.8 has commits not in migtools/kubevirt-velero-plugin:oadp-1.5

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-10-21](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.5) | — | [1.25.7](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/2 | — | [2026-10-21](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `8d205f2a2d7e`
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `8d205f2a2d7e`
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/6 | — | [2026-10-21](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 2/4 | — | [2026-10-21](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `8d205f2a2d7e`
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `8d205f2a2d7e`
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `31d41dff6dc7`
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5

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
