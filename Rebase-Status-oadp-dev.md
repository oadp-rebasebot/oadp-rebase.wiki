# OADP Rebase Status: oadp-dev

_Generated 2026-12-24 06:20 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**8/19 repos ready (42%)** | 17 errors

### :shield: Open CVE Fix PRs (3)

| Repo | PR | Opened |
| --- | --- | --- |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [#2539 fix(CVE-2026-116591): upgrade github.com/klauspost/compress v1.18.6 -> v1.20.2](https://github.com/openshift/oadp-operator/pull/2539) | 2026-11-06 |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [#2536 fix(CVE-2026-84303): upgrade google.golang.org/grpc v1.82.1 -> v1.83.1](https://github.com/openshift/oadp-operator/pull/2536) | 2026-11-05 |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [#2535 fix(CVE-2026-81870): upgrade go.opentelemetry.io/otel/sdk v1.44.0 -> v1.45.0](https://github.com/openshift/oadp-operator/pull/2535) | 2026-11-05 |


## :construction: Wave 1 — Independent Dependencies (3/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO](https://github.com/project-velero/kopia/tree/$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-dev) | — | [1.25.8](https://github.com/migtools/kopia/blob/oadp-dev/go.mod) | — | ✅ | — | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-dev) | diverged | [1.27.0](https://github.com/migtools/filebrowser/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | 4 | [2026-12-24](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/filebrowser/blob/oadp-dev/konflux.Dockerfile) |
| [udistribution](https://github.com/migtools/udistribution/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main) | — | [✅](https://github.com/oadp-rebasebot/udistribution/tree/rebase-bot-main) | — | [1.26.0](https://github.com/migtools/udistribution/blob/main/go.mod) | — | ✅ | — | — | — |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-dev](https://github.com/migtools/kopia/tree/oadp-dev) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-dev) | ✅ | [1.26.0](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-12-24](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/konflux.Dockerfile) |

**filebrowser**
- :chart_with_downwards_trend: `golang.org/x/text`: `v0.38.0` → `v0.40.0`
- :chart_with_downwards_trend: `github.com/asticode/go-astisub`: `v0.41.0` → `v0.42.0`
- :chart_with_downwards_trend: `golang.org/x/crypto`: `v0.53.0` → `v0.54.0`
- :chart_with_downwards_trend: `golang.org/x/image`: `v0.43.0` → `v0.44.0`
- :x: upstream https://github.com/filebrowser/filebrowser:master has 49 commit(s) not in migtools/filebrowser:oadp-dev
- :x: 4 direct deps downgraded vs upstream

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | 1 | [2026-12-24](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.27](https://github.com/openshift/velero/blob/oadp-dev/konflux.Dockerfile) |

**velero**
- :chart_with_downwards_trend: `github.com/gobwas/glob`: `v0.2.3` → `v1.1.0`
- :x: upstream https://github.com/velero-io/velero:main has 59 commit(s) not in openshift/velero:oadp-dev
- :x: 1 direct deps downgraded vs upstream

## :construction: Wave 3 — Plugins and Operator (3/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/kubevirt/kubevirt-velero-plugin/tree/main) | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-main) | diverged | [1.27](https://github.com/migtools/kubevirt-velero-plugin/blob/main/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | ✅ | ❌ | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-velero-plugin/blob/main/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-main) | — | [1.27](https://github.com/openshift/hypershift-oadp-plugin/blob/main/go.mod) | — | 1/1 | — | — | [golang-builder-v1.26-rhel9](https://github.com/openshift/hypershift-oadp-plugin/blob/main/konflux.Dockerfile) |
| [velero-plugin-for-csi](https://github.com/openshift/velero-plugin-for-csi/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/oadp-operator/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-12-24](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | — |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-aws/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | 4 | [2026-12-24](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | — | [2026-12-24](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | ✅ | ❌ | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-gcp/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-12-24](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :package: [kubevirt-velero-plugin](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags): missing `:latest`
- :x: upstream https://github.com/kubevirt/kubevirt-velero-plugin:main has 16 commit(s) not in migtools/kubevirt-velero-plugin:main
- :x: no images found with tag latest on quay.io; push upstream images

**velero-plugin-for-aws**
- :chart_with_downwards_trend: `github.com/aws/aws-sdk-go-v2/service/s3`: `v1.101.0` → `v1.116.0`
- :chart_with_downwards_trend: `github.com/aws/smithy-go`: `v1.27.1` → `v1.28.9`
- :chart_with_downwards_trend: `github.com/aws/aws-sdk-go-v2`: `v1.41.12` → `v1.48.0`
- :chart_with_downwards_trend: `github.com/aws/aws-sdk-go-v2/config`: `v1.32.17` → `v1.33.21`
- :x: upstream https://github.com/velero-io/velero-plugin-for-aws:main has 4 commit(s) not in openshift/velero-plugin-for-aws:oadp-dev
- :x: 4 direct deps downgraded vs upstream

**velero-plugin-for-microsoft-azure**
- :package: [velero-plugin-for-microsoft-azure](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags): missing `:latest`
- :x: upstream https://github.com/velero-io/velero-plugin-for-microsoft-azure:main has 2 commit(s) not in openshift/velero-plugin-for-microsoft-azure:oadp-dev
- :x: no images found with tag latest on quay.io; push upstream images

**velero-plugin-for-gcp**
- :x: upstream https://github.com/velero-io/velero-plugin-for-gcp:main has 2 commit(s) not in openshift/velero-plugin-for-gcp:oadp-dev

## :construction: Wave 4 — Downstream Controllers (2/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/go.mod) | ❌ | 1/2 | — | [2026-12-24](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.27](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/2 | — | [2026-12-24](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 1/1 | — | [2026-12-24](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-dev/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | — | [2026-12-24](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.27](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `173acb6f5b10` → `d312bf9379dd`
  - [`5232502708a8`](https://github.com/openshift/oadp-operator/commit/5232502708a89ba130609bd8d269c5a6b88ecf0d) docs: add design proposal for AllNamespaces install mode
  - [`58f36a79624b`](https://github.com/openshift/oadp-operator/commit/58f36a79624b71cc93dd18e813e372fa2e627a44) docs: present channels and packages as open delivery options
  - [`c195387cf5f5`](https://github.com/openshift/oadp-operator/commit/c195387cf5f51c9ecdf7d4c3cf4ed077837adaf6) docs: simplify plan — AllNamespaces as install mode only
  - [`3bd49f077831`](https://github.com/openshift/oadp-operator/commit/3bd49f077831147712519adc946e19159326d213) docs: merge CSV change into build infra phase
  - [`4d9cb4feef32`](https://github.com/openshift/oadp-operator/commit/4d9cb4feef32ba5ea6afd90edcda2c1903fd69e3) docs: commit to channel approach, add upgrade path rationale
  - [`ba0713e845e9`](https://github.com/openshift/oadp-operator/commit/ba0713e845e9a10db029bd872cac7a3079c1f404) docs: add deploy+CI phase before test scenarios
  - [`d1c375657dce`](https://github.com/openshift/oadp-operator/commit/d1c375657dcef902307933db4fe62fcf56e831eb) docs: address CodeRabbit review feedback
  - [`87b287e3b333`](https://github.com/openshift/oadp-operator/commit/87b287e3b333608eadab2e09d4a34b0f0b8d0ee1) docs: rewrite plan for single-CSV approach
  - [`b6360a25e938`](https://github.com/openshift/oadp-operator/commit/b6360a25e9380ec4b9b0f3735d95b69efe0de4b1) docs: incorporate review feedback and dual-mode test results
  - [`a3469b153fb4`](https://github.com/openshift/oadp-operator/commit/a3469b153fb44d3ecad2d4938701d3824b1c43a6) docs: add Phase 3 for AllNamespaces install e2e tests
  - [`ec5bcde1abac`](https://github.com/openshift/oadp-operator/commit/ec5bcde1abacc793f287e9246eef40f5c2531a7b) docs: tighten design doc structure and clarity
  - [`f25f758aa0ca`](https://github.com/openshift/oadp-operator/commit/f25f758aa0ca12d0be38b6ac56ba6ae4cdacea64) docs: expand background with OLMv0/OLMv1 context and improve readability
  - [`91357ab5a3d1`](https://github.com/openshift/oadp-operator/commit/91357ab5a3d1c8c32e1d5fe7fb30d02f4d9d1221) docs: add sources and address unsupported claims in design doc
  - [`94a45aa00984`](https://github.com/openshift/oadp-operator/commit/94a45aa0098414c1c5fd780c0d6d37fc0634ff3a) docs: correct WATCH_NAMESPACE approach based on SDK and OLM research
  - [`daa2d3f31565`](https://github.com/openshift/oadp-operator/commit/daa2d3f315655b261c45c0b43ca366d43e69a97f) feat: add OPERATOR_NAMESPACE env var and Go fallback for AllNamespaces mode
  - [`da1ca8e57143`](https://github.com/openshift/oadp-operator/commit/da1ca8e571436ff86d7852c98519d59012281758) docs: update validation with confirmed AllNamespaces test results
  - [`b70795687575`](https://github.com/openshift/oadp-operator/commit/b70795687575d2fee7b867d23d6b8de69900262a) chore: revert implementation files, keep only design doc
  - [`1057f4e82572`](https://github.com/openshift/oadp-operator/commit/1057f4e8257259f3adc3388aa99b504d739883c1) docs: update Future Enhancements — OPERATOR_NAMESPACE already implemented
  - [`b00dc815aa9e`](https://github.com/openshift/oadp-operator/commit/b00dc815aa9e7495c60fde63cf4a455e1ca9dab3) docs: move multi-tenant Velero from Non-Goals to Future Considerations
  - [`0f73e412e778`](https://github.com/openshift/oadp-operator/commit/0f73e412e7786065e52eb9304610dc088ea7ca0a) docs: expand design for multi-tenant DPA support
  - [`7b49bf08eefc`](https://github.com/openshift/oadp-operator/commit/7b49bf08eefcb7a6e243b025c5bf9909e8c40f3e) docs: present both AllNamespaces install paths in Phase 2
  - [`f147dae22c4e`](https://github.com/openshift/oadp-operator/commit/f147dae22c4e7cb32e00e4a5437e07b75d2c7a41) docs: record Change 5 velero RBAC design and live verification
  - [`2f798ca03f3a`](https://github.com/openshift/oadp-operator/commit/2f798ca03f3aa351e3424281832bd7cb8c3c59a1) docs: update commit references after history cleanup
  - [`e6e8d3a3c614`](https://github.com/openshift/oadp-operator/commit/e6e8d3a3c6141cee80a5bf83c73e5ae30503f189) docs: update Change 5 commit reference to PR branch
  - [`8d978cf64082`](https://github.com/openshift/oadp-operator/commit/8d978cf6408209011f61a9f01a71f4d85683a207) docs: correct OLMv1 framing and add v0/v1 concept comparison diagrams
  - [`aef0d58647c8`](https://github.com/openshift/oadp-operator/commit/aef0d58647c8fa4b8296d60b8794aaffe336a79b) docs: record mutex removal, review fixes, and CI results
  - [`8080e7bcddd3`](https://github.com/openshift/oadp-operator/commit/8080e7bcddd3fb3aeab7b47b05906f30b680d042) docs: record AllNamespaces CI jobs passing on PR 2488
  - [`43f11b255b0e`](https://github.com/openshift/oadp-operator/commit/43f11b255b0e5df983d605f0e1f92d6a51824dac) docs: record CI evidence chain for the AllNamespaces install
  - [`91f3e07f5392`](https://github.com/openshift/oadp-operator/commit/91f3e07f5392c0f8890cee01f51095cb2868e014) Add OLMv1 timeline and install-mode wiring docs
  - [`41c93293938e`](https://github.com/openshift/oadp-operator/commit/41c93293938e574635917f3105fb70c945d57898) docs: add AllNamespaces-only upgrade failure analysis
  - [`9b06e2458452`](https://github.com/openshift/oadp-operator/commit/9b06e24584524424ac96bf3294642099ac16fdf2) docs: record dual-mode 1.7 validation
  - [`8b065776d2fe`](https://github.com/openshift/oadp-operator/commit/8b065776d2febb32abe60cca760764f5710bc66f) docs: rewrite AllNamespaces design for dual-mode multi-tenancy
  - [`fb6b3dbf2b4b`](https://github.com/openshift/oadp-operator/commit/fb6b3dbf2b4be0033ebaf80de51a13d76741e747) docs: scope tenant allowlist to all three OADP CRDs
  - [`e0d2736a3281`](https://github.com/openshift/oadp-operator/commit/e0d2736a32819b49dced6ba1a423ca225495dd76) docs: adopt reviewer feedback on AllNamespaces design
  - [`b921294efdbe`](https://github.com/openshift/oadp-operator/commit/b921294efdbe5cadd02857b592775e201f0a6874) docs: add tenant trust model and CVE-2026-133354 reference; sync design with implementation
  - [`0d724302093a`](https://github.com/openshift/oadp-operator/commit/0d724302093a8ac71776a24c34bc310a5014811f) docs: record live verification of tenant boundary behavior
  - [`d2663f2416ea`](https://github.com/openshift/oadp-operator/commit/d2663f2416eafccd225944a5bd3183bd637eeddc) docs: fix mermaid diagrams that fail to render on GitHub
  - [`3fde879b0c68`](https://github.com/openshift/oadp-operator/commit/3fde879b0c68840c7de466e4333c1edc0b45b6fa) docs: add mermaid diagrams to tenant boundary layer and security sections
  - [`ef5a14c052fb`](https://github.com/openshift/oadp-operator/commit/ef5a14c052fb34f102665cc258c55e0df67bfc8e) docs: scope CloudStorage bucket-ownership diagram to tenant namespaces
  - [`be847cc6fa4b`](https://github.com/openshift/oadp-operator/commit/be847cc6fa4b724117b595cabfe44b33128d8281) docs: design-doc coherence pass — invariants, structure, new diagrams
  - [`e3f2cda8da07`](https://github.com/openshift/oadp-operator/commit/e3f2cda8da07f29a79b5902f9f469e3bfd8e4602) docs: explain WATCH_NAMESPACE vs OPERATOR_NAMESPACE; add reading path
  - [`2081ed15c733`](https://github.com/openshift/oadp-operator/commit/2081ed15c733bbe411ea16475fe0e1dd7bb66a88) docs: draft slim v2 design with linked annexes (new dir, unpushed)
  - [`2dbca0838bf2`](https://github.com/openshift/oadp-operator/commit/2dbca0838bf246b9db4708409a03b1010596b928) docs: move all diagrams into the v2 working set
  - [`ab4a7cb04638`](https://github.com/openshift/oadp-operator/commit/ab4a7cb04638a0edd7b8251c641f64a9e0061de5) docs: v2 design — navigation block, pillar diagram, pillar sections
  - [`96c755a89a2f`](https://github.com/openshift/oadp-operator/commit/96c755a89a2f1e052d8b6b378a2884597f594abf) docs: caption the four allowlist diagrams in §4
  - [`b3490ee902b8`](https://github.com/openshift/oadp-operator/commit/b3490ee902b8ba15cc07f3dfe92be4b98449b422) docs: rewrite design doc as narrative; wire four-doc corpus
  - [`f58322c808c3`](https://github.com/openshift/oadp-operator/commit/f58322c808c3488f2723192acb7b99f4bd442c9f) docs(allnamespaces): rewrite v2 design as five-pillar narrative; drop glossary
  - [`5807cfd997de`](https://github.com/openshift/oadp-operator/commit/5807cfd997de3d9c7d24ef6e4a654bfe3b37a5af) docs(allnamespaces): measure cache scoping alternatives; live-verify split client
  - [`b763715d7d6f`](https://github.com/openshift/oadp-operator/commit/b763715d7d6f482f5833a2c39b91a47fecdaa5f7) Only reconcile OADP CRs in the operator namespace
  - [`eb2ef60547cf`](https://github.com/openshift/oadp-operator/commit/eb2ef60547cf8ed46570d6638dabb74f6941be9b) Add non-admin backup schedules user documentation
  - [`6203bd419f7d`](https://github.com/openshift/oadp-operator/commit/6203bd419f7d0281abdcbaf5328c15d71f85466f) docs(allnamespaces): all optional operands are operator-namespace-only
  - [`5686cfce7298`](https://github.com/openshift/oadp-operator/commit/5686cfce7298e14a805e842c02e45fa0911b61c5) docs(allnamespaces): archive v1 design and OLM transition timeline
  - [`3775e4f13356`](https://github.com/openshift/oadp-operator/commit/3775e4f1335604821fa1ac84cf88c2c1efac5097) docs(allnamespaces): flatten corpus — v2 promoted to parent
  - [`67fc2d29cf44`](https://github.com/openshift/oadp-operator/commit/67fc2d29cf4465dfe42daae2552e3d7cbac1bc83) docs(allnamespaces): address shubham's two doc nits
  - [`d4ae74be1c9a`](https://github.com/openshift/oadp-operator/commit/d4ae74be1c9a52bfe6c091b4e1b373410125fb0a) Merge pull request #2569 from shubham-pampattiwar/fix/dpt-pvc-namespace
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19
  - [`4a2461c325b3`](https://github.com/openshift/oadp-operator/commit/4a2461c325b3abd7413deb3922b2d9be7f2ce743) docs(allnamespaces): state the tenant credential rule explicitly
  - [`2754fc2adee9`](https://github.com/openshift/oadp-operator/commit/2754fc2adee98b7d2b04a71cc3a25b47da436d03) Merge pull request #2571 from shubham-pampattiwar/nonadmin-schedule-user-docs
  - [`e2c2dadcedcb`](https://github.com/openshift/oadp-operator/commit/e2c2dadcedcb4f0ebfefa6b76e18095f4bb9fb48) Add volumeattributesclasses to restore resource priorities
  - [`5e0ee42b01d8`](https://github.com/openshift/oadp-operator/commit/5e0ee42b01d8bd7c5f48ff9b59ae7e5d09e46b6a) Merge pull request #2579 from redhat-chai-bot/oadp-operator-add-volumeattributesclasses-restore-priority
  - [`d312bf9379dd`](https://github.com/openshift/oadp-operator/commit/d312bf9379ddf3c3717aec1dc4fa197305f91cbe) Merge pull request #2371 from Joeavaikath/worktree-allnamespaces-plan
- :x: no ci-operator config for branch oadp-dev in openshift/release

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `173acb6f5b10` → `d312bf9379dd`
  - [`5232502708a8`](https://github.com/openshift/oadp-operator/commit/5232502708a89ba130609bd8d269c5a6b88ecf0d) docs: add design proposal for AllNamespaces install mode
  - [`58f36a79624b`](https://github.com/openshift/oadp-operator/commit/58f36a79624b71cc93dd18e813e372fa2e627a44) docs: present channels and packages as open delivery options
  - [`c195387cf5f5`](https://github.com/openshift/oadp-operator/commit/c195387cf5f51c9ecdf7d4c3cf4ed077837adaf6) docs: simplify plan — AllNamespaces as install mode only
  - [`3bd49f077831`](https://github.com/openshift/oadp-operator/commit/3bd49f077831147712519adc946e19159326d213) docs: merge CSV change into build infra phase
  - [`4d9cb4feef32`](https://github.com/openshift/oadp-operator/commit/4d9cb4feef32ba5ea6afd90edcda2c1903fd69e3) docs: commit to channel approach, add upgrade path rationale
  - [`ba0713e845e9`](https://github.com/openshift/oadp-operator/commit/ba0713e845e9a10db029bd872cac7a3079c1f404) docs: add deploy+CI phase before test scenarios
  - [`d1c375657dce`](https://github.com/openshift/oadp-operator/commit/d1c375657dcef902307933db4fe62fcf56e831eb) docs: address CodeRabbit review feedback
  - [`87b287e3b333`](https://github.com/openshift/oadp-operator/commit/87b287e3b333608eadab2e09d4a34b0f0b8d0ee1) docs: rewrite plan for single-CSV approach
  - [`b6360a25e938`](https://github.com/openshift/oadp-operator/commit/b6360a25e9380ec4b9b0f3735d95b69efe0de4b1) docs: incorporate review feedback and dual-mode test results
  - [`a3469b153fb4`](https://github.com/openshift/oadp-operator/commit/a3469b153fb44d3ecad2d4938701d3824b1c43a6) docs: add Phase 3 for AllNamespaces install e2e tests
  - [`ec5bcde1abac`](https://github.com/openshift/oadp-operator/commit/ec5bcde1abacc793f287e9246eef40f5c2531a7b) docs: tighten design doc structure and clarity
  - [`f25f758aa0ca`](https://github.com/openshift/oadp-operator/commit/f25f758aa0ca12d0be38b6ac56ba6ae4cdacea64) docs: expand background with OLMv0/OLMv1 context and improve readability
  - [`91357ab5a3d1`](https://github.com/openshift/oadp-operator/commit/91357ab5a3d1c8c32e1d5fe7fb30d02f4d9d1221) docs: add sources and address unsupported claims in design doc
  - [`94a45aa00984`](https://github.com/openshift/oadp-operator/commit/94a45aa0098414c1c5fd780c0d6d37fc0634ff3a) docs: correct WATCH_NAMESPACE approach based on SDK and OLM research
  - [`daa2d3f31565`](https://github.com/openshift/oadp-operator/commit/daa2d3f315655b261c45c0b43ca366d43e69a97f) feat: add OPERATOR_NAMESPACE env var and Go fallback for AllNamespaces mode
  - [`da1ca8e57143`](https://github.com/openshift/oadp-operator/commit/da1ca8e571436ff86d7852c98519d59012281758) docs: update validation with confirmed AllNamespaces test results
  - [`b70795687575`](https://github.com/openshift/oadp-operator/commit/b70795687575d2fee7b867d23d6b8de69900262a) chore: revert implementation files, keep only design doc
  - [`1057f4e82572`](https://github.com/openshift/oadp-operator/commit/1057f4e8257259f3adc3388aa99b504d739883c1) docs: update Future Enhancements — OPERATOR_NAMESPACE already implemented
  - [`b00dc815aa9e`](https://github.com/openshift/oadp-operator/commit/b00dc815aa9e7495c60fde63cf4a455e1ca9dab3) docs: move multi-tenant Velero from Non-Goals to Future Considerations
  - [`0f73e412e778`](https://github.com/openshift/oadp-operator/commit/0f73e412e7786065e52eb9304610dc088ea7ca0a) docs: expand design for multi-tenant DPA support
  - [`7b49bf08eefc`](https://github.com/openshift/oadp-operator/commit/7b49bf08eefcb7a6e243b025c5bf9909e8c40f3e) docs: present both AllNamespaces install paths in Phase 2
  - [`f147dae22c4e`](https://github.com/openshift/oadp-operator/commit/f147dae22c4e7cb32e00e4a5437e07b75d2c7a41) docs: record Change 5 velero RBAC design and live verification
  - [`2f798ca03f3a`](https://github.com/openshift/oadp-operator/commit/2f798ca03f3aa351e3424281832bd7cb8c3c59a1) docs: update commit references after history cleanup
  - [`e6e8d3a3c614`](https://github.com/openshift/oadp-operator/commit/e6e8d3a3c6141cee80a5bf83c73e5ae30503f189) docs: update Change 5 commit reference to PR branch
  - [`8d978cf64082`](https://github.com/openshift/oadp-operator/commit/8d978cf6408209011f61a9f01a71f4d85683a207) docs: correct OLMv1 framing and add v0/v1 concept comparison diagrams
  - [`aef0d58647c8`](https://github.com/openshift/oadp-operator/commit/aef0d58647c8fa4b8296d60b8794aaffe336a79b) docs: record mutex removal, review fixes, and CI results
  - [`8080e7bcddd3`](https://github.com/openshift/oadp-operator/commit/8080e7bcddd3fb3aeab7b47b05906f30b680d042) docs: record AllNamespaces CI jobs passing on PR 2488
  - [`43f11b255b0e`](https://github.com/openshift/oadp-operator/commit/43f11b255b0e5df983d605f0e1f92d6a51824dac) docs: record CI evidence chain for the AllNamespaces install
  - [`91f3e07f5392`](https://github.com/openshift/oadp-operator/commit/91f3e07f5392c0f8890cee01f51095cb2868e014) Add OLMv1 timeline and install-mode wiring docs
  - [`41c93293938e`](https://github.com/openshift/oadp-operator/commit/41c93293938e574635917f3105fb70c945d57898) docs: add AllNamespaces-only upgrade failure analysis
  - [`9b06e2458452`](https://github.com/openshift/oadp-operator/commit/9b06e24584524424ac96bf3294642099ac16fdf2) docs: record dual-mode 1.7 validation
  - [`8b065776d2fe`](https://github.com/openshift/oadp-operator/commit/8b065776d2febb32abe60cca760764f5710bc66f) docs: rewrite AllNamespaces design for dual-mode multi-tenancy
  - [`fb6b3dbf2b4b`](https://github.com/openshift/oadp-operator/commit/fb6b3dbf2b4be0033ebaf80de51a13d76741e747) docs: scope tenant allowlist to all three OADP CRDs
  - [`e0d2736a3281`](https://github.com/openshift/oadp-operator/commit/e0d2736a32819b49dced6ba1a423ca225495dd76) docs: adopt reviewer feedback on AllNamespaces design
  - [`b921294efdbe`](https://github.com/openshift/oadp-operator/commit/b921294efdbe5cadd02857b592775e201f0a6874) docs: add tenant trust model and CVE-2026-133354 reference; sync design with implementation
  - [`0d724302093a`](https://github.com/openshift/oadp-operator/commit/0d724302093a8ac71776a24c34bc310a5014811f) docs: record live verification of tenant boundary behavior
  - [`d2663f2416ea`](https://github.com/openshift/oadp-operator/commit/d2663f2416eafccd225944a5bd3183bd637eeddc) docs: fix mermaid diagrams that fail to render on GitHub
  - [`3fde879b0c68`](https://github.com/openshift/oadp-operator/commit/3fde879b0c68840c7de466e4333c1edc0b45b6fa) docs: add mermaid diagrams to tenant boundary layer and security sections
  - [`ef5a14c052fb`](https://github.com/openshift/oadp-operator/commit/ef5a14c052fb34f102665cc258c55e0df67bfc8e) docs: scope CloudStorage bucket-ownership diagram to tenant namespaces
  - [`be847cc6fa4b`](https://github.com/openshift/oadp-operator/commit/be847cc6fa4b724117b595cabfe44b33128d8281) docs: design-doc coherence pass — invariants, structure, new diagrams
  - [`e3f2cda8da07`](https://github.com/openshift/oadp-operator/commit/e3f2cda8da07f29a79b5902f9f469e3bfd8e4602) docs: explain WATCH_NAMESPACE vs OPERATOR_NAMESPACE; add reading path
  - [`2081ed15c733`](https://github.com/openshift/oadp-operator/commit/2081ed15c733bbe411ea16475fe0e1dd7bb66a88) docs: draft slim v2 design with linked annexes (new dir, unpushed)
  - [`2dbca0838bf2`](https://github.com/openshift/oadp-operator/commit/2dbca0838bf246b9db4708409a03b1010596b928) docs: move all diagrams into the v2 working set
  - [`ab4a7cb04638`](https://github.com/openshift/oadp-operator/commit/ab4a7cb04638a0edd7b8251c641f64a9e0061de5) docs: v2 design — navigation block, pillar diagram, pillar sections
  - [`96c755a89a2f`](https://github.com/openshift/oadp-operator/commit/96c755a89a2f1e052d8b6b378a2884597f594abf) docs: caption the four allowlist diagrams in §4
  - [`b3490ee902b8`](https://github.com/openshift/oadp-operator/commit/b3490ee902b8ba15cc07f3dfe92be4b98449b422) docs: rewrite design doc as narrative; wire four-doc corpus
  - [`f58322c808c3`](https://github.com/openshift/oadp-operator/commit/f58322c808c3488f2723192acb7b99f4bd442c9f) docs(allnamespaces): rewrite v2 design as five-pillar narrative; drop glossary
  - [`5807cfd997de`](https://github.com/openshift/oadp-operator/commit/5807cfd997de3d9c7d24ef6e4a654bfe3b37a5af) docs(allnamespaces): measure cache scoping alternatives; live-verify split client
  - [`b763715d7d6f`](https://github.com/openshift/oadp-operator/commit/b763715d7d6f482f5833a2c39b91a47fecdaa5f7) Only reconcile OADP CRs in the operator namespace
  - [`eb2ef60547cf`](https://github.com/openshift/oadp-operator/commit/eb2ef60547cf8ed46570d6638dabb74f6941be9b) Add non-admin backup schedules user documentation
  - [`6203bd419f7d`](https://github.com/openshift/oadp-operator/commit/6203bd419f7d0281abdcbaf5328c15d71f85466f) docs(allnamespaces): all optional operands are operator-namespace-only
  - [`5686cfce7298`](https://github.com/openshift/oadp-operator/commit/5686cfce7298e14a805e842c02e45fa0911b61c5) docs(allnamespaces): archive v1 design and OLM transition timeline
  - [`3775e4f13356`](https://github.com/openshift/oadp-operator/commit/3775e4f1335604821fa1ac84cf88c2c1efac5097) docs(allnamespaces): flatten corpus — v2 promoted to parent
  - [`67fc2d29cf44`](https://github.com/openshift/oadp-operator/commit/67fc2d29cf4465dfe42daae2552e3d7cbac1bc83) docs(allnamespaces): address shubham's two doc nits
  - [`d4ae74be1c9a`](https://github.com/openshift/oadp-operator/commit/d4ae74be1c9a52bfe6c091b4e1b373410125fb0a) Merge pull request #2569 from shubham-pampattiwar/fix/dpt-pvc-namespace
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19
  - [`4a2461c325b3`](https://github.com/openshift/oadp-operator/commit/4a2461c325b3abd7413deb3922b2d9be7f2ce743) docs(allnamespaces): state the tenant credential rule explicitly
  - [`2754fc2adee9`](https://github.com/openshift/oadp-operator/commit/2754fc2adee98b7d2b04a71cc3a25b47da436d03) Merge pull request #2571 from shubham-pampattiwar/nonadmin-schedule-user-docs
  - [`e2c2dadcedcb`](https://github.com/openshift/oadp-operator/commit/e2c2dadcedcb4f0ebfefa6b76e18095f4bb9fb48) Add volumeattributesclasses to restore resource priorities
  - [`5e0ee42b01d8`](https://github.com/openshift/oadp-operator/commit/5e0ee42b01d8bd7c5f48ff9b59ae7e5d09e46b6a) Merge pull request #2579 from redhat-chai-bot/oadp-operator-add-volumeattributesclasses-restore-priority
  - [`d312bf9379dd`](https://github.com/openshift/oadp-operator/commit/d312bf9379ddf3c3717aec1dc4fa197305f91cbe) Merge pull request #2371 from Joeavaikath/worktree-allnamespaces-plan

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:latest` (2026-12-24)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:latest` (2026-12-24)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:latest` (2026-12-24)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 2/7 | — | [2026-12-24](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/oadp-cli/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 2/4 | — | [2026-12-24](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.27](https://github.com/migtools/oadp-cli/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 1/2 | — | [2026-12-24](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | — |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-dev): `ee868ce53043` → `21d9d57b7b5b`
  - [`f4a86e0ca2b3`](https://github.com/migtools/oadp-non-admin/commit/f4a86e0ca2b38ceb488aa8235d4349f623a33a92) Validate NonAdminBackupStorageLocation credentials before syncing
  - [`65f3f32e76f6`](https://github.com/migtools/oadp-non-admin/commit/65f3f32e76f62f3360a8e3288f65dc2339a1b888) Address review: require static keys, effective spec, secret updates
  - [`0266bcdeea8f`](https://github.com/migtools/oadp-non-admin/commit/0266bcdeea8f369fa58219b40075479cd285ab2b) Merge pull request #405 from shubham-pampattiwar/fix/nabsl-credential-validation
  - [`6b9a3929ec31`](https://github.com/migtools/oadp-non-admin/commit/6b9a3929ec31be9acf04ec5327a86140e020e654) RFE-9751: Add non-admin backup schedules
  - [`cd27f4cf2a55`](https://github.com/migtools/oadp-non-admin/commit/cd27f4cf2a55975af9fbcc81837a69bf812d75d7) RFE-9751: Harden NonAdminSchedule ownership, naming, and validation
  - [`d9cf6c18cc62`](https://github.com/migtools/oadp-non-admin/commit/d9cf6c18cc627df05ba76534677667d3c584c326) RFE-9751: Reap schedule child NonAdminBackups independent of the schedule
  - [`8daad68f4a91`](https://github.com/migtools/oadp-non-admin/commit/8daad68f4a91f75dd0ad5a22ed2c8a23c2467a03) RFE-9751: Handle schedules without a tenant storage location
  - [`4dabb99e016d`](https://github.com/migtools/oadp-non-admin/commit/4dabb99e016d61a92dbe6d0918768aa57e793ca6) RFE-9751: Reap pre-Created schedule children on confirmed backup deletion
  - [`bf41cec9b85f`](https://github.com/migtools/oadp-non-admin/commit/bf41cec9b85fb168ec1108075256b5b28719cc12) RFE-9751: Add NonAdminSchedule naming convention examples
  - [`7a9f33e2920e`](https://github.com/migtools/oadp-non-admin/commit/7a9f33e2920e44d73b47b37aba56191ece6008a4) RFE-9751: Address review of NonAdminSchedule controller
  - [`d950d4c57be0`](https://github.com/migtools/oadp-non-admin/commit/d950d4c57be0dc1b77bc98f875a16cd0ec4f866e) RFE-9751: Adapt NonAdminSchedule to velero-io import path and Velero 1.19
  - [`e7884e42ec42`](https://github.com/migtools/oadp-non-admin/commit/e7884e42ec42f4ea8bfd96aa020aeb8efd4d4328) RFE-9751: Sync bundled Velero CRDs via update-velero-manifests
  - [`27ad1fa52ecd`](https://github.com/migtools/oadp-non-admin/commit/27ad1fa52ecd3b943120f1b89209fe258056fa43) RFE-9751: Address review feedback on NonAdminSchedule
  - [`21d9d57b7b5b`](https://github.com/migtools/oadp-non-admin/commit/21d9d57b7b5b7d09bf88e71efc4672c24c192364) Merge pull request #385 from shubham-pampattiwar/rfe-9751-nonadminschedule
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `d4ae74be1c9a` → `d312bf9379dd`
  - [`5232502708a8`](https://github.com/openshift/oadp-operator/commit/5232502708a89ba130609bd8d269c5a6b88ecf0d) docs: add design proposal for AllNamespaces install mode
  - [`58f36a79624b`](https://github.com/openshift/oadp-operator/commit/58f36a79624b71cc93dd18e813e372fa2e627a44) docs: present channels and packages as open delivery options
  - [`c195387cf5f5`](https://github.com/openshift/oadp-operator/commit/c195387cf5f51c9ecdf7d4c3cf4ed077837adaf6) docs: simplify plan — AllNamespaces as install mode only
  - [`3bd49f077831`](https://github.com/openshift/oadp-operator/commit/3bd49f077831147712519adc946e19159326d213) docs: merge CSV change into build infra phase
  - [`4d9cb4feef32`](https://github.com/openshift/oadp-operator/commit/4d9cb4feef32ba5ea6afd90edcda2c1903fd69e3) docs: commit to channel approach, add upgrade path rationale
  - [`ba0713e845e9`](https://github.com/openshift/oadp-operator/commit/ba0713e845e9a10db029bd872cac7a3079c1f404) docs: add deploy+CI phase before test scenarios
  - [`d1c375657dce`](https://github.com/openshift/oadp-operator/commit/d1c375657dcef902307933db4fe62fcf56e831eb) docs: address CodeRabbit review feedback
  - [`87b287e3b333`](https://github.com/openshift/oadp-operator/commit/87b287e3b333608eadab2e09d4a34b0f0b8d0ee1) docs: rewrite plan for single-CSV approach
  - [`b6360a25e938`](https://github.com/openshift/oadp-operator/commit/b6360a25e9380ec4b9b0f3735d95b69efe0de4b1) docs: incorporate review feedback and dual-mode test results
  - [`a3469b153fb4`](https://github.com/openshift/oadp-operator/commit/a3469b153fb44d3ecad2d4938701d3824b1c43a6) docs: add Phase 3 for AllNamespaces install e2e tests
  - [`ec5bcde1abac`](https://github.com/openshift/oadp-operator/commit/ec5bcde1abacc793f287e9246eef40f5c2531a7b) docs: tighten design doc structure and clarity
  - [`f25f758aa0ca`](https://github.com/openshift/oadp-operator/commit/f25f758aa0ca12d0be38b6ac56ba6ae4cdacea64) docs: expand background with OLMv0/OLMv1 context and improve readability
  - [`91357ab5a3d1`](https://github.com/openshift/oadp-operator/commit/91357ab5a3d1c8c32e1d5fe7fb30d02f4d9d1221) docs: add sources and address unsupported claims in design doc
  - [`94a45aa00984`](https://github.com/openshift/oadp-operator/commit/94a45aa0098414c1c5fd780c0d6d37fc0634ff3a) docs: correct WATCH_NAMESPACE approach based on SDK and OLM research
  - [`daa2d3f31565`](https://github.com/openshift/oadp-operator/commit/daa2d3f315655b261c45c0b43ca366d43e69a97f) feat: add OPERATOR_NAMESPACE env var and Go fallback for AllNamespaces mode
  - [`da1ca8e57143`](https://github.com/openshift/oadp-operator/commit/da1ca8e571436ff86d7852c98519d59012281758) docs: update validation with confirmed AllNamespaces test results
  - [`b70795687575`](https://github.com/openshift/oadp-operator/commit/b70795687575d2fee7b867d23d6b8de69900262a) chore: revert implementation files, keep only design doc
  - [`1057f4e82572`](https://github.com/openshift/oadp-operator/commit/1057f4e8257259f3adc3388aa99b504d739883c1) docs: update Future Enhancements — OPERATOR_NAMESPACE already implemented
  - [`b00dc815aa9e`](https://github.com/openshift/oadp-operator/commit/b00dc815aa9e7495c60fde63cf4a455e1ca9dab3) docs: move multi-tenant Velero from Non-Goals to Future Considerations
  - [`0f73e412e778`](https://github.com/openshift/oadp-operator/commit/0f73e412e7786065e52eb9304610dc088ea7ca0a) docs: expand design for multi-tenant DPA support
  - [`7b49bf08eefc`](https://github.com/openshift/oadp-operator/commit/7b49bf08eefcb7a6e243b025c5bf9909e8c40f3e) docs: present both AllNamespaces install paths in Phase 2
  - [`f147dae22c4e`](https://github.com/openshift/oadp-operator/commit/f147dae22c4e7cb32e00e4a5437e07b75d2c7a41) docs: record Change 5 velero RBAC design and live verification
  - [`2f798ca03f3a`](https://github.com/openshift/oadp-operator/commit/2f798ca03f3aa351e3424281832bd7cb8c3c59a1) docs: update commit references after history cleanup
  - [`e6e8d3a3c614`](https://github.com/openshift/oadp-operator/commit/e6e8d3a3c6141cee80a5bf83c73e5ae30503f189) docs: update Change 5 commit reference to PR branch
  - [`8d978cf64082`](https://github.com/openshift/oadp-operator/commit/8d978cf6408209011f61a9f01a71f4d85683a207) docs: correct OLMv1 framing and add v0/v1 concept comparison diagrams
  - [`aef0d58647c8`](https://github.com/openshift/oadp-operator/commit/aef0d58647c8fa4b8296d60b8794aaffe336a79b) docs: record mutex removal, review fixes, and CI results
  - [`8080e7bcddd3`](https://github.com/openshift/oadp-operator/commit/8080e7bcddd3fb3aeab7b47b05906f30b680d042) docs: record AllNamespaces CI jobs passing on PR 2488
  - [`43f11b255b0e`](https://github.com/openshift/oadp-operator/commit/43f11b255b0e5df983d605f0e1f92d6a51824dac) docs: record CI evidence chain for the AllNamespaces install
  - [`91f3e07f5392`](https://github.com/openshift/oadp-operator/commit/91f3e07f5392c0f8890cee01f51095cb2868e014) Add OLMv1 timeline and install-mode wiring docs
  - [`41c93293938e`](https://github.com/openshift/oadp-operator/commit/41c93293938e574635917f3105fb70c945d57898) docs: add AllNamespaces-only upgrade failure analysis
  - [`9b06e2458452`](https://github.com/openshift/oadp-operator/commit/9b06e24584524424ac96bf3294642099ac16fdf2) docs: record dual-mode 1.7 validation
  - [`8b065776d2fe`](https://github.com/openshift/oadp-operator/commit/8b065776d2febb32abe60cca760764f5710bc66f) docs: rewrite AllNamespaces design for dual-mode multi-tenancy
  - [`fb6b3dbf2b4b`](https://github.com/openshift/oadp-operator/commit/fb6b3dbf2b4be0033ebaf80de51a13d76741e747) docs: scope tenant allowlist to all three OADP CRDs
  - [`e0d2736a3281`](https://github.com/openshift/oadp-operator/commit/e0d2736a32819b49dced6ba1a423ca225495dd76) docs: adopt reviewer feedback on AllNamespaces design
  - [`b921294efdbe`](https://github.com/openshift/oadp-operator/commit/b921294efdbe5cadd02857b592775e201f0a6874) docs: add tenant trust model and CVE-2026-133354 reference; sync design with implementation
  - [`0d724302093a`](https://github.com/openshift/oadp-operator/commit/0d724302093a8ac71776a24c34bc310a5014811f) docs: record live verification of tenant boundary behavior
  - [`d2663f2416ea`](https://github.com/openshift/oadp-operator/commit/d2663f2416eafccd225944a5bd3183bd637eeddc) docs: fix mermaid diagrams that fail to render on GitHub
  - [`3fde879b0c68`](https://github.com/openshift/oadp-operator/commit/3fde879b0c68840c7de466e4333c1edc0b45b6fa) docs: add mermaid diagrams to tenant boundary layer and security sections
  - [`ef5a14c052fb`](https://github.com/openshift/oadp-operator/commit/ef5a14c052fb34f102665cc258c55e0df67bfc8e) docs: scope CloudStorage bucket-ownership diagram to tenant namespaces
  - [`be847cc6fa4b`](https://github.com/openshift/oadp-operator/commit/be847cc6fa4b724117b595cabfe44b33128d8281) docs: design-doc coherence pass — invariants, structure, new diagrams
  - [`e3f2cda8da07`](https://github.com/openshift/oadp-operator/commit/e3f2cda8da07f29a79b5902f9f469e3bfd8e4602) docs: explain WATCH_NAMESPACE vs OPERATOR_NAMESPACE; add reading path
  - [`2081ed15c733`](https://github.com/openshift/oadp-operator/commit/2081ed15c733bbe411ea16475fe0e1dd7bb66a88) docs: draft slim v2 design with linked annexes (new dir, unpushed)
  - [`2dbca0838bf2`](https://github.com/openshift/oadp-operator/commit/2dbca0838bf246b9db4708409a03b1010596b928) docs: move all diagrams into the v2 working set
  - [`ab4a7cb04638`](https://github.com/openshift/oadp-operator/commit/ab4a7cb04638a0edd7b8251c641f64a9e0061de5) docs: v2 design — navigation block, pillar diagram, pillar sections
  - [`96c755a89a2f`](https://github.com/openshift/oadp-operator/commit/96c755a89a2f1e052d8b6b378a2884597f594abf) docs: caption the four allowlist diagrams in §4
  - [`b3490ee902b8`](https://github.com/openshift/oadp-operator/commit/b3490ee902b8ba15cc07f3dfe92be4b98449b422) docs: rewrite design doc as narrative; wire four-doc corpus
  - [`f58322c808c3`](https://github.com/openshift/oadp-operator/commit/f58322c808c3488f2723192acb7b99f4bd442c9f) docs(allnamespaces): rewrite v2 design as five-pillar narrative; drop glossary
  - [`5807cfd997de`](https://github.com/openshift/oadp-operator/commit/5807cfd997de3d9c7d24ef6e4a654bfe3b37a5af) docs(allnamespaces): measure cache scoping alternatives; live-verify split client
  - [`eb2ef60547cf`](https://github.com/openshift/oadp-operator/commit/eb2ef60547cf8ed46570d6638dabb74f6941be9b) Add non-admin backup schedules user documentation
  - [`6203bd419f7d`](https://github.com/openshift/oadp-operator/commit/6203bd419f7d0281abdcbaf5328c15d71f85466f) docs(allnamespaces): all optional operands are operator-namespace-only
  - [`5686cfce7298`](https://github.com/openshift/oadp-operator/commit/5686cfce7298e14a805e842c02e45fa0911b61c5) docs(allnamespaces): archive v1 design and OLM transition timeline
  - [`3775e4f13356`](https://github.com/openshift/oadp-operator/commit/3775e4f1335604821fa1ac84cf88c2c1efac5097) docs(allnamespaces): flatten corpus — v2 promoted to parent
  - [`67fc2d29cf44`](https://github.com/openshift/oadp-operator/commit/67fc2d29cf4465dfe42daae2552e3d7cbac1bc83) docs(allnamespaces): address shubham's two doc nits
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19
  - [`4a2461c325b3`](https://github.com/openshift/oadp-operator/commit/4a2461c325b3abd7413deb3922b2d9be7f2ce743) docs(allnamespaces): state the tenant credential rule explicitly
  - [`2754fc2adee9`](https://github.com/openshift/oadp-operator/commit/2754fc2adee98b7d2b04a71cc3a25b47da436d03) Merge pull request #2571 from shubham-pampattiwar/nonadmin-schedule-user-docs
  - [`e2c2dadcedcb`](https://github.com/openshift/oadp-operator/commit/e2c2dadcedcb4f0ebfefa6b76e18095f4bb9fb48) Add volumeattributesclasses to restore resource priorities
  - [`5e0ee42b01d8`](https://github.com/openshift/oadp-operator/commit/5e0ee42b01d8bd7c5f48ff9b59ae7e5d09e46b6a) Merge pull request #2579 from redhat-chai-bot/oadp-operator-add-volumeattributesclasses-restore-priority
  - [`d312bf9379dd`](https://github.com/openshift/oadp-operator/commit/d312bf9379ddf3c3717aec1dc4fa197305f91cbe) Merge pull request #2371 from Joeavaikath/worktree-allnamespaces-plan
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `56ba9c6f9c7f` → `ae5f22326f18`
  - [`2d152b9b847c`](https://github.com/openshift/velero/commit/2d152b9b847c0c8550338af7bf936430b5007bdf) Warn when the volume data backed up by snapshot is not restored
  - [`67e2cf42ea30`](https://github.com/openshift/velero/commit/67e2cf42ea304f353580d03060307e72573c48af) Return on the in-place restore pre-flight failure of an existing pod
  - [`36fb29870a07`](https://github.com/openshift/velero/commit/36fb29870a072635c4da141229aa784535d880a2) docs: use consistent excludedNames glob pattern in filter design examples (#10051)
  - [`170085858ee6`](https://github.com/openshift/velero/commit/170085858ee654ccdde5c68cd8715ccfa92d2bb8) fix(uninstall): standardize error messages to Velero lowercase conventions (#10619)
  - [`c4792779eb9d`](https://github.com/openshift/velero/commit/c4792779eb9d35343024904b4eaf36f58ecf232b) Fix concurrent map writes crash in pvcPvMap
  - [`79e7d1a3c89a`](https://github.com/openshift/velero/commit/79e7d1a3c89a0bc2c62aeee9c65fbff8bdd8df70) e2e: document running the CSI cases on kind (#10630)
  - [`1af945cfde00`](https://github.com/openshift/velero/commit/1af945cfde0038ec3d5747473330b526c435b8a6) e2e: correct why the kind backup cases are skipped (#10636)
  - [`fca7ff8705d1`](https://github.com/openshift/velero/commit/fca7ff8705d14d5fffa1e8241409266cf50689f0) Issue 10614: fix the repo metadata cache duration and stale problem (#10637)
  - [`6fcf350fb9e1`](https://github.com/openshift/velero/commit/6fcf350fb9e1bf9fd49b52704c0878cb7b9b2bc7) e2e: add VolumeGroupSnapshot coverage (#10598)
  - [`8c59d546b043`](https://github.com/openshift/velero/commit/8c59d546b04341c752d154f3c9950f6b5bd51972) e2e: make the StorageClass definitions configurable (#10588)
  - [`3ee33e26e4a8`](https://github.com/openshift/velero/commit/3ee33e26e4a8eaee1cf84d48b5e181b26db14c30) e2e: document the StorageClass flag instead of editing test data
  - [`fd3278a7332a`](https://github.com/openshift/velero/commit/fd3278a7332af647ce14c9503ea084a837e295e3) Add changelog for #10643
  - [`c379197b4c92`](https://github.com/openshift/velero/commit/c379197b4c92d16358b06b05e20f09314bcf4439) Merge pull request #10570 from chlins/fix-inplace-csi-snapshot-pvc-warning
  - [`476065fd29de`](https://github.com/openshift/velero/commit/476065fd29de03420734d9d9cc2cb32d0423bff1) Merge pull request #10635 from shubham-pampattiwar/fix-concurrent-map-write-pvcpvmap
  - [`0e16562a110e`](https://github.com/openshift/velero/commit/0e16562a110e745d47ad0bdd8c09268f0b87d62b) Bump helm/kind-action from 1.15.0 to 1.15.1 in the github-actions group (#10647)
  - [`0d28bab85ebf`](https://github.com/openshift/velero/commit/0d28bab85ebf21b165dd42850d86295d52ef92d1) fix(cli): update legacy repository issue URLs in velero bug command (#10640)
  - [`ca72d85d26f4`](https://github.com/openshift/velero/commit/ca72d85d26f4ec01e851360470e48df7760218db) Makefile: fix make serve-docs on buildx setups
  - [`0a930da6a075`](https://github.com/openshift/velero/commit/0a930da6a075d4a6843d63eb2c947adb1860d46f) Changelog
  - [`c11100891291`](https://github.com/openshift/velero/commit/c111008912919e6a1a4127b2a0b8a641ee2dad80) docs: fix broken anchor links in main docs (#10638)
  - [`6c06da8778c1`](https://github.com/openshift/velero/commit/6c06da8778c12531dd220674c020778b1a7a7afd) Update for "vmware-tanzu" to "velero-io" update (#10650)
  - [`4805271d9048`](https://github.com/openshift/velero/commit/4805271d9048dde64326248cea61939ef1587ebe) Merge pull request #10643 from krishhna24/e2e-readme-storage-class-flag
  - [`931a80520767`](https://github.com/openshift/velero/commit/931a80520767518dcbe057b066bbca408725a23f) e2e: run the CSI cases on kind in CI (#10644)
  - [`c0d13fc51f4b`](https://github.com/openshift/velero/commit/c0d13fc51f4b2bd748d2db0b0f936cadfd67bebb) Reuse cached Go modules across CI jobs
  - [`7802f24fe997`](https://github.com/openshift/velero/commit/7802f24fe997cbfc15cb65d9b6da31048d3970f9) Add changelog for #10656
  - [`c6632db674b3`](https://github.com/openshift/velero/commit/c6632db674b3ae02b85bf0ff2e4602d627e64e8c) Introduce "AllowExistingVolumeMismatch" in restore to support bypassing same volume handle pre-flight checking (#10651)
  - [`c456d168896a`](https://github.com/openshift/velero/commit/c456d168896aa2fb2975cb0697794ce74e46264e) Merge pull request #10656 from MannXo/ci/10653-go-module-cache
  - [`b7ec0d6264ef`](https://github.com/openshift/velero/commit/b7ec0d6264efd9ce3a2d2f7b976b6f9e32903da1) e2e: point Kibishii at the kind-csi overlay when CSI is enabled (#10657)
  - [`9ead13efb02d`](https://github.com/openshift/velero/commit/9ead13efb02ded4c39c3288db73ec30f36a8d8ad) build(deps): bump the github-actions group with 2 updates (#10666)
  - [`88f7f4fcc60e`](https://github.com/openshift/velero/commit/88f7f4fcc60ecf16add93b49b89acc7b3d6c9361) Merge pull request #10649 from Joeavaikath/fix-make-serve
  - [`7adf8a318d87`](https://github.com/openshift/velero/commit/7adf8a318d87a078f858b144d43364668561a9ef) Recognize GCS object-not-found error during backup deletion
  - [`dea78cddfa8b`](https://github.com/openshift/velero/commit/dea78cddfa8b11122b388454ef877ad4ceedbae3) Add changelog for PR #10673
  - [`b156833d088e`](https://github.com/openshift/velero/commit/b156833d088e1dc364f77ae064e99fa7ae5aeb2e) Merge pull request #10660 from krishhna24/e2e-drop-skip-kind
  - [`d27231f5889a`](https://github.com/openshift/velero/commit/d27231f5889a7e7b6f8efce5a8d9e5b56958e950) Merge branch 'main' into fix/gcs-object-not-found
  - [`ae329706aebf`](https://github.com/openshift/velero/commit/ae329706aebf8b8de097cd0c63a591f77e794982) e2e: run the Kibishii snapshot cases on kind under CSI (#10658)
  - [`642a5bdf873b`](https://github.com/openshift/velero/commit/642a5bdf873be71c0af74e2b2b6b97ea0fb92cc9) e2e: match --features as the comma-separated list it is (#10661)
  - [`6093ea050cc4`](https://github.com/openshift/velero/commit/6093ea050cc408ab927ee9321fd5cbfcab2e2ce6) e2e: fail the suite when a label filter selects no specs (#10674)
  - [`b02f684ece3a`](https://github.com/openshift/velero/commit/b02f684ece3ab617bff956e6979bad8ad017302d) Clarify client and server version mismatch warnings (#10655)
  - [`e1a6c324b3c8`](https://github.com/openshift/velero/commit/e1a6c324b3c8155d993c4f53fcd9042cc6ba40c6) Fix restore resource priorities aliasing that can skip restoring resources (#10665)
  - [`eb4a0856036f`](https://github.com/openshift/velero/commit/eb4a0856036f18b29b0b9883186a9812ce267412) Allow backup and restore logs to be fetched while Finalizing
  - [`519cdcdac885`](https://github.com/openshift/velero/commit/519cdcdac885d196c7bf94917de4c88e814338f2) docs: point README OpenSSF Best Practices badge at bestpractices.dev (#10683)
  - [`6ab702cb0d33`](https://github.com/openshift/velero/commit/6ab702cb0d33c6f945872e41161789fa764e4bb6) Fix BLKZEROOUT ioctl request number in block uploader
  - [`c3dabae7a2f4`](https://github.com/openshift/velero/commit/c3dabae7a2f43850f4f15e0583209bbde33520f7) Rename changelog to PR number
  - [`d3f674fd2eeb`](https://github.com/openshift/velero/commit/d3f674fd2eebfa2a1127d64aa7588f3c6c677654) Treat a kopia snapshot not found after a repo refresh as deleted
  - [`5dde68f51b1d`](https://github.com/openshift/velero/commit/5dde68f51b1dfe8455caca88f96775236d6216f2) Add changelog for #10700
  - [`61b61769d1fd`](https://github.com/openshift/velero/commit/61b61769d1fd6a5ecb4b86966ed40e161a912cf5) Log the already deleted kopia snapshot with the repository logger
  - [`7ef330a05c9e`](https://github.com/openshift/velero/commit/7ef330a05c9e291c1aa859de8e61c537397c2649) Address review: document BLKZEROOUT constant, pin zero fallback test
  - [`8fd83a9dd2a6`](https://github.com/openshift/velero/commit/8fd83a9dd2a61afe4570497830c1c5082b3173c6) build(deps): bump github/codeql-action (#10697)
  - [`30c6d091fbea`](https://github.com/openshift/velero/commit/30c6d091fbea43e496424a0483f4f10cf4b089d9) docs: fix Kubernetes version check for volume group snapshots (#10685)
  - [`1e6c6e928784`](https://github.com/openshift/velero/commit/1e6c6e928784eaac88f188aa9838bbf0d10f575e) e2e: give the namespace-mapping cases real volumes on kind under CSI (#10679)
  - [`1c0a5792085e`](https://github.com/openshift/velero/commit/1c0a5792085ee0b9a48c0258ffb4d8d7ebe8a711) Merge pull request #10698 from kaovilai/fix-blkzeroout
  - [`3a642503a11b`](https://github.com/openshift/velero/commit/3a642503a11b7166a917ddcd616fea400f0f9a78) design: fix the order of the snapshot retention cases in block data mover (#10696)
  - [`3d8b9a8fed4f`](https://github.com/openshift/velero/commit/3d8b9a8fed4fa4b3c0e38cad152b1697b639b16f) Merge pull request #10700 from kaovilai/kopia-delete-snapshot-not-found
  - [`f7f684e6a571`](https://github.com/openshift/velero/commit/f7f684e6a5719bdca0dc34f4888a37c6cff645ed) Add user guide doc for volume data in-place restore (#10672)
  - [`e132f9adc739`](https://github.com/openshift/velero/commit/e132f9adc739424776fda890299719a6ae37c69e) Merge pull request #10673 from sapnasingh4852-source/fix/gcs-object-not-found
  - [`bcd162299f51`](https://github.com/openshift/velero/commit/bcd162299f51c1dc9e9fa7e96bbc6af7483d5580) Merge pull request #10684 from MaxFreedomPollard/fix/logs-during-finalizing
  - [`dfc7bd5373dc`](https://github.com/openshift/velero/commit/dfc7bd5373dcb6e54b3f9ce275b1122df0085462) add parallel-blocks-upload for block data mover
  - [`b7797c69217c`](https://github.com/openshift/velero/commit/b7797c69217cd7b619396e51cf0f296e87b4bb1a) overwrite default parallel-upload
  - [`49b8ababbc6a`](https://github.com/openshift/velero/commit/49b8ababbc6acd9480c309c6917157a0fc65356c) add UT for parallel files/blocks upload
  - [`e752f5585249`](https://github.com/openshift/velero/commit/e752f5585249197849fb1032e3b9a89265fae586) Merge branch 'main' into issue-fix-10724
  - [`2ab2078f8ad8`](https://github.com/openshift/velero/commit/2ab2078f8ad81d36ecb7594085b2ff3e44df596c) add doc for parallel file upload/download
  - [`7c570d884860`](https://github.com/openshift/velero/commit/7c570d884860f394041a584ea045e99181b4b10c) control parallel files download
  - [`e1d82fe4836c`](https://github.com/openshift/velero/commit/e1d82fe4836c77da0b99a7266605088766a67b7d) change log for issue 10724
  - [`73bddec8f7db`](https://github.com/openshift/velero/commit/73bddec8f7db0731aeff6f9815b7f9fd662793a2) e2e: run the Kibishii file system backup cases on kind under CSI (#10680)
  - [`fdb626231cb8`](https://github.com/openshift/velero/commit/fdb626231cb8de9bc1b63acfe9e2e73ed027a211) Remove qiuming-best from OWNERS of PROW action (#10742)
  - [`3efaa0c5ee85`](https://github.com/openshift/velero/commit/3efaa0c5ee85da1ab24c77945adab773bf17d591) e2e: finish converting the CSI feature checks to FeatureEnabled (#10678)
  - [`3a408a24be31`](https://github.com/openshift/velero/commit/3a408a24be31d7d9073983ebbe3aa9db27e5f1ef) e2e: add a target that runs the tests on a kind cluster it creates (#10652)
  - [`27c51514835e`](https://github.com/openshift/velero/commit/27c51514835ef601bf65707627d2fc4552462b60) e2e: run the BSL deletion snapshot case on kind under CSI (#10747)
  - [`323d828fb874`](https://github.com/openshift/velero/commit/323d828fb874a9938acc71639dcc24e7bd050081) build(deps): bump github.com/go-jose/go-jose/v4 from 4.1.4 to 4.1.6 (#10751)
  - [`c0bb00c9ef8d`](https://github.com/openshift/velero/commit/c0bb00c9ef8dfaa7b3c7d9a886efa2c84c14e73b) Merge pull request #10740 from Lyndon-Li/issue-fix-10724
  - [`7d51ed7e9c8f`](https://github.com/openshift/velero/commit/7d51ed7e9c8f6628a0c55eebadd9e992d69b0acc) rollback create retain snapshot from snapshotClass
  - [`38d99e726b23`](https://github.com/openshift/velero/commit/38d99e726b23e19625e7cebe5a5bc1306238cf12) add doc for volumeSnapshotClass
  - [`4420dd820c4b`](https://github.com/openshift/velero/commit/4420dd820c4b5021201371a653081c2a0c220f04) rollback create retain snapshot- #10753
  - [`e57e0ad22b1d`](https://github.com/openshift/velero/commit/e57e0ad22b1d64ad2d276408478402656e23438d) Fix the links to slack channels (#10755)
  - [`048ae636a2e2`](https://github.com/openshift/velero/commit/048ae636a2e236b8388df59f418f77f905a04d2c) Merge pull request #10753 from Lyndon-Li/rollback-create-retain-snapshot
  - [`f44d669c12cd`](https://github.com/openshift/velero/commit/f44d669c12cd7d6786741e05c7b3b53488b8e085) add doc for custom action in volume policy (#10760)
  - [`ba0415868dd0`](https://github.com/openshift/velero/commit/ba0415868dd090db0fbd3aaf09fa9541d28c65a1) docs: add data mover memory and upload concurrency tuning guidance (#10752)
  - [`65d40341b07c`](https://github.com/openshift/velero/commit/65d40341b07c490b41aafe76c67fb851be50af06) relocate kopia repo to velero-io (#10763)
  - [`ce474d01e858`](https://github.com/openshift/velero/commit/ce474d01e85834205d6a1311f3d44589bea85e31) Expose resourcemodifiers package to pkg for plugin reuse (#10759)
  - [`660f0e600346`](https://github.com/openshift/velero/commit/660f0e600346dd7a4594498c76d6af57e1cce238) restic deprecation: ignore-invalid-pvb-uploader (#10762)
  - [`9a8ab86f1b03`](https://github.com/openshift/velero/commit/9a8ab86f1b035f2229d6d5c5a92be1becab9a923) Modify the upgrade E2E test's from verion in Windows environment. (#10765)
  - [`4681af6e7524`](https://github.com/openshift/velero/commit/4681af6e75244c70ac4496fbdcd5c26b950e731a) ci: add CodeQL analysis for Go (#10695)
  - [`10d28735d33a`](https://github.com/openshift/velero/commit/10d28735d33aee36eb2bf15c6d93f2aa4baf248c) Group Go security updates in Dependabot (#10689)
  - [`a3d52faa8577`](https://github.com/openshift/velero/commit/a3d52faa8577d4efecc8375677af1cac727f8571) build(deps): bump the github-actions group with 2 updates
  - [`69a88f0a2e83`](https://github.com/openshift/velero/commit/69a88f0a2e83476985875e63f7a9a8aa405d9121) ignore incomplete PVB for backup sync
  - [`6a8d3d713dc6`](https://github.com/openshift/velero/commit/6a8d3d713dc6d8b4da0473cdaf9c45220a589860) Merge pull request #10769 from Lyndon-Li/igonre-incomplete-pvb-for-backup-sync
  - [`722b6d58f616`](https://github.com/openshift/velero/commit/722b6d58f6169665d5a4cb38d092c7205641407a) Merge pull request #10766 from velero-io/dependabot/github_actions/github-actions-271845e79b
  - [`ca903c4986a4`](https://github.com/openshift/velero/commit/ca903c4986a48854d272924724751938ba439634) remove the possible nil object from object list retrieved from BSL (#10771)
  - [`980dbc2de9bb`](https://github.com/openshift/velero/commit/980dbc2de9bb6d0e8956259e89e5913fc2ba92cc) Add tiger to OWNERS file
  - [`99ec7713de06`](https://github.com/openshift/velero/commit/99ec7713de0670cae775b392e7281b34331ae4f3) Revert API module split from PR #9943 (#10770)
  - [`7a82bfe395b3`](https://github.com/openshift/velero/commit/7a82bfe395b3e767f4ba48b615b2de99c2f32384) Refine the maintainers page on website
  - [`847d119291bb`](https://github.com/openshift/velero/commit/847d119291bbc491e2b08aab7011dd106bd2b960) e2e: run the FSBackup backup deletion case on kind under CSI (#10764)
  - [`b0d54e19a2fd`](https://github.com/openshift/velero/commit/b0d54e19a2fd6dc9606e6ac977f289c9615aa042) add upgrade to 1.19 doc (#10782)
  - [`7a5eb79bd450`](https://github.com/openshift/velero/commit/7a5eb79bd4509ce69dee85a696ffde4bbbb6757c) update readme for 1.19
  - [`88921b81a9d5`](https://github.com/openshift/velero/commit/88921b81a9d530fbce4aa911ee81f1e27abf026a) Merge pull request #10783 from Lyndon-Li/update-1.19-readme
  - [`cda9cde33ceb`](https://github.com/openshift/velero/commit/cda9cde33cebb87e6ac6dd9a5b37a87bc8900009) Merge pull request #10773 from reasonerjt/update-OWNERS
  - [`7a4b9ee1370b`](https://github.com/openshift/velero/commit/7a4b9ee1370b969408f66613c8d24d24a245bb16) Merge pull request #10778 from reasonerjt/update-doc-maintainer
  - [`ad5234e8cd7f`](https://github.com/openshift/velero/commit/ad5234e8cd7f9738334948a86a4bac2eeb7f0c73) add doc for 1.19
  - [`380094343b53`](https://github.com/openshift/velero/commit/380094343b5328d2fd2add2c87ba19557d263626) Add 1.19 release notes (#10761)
  - [`8eaef0e9b87d`](https://github.com/openshift/velero/commit/8eaef0e9b87d4a457ec6495af6ca7cffd3fbb698) Fix image vulnerabilities and bump Go to 1.27 (#10781)
  - [`0d9d93302d75`](https://github.com/openshift/velero/commit/0d9d93302d7548e03cd4df202a905fc035a4e05c) fix doc link for 1.19 implemented designs
  - [`9e51bbd032c4`](https://github.com/openshift/velero/commit/9e51bbd032c4a75024df1e9b3f0e95373e616174) Add 1.19 changelog and move implemented designs (#10786)
  - [`848a24edd322`](https://github.com/openshift/velero/commit/848a24edd3220ce32997f9c74c55752c5d23498a) Merge pull request #10785 from Lyndon-Li/1.19-doc
  - [`ff42d943d62f`](https://github.com/openshift/velero/commit/ff42d943d62f3ec87b8f017c88098f912cdf944c) fix(tilt): make the dev setup work on a clean checkout and on arm64 (#10739)
  - [`6ed67c01a00c`](https://github.com/openshift/velero/commit/6ed67c01a00cf4597155aebc621877f490073f95) Add Dependabot updates for run-jammy-tiny on supported release branches (#10692)
  - [`351c7db3055e`](https://github.com/openshift/velero/commit/351c7db3055e7932861fb6d3ec075b1895dee7e3) set 1.19 doc as latest (#10787)
  - [`1a122acdbd18`](https://github.com/openshift/velero/commit/1a122acdbd189138aeb76e264dd221ba801d8dc6) Add DATA_MOVER parameter to E2E tests (#10775)
  - [`00d439d6beff`](https://github.com/openshift/velero/commit/00d439d6beff5b3a4e1b21e26d650c2459122e3c) Fix E2E provider plugin images and add Velero v1.18 (#10774)
  - [`d2755e4042a0`](https://github.com/openshift/velero/commit/d2755e4042a0d96576bc7519df0087de06580eff) build(deps): bump the github-actions group across 1 directory with 6 updates (#10803)
  - [`beea69c13e86`](https://github.com/openshift/velero/commit/beea69c13e8668c59b319dea0f321f1427ba5d7e) Update the repositories on the support-process page (#10811)
  - [`5849559ae476`](https://github.com/openshift/velero/commit/5849559ae476e48d1a9cd4a03d574bfdf439b1f1) Reject malformed glob patterns in resource filters (#10586)
  - [`593c11b3ef05`](https://github.com/openshift/velero/commit/593c11b3ef05c82a6703c60fe9feb2d56f64aa31) Issue 10303: add pod deletion handler for VGDP watcher (#10807)
  - [`f01313083b74`](https://github.com/openshift/velero/commit/f01313083b749fdfe61301e9f2c9ee2fd380b5ae) Add Hippius to the S3-compatible object store providers list (#10815)
  - [`d3a43f1111ae`](https://github.com/openshift/velero/commit/d3a43f1111ae7fa32fd44407d9aa7e5b2bb1048f) Skip items with no applicable DeleteItemAction during backup deletion (#10808)
  - [`b64a671cf86a`](https://github.com/openshift/velero/commit/b64a671cf86aaf4dcbcd419b8a25393c0c73cd1a) Add E2E automation test cases for in-place restore (#10734)
  - [`71374158a8b9`](https://github.com/openshift/velero/commit/71374158a8b90920a744eb065b35e898d36ed554) Count backup/restore failures in metrics during startup cleanup (#10687)
  - [`9fa15e55b582`](https://github.com/openshift/velero/commit/9fa15e55b582736fea040bffa27f20a070fff36d) fix(controller): propagate context to PodVolumeRestore pod event handlers (#10810)
  - [`803939c5bea7`](https://github.com/openshift/velero/commit/803939c5bea753701d284a7f3cee77df620ce0e7) docs: fix the all-groups wildcard example for resource modifiers (#10820)
  - [`48b876fe2db6`](https://github.com/openshift/velero/commit/48b876fe2db639b56a84643bd8fb312049bf9cd5) build(deps): bump go.opentelemetry.io/otel/sdk (#10829)
  - [`4ffd3f864e06`](https://github.com/openshift/velero/commit/4ffd3f864e06679022b272a6cbbc1ba7a452c584) Fix cross-namespace data mover restore regressed by #10333
  - [`26c5a7b5314f`](https://github.com/openshift/velero/commit/26c5a7b5314f61a1b6071e8e595ba0f73996a1d4) Add changelog for #10834
  - [`cebccb40b4b0`](https://github.com/openshift/velero/commit/cebccb40b4b0e4aec375fefcb55dcfd34ec43d74) build(deps): bump korthout/backport-action (#10832)
  - [`89467eea8993`](https://github.com/openshift/velero/commit/89467eea8993452adca0aee7f20b75717aad5117) issue 10836: don't save snapshot when fs-uploader is incomplete
  - [`d5d410729c0d`](https://github.com/openshift/velero/commit/d5d410729c0d7853732f4f22e91c1c82015d1654) issue 10835: check cancel from context instead of kopia uploader
  - [`00fc527d4834`](https://github.com/openshift/velero/commit/00fc527d48345698723f612202dd3fd04e08209c) e2e: skip the remote snapshot waits on kind (#10822)
  - [`b160b56c86e0`](https://github.com/openshift/velero/commit/b160b56c86e0d918e310058ec26af2ca9ab79881) Merge pull request #10838 from Lyndon-Li/issue-fix-10835
  - [`36382119e907`](https://github.com/openshift/velero/commit/36382119e90756865a0d522b07653f963976ab97) Merge pull request #10837 from Lyndon-Li/issue-fix-10836
  - [`7bcb0f386c4b`](https://github.com/openshift/velero/commit/7bcb0f386c4ba8f5bfd7de9f7d48c17f0109b3df) Merge pull request #10834 from Abhayanthk/fix-restore-musthave-velero-namespace
  - [`290a05a756f0`](https://github.com/openshift/velero/commit/290a05a756f021e649105257c664970ce2f99805) fix(controller): propagate context to PodVolumeBackup pod event handlers (#10823)
  - [`d69d91aee2e3`](https://github.com/openshift/velero/commit/d69d91aee2e3f72df1187955721588e818adc3d3) issue 10839: remove the pod name when PVB is for a PVC (#10842)
  - [`4535816f7fdb`](https://github.com/openshift/velero/commit/4535816f7fdb0d8611abba3ec3ee077b11bde667) Fix VGS backup failure when backup name exceeds 63 characters (#10848)
  - [`25386e1d6f3d`](https://github.com/openshift/velero/commit/25386e1d6f3d83091444529d01aa1fd5005fdc24) e2e: verify the restore in the VolumeGroupSnapshot case (#10821)
  - [`18b11fb1cfb3`](https://github.com/openshift/velero/commit/18b11fb1cfb3f2353b6f6323d8265c787c950279) print load affinity value not address (#10827)
  - [`5a780cdf6dd6`](https://github.com/openshift/velero/commit/5a780cdf6dd6d7d0280b1f71d2f7080df2fef7b2) docs: correct schedule useOwnerReferencesInBackup deletion and block data mover volume mode guidance (#10718)
  - [`7d497c2ea658`](https://github.com/openshift/velero/commit/7d497c2ea658a574cf0b6e2eb94b45e061f374bf) Label Velero namespace with velero.io/exclude-from-backup=true on install (#9615)
  - [`b495afa53ed7`](https://github.com/openshift/velero/commit/b495afa53ed703bddb8030419a08ce8657c148a4) refactor: propagate context.Context in core kube secrets and namespace utilities (#10385)
  - [`433903dd4f50`](https://github.com/openshift/velero/commit/433903dd4f50b749efc7251f0a20b9633cf2edaa) build(deps): bump actions/setup-go (#10869)
  - [`57c25b73dad3`](https://github.com/openshift/velero/commit/57c25b73dad3e61984935e975dd17995813c44d0) Enable TLS for MinIO in the kind E2E workflow (#10794)
  - [`fc2fef583ece`](https://github.com/openshift/velero/commit/fc2fef583ece6c1db1b9ed60f14e9fb15a55c4ce) Remove the useless cases for retained PV (#10853)
  - [`f81260e8e22f`](https://github.com/openshift/velero/commit/f81260e8e22ff1202fa4c8f0720015e98876d955) fix(controller): use request context when fetching BSL in backup deletion (#10865)
  - [`21c6aee3cc2d`](https://github.com/openshift/velero/commit/21c6aee3cc2d5d516fea75b9a135fe689ca28d41) fix(maintenance): propagate caller context in maintenance job helpers (#10866)
  - [`ce3f1f65c1ea`](https://github.com/openshift/velero/commit/ce3f1f65c1ead42d3ca9d2e57d267bfd1ccd932f) Update Dependabot release branches
  - [`d463061885da`](https://github.com/openshift/velero/commit/d463061885dae0b77f17ea03c890cbb4fbbd2827) fix(controller): honor caller context when marking PVB/PVR as failed (#10858)
  - [`9b2dc40cbdf0`](https://github.com/openshift/velero/commit/9b2dc40cbdf02ce44ee80953a37758a57e86df73) Improve schedule validation errors with actionable cron guidance (#10595)
  - [`10765840f092`](https://github.com/openshift/velero/commit/10765840f0920414fe5bffcbaa86d93dabb920b0) Fix ReadyToStart backup recovery after restart (#10629)
  - [`027e179ba7e5`](https://github.com/openshift/velero/commit/027e179ba7e50be850b6a4a83ca4a9e430fdc0d0) docs: add Exaqube to ADOPTERS.md
  - [`cd4ce2b145ff`](https://github.com/openshift/velero/commit/cd4ce2b145ff675d03542e1f861f19f8963fa063) docs: wait for successful backups before simulating disasters (#10849)
  - [`4ec216306b9e`](https://github.com/openshift/velero/commit/4ec216306b9e2c27f5b7b10fd42578169230c22b) issue 10886: close VGDP when data mover CR is cancelled by controller
  - [`ef7b32018442`](https://github.com/openshift/velero/commit/ef7b320184422d29005ea79771a0ee7ca5d1b575) Merge pull request #10887 from Lyndon-Li/issue-fix-10886
  - [`4dd133413534`](https://github.com/openshift/velero/commit/4dd133413534e0f2d42c57e363b10cb5c223006d) Fix schedule overlap checks for queued backups
  - [`8bb2006028e0`](https://github.com/openshift/velero/commit/8bb2006028e042de93ff180df64beeabc4d26a6d) Fix changelog filename for PR 10898
  - [`b2efc0b9b856`](https://github.com/openshift/velero/commit/b2efc0b9b856f159ba98e2262034b9a9e7be6879) Document backup storage location availability and directory validation (#10890)
  - [`757a5d82e67e`](https://github.com/openshift/velero/commit/757a5d82e67e0e603ca53d74338a85a4b738a0fd) Add intolerate source node backupPVC configuration (#10889)
  - [`a9672d16eb20`](https://github.com/openshift/velero/commit/a9672d16eb2050d202a254c44575f947d317ef07) Update Dependabot release branches (#10878)
  - [`daedf6312cd3`](https://github.com/openshift/velero/commit/daedf6312cd3a04b5aad6f5d6fc2348545c804c5) fix(controller): use reconcile context for backup lookups in restore controllers (#10891)
  - [`64d40dd74b38`](https://github.com/openshift/velero/commit/64d40dd74b387cb2029e4486d96ac1a5c568b050) Treat omitted backup hook on-error as Fail (#10817)
  - [`3aab1593d782`](https://github.com/openshift/velero/commit/3aab1593d78224776e6e34339239b073c59bbb1f) issue 10912: retry of retrieving data mover CR before it reaches to InProgress (#10914)
  - [`373a14c482eb`](https://github.com/openshift/velero/commit/373a14c482ebad57357dee6cd08cea048c896142) Add OpenContainer source label to Dockerfiles
  - [`8dcae2dc0750`](https://github.com/openshift/velero/commit/8dcae2dc0750b28b9957dc973f5df0c728cce202) build(deps): bump the github-actions group across 1 directory with 4 updates (#10907)
  - [`e04cb550d91e`](https://github.com/openshift/velero/commit/e04cb550d91ee546563774285be781fc5015abd8) design for volume backup content exclusions
  - [`5def703240f2`](https://github.com/openshift/velero/commit/5def703240f257fffd18fb28afab8310ff96ae45) Address review feedbacks
  - [`927f6994e4df`](https://github.com/openshift/velero/commit/927f6994e4df5b76cd533b92d0d3abf9888d2fe1) Clarify exclusion policy scope and uploader-specific behavior
  - [`bdccbd3a0eb6`](https://github.com/openshift/velero/commit/bdccbd3a0eb6d94b2ca6c035ce89ff3d9d463211) Merge pull request #10844 from adam-jian-zhang/design/content-exclusion-for-volume-bakcup
  - [`14eebd9f2c9c`](https://github.com/openshift/velero/commit/14eebd9f2c9cf8a53296ea7b5a127bd183f7721e) docs: fix two section links in the restore reference (#10911)
  - [`80c3e161ca11`](https://github.com/openshift/velero/commit/80c3e161ca11d4562ffc1347652107e9cc3da252) Merge pull request #10898 from blackpiglet/fix-schedule-queued-backups
  - [`3d700e607ea0`](https://github.com/openshift/velero/commit/3d700e607ea0bf6ddab48ff5f8e1be40b81e17d8) Merge pull request #10923 from daveol/docker-opencontainer-label
  - [`4a3e62ac1000`](https://github.com/openshift/velero/commit/4a3e62ac1000374dbea5de664b95b2771417bb0d) Merge pull request #10883 from exaqube/adopters-exaqube
  - [`ea4d0f88f376`](https://github.com/openshift/velero/commit/ea4d0f88f37661a4f074d7982d5e1051891dd7df) bump up CSI snapshot metadata (#10934)
  - [`9c26c08d1795`](https://github.com/openshift/velero/commit/9c26c08d1795e1c44fa0afc71260b4c9dc90af7d) site: add a blog post on the CSI snapshot tests on kind (#10780)
  - [`83c63702efa8`](https://github.com/openshift/velero/commit/83c63702efa8961361320f53b6c0c8cb3330e289) fix(kopia): fix block restore write loop slice bounds (#10090)
  - [`b20347562783`](https://github.com/openshift/velero/commit/b2034756278387cbfdc929c96c70e73569cc3980) docs: add Oreon IT to ADOPTERS.md (#10944)
  - [`0ed5d04a857e`](https://github.com/openshift/velero/commit/0ed5d04a857e1e4b59015a8e00f9189f97102d30) Add S3 SSE-C headers to download requests (#10654)
  - [`d69a409981e1`](https://github.com/openshift/velero/commit/d69a409981e1063638811e8297e0ac19808f6f26) Fix restore finalization for restore names longer than 63 characters (#10942)
  - [`750198e5f45b`](https://github.com/openshift/velero/commit/750198e5f45b1d7faf8a4731700035ff9d700adc) merge upstream/main into oadp-dev
  - [`47697a0c6fa7`](https://github.com/openshift/velero/commit/47697a0c6fa7e2e93208ba405f6d5eac60c91eab) skip subresource in resource discovery (#6688)
  - [`82906f472b21`](https://github.com/openshift/velero/commit/82906f472b21d209615164be50b321032fa4d719) fix issue 6753
  - [`1519e97a2a78`](https://github.com/openshift/velero/commit/1519e97a2a787f1b761de95f1c1b64a3d9ec4aa7) Update restore controller logic for restore deletion (#6761)
  - [`58dc0f258e40`](https://github.com/openshift/velero/commit/58dc0f258e40af997072d809f9d0036d8a39454e) Fix #6752: add namespace exclude check.
  - [`31c0d8108003`](https://github.com/openshift/velero/commit/31c0d8108003ba0b09d94d2d3322e2ee9fde5345) add csi snapshot data movement doc
  - [`e980712dc184`](https://github.com/openshift/velero/commit/e980712dc1845ba0acec2777e88e020b529a9257) Modify changelogs for v1.12
  - [`bee715c53f4e`](https://github.com/openshift/velero/commit/bee715c53f4e47d887a7ac87fc1e8069abe9b02f) issue 6786:always delete VSC regardless of the deletion policy
  - [`8997f7fc25cd`](https://github.com/openshift/velero/commit/8997f7fc25cda7194785591c65de161fac7b47dc) issue: move plugin depdending podvolume functions to util pkg
  - [`cfa2f7c66561`](https://github.com/openshift/velero/commit/cfa2f7c66561698380a19357b5d88678b1b64396) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`955e5b13d453`](https://github.com/openshift/velero/commit/955e5b13d4531e52b924d21d60c8d502cdd7e859) changelog
  - [`f9871da63640`](https://github.com/openshift/velero/commit/f9871da63640c2a44044f32982a21ef42485ed0c) Add support for block volumes (#6680) (#6897)
  - [`9e12dde5a1ed`](https://github.com/openshift/velero/commit/9e12dde5a1eda65d096475f4327882026e86696c) Replace the base image with paketobuildpacks image
  - [`0f3089f25f0a`](https://github.com/openshift/velero/commit/0f3089f25f0abd85ef8dee08c7dd59406d0e49b4) issue 6734: spread backup pod evenly
  - [`ecbd40ad4d97`](https://github.com/openshift/velero/commit/ecbd40ad4d97fbba0cd789ad90c1f02b1d769b1d) Add doc links for new features to release note
  - [`d82a93993725`](https://github.com/openshift/velero/commit/d82a93993725008cba3e916cd44014f1d8d49795) fix issue 6647
  - [`51f9552d2cfe`](https://github.com/openshift/velero/commit/51f9552d2cfeb7bb8bdc0fc3efdcc7040c844571) Perf improvements for existing resource restore
  - [`ca4a76fbb3e5`](https://github.com/openshift/velero/commit/ca4a76fbb3e5761dae353351050b8c8edc98d723) issue #6807: Retry failed create when using generateName
  - [`a69cdcb64f62`](https://github.com/openshift/velero/commit/a69cdcb64f6227b0362b45b88b8eb6e65fb8712e) Import auth provider plugins
  - [`e62b07da8efc`](https://github.com/openshift/velero/commit/e62b07da8efcd09da56f717e3379bc787e38de19) Add v1.12.1 changelog
  - [`22ca757a9e07`](https://github.com/openshift/velero/commit/22ca757a9e075b5e463d4d95910c0a183043e6fe) Make Windows build skip BlockMode code.
  - [`9e2493e9d3dc`](https://github.com/openshift/velero/commit/9e2493e9d3dcbe9a8b0b4017f65e37b6394c4419) udmrepo use region specified in BSL when s3URL is empty
  - [`761b4901222e`](https://github.com/openshift/velero/commit/761b4901222ed10ea14d3a61a68a44bf5fedea29) Change v1.12.1 changelog
  - [`de2910e2284c`](https://github.com/openshift/velero/commit/de2910e2284cdb1658fc11a51630eab0282077d2) Dockerfile.ubi/travis local files
  - [`e846861e3d76`](https://github.com/openshift/velero/commit/e846861e3d761b4ef84e6a9702d50d9387db9237) Add BZ + Publish automation to repo (#82)
  - [`69039454e381`](https://github.com/openshift/velero/commit/69039454e381cd13ce537746ac55eea4ec44126f) remove dependabot config from fork
  - [`0ea5cafc467e`](https://github.com/openshift/velero/commit/0ea5cafc467e6359ea94442755fa8eb7b1ea6fce) Create Makefile.prow
  - [`c3c932a42904`](https://github.com/openshift/velero/commit/c3c932a42904753eeaa21ce2b899d774a543fb83) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`20b2cfd06302`](https://github.com/openshift/velero/commit/20b2cfd06302b13a9dc7bd60adbe04be8e9bcf4a) build velero-helper binary for datamover pod
  - [`9b7c200cc166`](https://github.com/openshift/velero/commit/9b7c200cc166c4c37aef6c302be3050b614f0fa3) restore: Use warning when Create IsAlreadyExist and Get error
  - [`bf8c755579b3`](https://github.com/openshift/velero/commit/bf8c755579b3d072865ff7a893ec5f75a36d2ccf) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`8839dbe4c125`](https://github.com/openshift/velero/commit/8839dbe4c1253623554ad9127c7aa30049f8312c) use ubi9-latest to build
  - [`5e61b7d66176`](https://github.com/openshift/velero/commit/5e61b7d661764ef476b6ceca97bac2ed21912da0) OADP-4225: add tzdata to Dockerfile.ubi
  - [`81d4b3707099`](https://github.com/openshift/velero/commit/81d4b370709901345e1e6a6bfc50b90a617cdfd0) fix: CI (#316)
  - [`44240a2a82a4`](https://github.com/openshift/velero/commit/44240a2a82a4d37ded3a147b0a861cc83baa3e12) fix: ARM images (#332)
  - [`028101e0cc0c`](https://github.com/openshift/velero/commit/028101e0cc0ca32a162ffd3f8fb7ba6f4e3cfabd) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`d89a78362450`](https://github.com/openshift/velero/commit/d89a783624500e78ffdcccd82f3eaa21fbe1aa89) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`18a447c266fc`](https://github.com/openshift/velero/commit/18a447c266fc2b02761a3f8f045208b5ff09f27f) Downstream only: Rework of Makefile and incusion of lint
  - [`1b38a1f99f21`](https://github.com/openshift/velero/commit/1b38a1f99f219df753f0cd0d4243961e53bfbc41) Downstream only - fix lint error in downtream change (#343)
  - [`36ec81297cb5`](https://github.com/openshift/velero/commit/36ec81297cb59a7684696f21226ae337cb43d704) run oadp-operator e2e test from the velero repo (#353)
  - [`c37d73cc005c`](https://github.com/openshift/velero/commit/c37d73cc005cc2fea6f4e1b6095bf0f4906ee46c) DS Owners
  - [`c375bb18f83a`](https://github.com/openshift/velero/commit/c375bb18f83a3568ad6dba419bbf53c91fcfd287) updated controller-gen version
  - [`e0cc0e01dfd2`](https://github.com/openshift/velero/commit/e0cc0e01dfd226b719c8d695c8fbe3031c568357) Include velero-restore-helper binary in velero image (#374)
  - [`0a60231d75a7`](https://github.com/openshift/velero/commit/0a60231d75a772d69d9d7f79a6d91494de8b5a59) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`0c71fc9a1b45`](https://github.com/openshift/velero/commit/0c71fc9a1b45b75147a86bd19b1a90e6829b626e) UPSTREAM: <drop>: Updating go modules
  - [`6e9ffd3b84c5`](https://github.com/openshift/velero/commit/6e9ffd3b84c5eee9690aa6b5683bcfbd144288c5) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`ef6764cac56a`](https://github.com/openshift/velero/commit/ef6764cac56adb082471702959edf4d1979fd6b9) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`2bdbd948d69f`](https://github.com/openshift/velero/commit/2bdbd948d69ffb61266afd7317e6536ff42f3ff3) UPSTREAM: <drop>: Updating go modules
  - [`72f03e1370c3`](https://github.com/openshift/velero/commit/72f03e1370c3c7bc4b44351a9e22c222af19d6f2) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`1bf5a4361fb5`](https://github.com/openshift/velero/commit/1bf5a4361fb5c8d6e27210470e96cbdbbdc5b20e) add konfluxdockerfile for future
  - [`b80113e5c998`](https://github.com/openshift/velero/commit/b80113e5c99863f343b5a10df1af4e00c56fce91) UPSTREAM: <drop>: Updating go modules
  - [`fce3ce98ff24`](https://github.com/openshift/velero/commit/fce3ce98ff2453ba0d5c98f3d1205a3c70aa25d3) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`3481cff137a4`](https://github.com/openshift/velero/commit/3481cff137a4ab0d93d56e5f7df916f1129f93a8) Fail fast when golangci-lint version extraction returns empty
  - [`717e72e93269`](https://github.com/openshift/velero/commit/717e72e93269ac843f96124a81ebe0341a2082e9) Add joeavaikath to OWNERS
  - [`3217ad7c2856`](https://github.com/openshift/velero/commit/3217ad7c2856086e82d03e4b04063f89482d5179) UPSTREAM: <carry>: Fix non-constant format strings flagged by go vet
  - [`469c68f2e0ac`](https://github.com/openshift/velero/commit/469c68f2e0ace066fe2703646a2e9a14b21c4932) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`6f0de4748386`](https://github.com/openshift/velero/commit/6f0de4748386fe891a0b945274536414a86423a5) UPSTREAM: <drop>: Updating go modules
  - [`8b69de9c16a4`](https://github.com/openshift/velero/commit/8b69de9c16a44ccfb485f2ed219cbe8fce787fdd) UPSTREAM: <drop>: update restic @ 179f18d3d (branch oadp-dev)
  - [`2233f9bbe3c9`](https://github.com/openshift/velero/commit/2233f9bbe3c9f96674e2719efc0d61f584c9466f) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`9317b20c3989`](https://github.com/openshift/velero/commit/9317b20c3989f7575f86ca51b43343bfcef8d28d) UPSTREAM: <drop>: Updating go modules
  - [`b059d5b84b94`](https://github.com/openshift/velero/commit/b059d5b84b94416aa1f3338bc740d6e43a2b0b01) UPSTREAM: <drop>: update restic @ 21e781dec (branch oadp-dev)
  - [`ace44d4ea129`](https://github.com/openshift/velero/commit/ace44d4ea129cd5b7853582f48239309e73a4a01) Remove inactive users from OWNERS
  - [`8dbd3dcf51fc`](https://github.com/openshift/velero/commit/8dbd3dcf51fcc7114acddfabca5e137bdd5eedc7) refactor: Optimize VSC handle readiness polling for VSS backups
  - [`d5a1d565f5df`](https://github.com/openshift/velero/commit/d5a1d565f5df4df88ab3208b7276ab725dfae268) feat: Implement early frequent polling for CSI snapshots
  - [`5d22926b3b1e`](https://github.com/openshift/velero/commit/5d22926b3b1ed9d140c8cf785cfa73d0e7632299) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`c78d9fb7fd32`](https://github.com/openshift/velero/commit/c78d9fb7fd328689503390cd54d17be227cc3ef3) UPSTREAM: <carry>: restore DefaultResourceModifierConfigMap field dropped during rebase
  - [`c04dda78a92d`](https://github.com/openshift/velero/commit/c04dda78a92d84e99deaf9da8c76a3e47dece23c) UPSTREAM: <drop>: Updating go modules
  - [`bd14d4ce1545`](https://github.com/openshift/velero/commit/bd14d4ce1545068d0e0bce7ed3bd30fe5b19bf25) UPSTREAM: <carry>: gofmt alignment fix for install package structs
  - [`d6a4b8690170`](https://github.com/openshift/velero/commit/d6a4b869017019b8245aa6e19c795916816afa8e) Add PrasadJoshi12 as approver and reviewer
  - [`e007f2067bda`](https://github.com/openshift/velero/commit/e007f2067bdae3c3436a4ce77bc95d12992798e3) Remove bz-pr-action GitHub Actions workflow
  - [`dc5d0352d197`](https://github.com/openshift/velero/commit/dc5d0352d1971c26afa4b187898da9e6ade541db) Remove obsolete bz-on-pr-merge workflow
  - [`8730595656b6`](https://github.com/openshift/velero/commit/8730595656b6577420268552ed713c6187ec2b42) Add AGENTS.md and AI tool configurations for agentic development readiness
  - [`5ab0bf05991c`](https://github.com/openshift/velero/commit/5ab0bf05991c8949850df64415af97007263fcb5) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`93b4b110618d`](https://github.com/openshift/velero/commit/93b4b110618db1e0f148ebfb03a30eb237196126) UPSTREAM: <carry>: keep the OADP kopia env override, upstream owns the defaults
  - [`f4cc3ffc85ba`](https://github.com/openshift/velero/commit/f4cc3ffc85ba304568cce2993a114b6d56285fd0) UPSTREAM: <carry>: adapt to velero-io module, pkg/apis revert, and cacert signature
  - [`64ebde1d4a8e`](https://github.com/openshift/velero/commit/64ebde1d4a8ec19e73c33e0e6882a3017544f6fe) UPSTREAM: <drop>: update restic @ a4f8eef61 (branch oadp-dev)
  - [`44d2555c7ef2`](https://github.com/openshift/velero/commit/44d2555c7ef282dd192c33f14bf78b2694677894) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae5f22326f18`](https://github.com/openshift/velero/commit/ae5f22326f18d71875ac5cdaef2b21f47bf4c28c) Merge pull request #609 from oadp-rebasebot/rebase-bot-oadp-dev
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-dev): `35c7b5331189` → `a4f8eef617b9`
  - [`6e205d2a7dd7`](https://github.com/openshift/restic/commit/6e205d2a7dd7fa8cf9eb78faa66064d33b8b1d3c) CVE fixes from velero
  - [`8c4c3fbfe03e`](https://github.com/openshift/restic/commit/8c4c3fbfe03e831fe1e81bb8ec486aae94bfeabb) Merge pull request #42 from sseago/go-mod-cve
  - [`356d18040ed4`](https://github.com/openshift/restic/commit/356d18040ed456a5ae70b0847dec53c8c87660dc) fix CVE-2026-33186
  - [`179f18d3d9a1`](https://github.com/openshift/restic/commit/179f18d3d9a1a06081bdc5d3952a27f30d786277) using go 1.26
  - [`e986314c2dfb`](https://github.com/openshift/restic/commit/e986314c2dfb2bac3986825402bbbd743b2711a8) Group all Go dependency updates in Dependabot
  - [`21e781dec020`](https://github.com/openshift/restic/commit/21e781dec020ce840755c1ecdd86f42e673cc6ee) Merge pull request #63 from openshift/dependabot-group-go-deps
  - [`06ef7dbbd8d4`](https://github.com/openshift/restic/commit/06ef7dbbd8d41c0c3340fb344a6e6df77241055d) ci: disable upstream tests workflow
  - [`a4f8eef617b9`](https://github.com/openshift/restic/commit/a4f8eef617b9d278d6fa6ab011bbeca30044282f) Merge pull request #77 from kaovilai/ci/disable-tests-workflow-oadp-dev
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-dev): `20bfabbfc7a0` → `9484815ab194`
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
  - [`db82e4571679`](https://github.com/migtools/kopia/commit/db82e45716790e945f598c95b399a70c047a0c1b) deps(build): upgrade Go to 1.25.5 (#5059)
  - [`f36079b69ea6`](https://github.com/migtools/kopia/commit/f36079b69ea68ec166114ca59647abb1462735ac) build(deps): bump the common-golang-dependencies group with 10 updates (#5067)
  - [`e25a7ae35501`](https://github.com/migtools/kopia/commit/e25a7ae3550137a1892652a72e04720a6521a0c6) build(deps): bump the telemetry-dependencies group with 4 updates (#5068)
  - [`3a86da40d780`](https://github.com/migtools/kopia/commit/3a86da40d78044ab9719cac35f5b50260f8690d8) build(deps): bump google.golang.org/protobuf (#5073)
  - [`6e7cb5990ec6`](https://github.com/migtools/kopia/commit/6e7cb5990ec6605abccce95f11d659a33a0e5457) Add a new function to create the Azure backend storage with the provided client
  - [`d946b1e75197`](https://github.com/migtools/kopia/commit/d946b1e751970b74e70cc64e6fa3eaaac591817f) Merge pull request #29 from Lyndon-Li/v0.22.3-velero-patch
  - [`5e6d45833961`](https://github.com/migtools/kopia/commit/5e6d45833961940f2ba069a999a535188ad01524) merge upstream/v0.22.3-velero-patch into oadp-dev
  - [`faf97c3be0a9`](https://github.com/migtools/kopia/commit/faf97c3be0a9300ded62874088213b48401e0d0b) build(deps): bump the github-actions group with 5 updates (#5087)
  - [`84df2a754569`](https://github.com/migtools/kopia/commit/84df2a7545698429617fcdd7ada7ae688a4f3e91) build(deps): bump github.com/prometheus/common (#5093)
  - [`12e59e388d4a`](https://github.com/migtools/kopia/commit/12e59e388d4adf2f1b62e332e2f31e05b19d0abd) build(deps): bump docker/setup-buildx-action in the docker group (#5088)
  - [`883cac3d9a92`](https://github.com/migtools/kopia/commit/883cac3d9a92b2c884a2d5a3213712319fe503ca) Upgrade Go to 1.25.6 (#5127)
  - [`0cd4c96026a5`](https://github.com/migtools/kopia/commit/0cd4c96026a594b24d7980ede305cd4daccfca0d) build(deps): bump tar and electron-builder in /app (#5121)
  - [`02a6838f8fdb`](https://github.com/migtools/kopia/commit/02a6838f8fdb794a779fb752f5c8192a63d626e9) build(deps): bump codecov/codecov-action from 5.5.1 to 5.5.2 (#5090)
  - [`2800046e988d`](https://github.com/migtools/kopia/commit/2800046e988db0cebd5fc86ed3a176759b88ff31) build(deps-dev): bump lodash from 4.17.21 to 4.17.23 in /app (#5114)
  - [`2e34b51d095a`](https://github.com/migtools/kopia/commit/2e34b51d095aac41a4784359a705418c46095826) build(deps): bump github.com/klauspost/compress from 1.18.2 to 1.18.3 (#5111)
  - [`db177169ce66`](https://github.com/migtools/kopia/commit/db177169ce6661bdd05008deb41cb03261a8a66b) build(deps): bump github.com/studio-b12/gowebdav from 0.11.0 to 0.12.0 (#5119)
  - [`a4d6f0036791`](https://github.com/migtools/kopia/commit/a4d6f0036791677fa981f78328e099927e3160db) build(deps): bump the telemetry-dependencies group with 4 updates (#5128)
  - [`adf89380a6cb`](https://github.com/migtools/kopia/commit/adf89380a6cbc6b13577d9f419d16318ffe9737c) build(deps): bump the github-actions group with 3 updates (#5125)
  - [`455ae571e3db`](https://github.com/migtools/kopia/commit/455ae571e3dbc3b4e674f495de63ccef566a1e55) build(deps): bump github.com/klauspost/reedsolomon from 1.12.6 to 1.13.1 (#5129)
  - [`243c21ad5498`](https://github.com/migtools/kopia/commit/243c21ad5498b77312e8d70ddd375268f1da4add) build(deps): bump dawidd6/action-homebrew-bump-formula from 5 to 7 (#5089)
  - [`88c3cb524c62`](https://github.com/migtools/kopia/commit/88c3cb524c621e87a3c611267bd39edaeaf8e9e6) docs: Fix typos in Architecture documentation (#5120)
  - [`ddac7c36c0ee`](https://github.com/migtools/kopia/commit/ddac7c36c0eeac22494621aa0ceb8618b802b995) build(deps): bump the common-golang-dependencies group across 1 directory with 5 updates (#5131)
  - [`c883d86eee6b`](https://github.com/migtools/kopia/commit/c883d86eee6b7614f45f2723e6a88ae993290e1e) build(deps-dev): bump @isaacs/brace-expansion in /app (#5133)
  - [`77ccabb69710`](https://github.com/migtools/kopia/commit/77ccabb69710a02cc40f84a93a1c96fa7925cfe6) build(deps): bump github.com/coreos/go-systemd/v22 from 22.6.0 to 22.7.0 (#5135)
  - [`804555574421`](https://github.com/migtools/kopia/commit/80455557442131d73449e0d4ff92277212c3e59a) build(deps): bump the common-golang-dependencies group across 1 directory with 2 updates (#5136)
  - [`313877c39713`](https://github.com/migtools/kopia/commit/313877c3971311a9729e5581274a32ef9352c3fe) feat(ui): upgraded htmlui to the latest version (#5137)
  - [`5cf7f8fb5fbb`](https://github.com/migtools/kopia/commit/5cf7f8fb5fbbcea10de60c68c1b98d592fe90f1c) build(deps): upgrade Go to 1.25.7 (#5143)
  - [`05ca6b3335bd`](https://github.com/migtools/kopia/commit/05ca6b3335bdeaf641fafc355c07f5df5d902abd) build(deps): bump google.golang.org/api (#5140)
  - [`6399642e4656`](https://github.com/migtools/kopia/commit/6399642e4656db15cba48584c61563f6a3de13d7) build(deps): bump github.com/klauspost/reedsolomon from 1.13.1 to 1.13.2 (#5141)
  - [`71e35d773fe1`](https://github.com/migtools/kopia/commit/71e35d773fe10e420f77bbc414ec779359b40007) feat(snapshot): disable progress by default if no tty (#5066)
  - [`f9fdc89dd178`](https://github.com/migtools/kopia/commit/f9fdc89dd178a14280ec4191aa0ad5981b8d2bd2) build(deps): bump the common-golang-dependencies group with 7 updates (#5148)
  - [`6b214b630a8b`](https://github.com/migtools/kopia/commit/6b214b630a8b683b0dfbeafd7656dddab4b0c0d1) build(deps): bump github.com/klauspost/compress from 1.18.3 to 1.18.4 (#5149)
  - [`f6e3c40a248f`](https://github.com/migtools/kopia/commit/f6e3c40a248f504edf07db884e42fd4c35ca91d1) chore(infra): update agent instructions (#5153)
  - [`33d2bb3f7457`](https://github.com/migtools/kopia/commit/33d2bb3f74576e8043a1d1d3d8817948704fc100) chore(ci): add install-checklocks convenience target (#5152)
  - [`8ec295eddd2f`](https://github.com/migtools/kopia/commit/8ec295eddd2f61ec0a4bd628d6b5fa2f40f031ea) fix(providers): sync file in FS provider to ensure data is persisted (#5150)
  - [`a9ad321f60d7`](https://github.com/migtools/kopia/commit/a9ad321f60d7a9444a6ddc45bbcbbde9da70040b) test(providers): notify after releasing the lock (#5154)
  - [`b68c22afd36d`](https://github.com/migtools/kopia/commit/b68c22afd36d13ed0a1bc89334ab4b0ae6e948b3) Merge pull request #11 from oadp-rebasebot/rebase-bot-oadp-dev
  - [`90311bb8c05a`](https://github.com/migtools/kopia/commit/90311bb8c05a163ccacf0baa7185a9cd666b75f0) build(deps): bump the common-golang-dependencies group with 3 updates (#5158)
  - [`a2d62c83404d`](https://github.com/migtools/kopia/commit/a2d62c83404d770e333929ae9690a911a0743f20) build(deps-dev): bump tar from 7.5.7 to 7.5.9 in /app (#5159)
  - [`d2a60d2081b9`](https://github.com/migtools/kopia/commit/d2a60d2081b907e1bb3938488e53cbb5cdfadf2f) fix(providers): cleanup temporary file on put blob failure (#5157)
  - [`77dd1b8150e4`](https://github.com/migtools/kopia/commit/77dd1b8150e472549efe26b3ca44c921ab00c558) test(providers): make tests with injected errors more robust (#5164)
  - [`59325e323ee4`](https://github.com/migtools/kopia/commit/59325e323ee4a98b628c2e449a7b48ffe64e4e8c) test(providers): update injected error message (#5165)
  - [`735393499db1`](https://github.com/migtools/kopia/commit/735393499db11c067c48c9bd43cac1178b1e11f6) test(providers): require.NoError (#5166)
  - [`7598f7409807`](https://github.com/migtools/kopia/commit/7598f74098072f6497185e9fadc74e9053956cda) build(deps): bump the kopia-ui-npm-dependencies group across 1 directory with 14 updates (#5126)
  - [`418b4849d866`](https://github.com/migtools/kopia/commit/418b4849d866110a0f01a5180e401b9f9652087b) fix(providers): perform maximum of 2 attempt in `PutBlobInPath` (#5168)
  - [`a5086ac9ab43`](https://github.com/migtools/kopia/commit/a5086ac9ab43b906209d3211c83b719233efb9e1) feat(ui): upgraded htmlui to the latest version (#5172)
  - [`a49a34b31d57`](https://github.com/migtools/kopia/commit/a49a34b31d57276d3a5c51902555e9433c34ed46) build(deps): bump google.golang.org/api (#5170)
  - [`48ed6122d993`](https://github.com/migtools/kopia/commit/48ed6122d99321ae569c063fbb23e1b80c86f3f6) build(deps-dev): bump electron (#5171)
  - [`888f049c9ced`](https://github.com/migtools/kopia/commit/888f049c9ced86f7c7dee39e9f49070048953107) build(deps): bump ajv from 6.12.6 to 6.14.0 in /app (#5175)
  - [`3a3ae93d7495`](https://github.com/migtools/kopia/commit/3a3ae93d7495d5b94544654f995b956fd763fb4f) feat(ui): upgraded htmlui to the latest version (#5177)
  - [`5adebb8347b1`](https://github.com/migtools/kopia/commit/5adebb8347b1d430b8e5c7b0ca30483b65801377) refactor(general): add byte units to maintenance stat summaries (#5178)
  - [`359854fabd57`](https://github.com/migtools/kopia/commit/359854fabd579f18cf7cbe8bfd6fca0dfc500e43) build(deps): bump google.golang.org/api (#5179)
  - [`f3f8c3c5c3a9`](https://github.com/migtools/kopia/commit/f3f8c3c5c3a983f606992a4e44e6bccfeae518aa) build(deps): bump the common-golang-dependencies group with 2 updates (#5191)
  - [`266021cc73b5`](https://github.com/migtools/kopia/commit/266021cc73b511381c77753ef4a39a4ad9ad69a7) feat(ui): upgraded htmlui to the latest version (#5190)
  - [`9cc4af9559e9`](https://github.com/migtools/kopia/commit/9cc4af9559e98fac63b63fc7d2652217040f32f9) build(deps-dev): bump minimatch from 3.1.2 to 3.1.5 in /app (#5193)
  - [`754c77739b6f`](https://github.com/migtools/kopia/commit/754c77739b6fba98ba192b7b0ab63989067e8dc0) build(deps): bump the github-actions group with 6 updates (#5192)
  - [`914d57c896b2`](https://github.com/migtools/kopia/commit/914d57c896b2dfca99f92a7691477001cd1f2a69) build(deps-dev): bump electron (#5189)
  - [`665c463827cd`](https://github.com/migtools/kopia/commit/665c463827cd265068e50b39f4bd30d0829231e1) build(deps): bump the telemetry-dependencies group with 4 updates (#5196)
  - [`af17b292c335`](https://github.com/migtools/kopia/commit/af17b292c3356734dd10a57760af77b99bf261b1) chore(docs): generate lock file for netlify build (#5195)
  - [`49e0071ebe80`](https://github.com/migtools/kopia/commit/49e0071ebe80ab8312b3ebcc8aa372d8872af7ea) build(deps-dev): bump tar from 7.5.9 to 7.5.10 in /app (#5204)
  - [`24b93de857ef`](https://github.com/migtools/kopia/commit/24b93de857ef93257f54de49f33a4357e52dd64a) build(deps): upgrade Go to 1.25.8 (#5212)
  - [`00f9eddf9edc`](https://github.com/migtools/kopia/commit/00f9eddf9edc80d66ccb4c921bcf152b7e6bb6ed) build(deps): bump the common-golang-dependencies group across 1 directory with 7 updates (#5214)
  - [`f4a4c4e48aa6`](https://github.com/migtools/kopia/commit/f4a4c4e48aa6331e4bbf0013d6236725f57fcf07) build(deps): bump the telemetry-dependencies group with 4 updates (#5209)
  - [`e7075a8f4ddc`](https://github.com/migtools/kopia/commit/e7075a8f4ddc689b6aa52150e6612b737f31e3a9) build(deps): bump github.com/klauspost/reedsolomon from 1.13.2 to 1.13.3 (#5211)
  - [`d698345d6b13`](https://github.com/migtools/kopia/commit/d698345d6b1380878574ce38d6316b8a64c9a131) build(deps): bump github.com/mxk/go-vss from 1.2.0 to 1.2.1 (#5210)
  - [`62106db4e9f9`](https://github.com/migtools/kopia/commit/62106db4e9f99af5d665396d0998a4d46ec54c46) build(deps-dev): bump tar from 7.5.10 to 7.5.11 in /app (#5213)
  - [`ce6b45043963`](https://github.com/migtools/kopia/commit/ce6b4504396336d46207841012b45c7ad171d89d) build(deps): bump the common-golang-dependencies group with 7 updates (#5220)
  - [`7723aa0274e2`](https://github.com/migtools/kopia/commit/7723aa0274e2db84cba14e347593714ac1909705) chore(ci): avoid duplicate test failure output (#5222)
  - [`9039fffb23ab`](https://github.com/migtools/kopia/commit/9039fffb23ab18bb07d20f9dd8cdcc651001979a) feat(ui): upgraded htmlui to the latest version (#5223)
  - [`ed40a2f8b48f`](https://github.com/migtools/kopia/commit/ed40a2f8b48f60a1ae78e831147064ada4d68336) fix(repository): failures when exceeding Windows `MAX_PATH` (#5226)
  - [`873a89a08df4`](https://github.com/migtools/kopia/commit/873a89a08df4bc8a228ee309f9cf908ae99517cc) refactor(general): move `SafeLongFilename` to `ospath` (#5227)
  - [`38fb7ef699ef`](https://github.com/migtools/kopia/commit/38fb7ef699ef98288e8b639b347c0f7ce27ef93f) refactor(testing): `TestSnapshotFail`* (#5225)
  - [`3ea28b4af382`](https://github.com/migtools/kopia/commit/3ea28b4af382e10725bd8c3cd877c7a00fcf82b8) refactor(testing): nits in TestSnapFail tests (#5228)
  - [`e37382478d37`](https://github.com/migtools/kopia/commit/e37382478d37331f89e417923ad6af8e20ba52eb) build(deps): bump google.golang.org/grpc from 1.79.2 to 1.79.3 (#5229)
  - [`4fe60817a0d4`](https://github.com/migtools/kopia/commit/4fe60817a0d41710fab4a97c33e0c74c2ce2ebce) fix(snapshots): inaccessible entry causes parent directory to be skipped (#5217)
  - [`66aa378203d1`](https://github.com/migtools/kopia/commit/66aa378203d1fc3c7c55035cf69f2ce83e4f14ae) Fix typo in backup validity and consistency section (#5215)
  - [`2fbd4f5c958b`](https://github.com/migtools/kopia/commit/2fbd4f5c958b76f71942b51d9d4c24d1a4d705e9) fix(deps): OADP-7565: bump Go toolchain to 1.25.8 and update dependencies
  - [`df247ecf9209`](https://github.com/migtools/kopia/commit/df247ecf920967a3fc5fed72daf1b4e5e6048064) fix(snapshots): ErrorEntry policy resolution to use child policy (#5234)
  - [`ad69cd258025`](https://github.com/migtools/kopia/commit/ad69cd2580250486095be751feeea4584aa3bd7e) fix(general): do not included concatenated entries in log (#5231)
  - [`30d2789aa138`](https://github.com/migtools/kopia/commit/30d2789aa138c1862005283559d05a0ac3e449a6) Merge pull request #14 from kaovilai/oadp-dev-go1.25.8
  - [`d1bc68ef61b0`](https://github.com/migtools/kopia/commit/d1bc68ef61b0b8fa245eef806f05ad332c43c011) refactor(general): cleanup nits (#5236)
  - [`568f9a8e8645`](https://github.com/migtools/kopia/commit/568f9a8e86450f138a81cb92aba0c2d936bd3d80) feat(ui): upgraded htmlui to the latest version (#5239)
  - [`39fcd3382363`](https://github.com/migtools/kopia/commit/39fcd3382363e5e5d10751f93c01899abeb3a7c1) build(deps): bump github.com/klauspost/compress from 1.18.4 to 1.18.5 (#5240)
  - [`e743e84b729d`](https://github.com/migtools/kopia/commit/e743e84b729dcdb16ae0f5bd89f84131f36c40bc) build(deps): bump github.com/zalando/go-keyring from 0.2.6 to 0.2.8 (#5241)
  - [`6ac516b96a68`](https://github.com/migtools/kopia/commit/6ac516b96a68c10d74fbb15497bbbbcdb0d19802) build(deps): bump github.com/fatih/color from 1.18.0 to 1.19.0 (#5242)
  - [`ee9ad38efeae`](https://github.com/migtools/kopia/commit/ee9ad38efeaecdba392cfc30e1b63be67675abda) build(deps-dev): gotestsum to v1.13.0 (#5246)
  - [`14aa20e69937`](https://github.com/migtools/kopia/commit/14aa20e69937206e62a848aa4cc6e1afdac18f49) build(deps-dev): bump picomatch from 4.0.3 to 4.0.4 in /app (#5249)
  - [`61328d515d34`](https://github.com/migtools/kopia/commit/61328d515d34f10a81db307cb862bda3884a880b) build(deps-dev): bump picomatch from 2.3.1 to 2.3.2 in /site (#5248)
  - [`2c6b9b259679`](https://github.com/migtools/kopia/commit/2c6b9b25967907f099d0df93ede9c42bb9dff28e) build(deps-dev): bump yaml from 2.8.2 to 2.8.3 in /site (#5250)
  - [`1d7539e0d231`](https://github.com/migtools/kopia/commit/1d7539e0d2315da3457724fd0cdef0b2a6f5ab21) feat(ui): upgraded htmlui to the latest version (#5251)
  - [`67f26feb9318`](https://github.com/migtools/kopia/commit/67f26feb931875a74537bca096f905f7268c3019) test(kopiaui): skip htmlui tests that are timing out (#5257)
  - [`5a9bf683ae03`](https://github.com/migtools/kopia/commit/5a9bf683ae03b7d2b695ec4d1c59b6cf2ceade6f) use gotestsum for htmlui-e2e tests (#5258)
  - [`42729447ccdb`](https://github.com/migtools/kopia/commit/42729447ccdb42df2a7a71d9062f6311404468a7) build(deps): bump google.golang.org/api (#5254)
  - [`9360017c9f17`](https://github.com/migtools/kopia/commit/9360017c9f1780a2096fd08a973018be6cf47e8d) build(deps-dev): bump brace-expansion from 1.1.12 to 1.1.13 in /app (#5260)
  - [`0f6e60b62126`](https://github.com/migtools/kopia/commit/0f6e60b62126a6e8bdb05a30f69fc6f2aa2294e6) build(deps-dev): bump @xmldom/xmldom from 0.8.11 to 0.8.12 in /app (#5261)
  - [`22e54a765a2c`](https://github.com/migtools/kopia/commit/22e54a765a2c6b9bca71482c451b0294ba8da195) UPSTREAM: <carry>: Add OWNERS file
  - [`7e7ed7704656`](https://github.com/migtools/kopia/commit/7e7ed77046565785a1440d653d8916283d1562b5) Merge pull request #15 from migtools/add-owners-oadp-dev
  - [`78407b1d5f96`](https://github.com/migtools/kopia/commit/78407b1d5f96e7771d4d0450111b178dab83a4c4) refactor(general): string nits (#5265)
  - [`29d4118aac50`](https://github.com/migtools/kopia/commit/29d4118aac50fc0b2831588cfd2ae20526b59052) refactor(general): address potential conversion overflows (#5266)
  - [`b984c25a218a`](https://github.com/migtools/kopia/commit/b984c25a218a118ff756774add1ebc726eb05d72) build(deps): bump codecov/codecov-action from 5.5.2 to 6.0.0 (#5269)
  - [`af97e6199acf`](https://github.com/migtools/kopia/commit/af97e6199acfcdc57a53760b2fbceace2bf2b8c8) build(deps): bump the docker group with 2 updates (#5268)
  - [`065eea75cc72`](https://github.com/migtools/kopia/commit/065eea75cc72c4a6b999111a68ffb534e3defd5f) build(deps-dev): bump the kopia-ui-npm-dependencies group (#5270)
  - [`11edc7289d6e`](https://github.com/migtools/kopia/commit/11edc7289d6eece2e480bf52a9fc825817af85e3) build(deps): bump the github-actions group with 4 updates (#5267)
  - [`06e5737936eb`](https://github.com/migtools/kopia/commit/06e5737936eb0d2d269c2eb76a4602a50ae7d89d) UPSTREAM: <carry>: Disable irrelevant upstream GitHub Actions workflows
  - [`8a940733f24b`](https://github.com/migtools/kopia/commit/8a940733f24bd4572eda4e61be0805dae992fed1) UPSTREAM: <carry>: Update lint and test workflows for downstream
  - [`13b9de8884d2`](https://github.com/migtools/kopia/commit/13b9de8884d2970f1dd5ae732e5b413f4d08515c) Merge pull request #18 from mpryc/disable-irrelevant-ci
  - [`c7f3f5eda706`](https://github.com/migtools/kopia/commit/c7f3f5eda70612122ff8e38d46f4ed2f5f873fe8) build(deps-dev): bump lodash from 4.17.23 to 4.18.1 in /app (#5272)
  - [`a2241dc06eea`](https://github.com/migtools/kopia/commit/a2241dc06eead71a90a14fb726fcf6031914e2aa) feat(ui): upgraded htmlui to the latest version (#5274)
  - [`079585c35132`](https://github.com/migtools/kopia/commit/079585c35132db7e5ed1695472f8b2856d8379a0) build(deps): bump github.com/go-jose/go-jose/v4 from 4.1.3 to 4.1.4 (#5277)
  - [`c7c0c163b449`](https://github.com/migtools/kopia/commit/c7c0c163b449548153f4d8b3ad895e98d3960a11) feat(ui): upgraded htmlui to the latest version (#5275)
  - [`a8359865c142`](https://github.com/migtools/kopia/commit/a8359865c1428dc146a4f71d69ce4cb330d15202) chore(infra): tweak copilot instructions (#5278)
  - [`179a2525452f`](https://github.com/migtools/kopia/commit/179a2525452f312a5ba390a55a8a0017671267f7) build(deps): bump the common-golang-dependencies group with 3 updates (#5279)
  - [`3134ebde50a1`](https://github.com/migtools/kopia/commit/3134ebde50a1b71a467becab1b34fd68643375ba) build(deps): bump the telemetry-dependencies group with 4 updates (#5280)
  - [`f868e2c29680`](https://github.com/migtools/kopia/commit/f868e2c29680339fa9ab2b7af8782f37d288516a) docs(site): document macOS mounting requirements (#5263)
  - [`6784d0b59104`](https://github.com/migtools/kopia/commit/6784d0b59104a84aac1565b63983c7bdb8e9a57f) build(deps): bump github.com/mocktools/go-smtp-mock/v2 (#5281)
  - [`6e9b4ab05345`](https://github.com/migtools/kopia/commit/6e9b4ab05345961adab74108a299ede6e6f00a3d) docs(site): Improve grammar and clarity in maintenance documentation (#5276)
  - [`632fb9bf342f`](https://github.com/migtools/kopia/commit/632fb9bf342f6cc4861682a0314757f60faf49c9) build(deps): bump cloud.google.com/go/storage (#5290)
  - [`0661f65703fd`](https://github.com/migtools/kopia/commit/0661f65703fd0dfdd1f367a3e369a9e876ca6798) chore(cli): handle potential conversion overflow when setting progress default (#5271)
  - [`0e8cded33b89`](https://github.com/migtools/kopia/commit/0e8cded33b89fa1936964b2ba65cdf93f5610cc5) feat(ui): upgraded htmlui to the latest version (#5291)
  - [`9833e92eb002`](https://github.com/migtools/kopia/commit/9833e92eb002706377b08ff9359c0b57a0cc1a69) build(deps): Go 1.25.9 (#5297)
  - [`66b320a710ee`](https://github.com/migtools/kopia/commit/66b320a710eebbaab21770deaee1bffa1e5a9b1b) refactor(testing): prefer assert.NoError (#5299)
  - [`956bc4931020`](https://github.com/migtools/kopia/commit/956bc4931020da78821eb7b35b734c34b5d58e2d) chore(ci): generate govulncheck SARIF report (#5300)
  - [`e1dce8a049c9`](https://github.com/migtools/kopia/commit/e1dce8a049c994eaf5f3ace5fdc53aa2c66886e2) fix(repository): sync index blob file before closing (#5292)
  - [`2a8ac65be439`](https://github.com/migtools/kopia/commit/2a8ac65be4398019d97e5abfc6ed9fbdca959b3f) refactor(general): make counters and size stats uint64 for consistency (#5262)
  - [`775fadcfcf0e`](https://github.com/migtools/kopia/commit/775fadcfcf0e7d67804edf55595a10ffb33f24c1) fix(general): retained log size double counting (#5302)
  - [`55629c6d12a8`](https://github.com/migtools/kopia/commit/55629c6d12a889fcd57b50ab5bb2b3d2b824f2bc) build(deps): bump the common-golang-dependencies group with 8 updates (#5304)
  - [`40e645e11ceb`](https://github.com/migtools/kopia/commit/40e645e11cebbdd95fdf413e6772c6da1b545c38) refactor(cli): leverage x/term.IsTerminal (#5308)
  - [`e6b1d56c74a8`](https://github.com/migtools/kopia/commit/e6b1d56c74a8e8593588ff1399458acf7f29ce0b) build(deps): bump github.com/mocktools/go-smtp-mock/v2 (#5306)
  - [`5fdfb19e7fa9`](https://github.com/migtools/kopia/commit/5fdfb19e7fa913b260fb289726ebe422b1e419d3) build(deps): bump github.com/mattn/go-isatty from 0.0.20 to 0.0.21 (#5305)
  - [`c9334c9bc56d`](https://github.com/migtools/kopia/commit/c9334c9bc56d4a504ce223e6268dcbc0dde14873) feat(ui): upgraded htmlui to the latest version (#5307)
  - [`be2ce68b5cef`](https://github.com/migtools/kopia/commit/be2ce68b5cef040491b20ba0c7abe59d55ae5d5a) breaking(general): remove support for LZ4 (#5296)
  - [`09542631c266`](https://github.com/migtools/kopia/commit/09542631c266956e30f2b1961f794972f7ad4f10) fix(cli): hash benchmarking count (#5312)
  - [`051312b1cef5`](https://github.com/migtools/kopia/commit/051312b1cef58cacdfadc629c4bbc2dd637c1071) feat(ui): upgraded htmlui to the latest version (#5311)
  - [`5bedcd5057cb`](https://github.com/migtools/kopia/commit/5bedcd5057cb79fa3875bcb0ea7c92066541e7b3) build(deps): upgrade to github.com/golang-jwt/jwt v5.3.1 (#5314)
  - [`d1e5c1d8a0f4`](https://github.com/migtools/kopia/commit/d1e5c1d8a0f46eda868b90f6aa2d06468ab77cb5) chore(general): clean nits (#5313)
  - [`9652abc58e81`](https://github.com/migtools/kopia/commit/9652abc58e81754981f066c512413f592e046478) build(deps): dependabot cooldown (#5316)
  - [`e82297d9c2d2`](https://github.com/migtools/kopia/commit/e82297d9c2d2d0c710dd0ae4073c118847907a08) build(deps-dev): bump the kopia-ui-npm-dependencies group (#5317)
  - [`526dbbc2cfc8`](https://github.com/migtools/kopia/commit/526dbbc2cfc8af003a693b81ea3f20457a5df6b2) build(deps): bump actions/upload-artifact in the github-actions group (#5318)
  - [`c8b8fe1c7ff6`](https://github.com/migtools/kopia/commit/c8b8fe1c7ff6cadd8a0e2eb32f10c60c880f1cba) refactor(general): bigmapbench profiling (#5321)
  - [`eee59b0e3c6e`](https://github.com/migtools/kopia/commit/eee59b0e3c6eeab0f2b1bf9763d530a8a08eb554) chore(providers): warn messages for extra storage providers (#5324)
  - [`d7165959f6bc`](https://github.com/migtools/kopia/commit/d7165959f6bcd256c30baab807b4f488e6175c1c) build(deps): bump the common-golang-dependencies group with 2 updates (#5325)
  - [`fd7a4fb5ffca`](https://github.com/migtools/kopia/commit/fd7a4fb5ffca6ec03950f8c762c1342f1ccf97e4) build(deps): upgrade uuid to v14 to resolve moderate npm audit vulnerability (#5341)
  - [`fe57e8d8d9b6`](https://github.com/migtools/kopia/commit/fe57e8d8d9b6659d7e6c70eff691dd30d22071a4) chore(ci): skip setup step on PRs on MacOS (#5344)
  - [`f7d80b90f8db`](https://github.com/migtools/kopia/commit/f7d80b90f8db48381e2b4e5e847dae3595164490) build(deps-dev): bump postcss (#5346)
  - [`3aa593164e57`](https://github.com/migtools/kopia/commit/3aa593164e570c8a9c3f959a7efbe0fde1eb4cdf) chore(ci): license-check-go make target (#5347)
  - [`7bd7f23910f9`](https://github.com/migtools/kopia/commit/7bd7f23910f92c03431a0f8a4066ff5cd6e68612) build(deps-dev): bump @xmldom/xmldom from 0.8.12 to 0.8.13 in /app (#5327)
  - [`6ca7b3442c34`](https://github.com/migtools/kopia/commit/6ca7b3442c3430f61d5066ead5d17d07ab0610fc) build(deps-dev): bump the kopia-ui-npm-dependencies group across 1 directory with 3 updates (#5328)
  - [`7f8f4c2b237a`](https://github.com/migtools/kopia/commit/7f8f4c2b237aa5837a922104871d93eacfeb1184) build(deps): bump github.com/hanwen/go-fuse/v2 from 2.9.0 to 2.10.1 (#5343)
  - [`1d826e9cfe9d`](https://github.com/migtools/kopia/commit/1d826e9cfe9dc8c7a0c8004c64456da6293a6148) chore(ci): split out linux-based lint targets (#5349)
  - [`6d259518115e`](https://github.com/migtools/kopia/commit/6d259518115e943a3b3a2ef0786e554598610bb7) refactor(cli): registration mechanism for storage providers (#5350)
  - [`35d7950da802`](https://github.com/migtools/kopia/commit/35d7950da8028f0ed59539cae49fc9401e6b45ef) build(deps): bump github/codeql-action in the github-actions group (#5352)
  - [`5db9d59b6e78`](https://github.com/migtools/kopia/commit/5db9d59b6e7891fe7d7fadeed4ffb8b108c7815e) build(deps-dev): bump electron (#5351)
  - [`4d6a84a71b46`](https://github.com/migtools/kopia/commit/4d6a84a71b468e2eacff1d4a80eca6393166144b) feat(ui): upgraded htmlui to the latest version (#5353)
  - [`b53c0321db38`](https://github.com/migtools/kopia/commit/b53c0321db38079a85a6953236f055dbeb96c047) build(deps): bump the common-golang-dependencies group with 2 updates (#5355)
  - [`3c3ff47e6e76`](https://github.com/migtools/kopia/commit/3c3ff47e6e765f356ef81c4aeaab55c416c33598) build(deps): bump go.uber.org/zap from 1.27.1 to 1.28.0 (#5356)
  - [`cf09101bc8e7`](https://github.com/migtools/kopia/commit/cf09101bc8e79cebde5b8d8e2994fa3d6ad7b5a4) build(deps): bump github.com/klauspost/reedsolomon from 1.13.3 to 1.14.0 (#5358)
  - [`17e43ef84ac0`](https://github.com/migtools/kopia/commit/17e43ef84ac09019b20f24dd7ebf61e6d3ec1845) build(deps): bump github.com/klauspost/compress from 1.18.5 to 1.18.6 (#5357)
  - [`c26c6a1b9734`](https://github.com/migtools/kopia/commit/c26c6a1b9734c5089217986ffa5cd19f8a6b8900) feat(cli): restrict insecure unauthenticated server to loopback binds (#5354)
  - [`24a5085e0b94`](https://github.com/migtools/kopia/commit/24a5085e0b94092e42b8bb48c1da58bad2973b53) Update golang toolchain to 1.25.10 (#5365)
  - [`1bb1901915e1`](https://github.com/migtools/kopia/commit/1bb1901915e142e36785176c9c28e94461608db7) build(deps): bump fast-uri from 3.1.0 to 3.1.2 in /app (#5366)
  - [`981d5f95ad7b`](https://github.com/migtools/kopia/commit/981d5f95ad7b64f834c46b7ac244d524644fbb46) build(deps-dev): update govulncheck version (#5367)
  - [`6af71d2d5779`](https://github.com/migtools/kopia/commit/6af71d2d5779ee8a419d545cdff9bc5acb35910e) build(deps): bump the common-golang-dependencies group with 8 updates (#5370)
  - [`0346afccee91`](https://github.com/migtools/kopia/commit/0346afccee9173f22d1d0ae7614615c6ce7e462e) fix(repository): selection of next epoch to compact (#5373)
  - [`7e36394b316e`](https://github.com/migtools/kopia/commit/7e36394b316e3e2d885b3aa57162983f7fa21783) test(repo): run compaction in epoch manager tests (#5372)
  - [`8b1341932799`](https://github.com/migtools/kopia/commit/8b1341932799e9f06a502646bbd856ed61fd8d3c) refactor(providers): no_extra_providers build tag (#5375)
  - [`b77bfaf7244a`](https://github.com/migtools/kopia/commit/b77bfaf7244a252cb8a0d639c181e29da210dfd1) build(deps): bump the common-golang-dependencies group with 3 updates (#5379)
  - [`ed55d7281077`](https://github.com/migtools/kopia/commit/ed55d7281077319c79d4919cdafe09b452b45632) build(deps-dev): bump ip-address from 10.1.0 to 10.2.0 in /app (#5363)
  - [`02415a87f9bf`](https://github.com/migtools/kopia/commit/02415a87f9bfa57789b40b43a08955c86f1e985e) feat(ui): upgraded htmlui to the latest version (#5380)
  - [`9ba7af26aab3`](https://github.com/migtools/kopia/commit/9ba7af26aab37ead997c6abbea6781d668591341) build(deps): upgrade golang.org/x/{net,sys,crypto} to address CVEs (#5383)
  - [`15b83f0547ee`](https://github.com/migtools/kopia/commit/15b83f0547ee57086afc2af9a66603b93373de4d) build(deps): bump the common-golang-dependencies group across 1 directory with 2 updates (#5388)
  - [`e28d3047a236`](https://github.com/migtools/kopia/commit/e28d3047a236b05c72280f315e64274c1784178b) build(deps-dev): bump tmp from 0.2.5 to 0.2.7 in /app (#5389)
  - [`fb95c523b9c1`](https://github.com/migtools/kopia/commit/fb95c523b9c15eb67ff0f813b60e32f2133cc797) build(deps): upgrade Go to 1.25.11 (#5404)
  - [`8c4f1cca6eee`](https://github.com/migtools/kopia/commit/8c4f1cca6eee8a861f6aa453166647b075dfeac8) build(deps): bump the common-golang-dependencies group with 2 updates (#5401)
  - [`4c2d8e2e207c`](https://github.com/migtools/kopia/commit/4c2d8e2e207c0b0997fa2c033e3c09a79f24370c) build(deps): bump github.com/mattn/go-colorable from 0.1.14 to 0.1.15 (#5403)
  - [`9d6c02366b23`](https://github.com/migtools/kopia/commit/9d6c02366b23016c0a99dd2de5c5a517ea3e751c) build(deps): bump the telemetry-dependencies group with 5 updates (#5402)
  - [`8d2291345175`](https://github.com/migtools/kopia/commit/8d22913451754929d52c35af94aa0fad4a8eb6f9) build(deps): bump the github-actions group across 1 directory with 3 updates (#5397)
  - [`17b4bdd335b1`](https://github.com/migtools/kopia/commit/17b4bdd335b1589d09091d224987595abc4484c7) build(deps): bump the docker group with 2 updates (#5398)
  - [`22d682802aa3`](https://github.com/migtools/kopia/commit/22d682802aa33d9bc652554305af0f32aa414e5b) build(deps): bump codecov/codecov-action from 6.0.0 to 6.0.1 (#5399)
  - [`58b325d61223`](https://github.com/migtools/kopia/commit/58b325d612235d9ad5f75cd66b28ca5add5e8e1d) feat(ui): upgraded htmlui to the latest version (#5410)
  - [`3c3bfabc98e2`](https://github.com/migtools/kopia/commit/3c3bfabc98e270651a7cac41e4303924662c4545) build(deps): bump github.com/prometheus/common (#5412)
  - [`ca16b62349c0`](https://github.com/migtools/kopia/commit/ca16b62349c06dae5a48050ac2d13fe11bd8d319) build(deps): bump the common-golang-dependencies group with 5 updates (#5411)
  - [`0c8933449935`](https://github.com/migtools/kopia/commit/0c8933449935491fffe37ce7e2ab8228f51250f7) chore(lint): annotations for other platforms (#5413)
  - [`ed6078b1a743`](https://github.com/migtools/kopia/commit/ed6078b1a7438ab7301f9a9f8d4ea35a2f48fc59) build(deps): bump shell-quote (#5414)
  - [`c5fc178f4e38`](https://github.com/migtools/kopia/commit/c5fc178f4e38333db76a7cb23d972a2711fcd1b8) build(deps): bump the kopia-ui-npm-dependencies group across 1 directory with 8 updates (#5415)
  - [`09c0760a2052`](https://github.com/migtools/kopia/commit/09c0760a2052a3ffadc5bc86dcc8a11b5aa7d26f) fix: update js-yaml to 4.2.0 and fast-uri to 3.1.2 to fix npm audit vulnerabilities (#5420)
  - [`72ec08fd8edb`](https://github.com/migtools/kopia/commit/72ec08fd8edb86c67ed27099bf1b955e1f308ffa) test(repository): Basic tests for getting epoch manager blob set (#5418)
  - [`6d8629a04520`](https://github.com/migtools/kopia/commit/6d8629a0452032a7bc056a1a6d265d40c2a7108f) Add a new function to create the Azure backend storage with the provided client
  - [`d83462d382c9`](https://github.com/migtools/kopia/commit/d83462d382c90caf6a24a7b32780daba62388dea) Merge pull request #44 from Lyndon-Li/v0.23.1-velero-patch
  - [`e8435803a8bd`](https://github.com/migtools/kopia/commit/e8435803a8bd13f77e83f77709432c187e1b22ac) merge upstream/v0.23.1-velero-patch into oadp-dev
  - [`8915ae8f4767`](https://github.com/migtools/kopia/commit/8915ae8f4767fee56482d7ec1036cfb990d7ba75) fix(deps): OADP-7565: bump Go toolchain to 1.25.8 and update dependencies
  - [`60dd442e806f`](https://github.com/migtools/kopia/commit/60dd442e806f53608cb7848996fb287c1d4ed6ef) UPSTREAM: <carry>: Add OWNERS file
  - [`1e67db056562`](https://github.com/migtools/kopia/commit/1e67db056562dc5f090ed3e2d9db214fc17107e9) UPSTREAM: <carry>: Disable irrelevant upstream GitHub Actions workflows
  - [`dd6e54bd2750`](https://github.com/migtools/kopia/commit/dd6e54bd2750928a5b8c802998d975b1d70b135e) UPSTREAM: <carry>: Update lint and test workflows for downstream
  - [`66528fc111e3`](https://github.com/migtools/kopia/commit/66528fc111e38ed18638abedc699ec833d815df5) UPSTREAM: <drop>: Updating go modules
  - [`f32d07a87d72`](https://github.com/migtools/kopia/commit/f32d07a87d729f89950e404a728778f31e565c2d) Merge pull request #23 from oadp-rebasebot/rebase-bot-oadp-dev
  - [`b7c209e93672`](https://github.com/migtools/kopia/commit/b7c209e936723d8702fbb270d8c2c918de9efd7c) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`c2f469569c22`](https://github.com/migtools/kopia/commit/c2f469569c226aa461bcf915654265dd71ef43d6) UPSTREAM: <drop>: Updating go modules
  - [`81dddf4e925a`](https://github.com/migtools/kopia/commit/81dddf4e925a62b47bf6b2278b1330b911fbc159) Merge pull request #43 from oadp-rebasebot/rebase-bot-oadp-dev
  - [`0da4cb8b42f8`](https://github.com/migtools/kopia/commit/0da4cb8b42f8bdb6a51e1b9be91a7c7e3cfb9a42) Remove inactive users from OWNERS
  - [`8961a5c645c9`](https://github.com/migtools/kopia/commit/8961a5c645c9978ebfcc47b7d363de697a59966c) Merge pull request #45 from redhat-chai-bot/remove-inactive-owners-kopia
  - [`c6984fee2766`](https://github.com/migtools/kopia/commit/c6984fee2766f25fd3712164d025a87e6ccd76a8) Add PrasadJoshi12 as approver and reviewer
  - [`9484815ab194`](https://github.com/migtools/kopia/commit/9484815ab194b4a62dc24d0ab643e523c6c250b6) Merge pull request #49 from redhat-chai-bot/add-PrasadJoshi12-owners-kopia

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-dev): `ee868ce53043` → `21d9d57b7b5b`
  - [`f4a86e0ca2b3`](https://github.com/migtools/oadp-non-admin/commit/f4a86e0ca2b38ceb488aa8235d4349f623a33a92) Validate NonAdminBackupStorageLocation credentials before syncing
  - [`65f3f32e76f6`](https://github.com/migtools/oadp-non-admin/commit/65f3f32e76f62f3360a8e3288f65dc2339a1b888) Address review: require static keys, effective spec, secret updates
  - [`0266bcdeea8f`](https://github.com/migtools/oadp-non-admin/commit/0266bcdeea8f369fa58219b40075479cd285ab2b) Merge pull request #405 from shubham-pampattiwar/fix/nabsl-credential-validation
  - [`6b9a3929ec31`](https://github.com/migtools/oadp-non-admin/commit/6b9a3929ec31be9acf04ec5327a86140e020e654) RFE-9751: Add non-admin backup schedules
  - [`cd27f4cf2a55`](https://github.com/migtools/oadp-non-admin/commit/cd27f4cf2a55975af9fbcc81837a69bf812d75d7) RFE-9751: Harden NonAdminSchedule ownership, naming, and validation
  - [`d9cf6c18cc62`](https://github.com/migtools/oadp-non-admin/commit/d9cf6c18cc627df05ba76534677667d3c584c326) RFE-9751: Reap schedule child NonAdminBackups independent of the schedule
  - [`8daad68f4a91`](https://github.com/migtools/oadp-non-admin/commit/8daad68f4a91f75dd0ad5a22ed2c8a23c2467a03) RFE-9751: Handle schedules without a tenant storage location
  - [`4dabb99e016d`](https://github.com/migtools/oadp-non-admin/commit/4dabb99e016d61a92dbe6d0918768aa57e793ca6) RFE-9751: Reap pre-Created schedule children on confirmed backup deletion
  - [`bf41cec9b85f`](https://github.com/migtools/oadp-non-admin/commit/bf41cec9b85fb168ec1108075256b5b28719cc12) RFE-9751: Add NonAdminSchedule naming convention examples
  - [`7a9f33e2920e`](https://github.com/migtools/oadp-non-admin/commit/7a9f33e2920e44d73b47b37aba56191ece6008a4) RFE-9751: Address review of NonAdminSchedule controller
  - [`d950d4c57be0`](https://github.com/migtools/oadp-non-admin/commit/d950d4c57be0dc1b77bc98f875a16cd0ec4f866e) RFE-9751: Adapt NonAdminSchedule to velero-io import path and Velero 1.19
  - [`e7884e42ec42`](https://github.com/migtools/oadp-non-admin/commit/e7884e42ec42f4ea8bfd96aa020aeb8efd4d4328) RFE-9751: Sync bundled Velero CRDs via update-velero-manifests
  - [`27ad1fa52ecd`](https://github.com/migtools/oadp-non-admin/commit/27ad1fa52ecd3b943120f1b89209fe258056fa43) RFE-9751: Address review feedback on NonAdminSchedule
  - [`21d9d57b7b5b`](https://github.com/migtools/oadp-non-admin/commit/21d9d57b7b5b7d09bf88e71efc4672c24c192364) Merge pull request #385 from shubham-pampattiwar/rfe-9751-nonadminschedule
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `d4ae74be1c9a` → `d312bf9379dd`
  - [`5232502708a8`](https://github.com/openshift/oadp-operator/commit/5232502708a89ba130609bd8d269c5a6b88ecf0d) docs: add design proposal for AllNamespaces install mode
  - [`58f36a79624b`](https://github.com/openshift/oadp-operator/commit/58f36a79624b71cc93dd18e813e372fa2e627a44) docs: present channels and packages as open delivery options
  - [`c195387cf5f5`](https://github.com/openshift/oadp-operator/commit/c195387cf5f51c9ecdf7d4c3cf4ed077837adaf6) docs: simplify plan — AllNamespaces as install mode only
  - [`3bd49f077831`](https://github.com/openshift/oadp-operator/commit/3bd49f077831147712519adc946e19159326d213) docs: merge CSV change into build infra phase
  - [`4d9cb4feef32`](https://github.com/openshift/oadp-operator/commit/4d9cb4feef32ba5ea6afd90edcda2c1903fd69e3) docs: commit to channel approach, add upgrade path rationale
  - [`ba0713e845e9`](https://github.com/openshift/oadp-operator/commit/ba0713e845e9a10db029bd872cac7a3079c1f404) docs: add deploy+CI phase before test scenarios
  - [`d1c375657dce`](https://github.com/openshift/oadp-operator/commit/d1c375657dcef902307933db4fe62fcf56e831eb) docs: address CodeRabbit review feedback
  - [`87b287e3b333`](https://github.com/openshift/oadp-operator/commit/87b287e3b333608eadab2e09d4a34b0f0b8d0ee1) docs: rewrite plan for single-CSV approach
  - [`b6360a25e938`](https://github.com/openshift/oadp-operator/commit/b6360a25e9380ec4b9b0f3735d95b69efe0de4b1) docs: incorporate review feedback and dual-mode test results
  - [`a3469b153fb4`](https://github.com/openshift/oadp-operator/commit/a3469b153fb44d3ecad2d4938701d3824b1c43a6) docs: add Phase 3 for AllNamespaces install e2e tests
  - [`ec5bcde1abac`](https://github.com/openshift/oadp-operator/commit/ec5bcde1abacc793f287e9246eef40f5c2531a7b) docs: tighten design doc structure and clarity
  - [`f25f758aa0ca`](https://github.com/openshift/oadp-operator/commit/f25f758aa0ca12d0be38b6ac56ba6ae4cdacea64) docs: expand background with OLMv0/OLMv1 context and improve readability
  - [`91357ab5a3d1`](https://github.com/openshift/oadp-operator/commit/91357ab5a3d1c8c32e1d5fe7fb30d02f4d9d1221) docs: add sources and address unsupported claims in design doc
  - [`94a45aa00984`](https://github.com/openshift/oadp-operator/commit/94a45aa0098414c1c5fd780c0d6d37fc0634ff3a) docs: correct WATCH_NAMESPACE approach based on SDK and OLM research
  - [`daa2d3f31565`](https://github.com/openshift/oadp-operator/commit/daa2d3f315655b261c45c0b43ca366d43e69a97f) feat: add OPERATOR_NAMESPACE env var and Go fallback for AllNamespaces mode
  - [`da1ca8e57143`](https://github.com/openshift/oadp-operator/commit/da1ca8e571436ff86d7852c98519d59012281758) docs: update validation with confirmed AllNamespaces test results
  - [`b70795687575`](https://github.com/openshift/oadp-operator/commit/b70795687575d2fee7b867d23d6b8de69900262a) chore: revert implementation files, keep only design doc
  - [`1057f4e82572`](https://github.com/openshift/oadp-operator/commit/1057f4e8257259f3adc3388aa99b504d739883c1) docs: update Future Enhancements — OPERATOR_NAMESPACE already implemented
  - [`b00dc815aa9e`](https://github.com/openshift/oadp-operator/commit/b00dc815aa9e7495c60fde63cf4a455e1ca9dab3) docs: move multi-tenant Velero from Non-Goals to Future Considerations
  - [`0f73e412e778`](https://github.com/openshift/oadp-operator/commit/0f73e412e7786065e52eb9304610dc088ea7ca0a) docs: expand design for multi-tenant DPA support
  - [`7b49bf08eefc`](https://github.com/openshift/oadp-operator/commit/7b49bf08eefcb7a6e243b025c5bf9909e8c40f3e) docs: present both AllNamespaces install paths in Phase 2
  - [`f147dae22c4e`](https://github.com/openshift/oadp-operator/commit/f147dae22c4e7cb32e00e4a5437e07b75d2c7a41) docs: record Change 5 velero RBAC design and live verification
  - [`2f798ca03f3a`](https://github.com/openshift/oadp-operator/commit/2f798ca03f3aa351e3424281832bd7cb8c3c59a1) docs: update commit references after history cleanup
  - [`e6e8d3a3c614`](https://github.com/openshift/oadp-operator/commit/e6e8d3a3c6141cee80a5bf83c73e5ae30503f189) docs: update Change 5 commit reference to PR branch
  - [`8d978cf64082`](https://github.com/openshift/oadp-operator/commit/8d978cf6408209011f61a9f01a71f4d85683a207) docs: correct OLMv1 framing and add v0/v1 concept comparison diagrams
  - [`aef0d58647c8`](https://github.com/openshift/oadp-operator/commit/aef0d58647c8fa4b8296d60b8794aaffe336a79b) docs: record mutex removal, review fixes, and CI results
  - [`8080e7bcddd3`](https://github.com/openshift/oadp-operator/commit/8080e7bcddd3fb3aeab7b47b05906f30b680d042) docs: record AllNamespaces CI jobs passing on PR 2488
  - [`43f11b255b0e`](https://github.com/openshift/oadp-operator/commit/43f11b255b0e5df983d605f0e1f92d6a51824dac) docs: record CI evidence chain for the AllNamespaces install
  - [`91f3e07f5392`](https://github.com/openshift/oadp-operator/commit/91f3e07f5392c0f8890cee01f51095cb2868e014) Add OLMv1 timeline and install-mode wiring docs
  - [`41c93293938e`](https://github.com/openshift/oadp-operator/commit/41c93293938e574635917f3105fb70c945d57898) docs: add AllNamespaces-only upgrade failure analysis
  - [`9b06e2458452`](https://github.com/openshift/oadp-operator/commit/9b06e24584524424ac96bf3294642099ac16fdf2) docs: record dual-mode 1.7 validation
  - [`8b065776d2fe`](https://github.com/openshift/oadp-operator/commit/8b065776d2febb32abe60cca760764f5710bc66f) docs: rewrite AllNamespaces design for dual-mode multi-tenancy
  - [`fb6b3dbf2b4b`](https://github.com/openshift/oadp-operator/commit/fb6b3dbf2b4be0033ebaf80de51a13d76741e747) docs: scope tenant allowlist to all three OADP CRDs
  - [`e0d2736a3281`](https://github.com/openshift/oadp-operator/commit/e0d2736a32819b49dced6ba1a423ca225495dd76) docs: adopt reviewer feedback on AllNamespaces design
  - [`b921294efdbe`](https://github.com/openshift/oadp-operator/commit/b921294efdbe5cadd02857b592775e201f0a6874) docs: add tenant trust model and CVE-2026-133354 reference; sync design with implementation
  - [`0d724302093a`](https://github.com/openshift/oadp-operator/commit/0d724302093a8ac71776a24c34bc310a5014811f) docs: record live verification of tenant boundary behavior
  - [`d2663f2416ea`](https://github.com/openshift/oadp-operator/commit/d2663f2416eafccd225944a5bd3183bd637eeddc) docs: fix mermaid diagrams that fail to render on GitHub
  - [`3fde879b0c68`](https://github.com/openshift/oadp-operator/commit/3fde879b0c68840c7de466e4333c1edc0b45b6fa) docs: add mermaid diagrams to tenant boundary layer and security sections
  - [`ef5a14c052fb`](https://github.com/openshift/oadp-operator/commit/ef5a14c052fb34f102665cc258c55e0df67bfc8e) docs: scope CloudStorage bucket-ownership diagram to tenant namespaces
  - [`be847cc6fa4b`](https://github.com/openshift/oadp-operator/commit/be847cc6fa4b724117b595cabfe44b33128d8281) docs: design-doc coherence pass — invariants, structure, new diagrams
  - [`e3f2cda8da07`](https://github.com/openshift/oadp-operator/commit/e3f2cda8da07f29a79b5902f9f469e3bfd8e4602) docs: explain WATCH_NAMESPACE vs OPERATOR_NAMESPACE; add reading path
  - [`2081ed15c733`](https://github.com/openshift/oadp-operator/commit/2081ed15c733bbe411ea16475fe0e1dd7bb66a88) docs: draft slim v2 design with linked annexes (new dir, unpushed)
  - [`2dbca0838bf2`](https://github.com/openshift/oadp-operator/commit/2dbca0838bf246b9db4708409a03b1010596b928) docs: move all diagrams into the v2 working set
  - [`ab4a7cb04638`](https://github.com/openshift/oadp-operator/commit/ab4a7cb04638a0edd7b8251c641f64a9e0061de5) docs: v2 design — navigation block, pillar diagram, pillar sections
  - [`96c755a89a2f`](https://github.com/openshift/oadp-operator/commit/96c755a89a2f1e052d8b6b378a2884597f594abf) docs: caption the four allowlist diagrams in §4
  - [`b3490ee902b8`](https://github.com/openshift/oadp-operator/commit/b3490ee902b8ba15cc07f3dfe92be4b98449b422) docs: rewrite design doc as narrative; wire four-doc corpus
  - [`f58322c808c3`](https://github.com/openshift/oadp-operator/commit/f58322c808c3488f2723192acb7b99f4bd442c9f) docs(allnamespaces): rewrite v2 design as five-pillar narrative; drop glossary
  - [`5807cfd997de`](https://github.com/openshift/oadp-operator/commit/5807cfd997de3d9c7d24ef6e4a654bfe3b37a5af) docs(allnamespaces): measure cache scoping alternatives; live-verify split client
  - [`eb2ef60547cf`](https://github.com/openshift/oadp-operator/commit/eb2ef60547cf8ed46570d6638dabb74f6941be9b) Add non-admin backup schedules user documentation
  - [`6203bd419f7d`](https://github.com/openshift/oadp-operator/commit/6203bd419f7d0281abdcbaf5328c15d71f85466f) docs(allnamespaces): all optional operands are operator-namespace-only
  - [`5686cfce7298`](https://github.com/openshift/oadp-operator/commit/5686cfce7298e14a805e842c02e45fa0911b61c5) docs(allnamespaces): archive v1 design and OLM transition timeline
  - [`3775e4f13356`](https://github.com/openshift/oadp-operator/commit/3775e4f1335604821fa1ac84cf88c2c1efac5097) docs(allnamespaces): flatten corpus — v2 promoted to parent
  - [`67fc2d29cf44`](https://github.com/openshift/oadp-operator/commit/67fc2d29cf4465dfe42daae2552e3d7cbac1bc83) docs(allnamespaces): address shubham's two doc nits
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19
  - [`4a2461c325b3`](https://github.com/openshift/oadp-operator/commit/4a2461c325b3abd7413deb3922b2d9be7f2ce743) docs(allnamespaces): state the tenant credential rule explicitly
  - [`2754fc2adee9`](https://github.com/openshift/oadp-operator/commit/2754fc2adee98b7d2b04a71cc3a25b47da436d03) Merge pull request #2571 from shubham-pampattiwar/nonadmin-schedule-user-docs
  - [`e2c2dadcedcb`](https://github.com/openshift/oadp-operator/commit/e2c2dadcedcb4f0ebfefa6b76e18095f4bb9fb48) Add volumeattributesclasses to restore resource priorities
  - [`5e0ee42b01d8`](https://github.com/openshift/oadp-operator/commit/5e0ee42b01d8bd7c5f48ff9b59ae7e5d09e46b6a) Merge pull request #2579 from redhat-chai-bot/oadp-operator-add-volumeattributesclasses-restore-priority
  - [`d312bf9379dd`](https://github.com/openshift/oadp-operator/commit/d312bf9379ddf3c3717aec1dc4fa197305f91cbe) Merge pull request #2371 from Joeavaikath/worktree-allnamespaces-plan

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-dev): `bb0379ade768` → `98bb1532dc5f`
  - [`1614404d1fb9`](https://github.com/migtools/kubevirt-datamover-controller/commit/1614404d1fb99bb70608f54d737a167e57381e8e) Group Go security updates in Dependabot
  - [`b4ecd642a51f`](https://github.com/migtools/kubevirt-datamover-controller/commit/b4ecd642a51f29265c0f83111ad8a5dd1e838e08) perf: event-driven concurrency slot notification with safety-net poll
  - [`ee5e266ffe61`](https://github.com/migtools/kubevirt-datamover-controller/commit/ee5e266ffe61a7e61243008edd1f2beac2ba926d) Merge branch 'oadp-dev' into kubevirt-datamover-event-driven-slots
  - [`84525cee2a63`](https://github.com/migtools/kubevirt-datamover-controller/commit/84525cee2a634349ff6cbcbbd5c36d44fa724092) Only reconcile DataUploads/DataDownloads in the OADP namespace
  - [`1c8ec61c4d78`](https://github.com/migtools/kubevirt-datamover-controller/commit/1c8ec61c4d78146b95ab07b9933baa233ae1abdc) Merge branch 'oadp-dev' into kubevirt-datamover-event-driven-slots
  - [`e6efa881e6e2`](https://github.com/migtools/kubevirt-datamover-controller/commit/e6efa881e6e23083467e45b0eb86918b550b79be) Merge pull request #267 from shubham-pampattiwar/fix/scope-du-dd-to-oadp-namespace
  - [`ecf2bdbfd933`](https://github.com/migtools/kubevirt-datamover-controller/commit/ecf2bdbfd933a2551c486fa3b1e1e682f4f27d99) Merge branch 'oadp-dev' into kubevirt-datamover-event-driven-slots
  - [`d56d227da885`](https://github.com/migtools/kubevirt-datamover-controller/commit/d56d227da885d6eefdddf8ad7049967bdfdb23ef) Merge pull request #250 from kaovilai/dependabot-group-security-updates
  - [`98bb1532dc5f`](https://github.com/migtools/kubevirt-datamover-controller/commit/98bb1532dc5f638211b48ebf68c5edd9eb74d7ef) Merge pull request #259 from redhat-chai-bot/kubevirt-datamover-event-driven-slots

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
