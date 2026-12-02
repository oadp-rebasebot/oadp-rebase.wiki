# OADP Rebase Status: oadp-dev

_Generated 2026-12-02 19:43 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**0/19 repos ready (0%)** | 19 errors | 89 warnings

### :white_check_mark: No open CVE fix PRs


## :construction: Wave 1 — Independent Dependencies (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO](https://github.com/project-velero/kopia/tree/$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-dev) | — | ❌ | ⚠️ err | ⚠️ err | — | ⚠️ err | ⚠️ err | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-dev) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-12-02](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | — |
| [udistribution](https://github.com/migtools/udistribution/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-udistribution-main) | — | ❌ | — | ⚠️ err | — | ⚠️ err | — | — | — |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-dev](https://github.com/migtools/kopia/tree/oadp-dev) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-dev) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-12-02](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | — |

**kopia**
- :warning: API error: GitHub API /repos/migtools/kopia/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/kopia
- :warning: API error: GitHub API /repos/migtools/kopia/contents/go.mod?ref=oadp-dev returned 403
- :warning: could not compare upstream https://github.com/project-velero/kopia:$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO: GitHub API /repos/project-velero/kopia/compare/$UPSTREAM_KOPIA_TAG_BRANCH_FOR_VELERO...migtools:oadp-dev returned 403
- :warning: API error: GitHub API /repos/migtools/kopia/contents/go.mod?ref=oadp-dev returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/migtools/kopia/contents/go.mod?ref=oadp-dev returned 403

**filebrowser**
- :warning: API error: GitHub API /repos/migtools/filebrowser/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/filebrowser
- :warning: API error: GitHub API /repos/migtools/filebrowser/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/filebrowser returned 403
- :warning: could not compare upstream https://github.com/filebrowser/filebrowser:master: GitHub API /repos/filebrowser/filebrowser/compare/master...migtools:oadp-dev returned 403
- :warning: API error: GitHub API /repos/migtools/filebrowser/contents/go.mod?ref=oadp-dev returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/migtools/filebrowser/contents/go.mod?ref=oadp-dev returned 403

**udistribution**
- :warning: API error: GitHub API /repos/migtools/udistribution/pulls?state=open&base=main&per_page=100 returned 403
- :x: branch rebase-bot-main not found in oadp-rebasebot/udistribution
- :warning: API error: GitHub API /repos/migtools/udistribution/contents/go.mod?ref=main returned 403
- :warning: API error: GitHub API /repos/migtools/udistribution/contents/go.mod?ref=main returned 403

**oadp-vmdp**
- :warning: API error: GitHub API /repos/migtools/oadp-vmdp/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/oadp-vmdp
- :warning: API error: GitHub API /repos/migtools/oadp-vmdp/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/oadp-vmdp returned 403
- :warning: could not compare upstream https://github.com/migtools/kopia:oadp-dev: GitHub API /repos/migtools/kopia/compare/oadp-dev...migtools:oadp-dev returned 403
- :warning: API error: GitHub API /repos/migtools/oadp-vmdp/contents/go.mod?ref=oadp-dev returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/migtools/oadp-vmdp/contents/go.mod?ref=oadp-dev returned 403

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-dev) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-12-02](https://quay.io/repository/konveyor/velero?tab=tags) | — |

**velero**
- :warning: API error: GitHub API /repos/openshift/velero/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/velero
- :warning: API error: GitHub API /repos/openshift/velero/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero returned 403
- :warning: could not compare upstream https://github.com/velero-io/velero:main: GitHub API /repos/velero-io/velero/compare/main...openshift:oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/velero/contents/go.mod?ref=oadp-dev returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero/contents/go.mod?ref=oadp-dev returned 403

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/kubevirt/kubevirt-velero-plugin/tree/main) | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-main) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-12-02](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | — |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | — | ❌ | — | ⚠️ err | — | ⚠️ err | — | — | — |
| [velero-plugin-for-csi](https://github.com/openshift/velero-plugin-for-csi/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | — |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-aws/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-dev) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-12-02](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | — |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | — |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-dev) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-12-02](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | — |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/velero-io/velero-plugin-for-gcp/tree/main) | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-dev) | — | ❌ | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | ⚠️ err | [2026-12-02](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | — |

**kubevirt-velero-plugin**
- :warning: API error: GitHub API /repos/migtools/kubevirt-velero-plugin/pulls?state=open&base=main&per_page=100 returned 403
- :x: branch rebase-bot-main not found in oadp-rebasebot/kubevirt-velero-plugin
- :warning: API error: GitHub API /repos/migtools/kubevirt-velero-plugin/contents/go.mod?ref=main returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/kubevirt-velero-plugin returned 403
- :warning: could not compare upstream https://github.com/kubevirt/kubevirt-velero-plugin:main: GitHub API /repos/kubevirt/kubevirt-velero-plugin/compare/main...migtools:main returned 403
- :warning: API error: GitHub API /repos/migtools/kubevirt-velero-plugin/contents/go.mod?ref=main returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/migtools/kubevirt-velero-plugin/contents/go.mod?ref=main returned 403

**hypershift-oadp-plugin**
- :warning: API error: GitHub API /repos/openshift/hypershift-oadp-plugin/pulls?state=open&base=main&per_page=100 returned 403
- :x: branch rebase-bot-main not found in oadp-rebasebot/hypershift-oadp-plugin
- :warning: API error: GitHub API /repos/openshift/hypershift-oadp-plugin/contents/go.mod?ref=main returned 403
- :warning: API error: GitHub API /repos/openshift/hypershift-oadp-plugin/contents/go.mod?ref=main returned 403

**oadp-operator**
- :warning: API error: GitHub API /repos/openshift/oadp-operator/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/oadp-operator
- :warning: API error: GitHub API /repos/openshift/oadp-operator/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/oadp-operator returned 403
- :warning: API error: GitHub API /repos/openshift/oadp-operator/contents/go.mod?ref=oadp-dev returned 403

**velero-plugin-for-aws**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-aws/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/velero-plugin-for-aws
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-aws/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-aws returned 403
- :warning: could not compare upstream https://github.com/velero-io/velero-plugin-for-aws:main: GitHub API /repos/velero-io/velero-plugin-for-aws/compare/main...openshift:oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-aws/contents/go.mod?ref=oadp-dev returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero-plugin-for-aws/contents/go.mod?ref=oadp-dev returned 403

**velero-plugin-for-legacy-aws**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-legacy-aws/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/velero-plugin-for-legacy-aws
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-legacy-aws/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-legacy-aws returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-legacy-aws/contents/go.mod?ref=oadp-dev returned 403

**velero-plugin-for-microsoft-azure**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/velero-plugin-for-microsoft-azure
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-microsoft-azure returned 403
- :warning: could not compare upstream https://github.com/velero-io/velero-plugin-for-microsoft-azure:main: GitHub API /repos/velero-io/velero-plugin-for-microsoft-azure/compare/main...openshift:oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/contents/go.mod?ref=oadp-dev returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/contents/go.mod?ref=oadp-dev returned 403

**velero-plugin-for-gcp**
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-gcp/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/velero-plugin-for-gcp
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-gcp/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/velero-plugin-for-gcp returned 403
- :warning: could not compare upstream https://github.com/velero-io/velero-plugin-for-gcp:main: GitHub API /repos/velero-io/velero-plugin-for-gcp/compare/main...openshift:oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-gcp/contents/go.mod?ref=oadp-dev returned 403
- :warning: fetch downstream go.mod: GitHub API /repos/openshift/velero-plugin-for-gcp/contents/go.mod?ref=oadp-dev returned 403

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | — |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | — |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | — |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | — |

**oadp-non-admin**
- :warning: API error: GitHub API /repos/migtools/oadp-non-admin/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/oadp-non-admin
- :warning: API error: GitHub API /repos/migtools/oadp-non-admin/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/oadp-non-admin returned 403
- :warning: API error: GitHub API /repos/migtools/oadp-non-admin/contents/go.mod?ref=oadp-dev returned 403

**openshift-velero-plugin**
- :warning: API error: GitHub API /repos/openshift/openshift-velero-plugin/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/openshift-velero-plugin
- :warning: API error: GitHub API /repos/openshift/openshift-velero-plugin/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/openshift-velero-plugin returned 403
- :warning: API error: GitHub API /repos/openshift/openshift-velero-plugin/contents/go.mod?ref=oadp-dev returned 403

**kubevirt-datamover-controller**
- :warning: API error: GitHub API /repos/migtools/kubevirt-datamover-controller/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/kubevirt-datamover-controller
- :warning: API error: GitHub API /repos/migtools/kubevirt-datamover-controller/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/kubevirt-datamover-controller returned 403
- :warning: API error: GitHub API /repos/migtools/kubevirt-datamover-controller/contents/go.mod?ref=oadp-dev returned 403

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:latest` (2026-12-02)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:latest` (2026-12-02)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:latest` (2026-12-02)
- :warning: API error: GitHub API /repos/migtools/oadp-vm-file-restore/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/oadp-vm-file-restore
- :warning: API error: GitHub API /repos/migtools/oadp-vm-file-restore/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/oadp-vm-file-restore returned 403
- :warning: API error: GitHub API /repos/migtools/oadp-vm-file-restore/contents/go.mod?ref=oadp-dev returned 403

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | — |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | — |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-dev](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-dev) | — | ❌ | — | ⚠️ err | ⚠️ err | ⚠️ err | — | [2026-12-02](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | — |

**oadp-must-gather**
- :warning: API error: GitHub API /repos/openshift/oadp-must-gather/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/oadp-must-gather
- :warning: API error: GitHub API /repos/openshift/oadp-must-gather/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/openshift/oadp-must-gather returned 403
- :warning: API error: GitHub API /repos/openshift/oadp-must-gather/contents/go.mod?ref=oadp-dev returned 403

**oadp-cli**
- :warning: API error: GitHub API /repos/migtools/oadp-cli/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/oadp-cli
- :warning: API error: GitHub API /repos/migtools/oadp-cli/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/oadp-cli returned 403
- :warning: API error: GitHub API /repos/migtools/oadp-cli/contents/go.mod?ref=oadp-dev returned 403

**kubevirt-datamover-plugin**
- :warning: API error: GitHub API /repos/migtools/kubevirt-datamover-plugin/pulls?state=open&base=oadp-dev&per_page=100 returned 403
- :x: branch rebase-bot-oadp-dev not found in oadp-rebasebot/kubevirt-datamover-plugin
- :warning: API error: GitHub API /repos/migtools/kubevirt-datamover-plugin/contents/go.mod?ref=oadp-dev returned 403
- :warning: API error: GitHub API /repos/openshift/release/contents/ci-operator/config/migtools/kubevirt-datamover-plugin returned 403
- :warning: API error: GitHub API /repos/migtools/kubevirt-datamover-plugin/contents/go.mod?ref=oadp-dev returned 403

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
