# OADP Rebase Status: oadp-1.5

_Generated 2026-12-14 14:23 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**1/13 repos ready (7%)** | 12 errors | 2 warnings

### :white_check_mark: Velero Tag Alignment

All 11 repos pinned at or after `v1.16.2` (`a60808256d36`)

Latest `openshift/velero` commit: `3ebc7cc1787a`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31) | :white_check_mark: | :x: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31) | :white_check_mark: | :x: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`552ff5870b31`](https://github.com/openshift/velero/commit/552ff5870b31) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a) | :white_check_mark: | :x: |


### :shield: Open CVE Fix PRs (1)

| Repo | PR | Opened |
| --- | --- | --- |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [#402 Fix CVE-2026-116591](https://github.com/migtools/oadp-non-admin/pull/402) | 2026-12-14 |


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.19.0-velero.1](https://github.com/project-velero/kopia/tree/v0.19.0-velero.1) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.5/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.16.2](https://github.com/velero-io/velero/tree/v1.16.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 0/2 | ✅ | [2026-12-14](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.5/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `d5ed1a45a415` → `90aa5a4dd84f`
  - [`90179ae5a583`](https://github.com/migtools/kopia/commit/90179ae5a583c630bd2e7393bb4206daaa3dbfdc) Fix 1 CVEs
  - [`90aa5a4dd84f`](https://github.com/migtools/kopia/commit/90aa5a4dd84f8af4d9c6bc1849f412a7569eb153) Merge pull request #73 from oadp-rebasebot/cve-fix/kopia/oadp-1.5/20261214-1
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.5): `be96c6f6e608` → `c0a42975b9c7`
  - [`3aea605b74c4`](https://github.com/openshift/restic/commit/3aea605b74c4484a2a1eeef362c68a462a372a63) Fix 1 CVEs
  - [`c0a42975b9c7`](https://github.com/openshift/restic/commit/c0a42975b9c787d587faea7e11f495dcb9628c62) Merge pull request #85 from oadp-rebasebot/cve-fix/restic/oadp-1.5/20261214-1

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [release-v0.8](https://github.com/kubevirt/kubevirt-velero-plugin/tree/release-v0.8) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-12-14](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.5) | — | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 0/1 | — | [2026-12-14](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.5) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/1 | — | [2026-12-14](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-operator/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-12-14](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.5) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-12-14](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-12-14](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.5/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.12.2) | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.5) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-12-14](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.5/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1
- :warning: API error: GitHub API /repos/migtools/kubevirt-velero-plugin/pulls?state=open&base=oadp-1.5&per_page=100 returned 503

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1
- :warning: API error: GitHub API /repos/openshift/velero-plugin-for-microsoft-azure/pulls?state=open&base=oadp-1.5&per_page=100 returned 503

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-5) | [#402](https://github.com/migtools/oadp-non-admin/pull/402) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.5) | — | [1.26.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 1/2 | — | [2026-12-14](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-non-admin/blob/oadp-1.5/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-5) | [#515](https://github.com/openshift/openshift-velero-plugin/pull/515) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.5) | — | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/2 | — | [2026-12-14](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [golang-builder-v1.26-rhel9](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `a552444dc44a` → `3ebc7cc1787a`
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1

**openshift-velero-plugin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `3f84065537ba` → `91f55c6dcf17`
  - [`1c7793af321b`](https://github.com/openshift/oadp-operator/commit/1c7793af321b6e26b5a4ffb7ce9f5382cc820515) UPSTREAM: <drop>: Updating go modules
  - [`4aead563d971`](https://github.com/openshift/oadp-operator/commit/4aead563d9710d608ece34c3e5ee694fc43b9344) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9b8071a9a57a`](https://github.com/openshift/oadp-operator/commit/9b8071a9a57a8cec8fc26e420b2b41d5e11c6441) Merge pull request #2567 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`81c8ee39fbf9`](https://github.com/openshift/oadp-operator/commit/81c8ee39fbf9468695a90ed8cff29d8e0b690f9e) Fix 1 CVEs
  - [`91f55c6dcf17`](https://github.com/openshift/oadp-operator/commit/91f55c6dcf17cfd21d269161a1c5a03f65713714) Merge pull request #2568 from oadp-rebasebot/cve-fix/oadp-operator/oadp-1.5/20261214-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `552ff5870b31` → `3ebc7cc1787a`
  - [`b8c8bd1cd698`](https://github.com/openshift/velero/commit/b8c8bd1cd6987fda063fb5324c6a6558a815c0e9) dnf install/reinstall on one line
  - [`690a2d69aed6`](https://github.com/openshift/velero/commit/690a2d69aed62856b26bd0cc9ad721c7a1d6354b) Merge pull request #611 from weshayutin/reinstall
  - [`20be2535759a`](https://github.com/openshift/velero/commit/20be2535759ad77f9ec82b02e21f60343901b75e) OADP-9169: Fix tzdata zoneinfo by using rpm -e + dnf install instead of reinstall
  - [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a1a6c1b567cd3cc742fcb8e6e0010) Merge pull request #616 from redhat-chai-bot/velero-oadp-1.5-tzdata-rpm-e-fix
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.5) | — | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/6 | — | [2026-12-14](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.5/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.5](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-5) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.5) | — | [1.26.0](https://github.com/migtools/oadp-cli/blob/oadp-1.5/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-12-14](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.5/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `2784bd930c4e` → `90fa42705021`
  - [`ba5a7e9f8c9b`](https://github.com/migtools/oadp-non-admin/commit/ba5a7e9f8c9baa576ba897f210870bd418e64165) UPSTREAM: <drop>: Updating go modules
  - [`eec230db0464`](https://github.com/migtools/oadp-non-admin/commit/eec230db04644a693601e77049eb64ea00ca46d0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`90fa42705021`](https://github.com/migtools/oadp-non-admin/commit/90fa42705021a6ebd640b6a9dfe028cd99ad5cc8) Merge pull request #401 from oadp-rebasebot/rebase-bot-oadp-1.5
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `3f84065537ba` → `91f55c6dcf17`
  - [`1c7793af321b`](https://github.com/openshift/oadp-operator/commit/1c7793af321b6e26b5a4ffb7ce9f5382cc820515) UPSTREAM: <drop>: Updating go modules
  - [`4aead563d971`](https://github.com/openshift/oadp-operator/commit/4aead563d9710d608ece34c3e5ee694fc43b9344) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9b8071a9a57a`](https://github.com/openshift/oadp-operator/commit/9b8071a9a57a8cec8fc26e420b2b41d5e11c6441) Merge pull request #2567 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`81c8ee39fbf9`](https://github.com/openshift/oadp-operator/commit/81c8ee39fbf9468695a90ed8cff29d8e0b690f9e) Fix 1 CVEs
  - [`91f55c6dcf17`](https://github.com/openshift/oadp-operator/commit/91f55c6dcf17cfd21d269161a1c5a03f65713714) Merge pull request #2568 from oadp-rebasebot/cve-fix/oadp-operator/oadp-1.5/20261214-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `552ff5870b31` → `3ebc7cc1787a`
  - [`b8c8bd1cd698`](https://github.com/openshift/velero/commit/b8c8bd1cd6987fda063fb5324c6a6558a815c0e9) dnf install/reinstall on one line
  - [`690a2d69aed6`](https://github.com/openshift/velero/commit/690a2d69aed62856b26bd0cc9ad721c7a1d6354b) Merge pull request #611 from weshayutin/reinstall
  - [`20be2535759a`](https://github.com/openshift/velero/commit/20be2535759ad77f9ec82b02e21f60343901b75e) OADP-9169: Fix tzdata zoneinfo by using rpm -e + dnf install instead of reinstall
  - [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a1a6c1b567cd3cc742fcb8e6e0010) Merge pull request #616 from redhat-chai-bot/velero-oadp-1.5-tzdata-rpm-e-fix
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `552ff5870b31` → `3ebc7cc1787a`
  - [`b8c8bd1cd698`](https://github.com/openshift/velero/commit/b8c8bd1cd6987fda063fb5324c6a6558a815c0e9) dnf install/reinstall on one line
  - [`690a2d69aed6`](https://github.com/openshift/velero/commit/690a2d69aed62856b26bd0cc9ad721c7a1d6354b) Merge pull request #611 from weshayutin/reinstall
  - [`20be2535759a`](https://github.com/openshift/velero/commit/20be2535759ad77f9ec82b02e21f60343901b75e) OADP-9169: Fix tzdata zoneinfo by using rpm -e + dnf install instead of reinstall
  - [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a1a6c1b567cd3cc742fcb8e6e0010) Merge pull request #616 from redhat-chai-bot/velero-oadp-1.5-tzdata-rpm-e-fix
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.5): `be96c6f6e608` → `c0a42975b9c7`
  - [`3aea605b74c4`](https://github.com/openshift/restic/commit/3aea605b74c4484a2a1eeef362c68a462a372a63) Fix 1 CVEs
  - [`c0a42975b9c7`](https://github.com/openshift/restic/commit/c0a42975b9c787d587faea7e11f495dcb9628c62) Merge pull request #85 from oadp-rebasebot/cve-fix/restic/oadp-1.5/20261214-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `d5ed1a45a415` → `90aa5a4dd84f`
  - [`90179ae5a583`](https://github.com/migtools/kopia/commit/90179ae5a583c630bd2e7393bb4206daaa3dbfdc) Fix 1 CVEs
  - [`90aa5a4dd84f`](https://github.com/migtools/kopia/commit/90aa5a4dd84f8af4d9c6bc1849f412a7569eb153) Merge pull request #73 from oadp-rebasebot/cve-fix/kopia/oadp-1.5/20261214-1

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.5): `2784bd930c4e` → `90fa42705021`
  - [`ba5a7e9f8c9b`](https://github.com/migtools/oadp-non-admin/commit/ba5a7e9f8c9baa576ba897f210870bd418e64165) UPSTREAM: <drop>: Updating go modules
  - [`eec230db0464`](https://github.com/migtools/oadp-non-admin/commit/eec230db04644a693601e77049eb64ea00ca46d0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`90fa42705021`](https://github.com/migtools/oadp-non-admin/commit/90fa42705021a6ebd640b6a9dfe028cd99ad5cc8) Merge pull request #401 from oadp-rebasebot/rebase-bot-oadp-1.5
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.5): `3f84065537ba` → `91f55c6dcf17`
  - [`1c7793af321b`](https://github.com/openshift/oadp-operator/commit/1c7793af321b6e26b5a4ffb7ce9f5382cc820515) UPSTREAM: <drop>: Updating go modules
  - [`4aead563d971`](https://github.com/openshift/oadp-operator/commit/4aead563d9710d608ece34c3e5ee694fc43b9344) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9b8071a9a57a`](https://github.com/openshift/oadp-operator/commit/9b8071a9a57a8cec8fc26e420b2b41d5e11c6441) Merge pull request #2567 from oadp-rebasebot/rebase-bot-oadp-1.5
  - [`81c8ee39fbf9`](https://github.com/openshift/oadp-operator/commit/81c8ee39fbf9468695a90ed8cff29d8e0b690f9e) Fix 1 CVEs
  - [`91f55c6dcf17`](https://github.com/openshift/oadp-operator/commit/91f55c6dcf17cfd21d269161a1c5a03f65713714) Merge pull request #2568 from oadp-rebasebot/cve-fix/oadp-operator/oadp-1.5/20261214-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.5): `552ff5870b31` → `3ebc7cc1787a`
  - [`b8c8bd1cd698`](https://github.com/openshift/velero/commit/b8c8bd1cd6987fda063fb5324c6a6558a815c0e9) dnf install/reinstall on one line
  - [`690a2d69aed6`](https://github.com/openshift/velero/commit/690a2d69aed62856b26bd0cc9ad721c7a1d6354b) Merge pull request #611 from weshayutin/reinstall
  - [`20be2535759a`](https://github.com/openshift/velero/commit/20be2535759ad77f9ec82b02e21f60343901b75e) OADP-9169: Fix tzdata zoneinfo by using rpm -e + dnf install instead of reinstall
  - [`a552444dc44a`](https://github.com/openshift/velero/commit/a552444dc44a1a6c1b567cd3cc742fcb8e6e0010) Merge pull request #616 from redhat-chai-bot/velero-oadp-1.5-tzdata-rpm-e-fix
  - [`a0252a4f08c6`](https://github.com/openshift/velero/commit/a0252a4f08c6d5bbfc1de5493e6902fb4d688253) Fix 1 CVEs
  - [`3ebc7cc1787a`](https://github.com/openshift/velero/commit/3ebc7cc1787a77d86564749d4e711223496aa2fc) Merge pull request #617 from oadp-rebasebot/cve-fix/velero/oadp-1.5/20261214-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.5): `d5ed1a45a415` → `90aa5a4dd84f`
  - [`90179ae5a583`](https://github.com/migtools/kopia/commit/90179ae5a583c630bd2e7393bb4206daaa3dbfdc) Fix 1 CVEs
  - [`90aa5a4dd84f`](https://github.com/migtools/kopia/commit/90aa5a4dd84f8af4d9c6bc1849f412a7569eb153) Merge pull request #73 from oadp-rebasebot/cve-fix/kopia/oadp-1.5/20261214-1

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
