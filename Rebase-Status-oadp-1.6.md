# OADP Rebase Status: oadp-1.6

_Generated 2026-07-02 09:57 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/18 repos ready (22%)** | 14 errors

### :white_check_mark: Velero Tag Alignment

All 14 repos pinned at or after `v1.18.2-rc.2` (`c253c7fe37d7`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d) | :white_check_mark: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d) | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29) | :white_check_mark: |


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.5](https://github.com/filebrowser/filebrowser/tree/v2.63.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-07-02](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | [#31](https://github.com/migtools/oadp-vmdp/pull/31) | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-07-02](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2](https://github.com/velero-io/velero/tree/v1.18.2-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | [2026-07-02](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | [#290](https://github.com/openshift/hypershift-oadp-plugin/pull/290) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | [2026-07-02](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [#150](https://github.com/openshift/velero-plugin-for-aws/pull/150) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `b7b4cdc9cc18`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `ca18637542e2` → `9ee940e2e48c`
  - [`450ef8634966`](https://github.com/migtools/kopia/commit/450ef86349668f25b3519294c693c8b7c10def7f) fix: update Go dependencies to address HIGH CVEs
  - [`ff261f1e1ab9`](https://github.com/migtools/kopia/commit/ff261f1e1ab9fa2b7638a948e781a5378cefb406) fix CVE-2026-41178
  - [`9ee940e2e48c`](https://github.com/migtools/kopia/commit/9ee940e2e48c0a8da166fb689ee7026c026bf67c) Merge pull request #34 from migtools/oadp16cvekopiafix

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `b7b4cdc9cc18`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | [2026-07-02](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | [2026-07-02](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `a92f1dd21569` → `28bfc0799a9e`
  - [`65de13ffe218`](https://github.com/openshift/oadp-operator/commit/65de13ffe218e308d3338c251e718b5b2c3c3485) UPSTREAM: <drop>: Updating go modules
  - [`28bfc0799a9e`](https://github.com/openshift/oadp-operator/commit/28bfc0799a9e18e18fe70035f8218b736fb24405) Merge pull request #2273 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-07-02)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-07-02)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-07-02)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [#125](https://github.com/openshift/oadp-must-gather/pull/125) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/6 | [2026-07-02](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [#217](https://github.com/migtools/oadp-cli/pull/217) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | [2026-07-02](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | [2026-07-02](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `92e77f840530` → `2cdf51584ad1`
  - [`b9fbb1838148`](https://github.com/migtools/oadp-non-admin/commit/b9fbb1838148f01ee975cbd175a2db25d8ad70d3) Merge https://github.com/migtools/oadp-non-admin:oadp-1.6 (92e77f8) into oadp-1.6 (#354)
  - [`7914c555ef54`](https://github.com/migtools/oadp-non-admin/commit/7914c555ef546f2af4387afe018bfc0007210da9) UPSTREAM: <drop>: Updating go modules
  - [`2cdf51584ad1`](https://github.com/migtools/oadp-non-admin/commit/2cdf51584ad123df668dcf2f6897bf24aa3d8783) Merge pull request #356 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `e24d0499119f` → `28bfc0799a9e`
  - [`02b3ef44948f`](https://github.com/openshift/oadp-operator/commit/02b3ef44948f5ad0936a8a73f3c3f17d7bf8bcd5) UPSTREAM: <drop>: Updating go modules (#2261)
  - [`49cf2cc9936a`](https://github.com/openshift/oadp-operator/commit/49cf2cc9936a8bb7c302fc9d96283928ccea38cc) Add joeavaikath to OWNERS
  - [`a92f1dd21569`](https://github.com/openshift/oadp-operator/commit/a92f1dd21569ec15a467352d04f8ff24791bba86) Merge pull request #2271 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
  - [`65de13ffe218`](https://github.com/openshift/oadp-operator/commit/65de13ffe218e308d3338c251e718b5b2c3c3485) UPSTREAM: <drop>: Updating go modules
  - [`28bfc0799a9e`](https://github.com/openshift/oadp-operator/commit/28bfc0799a9e18e18fe70035f8218b736fb24405) Merge pull request #2273 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `b7b4cdc9cc18`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `30af95b19e2d` → `b7b4cdc9cc18`
  - [`8ba018bd3980`](https://github.com/openshift/velero/commit/8ba018bd39802c65a088dca8830c0f723b65718a) Add joeavaikath to OWNERS
  - [`9f9d4dc4bf29`](https://github.com/openshift/velero/commit/9f9d4dc4bf29d6e2763f50e0eeb27c05833bd66b) Merge pull request #533 from Joeavaikath/owners-add-joeavaikath-oadp-1.6
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `ca18637542e2` → `9ee940e2e48c`
  - [`450ef8634966`](https://github.com/migtools/kopia/commit/450ef86349668f25b3519294c693c8b7c10def7f) fix: update Go dependencies to address HIGH CVEs
  - [`ff261f1e1ab9`](https://github.com/migtools/kopia/commit/ff261f1e1ab9fa2b7638a948e781a5378cefb406) fix CVE-2026-41178
  - [`9ee940e2e48c`](https://github.com/migtools/kopia/commit/9ee940e2e48c0a8da166fb689ee7026c026bf67c) Merge pull request #34 from migtools/oadp16cvekopiafix

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `b9fbb1838148` → `2cdf51584ad1`
  - [`7914c555ef54`](https://github.com/migtools/oadp-non-admin/commit/7914c555ef546f2af4387afe018bfc0007210da9) UPSTREAM: <drop>: Updating go modules
  - [`2cdf51584ad1`](https://github.com/migtools/oadp-non-admin/commit/2cdf51584ad123df668dcf2f6897bf24aa3d8783) Merge pull request #356 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `a92f1dd21569` → `28bfc0799a9e`
  - [`65de13ffe218`](https://github.com/openshift/oadp-operator/commit/65de13ffe218e308d3338c251e718b5b2c3c3485) UPSTREAM: <drop>: Updating go modules
  - [`28bfc0799a9e`](https://github.com/openshift/oadp-operator/commit/28bfc0799a9e18e18fe70035f8218b736fb24405) Merge pull request #2273 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `ca18637542e2` → `9ee940e2e48c`
  - [`450ef8634966`](https://github.com/migtools/kopia/commit/450ef86349668f25b3519294c693c8b7c10def7f) fix: update Go dependencies to address HIGH CVEs
  - [`ff261f1e1ab9`](https://github.com/migtools/kopia/commit/ff261f1e1ab9fa2b7638a948e781a5378cefb406) fix CVE-2026-41178
  - [`9ee940e2e48c`](https://github.com/migtools/kopia/commit/9ee940e2e48c0a8da166fb689ee7026c026bf67c) Merge pull request #34 from migtools/oadp16cvekopiafix

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `4097f9e9ddc3` → `347909007cb4`
  - [`ae1169a17a20`](https://github.com/migtools/kubevirt-datamover-controller/commit/ae1169a17a20ab2d0e33191b22e42aad3e71396f) UPSTREAM: <drop>: Updating go modules
  - [`347909007cb4`](https://github.com/migtools/kubevirt-datamover-controller/commit/347909007cb4f63af3574c5aad155dade2dde7da) Merge pull request #93 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `9f9d4dc4bf29` → `b7b4cdc9cc18`
  - [`4ff6f327e1c7`](https://github.com/openshift/velero/commit/4ff6f327e1c7e834fe148091916fc9caa2ac9e01) UPSTREAM: <drop>: Updating go modules
  - [`b7b4cdc9cc18`](https://github.com/openshift/velero/commit/b7b4cdc9cc180d78708fb7011e218dae3ae6dda6) Merge pull request #537 from oadp-rebasebot/rebase-bot-oadp-1.6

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
