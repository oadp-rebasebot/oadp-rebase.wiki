# OADP Rebase Status: oadp-1.4

_Generated 2026-12-16 12:17 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**2/11 repos ready (18%)** | 9 errors

### :white_check_mark: Velero Tag Alignment

All 9 repos pinned at or after `v1.14.0` (`2fc6300f2239`)

Latest `openshift/velero` commit: `b18cdc4c91df`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`872792ffd31c`](https://github.com/openshift/velero/commit/872792ffd31c) | :white_check_mark: | :x: |


### :shield: Open CVE Fix PRs (5)

| Repo | PR | Opened |
| --- | --- | --- |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [#119 fix(deps): Fix CVE-2026-78661, CVE-2026-97044, CVE-2026-97047](https://github.com/migtools/kubevirt-velero-plugin/pull/119) | 2026-12-16 |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [#2576 fix(deps): Fix 5 CVEs (CVE-2026-116587, CVE-2026-116591, CVE-2026-78661, ...)](https://github.com/openshift/oadp-operator/pull/2576) | 2026-12-16 |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [#200 fix(deps): Fix CVE-2026-78661, CVE-2026-97044, CVE-2026-97047](https://github.com/openshift/velero-plugin-for-aws/pull/200) | 2026-12-16 |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [#202 fix(deps): Fix CVE-2026-78661, CVE-2026-97044, CVE-2026-97047](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/202) | 2026-12-16 |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [#202 fix(deps): Fix 4 CVEs (CVE-2026-116587, CVE-2026-78661, CVE-2026-97044, ...)](https://github.com/openshift/velero-plugin-for-gcp/pull/202) | 2026-12-16 |


## :white_check_mark: Wave 1 — Independent Dependencies (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.17.0-velero.1](https://github.com/project-velero/kopia/tree/v0.17.0-velero.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.4/go.mod) | — | ✅ | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/velero-io/velero/tree/v1.14.0) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.26](https://github.com/openshift/velero/blob/oadp-1.4/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.4` (2026-12-16)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.4` (2026-12-16)

## :construction: Wave 3 — Plugins and Operator (0/6)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.7.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.7.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-4) | [#119](https://github.com/migtools/kubevirt-velero-plugin/pull/119) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-4) | [#2576](https://github.com/openshift/oadp-operator/pull/2576) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/2 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-4) | [#200](https://github.com/openshift/velero-plugin-for-aws/pull/200) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-4) | [#142](https://github.com/openshift/velero-plugin-for-legacy-aws/pull/142) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | — | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-4) | [#202](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/202) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.4/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.10.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.10.1) | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-4) | [#202](https://github.com/openshift/velero-plugin-for-gcp/pull/202) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.4) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | ✅ | [2026-12-16](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.4/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `cac232fd9119` → `2daf5dc75808`
  - [`232d3fde1243`](https://github.com/migtools/kopia/commit/232d3fde1243de78fa019942380e209de2bb347d) Fix 2 CVEs
  - [`7d05b94d812f`](https://github.com/migtools/kopia/commit/7d05b94d812f46cc94e6468c17463d54db42c57c) Merge pull request #68 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261207-1
  - [`014c03e946fd`](https://github.com/migtools/kopia/commit/014c03e946fd2a0ee3d436d9a4eefdd867d794ff) Fix 1 CVEs
  - [`2daf5dc75808`](https://github.com/migtools/kopia/commit/2daf5dc75808f2c1e95eb1205197c0316315543c) Merge pull request #74 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261215-1

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4

## :construction: Wave 4 — Downstream Controllers (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/3 | — | [2026-12-16](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.4/konflux.Dockerfile) |

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `cac232fd9119` → `2daf5dc75808`
  - [`232d3fde1243`](https://github.com/migtools/kopia/commit/232d3fde1243de78fa019942380e209de2bb347d) Fix 2 CVEs
  - [`7d05b94d812f`](https://github.com/migtools/kopia/commit/7d05b94d812f46cc94e6468c17463d54db42c57c) Merge pull request #68 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261207-1
  - [`014c03e946fd`](https://github.com/migtools/kopia/commit/014c03e946fd2a0ee3d436d9a4eefdd867d794ff) Fix 1 CVEs
  - [`2daf5dc75808`](https://github.com/migtools/kopia/commit/2daf5dc75808f2c1e95eb1205197c0316315543c) Merge pull request #74 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261215-1

## :construction: Wave 5 — Final Dependents (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/6 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.4/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.4](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-4) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.4) | — | [1.26.0](https://github.com/migtools/oadp-cli/blob/oadp-1.4/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/2 | — | [2026-12-16](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-cli/blob/oadp-1.4/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `cac232fd9119` → `2daf5dc75808`
  - [`232d3fde1243`](https://github.com/migtools/kopia/commit/232d3fde1243de78fa019942380e209de2bb347d) Fix 2 CVEs
  - [`7d05b94d812f`](https://github.com/migtools/kopia/commit/7d05b94d812f46cc94e6468c17463d54db42c57c) Merge pull request #68 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261207-1
  - [`014c03e946fd`](https://github.com/migtools/kopia/commit/014c03e946fd2a0ee3d436d9a4eefdd867d794ff) Fix 1 CVEs
  - [`2daf5dc75808`](https://github.com/migtools/kopia/commit/2daf5dc75808f2c1e95eb1205197c0316315543c) Merge pull request #74 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261215-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `cac232fd9119` → `2daf5dc75808`
  - [`232d3fde1243`](https://github.com/migtools/kopia/commit/232d3fde1243de78fa019942380e209de2bb347d) Fix 2 CVEs
  - [`7d05b94d812f`](https://github.com/migtools/kopia/commit/7d05b94d812f46cc94e6468c17463d54db42c57c) Merge pull request #68 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261207-1
  - [`014c03e946fd`](https://github.com/migtools/kopia/commit/014c03e946fd2a0ee3d436d9a4eefdd867d794ff) Fix 1 CVEs
  - [`2daf5dc75808`](https://github.com/migtools/kopia/commit/2daf5dc75808f2c1e95eb1205197c0316315543c) Merge pull request #74 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261215-1
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.4): `b8772004fb30` → `e18d2b89334d`
  - [`c47b4c0053f2`](https://github.com/openshift/restic/commit/c47b4c0053f252bf668d9d0208f9a36d0e42d73f) Fix 2 CVEs
  - [`7410908517f7`](https://github.com/openshift/restic/commit/7410908517f77ad418043ea60cb3b94b55db00e3) Merge pull request #82 from oadp-rebasebot/cve-fix/restic/oadp-1.4/20261207-1
  - [`222ad7d7bd61`](https://github.com/openshift/restic/commit/222ad7d7bd61f26838055c94bfc92b06479c053a) Fix 1 CVEs
  - [`e18d2b89334d`](https://github.com/openshift/restic/commit/e18d2b89334df49b983b90170dc951adfdc9fbae) Merge pull request #86 from oadp-rebasebot/cve-fix/restic/oadp-1.4/20261215-1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4

**oadp-cli**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.4): `872792ffd31c` → `b18cdc4c91df`
  - [`ac548065ea39`](https://github.com/openshift/velero/commit/ac548065ea39a3f0a8883245e5fda0384b9e34a3) UPSTREAM: <carry>: Fix non-constant format string go vet violations
  - [`142a1dc71cea`](https://github.com/openshift/velero/commit/142a1dc71ceacb79b92c716de8d1fcecb833cba3) Merge pull request #610 from redhat-chai-bot/velero-fix-govet-nonconstant-fmtstrings
  - [`b7e237f13564`](https://github.com/openshift/velero/commit/b7e237f1356443f76f5beb37c9a3755fb59df7a2) dnf install/reinstall on one line
  - [`7b231f53d653`](https://github.com/openshift/velero/commit/7b231f53d653471cc1fe4e70bc1480078bb4de97) Merge pull request #612 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.4
  - [`2a9d2a6764b4`](https://github.com/openshift/velero/commit/2a9d2a6764b432820aa66206f7b525c37780f55e) UPSTREAM: <carry>: Fix remaining non-constant format string go vet violations
  - [`fc6f73fc0e32`](https://github.com/openshift/velero/commit/fc6f73fc0e32f21788c537ea5c0bc7a8303d6fa2) Merge pull request #615 from redhat-chai-bot/velero-fix-govet-comprehensive
  - [`dde984b207fd`](https://github.com/openshift/velero/commit/dde984b207fda461f4e404082401434753d8fe5c) UPSTREAM: <drop>: Updating go modules
  - [`1f22d7be8b50`](https://github.com/openshift/velero/commit/1f22d7be8b504e1c90ef3689e2d346f355e31851) UPSTREAM: <drop>: update restic @ 741090851 (branch oadp-1.4)
  - [`d1e8075c3fe4`](https://github.com/openshift/velero/commit/d1e8075c3fe467222ea87c81b8e619ec35011a7f) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`755f3e186082`](https://github.com/openshift/velero/commit/755f3e186082515364257ffd0bdab3ba7db630a0) Fix 3 CVEs
  - [`4dafbfde73fc`](https://github.com/openshift/velero/commit/4dafbfde73fc4df3bce36f01f01b3ce3631d665c) Merge pull request #620 from oadp-rebasebot/cve-fix/velero/oadp-1.4/20261215-1
  - [`6a2a2df4a797`](https://github.com/openshift/velero/commit/6a2a2df4a79755596aaf098dde813e485970ec69) Merge pull request #619 from oadp-rebasebot/rebase-bot-oadp-1.4
  - [`8de1e6c9a07b`](https://github.com/openshift/velero/commit/8de1e6c9a07b42f00c6302e89e073ca8b6dccb15) UPSTREAM: <drop>: Updating go modules
  - [`56d4fb2b1be3`](https://github.com/openshift/velero/commit/56d4fb2b1be31ccdcb4f88c89a9d101075de011f) UPSTREAM: <drop>: update restic @ e18d2b893 (branch oadp-1.4)
  - [`b18cdc4c91df`](https://github.com/openshift/velero/commit/b18cdc4c91dfc71c2d69d9da886248c950347383) Merge pull request #621 from oadp-rebasebot/rebase-bot-oadp-1.4
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.4): `cac232fd9119` → `2daf5dc75808`
  - [`232d3fde1243`](https://github.com/migtools/kopia/commit/232d3fde1243de78fa019942380e209de2bb347d) Fix 2 CVEs
  - [`7d05b94d812f`](https://github.com/migtools/kopia/commit/7d05b94d812f46cc94e6468c17463d54db42c57c) Merge pull request #68 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261207-1
  - [`014c03e946fd`](https://github.com/migtools/kopia/commit/014c03e946fd2a0ee3d436d9a4eefdd867d794ff) Fix 1 CVEs
  - [`2daf5dc75808`](https://github.com/migtools/kopia/commit/2daf5dc75808f2c1e95eb1205197c0316315543c) Merge pull request #74 from oadp-rebasebot/cve-fix/kopia/oadp-1.4/20261215-1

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
