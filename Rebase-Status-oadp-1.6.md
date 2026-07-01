# OADP Rebase Status: oadp-1.6

_Generated 2026-07-01 13:25 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/18 repos ready (22%)** | 14 errors

## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.5](https://github.com/filebrowser/filebrowser/tree/v2.63.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-07-01](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-07-01](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | [2026-07-01](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | [#68](https://github.com/migtools/kubevirt-velero-plugin/pull/68) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | [#290](https://github.com/openshift/hypershift-oadp-plugin/pull/290) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [#2273](https://github.com/openshift/oadp-operator/pull/2273) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | [2026-07-01](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [#63](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/63) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [#150](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/150) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [#146](https://github.com/openshift/velero-plugin-for-gcp/pull/146) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [#356](https://github.com/migtools/oadp-non-admin/pull/356) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | [2026-07-01](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | [#424](https://github.com/openshift/openshift-velero-plugin/pull/424) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [#93](https://github.com/migtools/kubevirt-datamover-controller/pull/93) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [#87](https://github.com/migtools/oadp-vm-file-restore/pull/87) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | [2026-07-01](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `e24d0499119f` → `a92f1dd21569`
  - [`02b3ef44948f`](https://github.com/openshift/oadp-operator/commit/02b3ef44948f5ad0936a8a73f3c3f17d7bf8bcd5) UPSTREAM: <drop>: Updating go modules (#2261)
  - [`49cf2cc9936a`](https://github.com/openshift/oadp-operator/commit/49cf2cc9936a8bb7c302fc9d96283928ccea38cc) Add joeavaikath to OWNERS
  - [`a92f1dd21569`](https://github.com/openshift/oadp-operator/commit/a92f1dd21569ec15a467352d04f8ff24791bba86) Merge pull request #2271 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-07-01)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-07-01)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-07-01)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [#125](https://github.com/openshift/oadp-must-gather/pull/125) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 2/6 | [2026-07-01](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [#213](https://github.com/migtools/oadp-cli/pull/213) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | [2026-07-01](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [#26](https://github.com/migtools/kubevirt-datamover-plugin/pull/26) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | [2026-07-01](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `92e77f840530` → `b9fbb1838148`
  - [`b9fbb1838148`](https://github.com/migtools/oadp-non-admin/commit/b9fbb1838148f01ee975cbd175a2db25d8ad70d3) Merge https://github.com/migtools/oadp-non-admin:oadp-1.6 (92e77f8) into oadp-1.6 (#354)
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `e24d0499119f` → `a92f1dd21569`
  - [`02b3ef44948f`](https://github.com/openshift/oadp-operator/commit/02b3ef44948f5ad0936a8a73f3c3f17d7bf8bcd5) UPSTREAM: <drop>: Updating go modules (#2261)
  - [`49cf2cc9936a`](https://github.com/openshift/oadp-operator/commit/49cf2cc9936a8bb7c302fc9d96283928ccea38cc) Add joeavaikath to OWNERS
  - [`a92f1dd21569`](https://github.com/openshift/oadp-operator/commit/a92f1dd21569ec15a467352d04f8ff24791bba86) Merge pull request #2271 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `92e77f840530` → `b9fbb1838148`
  - [`b9fbb1838148`](https://github.com/migtools/oadp-non-admin/commit/b9fbb1838148f01ee975cbd175a2db25d8ad70d3) Merge https://github.com/migtools/oadp-non-admin:oadp-1.6 (92e77f8) into oadp-1.6 (#354)
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `e24d0499119f` → `a92f1dd21569`
  - [`02b3ef44948f`](https://github.com/openshift/oadp-operator/commit/02b3ef44948f5ad0936a8a73f3c3f17d7bf8bcd5) UPSTREAM: <drop>: Updating go modules (#2261)
  - [`49cf2cc9936a`](https://github.com/openshift/oadp-operator/commit/49cf2cc9936a8bb7c302fc9d96283928ccea38cc) Add joeavaikath to OWNERS
  - [`a92f1dd21569`](https://github.com/openshift/oadp-operator/commit/a92f1dd21569ec15a467352d04f8ff24791bba86) Merge pull request #2271 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `78bd83bfd3ed` → `4097f9e9ddc3`
  - [`d4dbe0886746`](https://github.com/migtools/kubevirt-datamover-controller/commit/d4dbe0886746416dac2ff6add3beed5d991c291d) Detect backup type mismatch and mark superseded S3 checkpoint entries
  - [`882e6c54ddbf`](https://github.com/migtools/kubevirt-datamover-controller/commit/882e6c54ddbf51db24c9fbb8843f216a04f8651b) Fix gofmt alignment in pod_builder.go and types.go
  - [`39414991e481`](https://github.com/migtools/kubevirt-datamover-controller/commit/39414991e481f7a0cfe00b51d950174e5a9bdb2f) Remove Superseded field and datamover-side plumbing
  - [`9d36192c708d`](https://github.com/migtools/kubevirt-datamover-controller/commit/9d36192c708d1aab8aa4642c896a1506d5e15ad4) Fix gofmt alignment in controller and run.go
  - [`1999135b4794`](https://github.com/migtools/kubevirt-datamover-controller/commit/1999135b479434aab7e76b5cb4d9e7f20a47758c) Use case-insensitive comparison for backup type mismatch detection
  - [`5dda52e244e8`](https://github.com/migtools/kubevirt-datamover-controller/commit/5dda52e244e8064237795821fcfb5fb3db838c7f) UPSTREAM: <drop>: Updating go modules
  - [`7c47cee237cd`](https://github.com/migtools/kubevirt-datamover-controller/commit/7c47cee237cdb9b3933119ac787774781a0c3e2e) Merge pull request #89 from openshift-cherrypick-robot/cherry-pick-82-to-oadp-1.6
  - [`4097f9e9ddc3`](https://github.com/migtools/kubevirt-datamover-controller/commit/4097f9e9ddc348a8bd980b66e7e8a477dbb82871) Merge pull request #90 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `9f9d4dc4bf29`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6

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
