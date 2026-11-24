# OADP Rebase Status: oadp-1.5

_Generated 2026-11-24 22:11 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/13 repos ready (15%)** | 12 errors

### :white_check_mark: Velero Tag Alignment

All 11 repos pinned at or after `v1.16.2` (`a60808256d36`)

Latest `openshift/velero` commit: `552ff5870b31`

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
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.19.0-velero.1](https://github.com/project-velero/kopia/tree/v0.19.0-velero.1) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.5/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.16.2](https://github.com/velero-io/velero/tree/v1.16.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-11-24](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.5/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [release-v0.8](https://github.com/kubevirt/kubevirt-velero-plugin/tree/release-v0.8) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5) | [#112](https://github.com/migtools/kubevirt-velero-plugin/pull/112) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.5) | diverged | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-11-24](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5) | [#341](https://github.com/openshift/hypershift-oadp-plugin/pull/341) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.5) | — | [1.25.0 (tc 1.25.8)](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-11-24](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5) | [#2557](https://github.com/openshift/oadp-operator/pull/2557) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/1 | — | [2026-11-24](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5) | [#192](https://github.com/openshift/velero-plugin-for-aws/pull/192) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-11-24](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5) | [#136](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/136) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-11-24](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5) | [#195](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/195) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-11-24](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5) | [#195](https://github.com/openshift/velero-plugin-for-gcp/pull/195) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.5) | ✅ | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-11-24](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5
- :x: upstream https://github.com/kubevirt/kubevirt-velero-plugin:release-v0.8 has commits not in migtools/kubevirt-velero-plugin:oadp-1.5

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-11-24](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.5) | — | [1.25.7](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/2 | — | [2026-11-24](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `27afc60656dc`
  - [`a5fe31de3929`](https://github.com/openshift/oadp-operator/commit/a5fe31de39293d6d9d2284f2156f8a3da2a429d1) OADP-7943: Fix DPA annotation changes not triggering reconciliation
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
  - [`969bac44daf8`](https://github.com/openshift/oadp-operator/commit/969bac44daf82364775d93a13ee569b6ca15717b) Add akarol and PrasadJoshi12 to OWNERS
  - [`e83159fcbcef`](https://github.com/openshift/oadp-operator/commit/e83159fcbcefb31be563ac34b6175482387967ab) Merge pull request #2506 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`f4f1712bc0d8`](https://github.com/openshift/oadp-operator/commit/f4f1712bc0d8470f6f2330567fdb9e2d9f2a6bcd) Fix misleading podAnnotations deprecation warning on OADP 1.5 (OADP-8788)
  - [`a8dcd3c73cf0`](https://github.com/openshift/oadp-operator/commit/a8dcd3c73cf0cfd1b8a87cb9f971db79405c7cbe) Merge pull request #2528 from shubham-pampattiwar/fix/oadp-8788-podannotations-warning-1.5
  - [`fccf41269bd9`](https://github.com/openshift/oadp-operator/commit/fccf41269bd93b03cae546ba7a8d23fefcae0332) Bump CSV metadata to v1.5.9
  - [`229be981000e`](https://github.com/openshift/oadp-operator/commit/229be981000e5e50db14638e543456cc94a94943) Merge pull request #2530 from akarol/bump-csv-1.5.9
  - [`27afc60656dc`](https://github.com/openshift/oadp-operator/commit/27afc60656dc1c7014ab1ba15b663b30caeeb8ef) Merge pull request #2207 from kaovilai/OADP-7943-fix-annotation-reconcile-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `27afc60656dc`
  - [`a5fe31de3929`](https://github.com/openshift/oadp-operator/commit/a5fe31de39293d6d9d2284f2156f8a3da2a429d1) OADP-7943: Fix DPA annotation changes not triggering reconciliation
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
  - [`969bac44daf8`](https://github.com/openshift/oadp-operator/commit/969bac44daf82364775d93a13ee569b6ca15717b) Add akarol and PrasadJoshi12 to OWNERS
  - [`e83159fcbcef`](https://github.com/openshift/oadp-operator/commit/e83159fcbcefb31be563ac34b6175482387967ab) Merge pull request #2506 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`f4f1712bc0d8`](https://github.com/openshift/oadp-operator/commit/f4f1712bc0d8470f6f2330567fdb9e2d9f2a6bcd) Fix misleading podAnnotations deprecation warning on OADP 1.5 (OADP-8788)
  - [`a8dcd3c73cf0`](https://github.com/openshift/oadp-operator/commit/a8dcd3c73cf0cfd1b8a87cb9f971db79405c7cbe) Merge pull request #2528 from shubham-pampattiwar/fix/oadp-8788-podannotations-warning-1.5
  - [`fccf41269bd9`](https://github.com/openshift/oadp-operator/commit/fccf41269bd93b03cae546ba7a8d23fefcae0332) Bump CSV metadata to v1.5.9
  - [`229be981000e`](https://github.com/openshift/oadp-operator/commit/229be981000e5e50db14638e543456cc94a94943) Merge pull request #2530 from akarol/bump-csv-1.5.9
  - [`27afc60656dc`](https://github.com/openshift/oadp-operator/commit/27afc60656dc1c7014ab1ba15b663b30caeeb8ef) Merge pull request #2207 from kaovilai/OADP-7943-fix-annotation-reconcile-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/6 | — | [2026-11-24](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.5) | — | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-11-24](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `21d8f9bf01a3` → `25707a3a6be3`
  - [`2ff45c33618f`](https://github.com/migtools/oadp-non-admin/commit/2ff45c33618ffb7bcdeecb898fa2dfc4b2027299) ci: build golangci-lint with repo Go toolchain via make lint
  - [`ba1dcde80f39`](https://github.com/migtools/oadp-non-admin/commit/ba1dcde80f39195df1193f9db5de2d71422b04fe) Fix license header in nonadminbackupstoragelocation controller test
  - [`25707a3a6be3`](https://github.com/migtools/oadp-non-admin/commit/25707a3a6be3a1b86f3818a539b3dd6c5127fc00) Merge pull request #396 from kaovilai/ci/fix-golangci-lint-oadp-1.5
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `27afc60656dc`
  - [`a5fe31de3929`](https://github.com/openshift/oadp-operator/commit/a5fe31de39293d6d9d2284f2156f8a3da2a429d1) OADP-7943: Fix DPA annotation changes not triggering reconciliation
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
  - [`969bac44daf8`](https://github.com/openshift/oadp-operator/commit/969bac44daf82364775d93a13ee569b6ca15717b) Add akarol and PrasadJoshi12 to OWNERS
  - [`e83159fcbcef`](https://github.com/openshift/oadp-operator/commit/e83159fcbcefb31be563ac34b6175482387967ab) Merge pull request #2506 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`f4f1712bc0d8`](https://github.com/openshift/oadp-operator/commit/f4f1712bc0d8470f6f2330567fdb9e2d9f2a6bcd) Fix misleading podAnnotations deprecation warning on OADP 1.5 (OADP-8788)
  - [`a8dcd3c73cf0`](https://github.com/openshift/oadp-operator/commit/a8dcd3c73cf0cfd1b8a87cb9f971db79405c7cbe) Merge pull request #2528 from shubham-pampattiwar/fix/oadp-8788-podannotations-warning-1.5
  - [`fccf41269bd9`](https://github.com/openshift/oadp-operator/commit/fccf41269bd93b03cae546ba7a8d23fefcae0332) Bump CSV metadata to v1.5.9
  - [`229be981000e`](https://github.com/openshift/oadp-operator/commit/229be981000e5e50db14638e543456cc94a94943) Merge pull request #2530 from akarol/bump-csv-1.5.9
  - [`27afc60656dc`](https://github.com/openshift/oadp-operator/commit/27afc60656dc1c7014ab1ba15b663b30caeeb8ef) Merge pull request #2207 from kaovilai/OADP-7943-fix-annotation-reconcile-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.5): `d10a6abd3b92` → `be96c6f6e608`
  - [`2902a88620bd`](https://github.com/openshift/restic/commit/2902a88620bd75a481ea481bd63b8aa933981201) ci: disable upstream tests workflow
  - [`f8e3bb0418ec`](https://github.com/openshift/restic/commit/f8e3bb0418ec8b1e897abd6ae049a4227501a9db) Merge pull request #75 from kaovilai/ci/disable-tests-workflow-oadp-1.5
  - [`c722a776217e`](https://github.com/openshift/restic/commit/c722a776217ea4ec1d85f56de06dd2fec123a0d0) Fix 3 CVEs
  - [`66e0cbf4cc22`](https://github.com/openshift/restic/commit/66e0cbf4cc22c48c3a997f83b99163825b511e01) Merge pull request #78 from oadp-rebasebot/cve-fix/restic/oadp-1.5/20261027-1
  - [`48e64816abab`](https://github.com/openshift/restic/commit/48e64816abab325ff992ae42b34db98523e87abe) Fix 2 CVEs
  - [`be96c6f6e608`](https://github.com/openshift/restic/commit/be96c6f6e6084412b2d25014532c6649d9b39f1a) Merge pull request #79 from oadp-rebasebot/cve-fix/restic/oadp-1.5/20261119-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `e46a7a65c7a4` → `d5ed1a45a415`
  - [`7d86f3b42b5e`](https://github.com/migtools/kopia/commit/7d86f3b42b5ee60023a9f99967d5c2700d33232b) Fix 3 CVEs
  - [`b122a22d5339`](https://github.com/migtools/kopia/commit/b122a22d53392dec5e45853c71c2f88d94d7311f) Merge pull request #64 from oadp-rebasebot/cve-fix/kopia/oadp-1.5/20261027-1
  - [`489589c7b03a`](https://github.com/migtools/kopia/commit/489589c7b03a76b866ddfe0acf8b8e52d0661802) Fix 2 CVEs
  - [`d5ed1a45a415`](https://github.com/migtools/kopia/commit/d5ed1a45a415982383f29c0ce289187ff4f63430) Merge pull request #65 from oadp-rebasebot/cve-fix/kopia/oadp-1.5/20261119-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `21d8f9bf01a3` → `25707a3a6be3`
  - [`2ff45c33618f`](https://github.com/migtools/oadp-non-admin/commit/2ff45c33618ffb7bcdeecb898fa2dfc4b2027299) ci: build golangci-lint with repo Go toolchain via make lint
  - [`ba1dcde80f39`](https://github.com/migtools/oadp-non-admin/commit/ba1dcde80f39195df1193f9db5de2d71422b04fe) Fix license header in nonadminbackupstoragelocation controller test
  - [`25707a3a6be3`](https://github.com/migtools/oadp-non-admin/commit/25707a3a6be3a1b86f3818a539b3dd6c5127fc00) Merge pull request #396 from kaovilai/ci/fix-golangci-lint-oadp-1.5
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `bdb91bda180e` → `27afc60656dc`
  - [`a5fe31de3929`](https://github.com/openshift/oadp-operator/commit/a5fe31de39293d6d9d2284f2156f8a3da2a429d1) OADP-7943: Fix DPA annotation changes not triggering reconciliation
  - [`87d4fe1fcbd5`](https://github.com/openshift/oadp-operator/commit/87d4fe1fcbd5bf263de8cdbbdfcd33c5d4fa8514) Merge pull request #2234 from kaovilai/OADP-7541-fix-nodeagent-matchexpressions-ordering
  - [`8d205f2a2d7e`](https://github.com/openshift/oadp-operator/commit/8d205f2a2d7ed059c0afdc9a5c8f9e6b76630500) Merge pull request #2446 from kaovilai/cherry-pick-2234-to-oadp-1.5
  - [`969bac44daf8`](https://github.com/openshift/oadp-operator/commit/969bac44daf82364775d93a13ee569b6ca15717b) Add akarol and PrasadJoshi12 to OWNERS
  - [`e83159fcbcef`](https://github.com/openshift/oadp-operator/commit/e83159fcbcefb31be563ac34b6175482387967ab) Merge pull request #2506 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`f4f1712bc0d8`](https://github.com/openshift/oadp-operator/commit/f4f1712bc0d8470f6f2330567fdb9e2d9f2a6bcd) Fix misleading podAnnotations deprecation warning on OADP 1.5 (OADP-8788)
  - [`a8dcd3c73cf0`](https://github.com/openshift/oadp-operator/commit/a8dcd3c73cf0cfd1b8a87cb9f971db79405c7cbe) Merge pull request #2528 from shubham-pampattiwar/fix/oadp-8788-podannotations-warning-1.5
  - [`fccf41269bd9`](https://github.com/openshift/oadp-operator/commit/fccf41269bd93b03cae546ba7a8d23fefcae0332) Bump CSV metadata to v1.5.9
  - [`229be981000e`](https://github.com/openshift/oadp-operator/commit/229be981000e5e50db14638e543456cc94a94943) Merge pull request #2530 from akarol/bump-csv-1.5.9
  - [`27afc60656dc`](https://github.com/openshift/oadp-operator/commit/27afc60656dc1c7014ab1ba15b663b30caeeb8ef) Merge pull request #2207 from kaovilai/OADP-7943-fix-annotation-reconcile-1.5
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `3fd503971caa` → `552ff5870b31`
  - [`ae19c4def263`](https://github.com/openshift/velero/commit/ae19c4def263640b18fa818733aaa8e44b920819) Add ConfigMap support for keepLatestMaintenanceJobs
  - [`62a0eea7aef4`](https://github.com/openshift/velero/commit/62a0eea7aef46b295efb76535f42cdfe1cb24d31) Fix corev1api alias in maintenance_test.go for oadp-1.5
  - [`107a3dd4ad24`](https://github.com/openshift/velero/commit/107a3dd4ad248fb9324f7750083b58d09b63ab8d) Skip upstream-only workflows on forks
  - [`256486499cd3`](https://github.com/openshift/velero/commit/256486499cd30022d2654cd0e99a99823acc3f67) ci: pin Bitnami MinIO build in the e2e workflow on oadp-1.5
  - [`169d41bb4bed`](https://github.com/openshift/velero/commit/169d41bb4bed6debc4d0dc742b990919f74a8e97) ci: replace unmaintained engineerd/setup-kind with helm/kind-action in e2e workflow
  - [`5cadc6726d2d`](https://github.com/openshift/velero/commit/5cadc6726d2dd37c5d37e5aa84aa4c4cdf2a1057) Add BSL status check for Velero Installation and BSL creation. (#9163)
  - [`31d41dff6dc7`](https://github.com/openshift/velero/commit/31d41dff6dc7a6b751eff1b66b3978c3751f6d31) Merge pull request #567 from kaovilai/workflow-skip-on-forks-oadp-1.5
  - [`12946909f3cf`](https://github.com/openshift/velero/commit/12946909f3cfcbb7128cf73137fd46b8d6a45d2a) Add akarol and PrasadJoshi12 to OWNERS
  - [`a48122a5773e`](https://github.com/openshift/velero/commit/a48122a5773ef87308491828469c096c3cf6d777) Merge pull request #596 from redhat-chai-bot/add-akarol-owners-oadp-1.5
  - [`e42d690b0caa`](https://github.com/openshift/velero/commit/e42d690b0caa7c6a4210189c73e5db9877308b85) Fix compile failures in backup repository controller test backport
  - [`99ef9f01fce3`](https://github.com/openshift/velero/commit/99ef9f01fce38ffa9ccd05df43afceb211ef1677) Merge pull request #593 from Joeavaikath/backport-9135-keepLatestMaintenanceJobs-oadp-1.5
  - [`0d5c8975ba01`](https://github.com/openshift/velero/commit/0d5c8975ba0159c0ff38398fd30f8478e2dc78c7) ci: bump Go 1.25 → 1.26 in Dockerfiles and golangci-lint to v2.15.0
  - [`0c2b05bbb484`](https://github.com/openshift/velero/commit/0c2b05bbb48434af6bde5dc2cf93181416601040) ci: fix golangci-lint checksum mismatch and disable inline govet analyzer
  - [`6ea4441e2a05`](https://github.com/openshift/velero/commit/6ea4441e2a053caf16937b83a8172a252c414b84) Merge pull request #608 from redhat-chai-bot/velero-bump-go-1.26-oadp-1.5
  - [`bf9671d1c6fe`](https://github.com/openshift/velero/commit/bf9671d1c6fe35e338a6f484ca5142ceca101526) UPSTREAM: <drop>: Updating go modules
  - [`ef2be2b280f4`](https://github.com/openshift/velero/commit/ef2be2b280f4b8c6cf324e82a47c21337332047b) UPSTREAM: <drop>: update restic @ be96c6f6e (branch oadp-1.5)
  - [`6429db70b5be`](https://github.com/openshift/velero/commit/6429db70b5be2a7acfc2e8e676f38879893121f0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31bb5e468a6ff06da3be2ad499f1a1) Merge pull request #607 from oadp-rebasebot/rebase-bot-oadp-1.5
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `e46a7a65c7a4` → `d5ed1a45a415`
  - [`7d86f3b42b5e`](https://github.com/migtools/kopia/commit/7d86f3b42b5ee60023a9f99967d5c2700d33232b) Fix 3 CVEs
  - [`b122a22d5339`](https://github.com/migtools/kopia/commit/b122a22d53392dec5e45853c71c2f88d94d7311f) Merge pull request #64 from oadp-rebasebot/cve-fix/kopia/oadp-1.5/20261027-1
  - [`489589c7b03a`](https://github.com/migtools/kopia/commit/489589c7b03a76b866ddfe0acf8b8e52d0661802) Fix 2 CVEs
  - [`d5ed1a45a415`](https://github.com/migtools/kopia/commit/d5ed1a45a415982383f29c0ce289187ff4f63430) Merge pull request #65 from oadp-rebasebot/cve-fix/kopia/oadp-1.5/20261119-1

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
