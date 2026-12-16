# OADP Rebase Status: oadp-dev

_Generated 2026-12-16 17:03 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**10/19 repos ready (52%)** | 13 errors | 1 warnings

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
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-dev) | diverged | [1.27.0](https://github.com/migtools/filebrowser/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | 4 | [2026-12-16](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | — |
| [udistribution](https://github.com/migtools/udistribution/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main) | — | [✅](https://github.com/oadp-rebasebot/udistribution/tree/rebase-bot-main) | — | [1.26.0](https://github.com/migtools/udistribution/blob/main/go.mod) | — | ✅ | — | — | — |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-dev](https://github.com/migtools/kopia/tree/oadp-dev) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-dev) | ✅ | [1.26.0](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-12-16](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vmdp/blob/oadp-dev/konflux.Dockerfile) |

**filebrowser**
- :chart_with_downwards_trend: `github.com/asticode/go-astisub`: `v0.41.0` → `v0.42.0`
- :chart_with_downwards_trend: `golang.org/x/image`: `v0.43.0` → `v0.44.0`
- :chart_with_downwards_trend: `golang.org/x/crypto`: `v0.53.0` → `v0.54.0`
- :chart_with_downwards_trend: `golang.org/x/text`: `v0.38.0` → `v0.40.0`
- :x: upstream https://github.com/filebrowser/filebrowser:master has 49 commit(s) not in migtools/filebrowser:oadp-dev
- :x: 4 direct deps downgraded vs upstream

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | 1 | [2026-12-16](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.27](https://github.com/openshift/velero/blob/oadp-dev/konflux.Dockerfile) |

**velero**
- :chart_with_downwards_trend: `github.com/gobwas/glob`: `v0.2.3` → `v1.1.0`
- :x: upstream https://github.com/velero-io/velero:main has 34 commit(s) not in openshift/velero:oadp-dev
- :x: 1 direct deps downgraded vs upstream

## :construction: Wave 3 — Plugins and Operator (3/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/kubevirt/kubevirt-velero-plugin/tree/main) | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-main) | diverged | [1.27](https://github.com/migtools/kubevirt-velero-plugin/blob/main/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | — |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-main) | — | [1.27](https://github.com/openshift/hypershift-oadp-plugin/blob/main/go.mod) | — | 1/1 | — | — | [golang-builder-v1.26-rhel9](https://github.com/openshift/hypershift-oadp-plugin/blob/main/konflux.Dockerfile) |
| [velero-plugin-for-csi](https://github.com/openshift/velero-plugin-for-csi/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/oadp-operator/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | — |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-aws/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | 4 | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | — | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-dev/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-gcp/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-dev) | diverged | [1.27](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-dev/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :x: upstream https://github.com/kubevirt/kubevirt-velero-plugin:main has 14 commit(s) not in migtools/kubevirt-velero-plugin:main

**velero-plugin-for-aws**
- :chart_with_downwards_trend: `github.com/aws/aws-sdk-go-v2/service/s3`: `v1.101.0` → `v1.116.0`
- :chart_with_downwards_trend: `github.com/aws/smithy-go`: `v1.27.1` → `v1.28.9`
- :chart_with_downwards_trend: `github.com/aws/aws-sdk-go-v2/config`: `v1.32.17` → `v1.33.21`
- :chart_with_downwards_trend: `github.com/aws/aws-sdk-go-v2`: `v1.41.12` → `v1.48.0`
- :x: upstream https://github.com/velero-io/velero-plugin-for-aws:main has 4 commit(s) not in openshift/velero-plugin-for-aws:oadp-dev
- :x: 4 direct deps downgraded vs upstream

**velero-plugin-for-microsoft-azure**
- :x: upstream https://github.com/velero-io/velero-plugin-for-microsoft-azure:main has 2 commit(s) not in openshift/velero-plugin-for-microsoft-azure:oadp-dev

**velero-plugin-for-gcp**
- :x: upstream https://github.com/velero-io/velero-plugin-for-gcp:main has 2 commit(s) not in openshift/velero-plugin-for-gcp:oadp-dev

## :construction: Wave 4 — Downstream Controllers (2/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/go.mod) | ❌ | 1/2 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.27](https://github.com/migtools/oadp-non-admin/blob/oadp-dev/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/2 | — | [2026-12-16](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/openshift-velero-plugin/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 1/1 | — | [2026-12-16](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-dev/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.27](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-dev/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `173acb6f5b10` → `eeff4ac490b7`
  - [`b763715d7d6f`](https://github.com/openshift/oadp-operator/commit/b763715d7d6f482f5833a2c39b91a47fecdaa5f7) Only reconcile OADP CRs in the operator namespace
  - [`d4ae74be1c9a`](https://github.com/openshift/oadp-operator/commit/d4ae74be1c9a52bfe6c091b4e1b373410125fb0a) Merge pull request #2569 from shubham-pampattiwar/fix/dpt-pvc-namespace
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19
- :x: no ci-operator config for branch oadp-dev in openshift/release

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `173acb6f5b10` → `eeff4ac490b7`
  - [`b763715d7d6f`](https://github.com/openshift/oadp-operator/commit/b763715d7d6f482f5833a2c39b91a47fecdaa5f7) Only reconcile OADP CRs in the operator namespace
  - [`d4ae74be1c9a`](https://github.com/openshift/oadp-operator/commit/d4ae74be1c9a52bfe6c091b4e1b373410125fb0a) Merge pull request #2569 from shubham-pampattiwar/fix/dpt-pvc-namespace
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:latest` (2026-12-16)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:latest` (2026-12-16)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:latest` (2026-12-16)

## :construction: Wave 5 — Final Dependents (2/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev) | [#81](https://github.com/openshift/oadp-must-gather/pull/81) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | ⚠️ 3/7 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-dev/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev) | [#234](https://github.com/migtools/oadp-cli/pull/234) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/oadp-cli/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 3/4 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.27](https://github.com/migtools/oadp-cli/blob/oadp-dev/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-dev) | — | [1.27](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-dev/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 2/2 | — | [2026-12-16](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | — |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `d4ae74be1c9a` → `eeff4ac490b7`
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-dev): `56ba9c6f9c7f` → ``
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-dev): `35c7b5331189` → ``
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
- :warning: could not resolve 2 internal dep(s)

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-dev): `d4ae74be1c9a` → `eeff4ac490b7`
  - [`55dd06a04c67`](https://github.com/openshift/oadp-operator/commit/55dd06a04c670b9cded0fc4c56b4f4f8101f1e7f) Sync NAC CRDs for Velero 1.19 fields
  - [`eeff4ac490b7`](https://github.com/openshift/oadp-operator/commit/eeff4ac490b76e67a6f23be435475519b334b7e1) Merge pull request #2573 from shubham-pampattiwar/nonadmin-schedule-manifests-1.19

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
