# OADP Rebase Status: oadp-dev

_Generated 2026-08-17 16:07 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**4/19 repos ready (21%)** | 17 errors | 1 warnings

### :white_check_mark: No open CVE fix PRs


## :construction: Wave 1 — Independent Dependencies (3/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO](https://github.com/project-velero/kopia/tree/$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-dev) | [1.25.8](https://github.com/migtools/kopia/blob/oadp-dev/go.mod) | — | ✅ | — | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-dev) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | 4 | [2026-08-17](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | — |
| [udistribution](https://github.com/migtools/udistribution/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main) | — | [✅](https://github.com/oadp-rebasebot/udistribution/tree/rebase-bot-main) | [1.23.0](https://github.com/migtools/udistribution/blob/main/go.mod) | — | ✅ | — | — | — |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-dev](https://github.com/migtools/kopia/tree/oadp-dev) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-dev) | [1.25.8](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-08-17](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/konflux.Dockerfile) |

**filebrowser**
- :chart_with_downwards_trend: `golang.org/x/image`: `v0.43.0` → `v0.44.0`
- :chart_with_downwards_trend: `golang.org/x/text`: `v0.38.0` → `v0.40.0`
- :chart_with_downwards_trend: `golang.org/x/crypto`: `v0.53.0` → `v0.54.0`
- :chart_with_downwards_trend: `github.com/asticode/go-astisub`: `v0.41.0` → `v0.42.0`
- :x: 4 direct deps downgraded vs upstream

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/2 | 1 | [2026-08-17](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-dev/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `81dddf4e925a` → `8961a5c645c9`
- :chart_with_downwards_trend: `google.golang.org/protobuf`: `v1.36.12-0.20260120151049-f2248ac996af` → `v1.36.12`
- :x: 1 direct deps downgraded vs upstream

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/kubevirt/kubevirt-velero-plugin/tree/main) | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-main) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/main/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | — |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | [#298](https://github.com/openshift/hypershift-oadp-plugin/pull/298) | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-main) | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/main/go.mod) | — | 0/1 | — | — | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/main/konflux.Dockerfile) |
| [velero-plugin-for-csi](https://github.com/openshift/velero-plugin-for-csi/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | — |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-aws/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev) | [#157](https://github.com/openshift/velero-plugin-for-aws/pull/157) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev) | [#68](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/68) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-dev) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-gcp/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev) | [#163](https://github.com/openshift/velero-plugin-for-gcp/pull/163) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-08-17](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/main): `c1eb1d016cd2` → `9835db7cd88f`

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/main): `e2178e7e7c29` → `9835db7cd88f`

**oadp-operator**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `b68c22afd36d` → `8961a5c645c9`

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `e2178e7e7c29` → `9835db7cd88f`

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `5cf28471570d` → `9835db7cd88f`

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev) | [#374](https://github.com/migtools/oadp-non-admin/pull/374) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/go.mod) | ❌ | 0/2 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev) | [#463](https://github.com/openshift/openshift-velero-plugin/pull/463) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev) | [#147](https://github.com/migtools/kubevirt-datamover-controller/pull/147) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | — |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev) | [#98](https://github.com/migtools/oadp-vm-file-restore/pull/98) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `5e9c79ae4b09` → `d4e20d753d1d`
  - [`ee1c692ed91e`](https://github.com/openshift/oadp-operator/commit/ee1c692ed91eb0d26c9e654077e661cb7380231a) add additive extraArgs for Velero server and node-agent (#2209)
  - [`edc84340826b`](https://github.com/openshift/oadp-operator/commit/edc84340826bf4fc7a1bbc276f54d2bd786b1c8b) address PR review: fix sensitive data logging, add key validation, document precedence
  - [`a604ddf906e8`](https://github.com/openshift/oadp-operator/commit/a604ddf906e858a65603d9072194fe96df8ca11f) Add e2e test for ImageStream backup with stale cross-namespace tag reference
  - [`080bd053c158`](https://github.com/openshift/oadp-operator/commit/080bd053c158ae1486a0929a3a2a94b0bfc7fa1a) UPSTREAM: <drop>: Updating go modules
  - [`a1ad375c6f99`](https://github.com/openshift/oadp-operator/commit/a1ad375c6f994dc602a883a4f19ccaf143e51509) UPSTREAM: <drop>: update Velero CRDs @ oadp-dev
  - [`7ca782705bac`](https://github.com/openshift/oadp-operator/commit/7ca782705bacfeb82d781a9173700e6614998073) UPSTREAM: <drop>: make bundle update
  - [`59be444102a9`](https://github.com/openshift/oadp-operator/commit/59be444102a94ef955e188a6284978b8a1f7eaf6) Merge pull request #2313 from kaovilai/e2e-ovp-443-imagestream-stale-tag
  - [`f63fc5915671`](https://github.com/openshift/oadp-operator/commit/f63fc5915671bd97bdc233aa2d6c9c158c03fd61) docs: fix broken links in README.md and update PARTNERS.md
  - [`2a24a6751599`](https://github.com/openshift/oadp-operator/commit/2a24a6751599e36f1f197c5649a110a4dbd1fe4d) docs: update config examples to use kopia uploader and fix errors
  - [`741ccb13f40e`](https://github.com/openshift/oadp-operator/commit/741ccb13f40e5124b06e89539cd9798753683e89) docs: move obsolete designs to docs/design/obsolete/ and update design docs
  - [`d9a068f0a5a5`](https://github.com/openshift/oadp-operator/commit/d9a068f0a5a5fa7bd30119688fe6132832ccaa45) docs: fix developer docs paths, typos, and outdated references
  - [`0ad7e5ed0f4d`](https://github.com/openshift/oadp-operator/commit/0ad7e5ed0f4daae107496f94c371a9f737a923fd) docs: fix examples links, add deprecation notes, and correct timelines
  - [`fca479d811ba`](https://github.com/openshift/oadp-operator/commit/fca479d811ba7feb20e3184292498bd25fe63c97) docs: add deprecation and context headers to blog posts
  - [`d56d3d7a2aa6`](https://github.com/openshift/oadp-operator/commit/d56d3d7a2aa6af2ca8da5704980f39a5df23542e) docs: remove obsolete documentation files
  - [`1d59f9503d0b`](https://github.com/openshift/oadp-operator/commit/1d59f9503d0b8df09c97e46189ea9ff861ac1b23) Merge branch 'docs/fix-developer' into docs/fix-links-and-typos
  - [`d36061d1d66c`](https://github.com/openshift/oadp-operator/commit/d36061d1d66c39d91bad3deb5373a99d11a6379d) Merge pull request #2333 from redhat-chai-bot/docs/fix-blogs
  - [`2ffca0e7d9ca`](https://github.com/openshift/oadp-operator/commit/2ffca0e7d9cace0c027cf5f2456e1940c6c067cf) docs: update PARTNERS.md branch ref to oadp-1.6 per review
  - [`8acf27fe6451`](https://github.com/openshift/oadp-operator/commit/8acf27fe64519e978871fe6bd62178a78f7ca09d) docs: update known_issues.md note per review
  - [`03e61dd06e52`](https://github.com/openshift/oadp-operator/commit/03e61dd06e52748fef2b5566a937d03ed99ec83f) Merge pull request #2332 from redhat-chai-bot/docs/fix-design
  - [`817e6f7141bf`](https://github.com/openshift/oadp-operator/commit/817e6f7141bf40c83df741477f4909a2e9471f17) Merge pull request #2335 from redhat-chai-bot/docs/fix-config
  - [`e87668ed63b1`](https://github.com/openshift/oadp-operator/commit/e87668ed63b12281036ce01b44c4dc6f40b68d98) Merge pull request #2336 from redhat-chai-bot/docs/remove-obsolete
  - [`05c394f38a68`](https://github.com/openshift/oadp-operator/commit/05c394f38a6825a45cc57f9fac607b9840655de0) update TROUBLESHOOTING.md to use oc oadp CLI instead of velero pod-exec alias
  - [`939cc59ae8e3`](https://github.com/openshift/oadp-operator/commit/939cc59ae8e3b7bd590c5e926524fca97f4ffb4b) Merge pull request #2334 from redhat-chai-bot/docs/fix-links-and-typos
  - [`46264ae20854`](https://github.com/openshift/oadp-operator/commit/46264ae20854ad61da383fc07280b19136b01dec) Merge pull request #2331 from redhat-chai-bot/docs/fix-examples
  - [`32cd3feb02a7`](https://github.com/openshift/oadp-operator/commit/32cd3feb02a7780a2194b608a914dbf39b7953e2) Merge pull request #2337 from NicholasYancey/docs-troubleshooting-oadp-cli
  - [`43c210d5f541`](https://github.com/openshift/oadp-operator/commit/43c210d5f54178c1d121d10bf2f9ea7141171c7d) Remove inactive users from OWNERS
  - [`6f5bb6c8a007`](https://github.com/openshift/oadp-operator/commit/6f5bb6c8a00775697e15507b4f30727f7ccc3c30) Merge pull request #2338 from redhat-chai-bot/remove-inactive-owners
  - [`6face9228c22`](https://github.com/openshift/oadp-operator/commit/6face9228c227c6486bc431c5bd7ab3bf3f6473a) Add missing image-producing repo badges to README
  - [`d7f7dc335d47`](https://github.com/openshift/oadp-operator/commit/d7f7dc335d47af007d771bd1d445d77e6927e03d) Merge pull request #2344 from redhat-chai-bot/add-missing-image-badges
  - [`8052cf3ad359`](https://github.com/openshift/oadp-operator/commit/8052cf3ad359ccf9f2b2fbf193d8496e0c824510) docs: add CI plugin image sync guidance to common.go
  - [`789130a5d301`](https://github.com/openshift/oadp-operator/commit/789130a5d30122d28b99e086e7f257e4bc934657) docs change, use oc oadp CLI instead of velero across remaining docs, fix restore logs command (#2347)
  - [`e8f0c8511bc5`](https://github.com/openshift/oadp-operator/commit/e8f0c8511bc55a9180f1534ef9670737e2992571) Add datadownloads RBAC to kubevirt-datamover ClusterRole
  - [`139b2ef4369a`](https://github.com/openshift/oadp-operator/commit/139b2ef4369adf43e7b68c0df58daa88e13de839) fix: use MergeFrom patch for DPA status update to avoid conflicts
  - [`0992b554e93c`](https://github.com/openshift/oadp-operator/commit/0992b554e93cd814b1f9ebce33311b48f28ebbe7) fix: correct comment on why MergeFrom patch avoids status conflicts
  - [`65aba4d162a5`](https://github.com/openshift/oadp-operator/commit/65aba4d162a554691d99db1c84ff8b3a14830a97) Merge pull request #2352 from kaovilai/wt/oadp-dev-20260804
  - [`0aa7038e0fd9`](https://github.com/openshift/oadp-operator/commit/0aa7038e0fd965f206c0358050a298b04982ab51) feat: use velero SA and add bound-sa-token volume for KDM controller
  - [`1c4c34228f6f`](https://github.com/openshift/oadp-operator/commit/1c4c34228f6feaeeb4405bce18287027b59a85b5) Merge pull request #2353 from kaovilai/issue-2236-dpa-reconcile-race
  - [`5b6f63705539`](https://github.com/openshift/oadp-operator/commit/5b6f637055393fc2e555bcc3fcbb88d3701da57a) Merge pull request #2349 from shubham-pampattiwar/feat/kdm-sts-bound-sa-token
  - [`24b9ba7a992f`](https://github.com/openshift/oadp-operator/commit/24b9ba7a992fca33de4a8283fdf3ff91cd7a3862) Add CRD-level key validation for ExtraArgs (CodeRabbit)
  - [`81bd0447c385`](https://github.com/openshift/oadp-operator/commit/81bd0447c385dd1b3c5d007f1811510e789ef63d) feat: expose staleDataUploadThreshold in DPA KubevirtDatamoverConfig
  - [`50677f36a538`](https://github.com/openshift/oadp-operator/commit/50677f36a5382a287cbed7554b2655ebf530e3bd) feat: add Azure Workload Identity support to kubevirt-datamover controller
  - [`7a3c9b0da0c5`](https://github.com/openshift/oadp-operator/commit/7a3c9b0da0c5d00d1b2f8e74615488a72b6056b2) Merge pull request #2230 from Shreyashxredhat/extraargs-velero-nodeagent
  - [`ea9340fabc7a`](https://github.com/openshift/oadp-operator/commit/ea9340fabc7ac77e7e4f901b896df412b4ca550b) Merge pull request #2362 from sseago/azure-sts
  - [`baeded1b1e5d`](https://github.com/openshift/oadp-operator/commit/baeded1b1e5d5785969c5e9169aa456066a43c41) Merge pull request #2361 from shubham-pampattiwar/feat/stale-du-threshold-config
  - [`110aad0fbb45`](https://github.com/openshift/oadp-operator/commit/110aad0fbb45ed03e079c1f5f1f5a4db78bf0225) Merge pull request #2346 from redhat-chai-bot/ci-plugin-image-sync-docs
  - [`d9d2e26846fb`](https://github.com/openshift/oadp-operator/commit/d9d2e26846fb2b1ce5e4bc299a09a57e9d4504bd) Merge remote-tracking branch 'upstream/oadp-dev' into pr2114-merge
  - [`cfe956ccca19`](https://github.com/openshift/oadp-operator/commit/cfe956ccca1990ded04527eacb8d07d55fd97dec) Update node-agent/velero test fixtures for velero NodeAffinity OS scheduling change
  - [`5ca837f9d72a`](https://github.com/openshift/oadp-operator/commit/5ca837f9d72af55a0e0cbd4d1e8f91c4504d1b8f) Bump vendored openshift/velero to merged rebase (velero#562)
  - [`d4e20d753d1d`](https://github.com/openshift/oadp-operator/commit/d4e20d753d1df7c568f1b5a3e4758371ff577b2a) Merge pull request #2114 from oadp-rebasebot/rebase-bot-oadp-dev
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`
- :x: no ci-operator config for branch oadp-dev in openshift/release

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `e2178e7e7c29` → `9835db7cd88f`

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `37c17dda0586` → `9835db7cd88f`

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:latest` (2026-08-17)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:latest` (2026-08-17)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:latest` (2026-08-17)

## :construction: Wave 5 — Final Dependents (1/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev) | [#81](https://github.com/openshift/oadp-must-gather/pull/81) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-dev) | [1.25.0 (tc 1.25.8)](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | ⚠️ 0/6 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev) | [#234](https://github.com/migtools/oadp-cli/pull/234) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-dev) | [1.25.0 (tc 1.25.8)](https://github.com/migtools/oadp-cli/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-08-17](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-dev) | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | — | [2026-08-17](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | — |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-dev): `4e222296abc4` → `6f2798f88e67`
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `d68148204751` → `d4e20d753d1d`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `584cf1148a74` → `9835db7cd88f`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `56ba9c6f9c7f` → ``
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-dev): `35c7b5331189` → ``
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `20bfabbfc7a0` → `8961a5c645c9`
- :warning: could not resolve 2 internal dep(s)

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-dev): `31a3bfc20310` → `6f2798f88e67`
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `f2f8c5ed3c61` → `d4e20d753d1d`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `5ef912f438f6` → `9835db7cd88f`
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `30d2789aa138` → `8961a5c645c9`

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-dev): `d1bbb9d5d32f` → `630a96768a1a`
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `2091b09b93bb` → `9835db7cd88f`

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
