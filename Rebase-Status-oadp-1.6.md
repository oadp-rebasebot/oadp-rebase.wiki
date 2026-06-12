# OADP Rebase Status: oadp-1.6

_Generated 2026-06-12 10:14 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**13/18 repos ready (72%)** | 5 errors

## :construction: Wave 1 — Independent Dependencies (2/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | ❌ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.5](https://github.com/filebrowser/filebrowser/tree/v2.63.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-06-12](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-06-12](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

**kopia**
- :x: no ci-operator config for branch oadp-1.6 in openshift/release

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.1](https://github.com/velero-io/velero/tree/v1.18.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 3 — Plugins and Operator (7/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | — | [1.25.7](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | — | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | [2026-06-12](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 4 — Downstream Controllers (3/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 1/2 | [2026-06-12](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | [2026-06-12](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `f9a4a0870574` → `fca7205015b4`
  - [`747216b2093a`](https://github.com/openshift/oadp-operator/commit/747216b2093ab9a101c1370c07708d9deed52d84) UPSTREAM: <drop>: Updating go modules (#2231)
  - [`7966e63bb682`](https://github.com/openshift/oadp-operator/commit/7966e63bb682c7b7713ebfbea138dfdb76cbd68a) DNM, first pass at kubevirt-datamover e2e test
  - [`8e5c00eebef8`](https://github.com/openshift/oadp-operator/commit/8e5c00eebef8658c339662940fa5c4b7e60e3b52) DNM, first pass at kubevirt-datamover e2e, working locally
  - [`6f62e1c1caec`](https://github.com/openshift/oadp-operator/commit/6f62e1c1caeca58fea6e7decbbb3c82f8edaba36) print out kubevirt objects, and directions
  - [`0f4795a7d3d4`](https://github.com/openshift/oadp-operator/commit/0f4795a7d3d4424bfc2495c545abcec5de4e390c) add fedora
  - [`d8f51cb9f46e`](https://github.com/openshift/oadp-operator/commit/d8f51cb9f46ee1428afc7dfa0c968476d82934d9) fix lint
  - [`5a55941d1a7a`](https://github.com/openshift/oadp-operator/commit/5a55941d1a7a09df23476f725f9ea09efd24e3bb) need the kubevirt 1.8 release for kubevirtdm
  - [`5b7d41409027`](https://github.com/openshift/oadp-operator/commit/5b7d41409027f804316e47adabfdfbca4403c109) ensure namespace is clean
  - [`21da6e8f9c6a`](https://github.com/openshift/oadp-operator/commit/21da6e8f9c6aa8ce3113a244f37a46b34418032f) update, remove fedora cbt, it's not ready for ci
  - [`24a82f27c93c`](https://github.com/openshift/oadp-operator/commit/24a82f27c93ce20c3edf8a5280ef8e29305317ee) clean up and retest
  - [`463d6083ec14`](https://github.com/openshift/oadp-operator/commit/463d6083ec1440328abc3d7810d561e8512e915f) add clean up and centos
  - [`be65b5340dae`](https://github.com/openshift/oadp-operator/commit/be65b5340dae6bb954ed524c9537e8eec950936a) update readme
  - [`93eb7621c44c`](https://github.com/openshift/oadp-operator/commit/93eb7621c44c320a3e5403a4ebad80c4e819421b) use the fedora container dv
  - [`2cbbe4b39c89`](https://github.com/openshift/oadp-operator/commit/2cbbe4b39c89daca317c2341828cf311eb0e5581) used tagged version of fedora
  - [`5ff5ef550b05`](https://github.com/openshift/oadp-operator/commit/5ff5ef550b050689fc9946e083bbfb6e043ad227) add annotation shell script
  - [`19a3343bddfd`](https://github.com/openshift/oadp-operator/commit/19a3343bddfd812bc7b1fb3c3c27091d2351fe41) update sc for vms
  - [`aa72d169875c`](https://github.com/openshift/oadp-operator/commit/aa72d169875cb3652af67fd1479b6570e4e66036) update clean up script
  - [`02ff08ab2825`](https://github.com/openshift/oadp-operator/commit/02ff08ab282556a3e77ab30aca2eed223f3f7c21) update for win
  - [`a43385987452`](https://github.com/openshift/oadp-operator/commit/a43385987452766fe908c4fc00c71124945ac202) fix fedora user login
  - [`893d4d203e69`](https://github.com/openshift/oadp-operator/commit/893d4d203e692e2889b25e6fc99c2148c28645f1) use fedora 44 containerdisk
  - [`0ae37df0ed77`](https://github.com/openshift/oadp-operator/commit/0ae37df0ed77922f215f73bf50c2095a0c65bf1d) update from comments
  - [`fca7205015b4`](https://github.com/openshift/oadp-operator/commit/fca7205015b4c5edebb53188fda54c2bc3dc479c) Merge pull request #2174 from weshayutin/kubevirt-datamover-e2e

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-06-12)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-06-12)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-06-12)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/3 | [2026-06-12](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 2/4 | [2026-06-12](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 1/2 | [2026-06-12](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `54d1934bbb11` → `728a8efb0883`
  - [`f53aac78ebc6`](https://github.com/migtools/oadp-non-admin/commit/f53aac78ebc6514baee87c983e33d6b75e2519a6) UPSTREAM: <drop>: Updating go modules
  - [`728a8efb0883`](https://github.com/migtools/oadp-non-admin/commit/728a8efb08838dbdc3e1858ebacc068b5a929e02) Merge pull request #347 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `f9a4a0870574` → `fca7205015b4`
  - [`747216b2093a`](https://github.com/openshift/oadp-operator/commit/747216b2093ab9a101c1370c07708d9deed52d84) UPSTREAM: <drop>: Updating go modules (#2231)
  - [`7966e63bb682`](https://github.com/openshift/oadp-operator/commit/7966e63bb682c7b7713ebfbea138dfdb76cbd68a) DNM, first pass at kubevirt-datamover e2e test
  - [`8e5c00eebef8`](https://github.com/openshift/oadp-operator/commit/8e5c00eebef8658c339662940fa5c4b7e60e3b52) DNM, first pass at kubevirt-datamover e2e, working locally
  - [`6f62e1c1caec`](https://github.com/openshift/oadp-operator/commit/6f62e1c1caeca58fea6e7decbbb3c82f8edaba36) print out kubevirt objects, and directions
  - [`0f4795a7d3d4`](https://github.com/openshift/oadp-operator/commit/0f4795a7d3d4424bfc2495c545abcec5de4e390c) add fedora
  - [`d8f51cb9f46e`](https://github.com/openshift/oadp-operator/commit/d8f51cb9f46ee1428afc7dfa0c968476d82934d9) fix lint
  - [`5a55941d1a7a`](https://github.com/openshift/oadp-operator/commit/5a55941d1a7a09df23476f725f9ea09efd24e3bb) need the kubevirt 1.8 release for kubevirtdm
  - [`5b7d41409027`](https://github.com/openshift/oadp-operator/commit/5b7d41409027f804316e47adabfdfbca4403c109) ensure namespace is clean
  - [`21da6e8f9c6a`](https://github.com/openshift/oadp-operator/commit/21da6e8f9c6aa8ce3113a244f37a46b34418032f) update, remove fedora cbt, it's not ready for ci
  - [`24a82f27c93c`](https://github.com/openshift/oadp-operator/commit/24a82f27c93ce20c3edf8a5280ef8e29305317ee) clean up and retest
  - [`463d6083ec14`](https://github.com/openshift/oadp-operator/commit/463d6083ec1440328abc3d7810d561e8512e915f) add clean up and centos
  - [`be65b5340dae`](https://github.com/openshift/oadp-operator/commit/be65b5340dae6bb954ed524c9537e8eec950936a) update readme
  - [`93eb7621c44c`](https://github.com/openshift/oadp-operator/commit/93eb7621c44c320a3e5403a4ebad80c4e819421b) use the fedora container dv
  - [`2cbbe4b39c89`](https://github.com/openshift/oadp-operator/commit/2cbbe4b39c89daca317c2341828cf311eb0e5581) used tagged version of fedora
  - [`5ff5ef550b05`](https://github.com/openshift/oadp-operator/commit/5ff5ef550b050689fc9946e083bbfb6e043ad227) add annotation shell script
  - [`19a3343bddfd`](https://github.com/openshift/oadp-operator/commit/19a3343bddfd812bc7b1fb3c3c27091d2351fe41) update sc for vms
  - [`aa72d169875c`](https://github.com/openshift/oadp-operator/commit/aa72d169875cb3652af67fd1479b6570e4e66036) update clean up script
  - [`02ff08ab2825`](https://github.com/openshift/oadp-operator/commit/02ff08ab282556a3e77ab30aca2eed223f3f7c21) update for win
  - [`a43385987452`](https://github.com/openshift/oadp-operator/commit/a43385987452766fe908c4fc00c71124945ac202) fix fedora user login
  - [`893d4d203e69`](https://github.com/openshift/oadp-operator/commit/893d4d203e692e2889b25e6fc99c2148c28645f1) use fedora 44 containerdisk
  - [`0ae37df0ed77`](https://github.com/openshift/oadp-operator/commit/0ae37df0ed77922f215f73bf50c2095a0c65bf1d) update from comments
  - [`fca7205015b4`](https://github.com/openshift/oadp-operator/commit/fca7205015b4c5edebb53188fda54c2bc3dc479c) Merge pull request #2174 from weshayutin/kubevirt-datamover-e2e

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `54d1934bbb11` → `728a8efb0883`
  - [`f53aac78ebc6`](https://github.com/migtools/oadp-non-admin/commit/f53aac78ebc6514baee87c983e33d6b75e2519a6) UPSTREAM: <drop>: Updating go modules
  - [`728a8efb0883`](https://github.com/migtools/oadp-non-admin/commit/728a8efb08838dbdc3e1858ebacc068b5a929e02) Merge pull request #347 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `f9a4a0870574` → `fca7205015b4`
  - [`747216b2093a`](https://github.com/openshift/oadp-operator/commit/747216b2093ab9a101c1370c07708d9deed52d84) UPSTREAM: <drop>: Updating go modules (#2231)
  - [`7966e63bb682`](https://github.com/openshift/oadp-operator/commit/7966e63bb682c7b7713ebfbea138dfdb76cbd68a) DNM, first pass at kubevirt-datamover e2e test
  - [`8e5c00eebef8`](https://github.com/openshift/oadp-operator/commit/8e5c00eebef8658c339662940fa5c4b7e60e3b52) DNM, first pass at kubevirt-datamover e2e, working locally
  - [`6f62e1c1caec`](https://github.com/openshift/oadp-operator/commit/6f62e1c1caeca58fea6e7decbbb3c82f8edaba36) print out kubevirt objects, and directions
  - [`0f4795a7d3d4`](https://github.com/openshift/oadp-operator/commit/0f4795a7d3d4424bfc2495c545abcec5de4e390c) add fedora
  - [`d8f51cb9f46e`](https://github.com/openshift/oadp-operator/commit/d8f51cb9f46ee1428afc7dfa0c968476d82934d9) fix lint
  - [`5a55941d1a7a`](https://github.com/openshift/oadp-operator/commit/5a55941d1a7a09df23476f725f9ea09efd24e3bb) need the kubevirt 1.8 release for kubevirtdm
  - [`5b7d41409027`](https://github.com/openshift/oadp-operator/commit/5b7d41409027f804316e47adabfdfbca4403c109) ensure namespace is clean
  - [`21da6e8f9c6a`](https://github.com/openshift/oadp-operator/commit/21da6e8f9c6aa8ce3113a244f37a46b34418032f) update, remove fedora cbt, it's not ready for ci
  - [`24a82f27c93c`](https://github.com/openshift/oadp-operator/commit/24a82f27c93ce20c3edf8a5280ef8e29305317ee) clean up and retest
  - [`463d6083ec14`](https://github.com/openshift/oadp-operator/commit/463d6083ec1440328abc3d7810d561e8512e915f) add clean up and centos
  - [`be65b5340dae`](https://github.com/openshift/oadp-operator/commit/be65b5340dae6bb954ed524c9537e8eec950936a) update readme
  - [`93eb7621c44c`](https://github.com/openshift/oadp-operator/commit/93eb7621c44c320a3e5403a4ebad80c4e819421b) use the fedora container dv
  - [`2cbbe4b39c89`](https://github.com/openshift/oadp-operator/commit/2cbbe4b39c89daca317c2341828cf311eb0e5581) used tagged version of fedora
  - [`5ff5ef550b05`](https://github.com/openshift/oadp-operator/commit/5ff5ef550b050689fc9946e083bbfb6e043ad227) add annotation shell script
  - [`19a3343bddfd`](https://github.com/openshift/oadp-operator/commit/19a3343bddfd812bc7b1fb3c3c27091d2351fe41) update sc for vms
  - [`aa72d169875c`](https://github.com/openshift/oadp-operator/commit/aa72d169875cb3652af67fd1479b6570e4e66036) update clean up script
  - [`02ff08ab2825`](https://github.com/openshift/oadp-operator/commit/02ff08ab282556a3e77ab30aca2eed223f3f7c21) update for win
  - [`a43385987452`](https://github.com/openshift/oadp-operator/commit/a43385987452766fe908c4fc00c71124945ac202) fix fedora user login
  - [`893d4d203e69`](https://github.com/openshift/oadp-operator/commit/893d4d203e692e2889b25e6fc99c2148c28645f1) use fedora 44 containerdisk
  - [`0ae37df0ed77`](https://github.com/openshift/oadp-operator/commit/0ae37df0ed77922f215f73bf50c2095a0c65bf1d) update from comments
  - [`fca7205015b4`](https://github.com/openshift/oadp-operator/commit/fca7205015b4c5edebb53188fda54c2bc3dc479c) Merge pull request #2174 from weshayutin/kubevirt-datamover-e2e

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `9169b8d1bbfb` → `779bb0664fac`
  - [`b962cc4ea2a7`](https://github.com/migtools/kubevirt-datamover-controller/commit/b962cc4ea2a73f713693e756492155b22fa2bfef) refactor: Move object store initialization logic to uploader package
  - [`798dcf1de702`](https://github.com/migtools/kubevirt-datamover-controller/commit/798dcf1de702bb55bf2fe7735c2e4b167b8ca781) fix: Update KubeVirtDataUpload tests to use uploader.GetCredentialsFromBSL
  - [`10436c04c8bd`](https://github.com/migtools/kubevirt-datamover-controller/commit/10436c04c8bd336539c7acb344034c08676cd768) update tests for refactor
  - [`f0039cd6305f`](https://github.com/migtools/kubevirt-datamover-controller/commit/f0039cd6305f47c2ae180c6d802ac119741e478d) feat: Expose object store byte operations and refactor callers
  - [`82605de78cf7`](https://github.com/migtools/kubevirt-datamover-controller/commit/82605de78cf7173d49d014a12a667e458587ac23) refactor: Call exported GetObjectBytes function
  - [`4c3123718f0f`](https://github.com/migtools/kubevirt-datamover-controller/commit/4c3123718f0f8ca7f5bd244d36d36bf118b4e5ae) remove unused imports
  - [`e7792bea1596`](https://github.com/migtools/kubevirt-datamover-controller/commit/e7792bea15964031304c6a0c04ea57f2d0c82584) higher level API calls for updating s3 artifacts
  - [`10e123371dfd`](https://github.com/migtools/kubevirt-datamover-controller/commit/10e123371dfda7bfaef0115551b67cb3192353f0) remove unused return val from GetVMBackupManifest
  - [`5c78a9d3372a`](https://github.com/migtools/kubevirt-datamover-controller/commit/5c78a9d3372accd988a31389dbd58063e9f61b6f) refactor: Simplify CheckpointChain to string slice
  - [`422f54477a47`](https://github.com/migtools/kubevirt-datamover-controller/commit/422f54477a47b37f23881c6bd7901f7f75d68bb2) feat: Add CheckpointIDs function to extract IDs
  - [`162f896117cf`](https://github.com/migtools/kubevirt-datamover-controller/commit/162f896117cf8371c2c84dfd84e1d8c8d94c75e8) updating VMBackupManifest checkpointChain
  - [`38ce5ca22deb`](https://github.com/migtools/kubevirt-datamover-controller/commit/38ce5ca22debdf8c002ce3919daf11d6ce05097c) allow for deleting qcow files
  - [`b3d1e41a68ad`](https://github.com/migtools/kubevirt-datamover-controller/commit/b3d1e41a68adc4540b650a741ccd5e9c9eaca8b0) fix lint
  - [`4b1b4d032a2d`](https://github.com/migtools/kubevirt-datamover-controller/commit/4b1b4d032a2d66e9402932d80b6cd82e88d740bc) fixed arg ordering bug
  - [`dafeea876dc9`](https://github.com/migtools/kubevirt-datamover-controller/commit/dafeea876dc96568ecc15d31fb4668b803399c97) fixed another arg ordering bug
  - [`91db1b069efd`](https://github.com/migtools/kubevirt-datamover-controller/commit/91db1b069efdcc3c01d37126da14462d63ceab8b) fixed param ordering again
  - [`a73f702a5e24`](https://github.com/migtools/kubevirt-datamover-controller/commit/a73f702a5e24a9ed1eceed79d2947ba3fbf217f3) fixed copy-paste typos
  - [`6244a0728974`](https://github.com/migtools/kubevirt-datamover-controller/commit/6244a0728974ae9bcf92e0f2d19c5f1dab0c1c86) fixed some git merge errors
  - [`2fdee3a7ba35`](https://github.com/migtools/kubevirt-datamover-controller/commit/2fdee3a7ba35fd196c1a93dac47eec633312661b) don't swallow parse errors
  - [`ed5a0ef8193a`](https://github.com/migtools/kubevirt-datamover-controller/commit/ed5a0ef8193a6a1fc17de3d3dfe6305041be0553) UPSTREAM: <drop>: Updating go modules
  - [`2047892922b7`](https://github.com/migtools/kubevirt-datamover-controller/commit/2047892922b7b2ddbe231e933712023ac532afa4) Merge pull request #81 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`97ff8e732489`](https://github.com/migtools/kubevirt-datamover-controller/commit/97ff8e732489dcfb1b8c9ca99f7038f56b1abbd7) Merge branch 'oadp-1.6' into cherry-pick-70-to-oadp-1.6
  - [`779bb0664fac`](https://github.com/migtools/kubevirt-datamover-controller/commit/779bb0664fac565cb6073e8e7b3a64cb3cc1eb6f) Merge pull request #79 from openshift-cherrypick-robot/cherry-pick-70-to-oadp-1.6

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
