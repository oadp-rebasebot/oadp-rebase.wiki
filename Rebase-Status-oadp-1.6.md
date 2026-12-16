# OADP Rebase Status: oadp-1.6

_Generated 2026-12-16 22:10 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**3/18 repos ready (16%)** | 20 errors

### :construction: Velero Tag Alignment

0/14 repos at or after `v1.18.5` (`54e8218e0bef`)

Latest `openshift/velero` commit: `ae4c1d24fc99`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ✅ | — | [rhel_9_golang_1.26](https://github.com/migtools/kopia/blob/oadp-1.6/konflux.Dockerfile) |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.23](https://github.com/filebrowser/filebrowser/tree/v2.63.23) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-12-16](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-12-16](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.5](https://github.com/velero-io/velero/tree/v1.18.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | [#623](https://github.com/openshift/velero/pull/623) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | diverged | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | 5 | [2026-12-16](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

**velero**
- :chart_with_downwards_trend: `golang.org/x/mod`: `v0.41.0` → `v0.42.0`
- :chart_with_downwards_trend: `go.yaml.in/yaml/v3`: `v3.0.4` → `v3.0.5`
- :chart_with_downwards_trend: `github.com/stretchr/testify`: `v1.11.1` → `v1.12.1`
- :chart_with_downwards_trend: `golang.org/x/sys`: `v0.49.0` → `v0.50.0`
- :chart_with_downwards_trend: `golang.org/x/text`: `v0.43.0` → `v0.44.0`
- :x: upstream https://github.com/velero-io/velero:v1.18.5 has 18 commit(s) not in openshift/velero:oadp-1.6
- :x: 5 direct deps downgraded vs upstream

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-12-16](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.5](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | diverged | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.5](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | diverged | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.5](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | diverged | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | 1 | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `47fc4a34751a` → `edc0f1c343b1`
  - [`c698479f7fda`](https://github.com/migtools/kopia/commit/c698479f7fdaedcd0f884769bf1193e83bf1591d) ci: disable quay binaries push workflow
  - [`f83e62070a5d`](https://github.com/migtools/kopia/commit/f83e62070a5dc7db7b75aa0f571f29bf369012dc) Merge pull request #62 from migtools/ci/disable-quay-push-1.6
  - [`870faaef8bc0`](https://github.com/migtools/kopia/commit/870faaef8bc059aeca12886e30c7b344a0a9b79e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9582f78fbeb0`](https://github.com/migtools/kopia/commit/9582f78fbeb0635925bad9b049a2c38e374cfc74) Merge pull request #69 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`0b8155cc4594`](https://github.com/migtools/kopia/commit/0b8155cc459453bebdc7c23783657c82204ee2f5) Fix 3 CVEs
  - [`3e62d15b4ad9`](https://github.com/migtools/kopia/commit/3e62d15b4ad99ff69dc013100344bb19a3e611be) Merge pull request #71 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261210-1
  - [`214a888b4d62`](https://github.com/migtools/kopia/commit/214a888b4d62d9e3f3235fe93532eb63fadaa334) Fix 1 CVEs
  - [`edc0f1c343b1`](https://github.com/migtools/kopia/commit/edc0f1c343b1238c4ac30c0df150d93195207780) Merge pull request #72 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261211-1

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
- :x: upstream https://github.com/velero-io/velero-plugin-for-aws:v1.14.5 has 4 commit(s) not in openshift/velero-plugin-for-aws:oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
- :x: upstream https://github.com/velero-io/velero-plugin-for-microsoft-azure:v1.14.5 has 5 commit(s) not in openshift/velero-plugin-for-microsoft-azure:oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
- :chart_with_downwards_trend: `github.com/stretchr/testify`: `v1.11.1` → `v1.12.1`
- :x: upstream https://github.com/velero-io/velero-plugin-for-gcp:v1.14.5 has 2 commit(s) not in openshift/velero-plugin-for-gcp:oadp-1.6
- :x: 1 direct deps downgraded vs upstream

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/2 | — | [2026-12-16](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-12-16](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `2d9a5c464972` → `cee15b85b0cf`
  - [`af03780db438`](https://github.com/openshift/oadp-operator/commit/af03780db438efc2f3c0fb472d2f1628813b3a11) Add akarol to OWNERS
  - [`483de5e05055`](https://github.com/openshift/oadp-operator/commit/483de5e05055352af7500c46bf40f5b9b447ddb8) Merge pull request #2507 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`73ba48cbe4e9`](https://github.com/openshift/oadp-operator/commit/73ba48cbe4e9ad397e7ceb26f97a468427d0f32a) Fall back to pinned HCO release on clusters too old for nightly
  - [`a60ab5c312f9`](https://github.com/openshift/oadp-operator/commit/a60ab5c312f983d67f7777f599357a569609f336) fix: retry AWS bucket region discovery on transient S3 errors
  - [`b67bfef0008c`](https://github.com/openshift/oadp-operator/commit/b67bfef0008c4e00460296ced413c6911aa925b0) fix: bound each AWS bucket region lookup attempt with a timeout
  - [`e4f370a52492`](https://github.com/openshift/oadp-operator/commit/e4f370a5249221fcc8a58f32b66a8aca9d63e63f) fix(virt-kdm-e2e): detect event-only kubevirt flake in VMB backup-type polls
  - [`1e77c8061b46`](https://github.com/openshift/oadp-operator/commit/1e77c8061b46fc7c4f639a4d8657a7e9fb7194c5) fix(e2e): read VMB backup type from status.includedVolumes[].type
  - [`492ca2b2fee1`](https://github.com/openshift/oadp-operator/commit/492ca2b2fee1618c8b56ac743ddc024a6114a752) test(virt-kdm-e2e): pend max-limit fallback spec on oadp-1.6 until KDM #256
  - [`80486a9860cc`](https://github.com/openshift/oadp-operator/commit/80486a9860cc3fea5e1582a907dfcec83301514f) Merge pull request #2547 from kaovilai/t3/flake-detection-events-1.6
  - [`cdde9ffc744b`](https://github.com/openshift/oadp-operator/commit/cdde9ffc744bed2874f385dbf5d5adef8b0d4d3f) Merge pull request #2542 from kaovilai/hco-nightly-min-kube-fallback-1.6
  - [`4ea44ff5c238`](https://github.com/openshift/oadp-operator/commit/4ea44ff5c2383b76343c3e9d68efbe89e1d35d5e) revert(e2e): read VMB backup type from status.type, not status.includedVolumes
  - [`760768182fc9`](https://github.com/openshift/oadp-operator/commit/760768182fc93c04f9c79b2208393cc6e9b9e00b) tests/e2e: increase VeleroPodIsRunning timeout in BSL CA cert test
  - [`cbf45e0d89e5`](https://github.com/openshift/oadp-operator/commit/cbf45e0d89e5a833ee0aaa81d61946bf38039bb9) Merge pull request #2552 from redhat-chai-bot/oadp-operator-revert-includedvolumes-1.6
  - [`e72af83c135e`](https://github.com/openshift/oadp-operator/commit/e72af83c135e58b5a41af28964bda1be5c5dc9ef) Merge pull request #2553 from openshift-cherrypick-robot/cherry-pick-2550-to-oadp-1.6
  - [`6e285898ccac`](https://github.com/openshift/oadp-operator/commit/6e285898ccac281c1b211e960d59c626fb2f1add) Merge pull request #2545 from kaovilai/cherry-pick-2515-to-oadp-1.6
  - [`db91a206c4e3`](https://github.com/openshift/oadp-operator/commit/db91a206c4e372aa787eb78b3fdf25ec62a6ab47) Bump CSV metadata to v1.6.3
  - [`cee15b85b0cf`](https://github.com/openshift/oadp-operator/commit/cee15b85b0cff251c2688c953a0e6e87c7d51dcf) Merge pull request #2561 from redhat-chai-bot/oadp-operator-bump-csv-1.6.3
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `2d9a5c464972` → `cee15b85b0cf`
  - [`af03780db438`](https://github.com/openshift/oadp-operator/commit/af03780db438efc2f3c0fb472d2f1628813b3a11) Add akarol to OWNERS
  - [`483de5e05055`](https://github.com/openshift/oadp-operator/commit/483de5e05055352af7500c46bf40f5b9b447ddb8) Merge pull request #2507 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`73ba48cbe4e9`](https://github.com/openshift/oadp-operator/commit/73ba48cbe4e9ad397e7ceb26f97a468427d0f32a) Fall back to pinned HCO release on clusters too old for nightly
  - [`a60ab5c312f9`](https://github.com/openshift/oadp-operator/commit/a60ab5c312f983d67f7777f599357a569609f336) fix: retry AWS bucket region discovery on transient S3 errors
  - [`b67bfef0008c`](https://github.com/openshift/oadp-operator/commit/b67bfef0008c4e00460296ced413c6911aa925b0) fix: bound each AWS bucket region lookup attempt with a timeout
  - [`e4f370a52492`](https://github.com/openshift/oadp-operator/commit/e4f370a5249221fcc8a58f32b66a8aca9d63e63f) fix(virt-kdm-e2e): detect event-only kubevirt flake in VMB backup-type polls
  - [`1e77c8061b46`](https://github.com/openshift/oadp-operator/commit/1e77c8061b46fc7c4f639a4d8657a7e9fb7194c5) fix(e2e): read VMB backup type from status.includedVolumes[].type
  - [`492ca2b2fee1`](https://github.com/openshift/oadp-operator/commit/492ca2b2fee1618c8b56ac743ddc024a6114a752) test(virt-kdm-e2e): pend max-limit fallback spec on oadp-1.6 until KDM #256
  - [`80486a9860cc`](https://github.com/openshift/oadp-operator/commit/80486a9860cc3fea5e1582a907dfcec83301514f) Merge pull request #2547 from kaovilai/t3/flake-detection-events-1.6
  - [`cdde9ffc744b`](https://github.com/openshift/oadp-operator/commit/cdde9ffc744bed2874f385dbf5d5adef8b0d4d3f) Merge pull request #2542 from kaovilai/hco-nightly-min-kube-fallback-1.6
  - [`4ea44ff5c238`](https://github.com/openshift/oadp-operator/commit/4ea44ff5c2383b76343c3e9d68efbe89e1d35d5e) revert(e2e): read VMB backup type from status.type, not status.includedVolumes
  - [`760768182fc9`](https://github.com/openshift/oadp-operator/commit/760768182fc93c04f9c79b2208393cc6e9b9e00b) tests/e2e: increase VeleroPodIsRunning timeout in BSL CA cert test
  - [`cbf45e0d89e5`](https://github.com/openshift/oadp-operator/commit/cbf45e0d89e5a833ee0aaa81d61946bf38039bb9) Merge pull request #2552 from redhat-chai-bot/oadp-operator-revert-includedvolumes-1.6
  - [`e72af83c135e`](https://github.com/openshift/oadp-operator/commit/e72af83c135e58b5a41af28964bda1be5c5dc9ef) Merge pull request #2553 from openshift-cherrypick-robot/cherry-pick-2550-to-oadp-1.6
  - [`6e285898ccac`](https://github.com/openshift/oadp-operator/commit/6e285898ccac281c1b211e960d59c626fb2f1add) Merge pull request #2545 from kaovilai/cherry-pick-2515-to-oadp-1.6
  - [`db91a206c4e3`](https://github.com/openshift/oadp-operator/commit/db91a206c4e372aa787eb78b3fdf25ec62a6ab47) Bump CSV metadata to v1.6.3
  - [`cee15b85b0cf`](https://github.com/openshift/oadp-operator/commit/cee15b85b0cff251c2688c953a0e6e87c7d51dcf) Merge pull request #2561 from redhat-chai-bot/oadp-operator-bump-csv-1.6.3
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-12-16)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-12-16)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-12-16)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/6 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 1/2 | — | [2026-12-16](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `2d9a5c464972` → `cee15b85b0cf`
  - [`af03780db438`](https://github.com/openshift/oadp-operator/commit/af03780db438efc2f3c0fb472d2f1628813b3a11) Add akarol to OWNERS
  - [`483de5e05055`](https://github.com/openshift/oadp-operator/commit/483de5e05055352af7500c46bf40f5b9b447ddb8) Merge pull request #2507 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`73ba48cbe4e9`](https://github.com/openshift/oadp-operator/commit/73ba48cbe4e9ad397e7ceb26f97a468427d0f32a) Fall back to pinned HCO release on clusters too old for nightly
  - [`a60ab5c312f9`](https://github.com/openshift/oadp-operator/commit/a60ab5c312f983d67f7777f599357a569609f336) fix: retry AWS bucket region discovery on transient S3 errors
  - [`b67bfef0008c`](https://github.com/openshift/oadp-operator/commit/b67bfef0008c4e00460296ced413c6911aa925b0) fix: bound each AWS bucket region lookup attempt with a timeout
  - [`e4f370a52492`](https://github.com/openshift/oadp-operator/commit/e4f370a5249221fcc8a58f32b66a8aca9d63e63f) fix(virt-kdm-e2e): detect event-only kubevirt flake in VMB backup-type polls
  - [`1e77c8061b46`](https://github.com/openshift/oadp-operator/commit/1e77c8061b46fc7c4f639a4d8657a7e9fb7194c5) fix(e2e): read VMB backup type from status.includedVolumes[].type
  - [`492ca2b2fee1`](https://github.com/openshift/oadp-operator/commit/492ca2b2fee1618c8b56ac743ddc024a6114a752) test(virt-kdm-e2e): pend max-limit fallback spec on oadp-1.6 until KDM #256
  - [`80486a9860cc`](https://github.com/openshift/oadp-operator/commit/80486a9860cc3fea5e1582a907dfcec83301514f) Merge pull request #2547 from kaovilai/t3/flake-detection-events-1.6
  - [`cdde9ffc744b`](https://github.com/openshift/oadp-operator/commit/cdde9ffc744bed2874f385dbf5d5adef8b0d4d3f) Merge pull request #2542 from kaovilai/hco-nightly-min-kube-fallback-1.6
  - [`4ea44ff5c238`](https://github.com/openshift/oadp-operator/commit/4ea44ff5c2383b76343c3e9d68efbe89e1d35d5e) revert(e2e): read VMB backup type from status.type, not status.includedVolumes
  - [`760768182fc9`](https://github.com/openshift/oadp-operator/commit/760768182fc93c04f9c79b2208393cc6e9b9e00b) tests/e2e: increase VeleroPodIsRunning timeout in BSL CA cert test
  - [`cbf45e0d89e5`](https://github.com/openshift/oadp-operator/commit/cbf45e0d89e5a833ee0aaa81d61946bf38039bb9) Merge pull request #2552 from redhat-chai-bot/oadp-operator-revert-includedvolumes-1.6
  - [`e72af83c135e`](https://github.com/openshift/oadp-operator/commit/e72af83c135e58b5a41af28964bda1be5c5dc9ef) Merge pull request #2553 from openshift-cherrypick-robot/cherry-pick-2550-to-oadp-1.6
  - [`6e285898ccac`](https://github.com/openshift/oadp-operator/commit/6e285898ccac281c1b211e960d59c626fb2f1add) Merge pull request #2545 from kaovilai/cherry-pick-2515-to-oadp-1.6
  - [`db91a206c4e3`](https://github.com/openshift/oadp-operator/commit/db91a206c4e372aa787eb78b3fdf25ec62a6ab47) Bump CSV metadata to v1.6.3
  - [`cee15b85b0cf`](https://github.com/openshift/oadp-operator/commit/cee15b85b0cff251c2688c953a0e6e87c7d51dcf) Merge pull request #2561 from redhat-chai-bot/oadp-operator-bump-csv-1.6.3
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.6): `616512f2dee8` → `ad8af5afc382`
  - [`31e761b3436d`](https://github.com/openshift/restic/commit/31e761b3436d1627e607df3d46dace9e9bd15382) ci: disable upstream tests workflow
  - [`e808d4d5a3b2`](https://github.com/openshift/restic/commit/e808d4d5a3b2033a4163cf7b9b97717fc61c0c2a) Merge pull request #76 from kaovilai/ci/disable-tests-workflow-oadp-1.6
  - [`d8ed74e5fbb5`](https://github.com/openshift/restic/commit/d8ed74e5fbb5320a4e4c6a351e03677269d87e4c) Fix 3 CVEs
  - [`30ea6052087d`](https://github.com/openshift/restic/commit/30ea6052087d2915cc61d6a8622941f063d3768e) Merge pull request #83 from oadp-rebasebot/cve-fix/restic/oadp-1.6/20261210-1
  - [`9a6cff94549f`](https://github.com/openshift/restic/commit/9a6cff94549f17ed031b143b427c82a851df511a) Fix 1 CVEs
  - [`ad8af5afc382`](https://github.com/openshift/restic/commit/ad8af5afc382decd513825d613fdbf871a30a5fb) Merge pull request #84 from oadp-rebasebot/cve-fix/restic/oadp-1.6/20261211-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `47fc4a34751a` → `edc0f1c343b1`
  - [`c698479f7fda`](https://github.com/migtools/kopia/commit/c698479f7fdaedcd0f884769bf1193e83bf1591d) ci: disable quay binaries push workflow
  - [`f83e62070a5d`](https://github.com/migtools/kopia/commit/f83e62070a5dc7db7b75aa0f571f29bf369012dc) Merge pull request #62 from migtools/ci/disable-quay-push-1.6
  - [`870faaef8bc0`](https://github.com/migtools/kopia/commit/870faaef8bc059aeca12886e30c7b344a0a9b79e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9582f78fbeb0`](https://github.com/migtools/kopia/commit/9582f78fbeb0635925bad9b049a2c38e374cfc74) Merge pull request #69 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`0b8155cc4594`](https://github.com/migtools/kopia/commit/0b8155cc459453bebdc7c23783657c82204ee2f5) Fix 3 CVEs
  - [`3e62d15b4ad9`](https://github.com/migtools/kopia/commit/3e62d15b4ad99ff69dc013100344bb19a3e611be) Merge pull request #71 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261210-1
  - [`214a888b4d62`](https://github.com/migtools/kopia/commit/214a888b4d62d9e3f3235fe93532eb63fadaa334) Fix 1 CVEs
  - [`edc0f1c343b1`](https://github.com/migtools/kopia/commit/edc0f1c343b1238c4ac30c0df150d93195207780) Merge pull request #72 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261211-1

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `2d9a5c464972` → `cee15b85b0cf`
  - [`af03780db438`](https://github.com/openshift/oadp-operator/commit/af03780db438efc2f3c0fb472d2f1628813b3a11) Add akarol to OWNERS
  - [`483de5e05055`](https://github.com/openshift/oadp-operator/commit/483de5e05055352af7500c46bf40f5b9b447ddb8) Merge pull request #2507 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`73ba48cbe4e9`](https://github.com/openshift/oadp-operator/commit/73ba48cbe4e9ad397e7ceb26f97a468427d0f32a) Fall back to pinned HCO release on clusters too old for nightly
  - [`a60ab5c312f9`](https://github.com/openshift/oadp-operator/commit/a60ab5c312f983d67f7777f599357a569609f336) fix: retry AWS bucket region discovery on transient S3 errors
  - [`b67bfef0008c`](https://github.com/openshift/oadp-operator/commit/b67bfef0008c4e00460296ced413c6911aa925b0) fix: bound each AWS bucket region lookup attempt with a timeout
  - [`e4f370a52492`](https://github.com/openshift/oadp-operator/commit/e4f370a5249221fcc8a58f32b66a8aca9d63e63f) fix(virt-kdm-e2e): detect event-only kubevirt flake in VMB backup-type polls
  - [`1e77c8061b46`](https://github.com/openshift/oadp-operator/commit/1e77c8061b46fc7c4f639a4d8657a7e9fb7194c5) fix(e2e): read VMB backup type from status.includedVolumes[].type
  - [`492ca2b2fee1`](https://github.com/openshift/oadp-operator/commit/492ca2b2fee1618c8b56ac743ddc024a6114a752) test(virt-kdm-e2e): pend max-limit fallback spec on oadp-1.6 until KDM #256
  - [`80486a9860cc`](https://github.com/openshift/oadp-operator/commit/80486a9860cc3fea5e1582a907dfcec83301514f) Merge pull request #2547 from kaovilai/t3/flake-detection-events-1.6
  - [`cdde9ffc744b`](https://github.com/openshift/oadp-operator/commit/cdde9ffc744bed2874f385dbf5d5adef8b0d4d3f) Merge pull request #2542 from kaovilai/hco-nightly-min-kube-fallback-1.6
  - [`4ea44ff5c238`](https://github.com/openshift/oadp-operator/commit/4ea44ff5c2383b76343c3e9d68efbe89e1d35d5e) revert(e2e): read VMB backup type from status.type, not status.includedVolumes
  - [`760768182fc9`](https://github.com/openshift/oadp-operator/commit/760768182fc93c04f9c79b2208393cc6e9b9e00b) tests/e2e: increase VeleroPodIsRunning timeout in BSL CA cert test
  - [`cbf45e0d89e5`](https://github.com/openshift/oadp-operator/commit/cbf45e0d89e5a833ee0aaa81d61946bf38039bb9) Merge pull request #2552 from redhat-chai-bot/oadp-operator-revert-includedvolumes-1.6
  - [`e72af83c135e`](https://github.com/openshift/oadp-operator/commit/e72af83c135e58b5a41af28964bda1be5c5dc9ef) Merge pull request #2553 from openshift-cherrypick-robot/cherry-pick-2550-to-oadp-1.6
  - [`6e285898ccac`](https://github.com/openshift/oadp-operator/commit/6e285898ccac281c1b211e960d59c626fb2f1add) Merge pull request #2545 from kaovilai/cherry-pick-2515-to-oadp-1.6
  - [`db91a206c4e3`](https://github.com/openshift/oadp-operator/commit/db91a206c4e372aa787eb78b3fdf25ec62a6ab47) Bump CSV metadata to v1.6.3
  - [`cee15b85b0cf`](https://github.com/openshift/oadp-operator/commit/cee15b85b0cff251c2688c953a0e6e87c7d51dcf) Merge pull request #2561 from redhat-chai-bot/oadp-operator-bump-csv-1.6.3
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `47fc4a34751a` → `edc0f1c343b1`
  - [`c698479f7fda`](https://github.com/migtools/kopia/commit/c698479f7fdaedcd0f884769bf1193e83bf1591d) ci: disable quay binaries push workflow
  - [`f83e62070a5d`](https://github.com/migtools/kopia/commit/f83e62070a5dc7db7b75aa0f571f29bf369012dc) Merge pull request #62 from migtools/ci/disable-quay-push-1.6
  - [`870faaef8bc0`](https://github.com/migtools/kopia/commit/870faaef8bc059aeca12886e30c7b344a0a9b79e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9582f78fbeb0`](https://github.com/migtools/kopia/commit/9582f78fbeb0635925bad9b049a2c38e374cfc74) Merge pull request #69 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`0b8155cc4594`](https://github.com/migtools/kopia/commit/0b8155cc459453bebdc7c23783657c82204ee2f5) Fix 3 CVEs
  - [`3e62d15b4ad9`](https://github.com/migtools/kopia/commit/3e62d15b4ad99ff69dc013100344bb19a3e611be) Merge pull request #71 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261210-1
  - [`214a888b4d62`](https://github.com/migtools/kopia/commit/214a888b4d62d9e3f3235fe93532eb63fadaa334) Fix 1 CVEs
  - [`edc0f1c343b1`](https://github.com/migtools/kopia/commit/edc0f1c343b1238c4ac30c0df150d93195207780) Merge pull request #72 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261211-1

**kubevirt-datamover-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `ae4c1d24fc99`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6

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
