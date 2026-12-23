# OADP Rebase Status: oadp-1.4

_Generated 2026-12-23 09:14 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**1/11 repos ready (9%)** | 11 errors

### :white_check_mark: Velero Tag Alignment

All 9 repos pinned at or after `v1.14.0` (`2fc6300f2239`)

Latest `openshift/velero` commit: `2ee2aa827430`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91df) | :white_check_mark: | :x: |


### :white_check_mark: No open CVE fix PRs


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :construction: Wave 2 — Velero Integration (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 0/2 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/velero?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.26](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `2daf5dc75808` → `ebc8f0a43441`
  - [`4d40f9b70a45`](https://github.com/migtools/kopia/commit/4d40f9b70a45074b845e2b451f2d64489229e8e7) fix(deps): Fix 2 CVEs
  - [`ebc8f0a43441`](https://github.com/migtools/kopia/commit/ebc8f0a4344165bc833bf993fa987ff1dd52983d) Merge pull request #78 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261222-1
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.4): `e18d2b89334d` → `0038b794d07a`
  - [`dd3eab70436d`](https://github.com/openshift/restic/commit/dd3eab70436d3460095dea4c119d3bbfdcd2c1aa) fix(deps): Fix 1 CVEs
  - [`0038b794d07a`](https://github.com/openshift/restic/commit/0038b794d07a521822c09db327441e454eb7566f) Merge pull request #87 from oadp-rebasebot/cve-fix/restic/oadp-1.4/20261222-1

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-12-23)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-12-23)

## :construction: Wave 3 — Plugins and Operator (0/6)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-12-23](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | ❌ | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `2daf5dc75808` → `ebc8f0a43441`
  - [`4d40f9b70a45`](https://github.com/migtools/kopia/commit/4d40f9b70a45074b845e2b451f2d64489229e8e7) fix(deps): Fix 2 CVEs
  - [`ebc8f0a43441`](https://github.com/migtools/kopia/commit/ebc8f0a4344165bc833bf993fa987ff1dd52983d) Merge pull request #78 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261222-1

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1
- :package: [velero-plugin-for-microsoft-azure](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags): missing `:oadp-1.4`
- :x: no images found with tag oadp-1.4 on quay.io; push upstream images

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1

## :construction: Wave 4 — Downstream Controllers (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/3 | — | [2026-12-23](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `2daf5dc75808` → `ebc8f0a43441`
  - [`4d40f9b70a45`](https://github.com/migtools/kopia/commit/4d40f9b70a45074b845e2b451f2d64489229e8e7) fix(deps): Fix 2 CVEs
  - [`ebc8f0a43441`](https://github.com/migtools/kopia/commit/ebc8f0a4344165bc833bf993fa987ff1dd52983d) Merge pull request #78 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261222-1

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/6 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/migtools/oadp-cli/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/2 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-cli/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `2daf5dc75808` → `ebc8f0a43441`
  - [`4d40f9b70a45`](https://github.com/migtools/kopia/commit/4d40f9b70a45074b845e2b451f2d64489229e8e7) fix(deps): Fix 2 CVEs
  - [`ebc8f0a43441`](https://github.com/migtools/kopia/commit/ebc8f0a4344165bc833bf993fa987ff1dd52983d) Merge pull request #78 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261222-1
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.4): `e18d2b89334d` → `0038b794d07a`
  - [`dd3eab70436d`](https://github.com/openshift/restic/commit/dd3eab70436d3460095dea4c119d3bbfdcd2c1aa) fix(deps): Fix 1 CVEs
  - [`0038b794d07a`](https://github.com/openshift/restic/commit/0038b794d07a521822c09db327441e454eb7566f) Merge pull request #87 from oadp-rebasebot/cve-fix/restic/oadp-1.4/20261222-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `2daf5dc75808` → `ebc8f0a43441`
  - [`4d40f9b70a45`](https://github.com/migtools/kopia/commit/4d40f9b70a45074b845e2b451f2d64489229e8e7) fix(deps): Fix 2 CVEs
  - [`ebc8f0a43441`](https://github.com/migtools/kopia/commit/ebc8f0a4344165bc833bf993fa987ff1dd52983d) Merge pull request #78 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261222-1

**oadp-cli**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `b18cdc4c91df` → `2ee2aa827430`
  - [`364772e63b38`](https://github.com/openshift/velero/commit/364772e63b38b43cf65501643a52e35080bc997e) fix(deps): Fix 1 CVEs
  - [`2ee2aa827430`](https://github.com/openshift/velero/commit/2ee2aa827430cb8f2bd1623965922f6994cc707b) Merge pull request #625 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261222-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `2daf5dc75808` → `ebc8f0a43441`
  - [`4d40f9b70a45`](https://github.com/migtools/kopia/commit/4d40f9b70a45074b845e2b451f2d64489229e8e7) fix(deps): Fix 2 CVEs
  - [`ebc8f0a43441`](https://github.com/migtools/kopia/commit/ebc8f0a4344165bc833bf993fa987ff1dd52983d) Merge pull request #78 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261222-1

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
