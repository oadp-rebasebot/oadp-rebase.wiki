# OADP Rebase Status: oadp-1.3

_Generated 2026-07-06 18:44 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**1/12 repos ready (8%)** | 22 errors | 5 warnings

### :construction: Velero Tag Alignment

2/3 repos at or after `v1.12.4` (`7d8417b2c587`)

| Repo | Pinned Commit | Status |
| --- | --- | :---: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`2a19a7bf1ac3`](https://github.com/openshift/velero/commit/2a19a7bf1ac3) | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`926f317d8f75`](https://github.com/openshift/velero/commit/926f317d8f75) | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`926f317d8f75`](https://github.com/openshift/velero/commit/926f317d8f75) | :white_check_mark: |


## :construction: Wave 1 — Independent Dependencies (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-3) | [#33](https://github.com/migtools/kopia/pull/33) | ❌ | [1.25.8](https://github.com/migtools/kopia/blob/oadp-1.3/go.mod) | — | ✅ | — | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |

**kopia**
- :x: no rebase config for migtools/kopia on branch oadp-1.3

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.12.4](https://github.com/velero-io/velero/tree/v1.12.4) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-3) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.3) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags) [(2/2)](#images-velero) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.3/konflux.Dockerfile) |

**velero**

<a id="images-velero"></a>
- :white_check_mark: [velero](https://quay.io/repository/konveyor/velero?tab=tags): `:oadp-1.3` (2026-07-06)
- :white_check_mark: [velero-restore-helper](https://quay.io/repository/konveyor/velero-restore-helper?tab=tags): `:oadp-1.3` (2026-07-06)

## :construction: Wave 3 — Plugins and Operator (0/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.6.2](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.6.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-3) | — | ❌ | [1.23.0 (tc 1.23.6)](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/go.mod) | ❌ | ✅ | ✅ | ❌ | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-3) | — | ❌ | ⚠️ N/A | — | ✅ | — | — | — |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-3) | [#2275](https://github.com/openshift/oadp-operator/pull/2275) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.3) | [1.23.0 (tc 1.23.6)](https://github.com/openshift/oadp-operator/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 0/1 | — | [2026-07-06](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/oadp-operator/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-3) | — | ❌ | [1.25.11](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | ✅ | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-3) | — | ❌ | ⚠️ N/A | ❌ | ✅ | — | ❌ | ❌ |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-3) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | ✅ | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.3/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.8.2](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.8.2) | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-3) | — | ❌ | [1.25.0 (tc 1.25.8)](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | ✅ | ✅ | [2026-07-06](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.3/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :package: [kubevirt-velero-plugin](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags): missing `:oadp-1.3`
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/kubevirt-velero-plugin
- :x: no ci-operator config for branch oadp-1.3 in openshift/release
- :x: no images found with tag oadp-1.3 on quay.io; push upstream images

**hypershift-oadp-plugin**
- :x: no rebase config for openshift/hypershift-oadp-plugin on branch oadp-1.3
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/hypershift-oadp-plugin (inferred, no config)
- :warning: go.mod not found on branch

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `926f317d8f75` → `3c36f973b6df`
  - [`9123420f1bea`](https://github.com/openshift/velero/commit/9123420f1bead4fbe67d0d54bd339f05a02e6a03) OADP-5859: CVE-2025-30204 (#372)
  - [`ef94930c57e0`](https://github.com/openshift/velero/commit/ef94930c57e05790bee9e1e8f37d8379a482743b) Red Hat Konflux update oadp-velero-oadp-1-3 (#420)
  - [`c56f18a099f5`](https://github.com/openshift/velero/commit/c56f18a099f59da72289894042ec9ad60e1bed51) Red Hat Konflux update oadp-velero-restic-restore-helper-oadp-1-3 (#419)
  - [`6dbe3b040c8e`](https://github.com/openshift/velero/commit/6dbe3b040c8e0873766cbdf930fd4ea50bdf3a77) add velero release to container tags (#426)
  - [`e315e52ebaff`](https://github.com/openshift/velero/commit/e315e52ebaff1efc3f4e33b6ff926d94857bac97) oadp-1.3: Update Konflux references (#428)
  - [`3ea0764a6e0c`](https://github.com/openshift/velero/commit/3ea0764a6e0c9d65d8211defcdc3e7f4485c4445) Red Hat Konflux purge oadp-velero-restic-restore-helper-oadp-1-3
  - [`a4ae327ad87e`](https://github.com/openshift/velero/commit/a4ae327ad87e67f7a3acab3648f2e2f02df95a30) Merge pull request #448 from openshift/konflux-purge-oadp-velero-restic-restore-helper-oadp-1-3
  - [`8389e60bd61b`](https://github.com/openshift/velero/commit/8389e60bd61b458abe6b19a0cab2ba618d076d78) Red Hat Konflux purge oadp-velero-oadp-1-3 (#447)
  - [`f1fed09c7480`](https://github.com/openshift/velero/commit/f1fed09c748080719d968daed11166ee4cf26bef) oadp-1.3: Prepare for ART Konflux builds
  - [`de5c55b86417`](https://github.com/openshift/velero/commit/de5c55b864173720ddf94fd58e1fc9eb4259dcfc) Merge pull request #451 from rayfordj/konflux/1.3/art
  - [`0d14443f4122`](https://github.com/openshift/velero/commit/0d14443f41228aeb3fbf99a4255df68cec617481) Konflux: ART: Add LABEL(s)
  - [`a6f2c0373600`](https://github.com/openshift/velero/commit/a6f2c0373600f8827fe1ad4103ab32638476355b) Merge pull request #453 from rayfordj/konflux/1-3/add-labels
  - [`1307ab9fe3e9`](https://github.com/openshift/velero/commit/1307ab9fe3e9035a3e856c5266be74e93fee5c34) OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update x/crypto, x/net, grpc, logrus
  - [`6aaa6c1421e3`](https://github.com/openshift/velero/commit/6aaa6c1421e3bd83e48193d026fc987f8ddadc58) Merge pull request #497 from kaovilai/oadp-13-cve
  - [`7730d4a6bdae`](https://github.com/openshift/velero/commit/7730d4a6bdae685c6031240433cea6b60588e762) OADP-7568: Fix unit-test CI: update setup-envtest to use new artifact location
  - [`9171f65293f3`](https://github.com/openshift/velero/commit/9171f65293f3aefb9fa74dd37d0dbcc6af35886f) OADP-7568: Update restic submodule to include goimports + vet fixes
  - [`e9e81790f1c7`](https://github.com/openshift/velero/commit/e9e81790f1c7c12adb00f9996192233ebefee08f) OADP-7568: Bump controller-gen to v0.17.0 for Go 1.25 compatibility
  - [`7727dfdc834c`](https://github.com/openshift/velero/commit/7727dfdc834c9e2e05dbdfad655c01cb85947b62) OADP-7568: Drop -coverprofile to fix covdata error on Go 1.25
  - [`e74e72558340`](https://github.com/openshift/velero/commit/e74e7255834051178f4e31e344d8e8d4ee9f9329) OADP-7568: Replace deprecated kubebuilder downloads with setup-envtest
  - [`5d3147538650`](https://github.com/openshift/velero/commit/5d3147538650070664ba31f3d00e41881d216a00) make update-crd
  - [`cc7f070aec04`](https://github.com/openshift/velero/commit/cc7f070aec049fd7c78b8c8134de512b7f481cce) UPSTREAM: <drop>: Update golangci-lint to v2.5.0, migrate config, auto-fix lint
  - [`6c52a12cd8ab`](https://github.com/openshift/velero/commit/6c52a12cd8ab0236aab5a110b1d69d5c9e31a018) UPSTREAM: <drop>: Fix goimports ordering for stdlib context import
  - [`d403eb3771ec`](https://github.com/openshift/velero/commit/d403eb3771ec04f7289fe0ad27088503b448a662) UPSTREAM: <drop>: Exclude restic submodule from goimports/gofmt verification
  - [`2d75065f4068`](https://github.com/openshift/velero/commit/2d75065f40682d67dcb18551e0101fc14ca586a8) Merge pull request #498 from kaovilai/oadp-13-fix-envtest
  - [`866183b1157b`](https://github.com/openshift/velero/commit/866183b1157bf3bfea90701f78c61ac6464bbbfb) Bump dependencies to fix CVEs
  - [`b08e19abe5ec`](https://github.com/openshift/velero/commit/b08e19abe5ec3ffa95a6d27a774a935808398d5c) Merge pull request #523 from weshayutin/oadp1310cve
  - [`0d1ebb86fc1c`](https://github.com/openshift/velero/commit/0d1ebb86fc1c3d656f2f662c3c11347af68b9e47) Add joeavaikath to OWNERS
  - [`21733ac177a2`](https://github.com/openshift/velero/commit/21733ac177a2ca6742062f5f9b7312b7a39eb13f) Merge pull request #530 from Joeavaikath/owners-add-joeavaikath-oadp-1.3
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3

**velero-plugin-for-aws**
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-aws

**velero-plugin-for-legacy-aws**
- :package: [velero-plugin-for-legacy-aws](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags): missing `:oadp-1.3`
- :x: no rebase config for openshift/velero-plugin-for-legacy-aws on branch oadp-1.3
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-legacy-aws (inferred, no config)
- :warning: go.mod not found on branch
- :x: no ci-operator config for branch oadp-1.3 in openshift/release
- :x: no images found with tag oadp-1.3 on quay.io; push upstream images
- :x: no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.3/images
- :warning: not in image-references; add entry to https://github.com/openshift/oadp-operator/blob/oadp-1.3/bundle/image-references

**velero-plugin-for-microsoft-azure**
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-microsoft-azure

**velero-plugin-for-gcp**
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/velero-plugin-for-gcp

## :construction: Wave 4 — Downstream Controllers (0/2)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-3) | — | ❌ | ⚠️ N/A | ❌ | ✅ | — | ❌ | ❌ |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-3) | [#425](https://github.com/openshift/openshift-velero-plugin/pull/425) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.3) | [1.23.0 (tc 1.23.6)](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | — | [2026-07-06](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.3/konflux.Dockerfile) |

**oadp-non-admin**
- :package: [oadp-non-admin](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags): missing `:oadp-1.3`
- :x: no rebase config for migtools/oadp-non-admin on branch oadp-1.3
- :x: branch rebase-bot-oadp-1.3 not found in oadp-rebasebot/oadp-non-admin (inferred, no config)
- :warning: go.mod not found on branch
- :x: no ci-operator config for branch oadp-1.3 in openshift/release
- :x: no images found with tag oadp-1.3 on quay.io; push upstream images
- :x: no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.3/images
- :warning: not in image-references; add entry to https://github.com/openshift/oadp-operator/blob/oadp-1.3/bundle/image-references

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `2a19a7bf1ac3` → `3c36f973b6df`
  - [`343e54f1b85b`](https://github.com/openshift/velero/commit/343e54f1b85bbe05879131d7706b568e8f3fc35f) Add 'orLabelSelector' for backup, restore command
  - [`bc4dc6c0c8fa`](https://github.com/openshift/velero/commit/bc4dc6c0c8fae715c8be333ac61f40a03653f966) Rename the changelog
  - [`a097094bcf56`](https://github.com/openshift/velero/commit/a097094bcf568422e63989e4e1d966188418f88b) Merge pull request #6881 from ywk253100/230927_cherry_pick
  - [`edefe7a63ba3`](https://github.com/openshift/velero/commit/edefe7a63ba315301f41600c7007c0f0aef63b9d) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`e4c2b2b157b0`](https://github.com/openshift/velero/commit/e4c2b2b157b087758fa4849d4133462177df50b5) Merge pull request #6886 from Lyndon-Li/release-1.12
  - [`27a89df34dbf`](https://github.com/openshift/velero/commit/27a89df34dbf0a9a0f86c96147a9050f8c7f4aca) code clean for repository (#6768)
  - [`2cd15f1e4b31`](https://github.com/openshift/velero/commit/2cd15f1e4b31261166c297fab6238a0569751b46) Merge pull request #6892 from reasonerjt/cp-6768-1.12
  - [`83f892d81f9d`](https://github.com/openshift/velero/commit/83f892d81f9d6e01c72f2cde0554bd879d63c9fc) Add go clean in Dockerfile and action. (#6896)
  - [`610307355144`](https://github.com/openshift/velero/commit/61030735514411d911218d4a413dca4719e004d5) Fix some wrong logs and code clean.
  - [`9d5dd8e09d35`](https://github.com/openshift/velero/commit/9d5dd8e09d358103ea2bc211b16dcf34009118fc) Merge pull request #6899 from sseago/pvb-start-logs
  - [`2f92f78be513`](https://github.com/openshift/velero/commit/2f92f78be513e11b4ad18e4f6cc927bcd064718b) Handle 1.27 k8s job label changes
  - [`3a410c9f0456`](https://github.com/openshift/velero/commit/3a410c9f04569b2987a3dbf87f56170d43c528b7) changelog
  - [`aba64ba15136`](https://github.com/openshift/velero/commit/aba64ba15136495c5a80b6122b59c7a76111c8c6) Remove legacy label version check, to be added back when version is known
  - [`554403df5c6a`](https://github.com/openshift/velero/commit/554403df5c6ac45e09a78eca7e98c4ed6e8a6450) Merge pull request #6713 from kaovilai/jobs-label-k8s1.27-velero1.12
  - [`c415fd4bcc99`](https://github.com/openshift/velero/commit/c415fd4bcc99051235498868107881436417b6d2) Add support for block volumes (#6680) (#6897)
  - [`0eaf14ed1992`](https://github.com/openshift/velero/commit/0eaf14ed1992432cca553c54ad98857fbcba091d) Code clean for backup cmd client. (#6750)
  - [`175047baa996`](https://github.com/openshift/velero/commit/175047baa9966930151a004b0a80f8c2c37b1f2e) Merge pull request #6912 from blackpiglet/6750_cherry_pick
  - [`432a5fe56654`](https://github.com/openshift/velero/commit/432a5fe56654845273b0b2c56503e850534ced70) [Cherry-pick v1.12]Keep the logs info ns/name is the same with other modules.
  - [`52878de077f5`](https://github.com/openshift/velero/commit/52878de077f508accb5134cfc59af71cbcbfbcc8) Merge branch 'release-1.12' into target-v1.12.1
  - [`a789976a0358`](https://github.com/openshift/velero/commit/a789976a0358d5553fdbbf6c161bdddc908b4cca) Merge pull request #6925 from qiuming-best/target-v1.12.1
  - [`b99a59480dff`](https://github.com/openshift/velero/commit/b99a59480dff2294fa5fda93d93ced699a11dc7e) Replace the base image with paketobuildpacks image
  - [`17b495fcfd3e`](https://github.com/openshift/velero/commit/17b495fcfd3ed78a58737ffc4ed555410efca16f) Merge pull request #6934 from ywk253100/231010_image
  - [`877592194b76`](https://github.com/openshift/velero/commit/877592194b76ddfd472cde71e56f434fd73a8eb4) issue 6734: spread backup pod evenly
  - [`15dd67e203a8`](https://github.com/openshift/velero/commit/15dd67e203a8f1fbbba7fd17c3c18e6e237ce301) Merge pull request #6935 from Lyndon-Li/release-1.12
  - [`d93cc9094a87`](https://github.com/openshift/velero/commit/d93cc9094a87435fb2a4ec064d483aee65558989) Add doc links for new features to release note
  - [`e53cfdf85e0b`](https://github.com/openshift/velero/commit/e53cfdf85e0b998b63334ecad470e7a342c9bd56) Merge pull request #6887 from allenxu404/release-1.12
  - [`8bf98e88954e`](https://github.com/openshift/velero/commit/8bf98e88954e2a9f58c813b758925610d851c4dd) fix issue 6647
  - [`c1ace314662e`](https://github.com/openshift/velero/commit/c1ace314662ea0a25c6751b9fe035b2087703423) Merge pull request #6940 from Lyndon-Li/release-1.12
  - [`a3cb39d62ed0`](https://github.com/openshift/velero/commit/a3cb39d62ed00de10404bcb622a4c68efed7972d) Perf improvements for existing resource restore
  - [`d92a05179583`](https://github.com/openshift/velero/commit/d92a051795837c038088ae821490833b19400581) Merge pull request #6948 from sseago/restore-get-perf1.12
  - [`af9697814e9b`](https://github.com/openshift/velero/commit/af9697814e9bd0679039516ca2dbc6a87bfecf28) Fix CVE-2023-39325.
  - [`b498847b5bd8`](https://github.com/openshift/velero/commit/b498847b5bd8558dac8523857f59b99d0deabb55) Merge pull request #6951 from blackpiglet/fix_CVE-2023-39325
  - [`457fcc689366`](https://github.com/openshift/velero/commit/457fcc689366276c20c282f26c825115035ade1a) issue #6807: Retry failed create when using generateName
  - [`ef1b9816b279`](https://github.com/openshift/velero/commit/ef1b9816b279730ada3eac337c3271bc28accb6b) Merge pull request #6943 from sseago/retry-generateName1.12
  - [`7a909d8ff562`](https://github.com/openshift/velero/commit/7a909d8ff56206c5e2b4ad40e85b807dc7bdb20e) Import auth provider plugins
  - [`6bf705fd2539`](https://github.com/openshift/velero/commit/6bf705fd2539d2ab2c48881946db17b225dc0bef) Merge pull request #6970 from ywk253100/231018_auth
  - [`468017d7db3a`](https://github.com/openshift/velero/commit/468017d7db3aa2d1aa21ca5282213a9bd333d40a) Add v1.12.1 changelog
  - [`353ff55e4278`](https://github.com/openshift/velero/commit/353ff55e427840fb785442809af9e3510d9e4fe7) Merge pull request #6984 from allenxu404/release-1.12
  - [`3034cdb44818`](https://github.com/openshift/velero/commit/3034cdb44818f0c0dedd59fd99326ca6f303ac26) Make Windows build skip BlockMode code.
  - [`905cd43140cb`](https://github.com/openshift/velero/commit/905cd43140cbdbdbcf953feabe7cfcd5dd6da78e) Merge pull request #6986 from blackpiglet/support_windows_build
  - [`10744ec5160e`](https://github.com/openshift/velero/commit/10744ec5160e2eeea1511178c88aeb5163c675e5) udmrepo use region specified in BSL when s3URL is empty
  - [`bbc979031658`](https://github.com/openshift/velero/commit/bbc9790316583377a9abce27e077c4d114697199) Merge pull request #6991 from Lyndon-Li/release-1.12
  - [`226237bab4fb`](https://github.com/openshift/velero/commit/226237bab4fb02e069140bc6ac5e50630eff63c6) Change v1.12.1 changelog
  - [`5c4fdfe14735`](https://github.com/openshift/velero/commit/5c4fdfe147357ec7b908339f4516cd96d6b97c61) Merge pull request #6993 from allenxu404/release-1.12
  - [`72b5e7aad6b8`](https://github.com/openshift/velero/commit/72b5e7aad6b8d5db2a2baf1fac349f9465ff9478) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`32deef7ae314`](https://github.com/openshift/velero/commit/32deef7ae31471e3f56df4e8d9d6e8bf8a3b1d04) Merge pull request #6997 from kaovilai/kopias3profilecred-1.12
  - [`1c462d5f6dbf`](https://github.com/openshift/velero/commit/1c462d5f6dbf0a2f2ce8370bbbbcff81d7e177ae) Update testbed matrix for v1.12.1
  - [`0be6ad3a06b5`](https://github.com/openshift/velero/commit/0be6ad3a06b5fe0067044bc2bd9818a92295b49c) Merge pull request #7019 from danfengliu/update-testbed-matrix-1.12.1
  - [`bb6c1f60ea01`](https://github.com/openshift/velero/commit/bb6c1f60ea01aff10d02ecd37bd6177791690572) CVE-2023-44487 gRPC-Go HTTP/2 Rapid Reset vulnerability
  - [`17ad48780347`](https://github.com/openshift/velero/commit/17ad48780347b83c0c053d73858a3870e434a2a0) Merge pull request #7020 from kaovilai/CVE-2023-44487-gRPC-Go-release-1.12
  - [`f1fcec35142c`](https://github.com/openshift/velero/commit/f1fcec35142cd8cb1574242669051b8c944602c0) Fix issue 6913
  - [`7b76047596af`](https://github.com/openshift/velero/commit/7b76047596af4936678e47b0698676f54ce97419) Make configmapref check case insensitive (#6804) (#7023)
  - [`36ad5dafa949`](https://github.com/openshift/velero/commit/36ad5dafa949c05f2775bff83e1f318e44beeb7d) Merge branch 'release-1.12' into cp-fix-ducr-cancel
  - [`dc525aa04543`](https://github.com/openshift/velero/commit/dc525aa045437edf841b8369729672e937562bba) Merge pull request #7025 from shubham-pampattiwar/cp-fix-ducr-cancel
  - [`dd825ef8bb5c`](https://github.com/openshift/velero/commit/dd825ef8bb5ce777815c20713581c3b6e5996701) Read information from the credential specified by BSL
  - [`482ec13d38e7`](https://github.com/openshift/velero/commit/482ec13d38e734eb721864bc8892841c89d34a55) Merge pull request #7033 from ywk253100/231030_azure
  - [`7e35fd32612f`](https://github.com/openshift/velero/commit/7e35fd32612f11beabfbaa39cbdffd83bdcaa9f7) restore: Use warning when Create IsAlreadyExist and Get error (#7004)
  - [`1264c438c163`](https://github.com/openshift/velero/commit/1264c438c16306f9cd99143c2188d95359bb4ca5) Merge pull request #7054 from kaovilai/warnOnCreateAlreadyExistsGetError-release-1.12
  - [`bb4f9094fd92`](https://github.com/openshift/velero/commit/bb4f9094fd92fc93d2feb36709fd2aed07273571) issue 7027: backup exposer -- don't assume first volume as the backup volume
  - [`a674a1eaff14`](https://github.com/openshift/velero/commit/a674a1eaff1414547148bad4cf55ca54da57f2c8) Merge pull request #7060 from Lyndon-Li/release-1.12
  - [`6438fc9a694a`](https://github.com/openshift/velero/commit/6438fc9a694a9e03bac2cb6c2075aa29e1301476) Truncate the credential file to avoid the change of secret content messing it up
  - [`dd9de76381a9`](https://github.com/openshift/velero/commit/dd9de76381a9fe7b552599f454690296f8929347) add description markers for dataupload and datadownload CRDs (#7028)
  - [`88732e9b510d`](https://github.com/openshift/velero/commit/88732e9b510d5c6c4c02387c3b1b04a1290f261c) Merge branch 'release-1.12' into add-desc-markers-1.12-rel
  - [`d1399225da59`](https://github.com/openshift/velero/commit/d1399225da594bf055891a326269c0554b8b47a0) Merge pull request #7058 from ywk253100/231106_file
  - [`5923046471a1`](https://github.com/openshift/velero/commit/5923046471a1b3e9e3ac011cae70c0da023fe614) Add DataUpload Result and CSI VolumeSnapshot check for restore PV.
  - [`86e34eec2828`](https://github.com/openshift/velero/commit/86e34eec2828ff326c31d5852b69276ff76ecf84) Merge pull request #7087 from blackpiglet/cherry_pick_7061_to_1.12
  - [`84d8bbda247a`](https://github.com/openshift/velero/commit/84d8bbda247a7c7841ca74a1b2911fceeeed00da) issue 7094: fallback to full backup if previous snapshot is not found
  - [`32a8bbb9ace1`](https://github.com/openshift/velero/commit/32a8bbb9ace1ccb26e94c337f5099e5f0d5529a7) Merge pull request #7097 from Lyndon-Li/release-1.12
  - [`06e3773b22e6`](https://github.com/openshift/velero/commit/06e3773b22e6f5cfe72091c7fe8678e49827bdd5) Fix node-agent missing metrics-addr parms to define the server start.
  - [`f1c93bd6c47a`](https://github.com/openshift/velero/commit/f1c93bd6c47a6284310b8427edcab7ceadc81053) Merge pull request #7098 from allenxu404/release-1.12
  - [`d7b4b0a77023`](https://github.com/openshift/velero/commit/d7b4b0a770230473bdb84495369a83229494c042) Merge pull request #6917 from 27149chen/rm-improvement
  - [`de55794381cb`](https://github.com/openshift/velero/commit/de55794381cb82ef47f68fe2a057652759f4a4ad) update changelog
  - [`0531dbb1a226`](https://github.com/openshift/velero/commit/0531dbb1a226aca974c9794fb5bc1b3aace77d5a) Merge branch 'release-1.12' into cherry-pick-6917
  - [`f92cdb1f7641`](https://github.com/openshift/velero/commit/f92cdb1f76410e6edf2bc07797e8074518859922) Bump up Velero base image to latest patch release
  - [`a036e8d463dc`](https://github.com/openshift/velero/commit/a036e8d463dcf644ebaf43c23a17c77539993d3c) Merge pull request #7110 from allenxu404/release-1.12
  - [`25fc2f4d6e8b`](https://github.com/openshift/velero/commit/25fc2f4d6e8bdc2fc11f862ada34108685816635) Issue 7068: add a finalizer to protect retained VSC
  - [`b2d3fa0bec8f`](https://github.com/openshift/velero/commit/b2d3fa0bec8f43c2287fe45730b269b865c4ddbe) Merge branch 'release-1.12' into cherry-pick-6917
  - [`3325a0cd1b89`](https://github.com/openshift/velero/commit/3325a0cd1b89d75e8831231482327ac94d50f8d1) Merge pull request #7114 from Lyndon-Li/release-1.12
  - [`5c44ed49a562`](https://github.com/openshift/velero/commit/5c44ed49a562184866e8f47f9341134bbf3757ae) Merge branch 'release-1.12' into cherry-pick-6917
  - [`c042d477ab1c`](https://github.com/openshift/velero/commit/c042d477ab1c1812b502b3ab5b93bfd285b6204e) Merge pull request #7049 from 27149chen/cherry-pick-6917
  - [`65939c920e11`](https://github.com/openshift/velero/commit/65939c920e119ed3614737465e6a6ab03c136308) Add PatchResource unit test for backup status
  - [`453bd93c909d`](https://github.com/openshift/velero/commit/453bd93c909dfde78cd0581c810723addbd76665) refactor backup snapshot status updates into UpdateBackupSnapshotsStatus() and run in backup_finalizer_controller
  - [`df7274590901`](https://github.com/openshift/velero/commit/df7274590901a819983bf6f911606da19eb6608a) skip this if SnapshotMoveData
  - [`fc44f3b8f03b`](https://github.com/openshift/velero/commit/fc44f3b8f03bd5e1180b68cef905ae29b35a3668) remove waiting during finalize
  - [`2d6578635dcf`](https://github.com/openshift/velero/commit/2d6578635dcf9e8126190687a5a88498226b56ba) CSIFeatureFlag enable check
  - [`ea25b8a79308`](https://github.com/openshift/velero/commit/ea25b8a79308307d08de7f530189875c093f23f0) update changelog to reflect removed waits
  - [`ccfbcc545507`](https://github.com/openshift/velero/commit/ccfbcc5455070cdc49f25fe5ac4eb5560245223c) `make update`
  - [`c8fd9d4d62dd`](https://github.com/openshift/velero/commit/c8fd9d4d62ddc7861303ae9dd7e452acde4ab430) revert test changes
  - [`7c051514fda8`](https://github.com/openshift/velero/commit/7c051514fda8dc40dd0a3fe8e5ae54c9367055d5) Merge pull request #7111 from kaovilai/backup-patch-status-unittest-release-1.12
  - [`5abd318b2c93`](https://github.com/openshift/velero/commit/5abd318b2c93622cdb21e00bf1c1219afd78554a) Add v1.12.2 changelog
  - [`b68486221d76`](https://github.com/openshift/velero/commit/b68486221d76e5245b1432b3a3ca8a78ec2aabe5) Merge pull request #7126 from allenxu404/release-1.12
  - [`06d12dec4030`](https://github.com/openshift/velero/commit/06d12dec4030703cb46b2699ca434cdabd9edbb0) RM support for Escaped bool, float, null (#7118) (#7131)
  - [`5e71b3899360`](https://github.com/openshift/velero/commit/5e71b3899360b173d7d4f78a09add49e72b8349e) issue 7189: generic restore - don't assume the first volume as the restore volume
  - [`a80981524b77`](https://github.com/openshift/velero/commit/a80981524b77012b653e1a615584226f3ea50f4d) Merge pull request #7203 from Lyndon-Li/release-1.12
  - [`ecb8e80f30ac`](https://github.com/openshift/velero/commit/ecb8e80f30acec36dfd1a05823572473f0500c2b) Fix issue #7163.
  - [`ee7b60f7238d`](https://github.com/openshift/velero/commit/ee7b60f7238df454b740ee6981e464f97e6bba38) Merge pull request #7202 from blackpiglet/7163_fix_release_1.12
  - [`33e3c9589b7d`](https://github.com/openshift/velero/commit/33e3c9589b7dceb9ba8fcdc028d69c9f912b2a2f) issue 7244: delete incomplete snapshot automatically for kopia uploader
  - [`5ff8a4f2a36e`](https://github.com/openshift/velero/commit/5ff8a4f2a36e7adce2374bbe7c649e463f63bc77) Issue 7244: delete incomplete snapshot automatically for kopia uploader
  - [`568e5bf04ae0`](https://github.com/openshift/velero/commit/568e5bf04ae0bc14f317fa6a8924216ed92003bf) Merge pull request #7247 from Lyndon-Li/release-1.12
  - [`c3b5b1fadd95`](https://github.com/openshift/velero/commit/c3b5b1fadd95d44546a48a8792a4e80ec244b2ef) Don't fail backup/restore on velero server restart in PhaseWaitingForPluginOperation
  - [`6ff9dfab3338`](https://github.com/openshift/velero/commit/6ff9dfab333869f973060d79adbde97e445ee145) Node agent restart enhancement
  - [`dd2553916eb8`](https://github.com/openshift/velero/commit/dd2553916eb8aa7816c74d38eac39d945ba0c48b) Merge pull request #7266 from qiuming-best/data-mover-recoverability
  - [`1da7f30fba2d`](https://github.com/openshift/velero/commit/1da7f30fba2d2db97ee7d88c5ea797f55a744bf1) Merge branch 'release-1.12' into node-agent-recoverability
  - [`09ff5af20838`](https://github.com/openshift/velero/commit/09ff5af20838b584c83454ddd4daa9111f7ca4f8) Merge pull request #7267 from qiuming-best/node-agent-recoverability
  - [`9a093a7b75a4`](https://github.com/openshift/velero/commit/9a093a7b75a4ef1f2e8b66184cc763a5739ac4ad) Fix intermediate pv delete for data mover
  - [`106e802f1e09`](https://github.com/openshift/velero/commit/106e802f1e09513a7baf25bb1032a029ae2b905d) Merge pull request #7273 from qiuming-best/cp-intermediate-pv-delete
  - [`0722927df25b`](https://github.com/openshift/velero/commit/0722927df25b20dd1bf7860cd09aa0b32efd339a) isue 6928: remove snapshot deletion timeout for PVB
  - [`cf7074f94304`](https://github.com/openshift/velero/commit/cf7074f9430473132c582eb2737a3ecc7e75230e) Merge pull request #7283 from Lyndon-Li/release-1.12
  - [`03bad256b0e5`](https://github.com/openshift/velero/commit/03bad256b0e5646f50352ca2a860e99361c1c6eb) Add v1.12.3 changelog
  - [`5a178b88d1b5`](https://github.com/openshift/velero/commit/5a178b88d1b5c65b288965d1d55f8f346d544851) Merge branch 'release-1.12' into release-1.12
  - [`4d544ac3bbc3`](https://github.com/openshift/velero/commit/4d544ac3bbc39fbaaa30bded6c21ca7b8c17afe8) Merge pull request #7289 from allenxu404/release-1.12
  - [`805ec1d3a6b0`](https://github.com/openshift/velero/commit/805ec1d3a6b02aadfe8e9a08213f3f2a249b25af) Modify changelog for v1.12.3
  - [`684f71306e9c`](https://github.com/openshift/velero/commit/684f71306e9c2fda204a16cb012dc209523cfae1) Merge pull request #7299 from allenxu404/release-1.12
  - [`ce00387ccf85`](https://github.com/openshift/velero/commit/ce00387ccf85f985181c1887efec82f49cba0b5d) Add sleep to avoid AWS snapshot throttle issue
  - [`165cd5e90877`](https://github.com/openshift/velero/commit/165cd5e9087773fc34bf36ac806107121de182b3) Merge pull request #7280 from danfengliu/fix-backup-deletion-snapshot-throttle-issue
  - [`6886ff66439f`](https://github.com/openshift/velero/commit/6886ff66439f22dbb5474ccf3c92d88467f9e762) Merge branch 'release-1.12' into add-desc-markers-1.12-rel
  - [`c3aecbb761ae`](https://github.com/openshift/velero/commit/c3aecbb761aefc1904a50b54e61465bab6f9187d) Merge pull request #7042 from shubham-pampattiwar/add-desc-markers-1.12-rel
  - [`85189a0dc670`](https://github.com/openshift/velero/commit/85189a0dc6708f336163873781ede50276f13350) Create informer per resources to avoid huge memory consumption
  - [`50a12217e451`](https://github.com/openshift/velero/commit/50a12217e451872693e23a7eae198d22b988b0bb) Merge pull request #7327 from ywk253100/240118_informer_1.12
  - [`1cc6f743418c`](https://github.com/openshift/velero/commit/1cc6f743418c2b4959f7c0838ba6afedd69fb597) Make "disable-informer-cache" option false(enabled) by default to keep it consistent with the help message
  - [`cd9b5ed37b75`](https://github.com/openshift/velero/commit/cd9b5ed37b75773117e752515815cc4f2d842683) Merge pull request #7298 from ywk253100/240110_informer_cache
  - [`509ceaafbfbf`](https://github.com/openshift/velero/commit/509ceaafbfbf1b62b3693094759a2efca1306e8e) Specify the Kind explicitly in the API resource
  - [`bd0ea3a648eb`](https://github.com/openshift/velero/commit/bd0ea3a648eb821ca5c1b13126809435e3bce5db) Do not attempt restore resource with no available GVK in cluster (#7322)
  - [`21667a14b482`](https://github.com/openshift/velero/commit/21667a14b48280005742fd9887a8b4825c56f981) Merge pull request #7337 from ywk253100/240122_cherrypick_1.12
  - [`7295609bd6b9`](https://github.com/openshift/velero/commit/7295609bd6b9dc11642a9e543001ecd792ca7105) Log the error got from the discovery helper
  - [`3c379edcd005`](https://github.com/openshift/velero/commit/3c379edcd00531be982157c32377215832763216) Merge pull request #7341 from ywk253100/240122_log_error_1.12
  - [`4d1c20bbab01`](https://github.com/openshift/velero/commit/4d1c20bbab0153382d87c5b972999c19374451fe) Check whether the API resource exists before creating the informer cache
  - [`5f3240396865`](https://github.com/openshift/velero/commit/5f3240396865e2535993eb1c92790ef760340b1b) Merge pull request #7350 from ywk253100/240124_informer_1.12
  - [`e0b437e2e1fa`](https://github.com/openshift/velero/commit/e0b437e2e1fae065cfc6d175b3b299d393efa619) BackupRepositories associated with a BSL are invalidated when BSL is (re-)created. (#7380)
  - [`341d8006afa8`](https://github.com/openshift/velero/commit/341d8006afa82df92dc471724b4bb6518a562ef9) Merge pull request #7397 from kaovilai/restic-recreate-repo-vel1.12
  - [`9e35ecd47a2a`](https://github.com/openshift/velero/commit/9e35ecd47a2a0aa5e3f4a70dd6696998b90d51b3) Bump the Restic's gRPC version in go.mod to fix CVEs.
  - [`d71b298ceb65`](https://github.com/openshift/velero/commit/d71b298ceb651e3ab76a61c75be4d0ded6aeb3ae) Merge pull request #7454 from blackpiglet/bump_grpc_for_restic_in_release-1.12
  - [`a3bb4d294715`](https://github.com/openshift/velero/commit/a3bb4d294715042fa77f557694ed3536bf643fcc) Add changelogs for v1.12.4
  - [`5b07cbb97f0c`](https://github.com/openshift/velero/commit/5b07cbb97f0c9b47868b44d21d1d3acb4276423c) Modify the label used by the restore CLI to filter the PVR.
  - [`dcdc32f16fc6`](https://github.com/openshift/velero/commit/dcdc32f16fc6df9cfa9223eafe5ef229f08de758) Merge branch 'release-1.12' into 7464_fix_release_1.12
  - [`dd5f74d53e7c`](https://github.com/openshift/velero/commit/dd5f74d53e7cf72b262d5f7f611d30d4486ea2dc) Merge pull request #7469 from blackpiglet/7464_fix_release_1.12
  - [`26ca08b1f5bc`](https://github.com/openshift/velero/commit/26ca08b1f5bc60164f3a3ca9d5daecbc989652b0) Merge branch 'vmware-tanzu:release-1.12' into release-1.12
  - [`7d8417b2c587`](https://github.com/openshift/velero/commit/7d8417b2c58792422ed6dd4b4c0cf3848b0beb56) Merge pull request #7466 from allenxu404/release-1.12
  - [`78d4c831686b`](https://github.com/openshift/velero/commit/78d4c831686b1735d1d9dcd28d38683759501f2b) fix backup_controller when credentials to volume snapshot location show error.
  - [`0a67811b8951`](https://github.com/openshift/velero/commit/0a67811b895150b2fefc8ae970f71c8d8d4e7874) add changelog
  - [`77e28f45dcb8`](https://github.com/openshift/velero/commit/77e28f45dcb80742c946e31c7c65362491bfb02f) Dockerfile.ubi/travis local files
  - [`839969b5b033`](https://github.com/openshift/velero/commit/839969b5b033c7fb17f2f133010c004f1750be01) Add BZ + Publish automation to repo (#82)
  - [`0f58fe99ebc3`](https://github.com/openshift/velero/commit/0f58fe99ebc336906cfde81223bede509d84a794) remove dependabot config from fork
  - [`43674f8660d7`](https://github.com/openshift/velero/commit/43674f8660d75f0b2b676db7e32d1caab3069add) Create Makefile.prow
  - [`9d21c9aaa297`](https://github.com/openshift/velero/commit/9d21c9aaa2971c3a77cb9cc85d9b39eaf1b24eef) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`18fb23bbd72f`](https://github.com/openshift/velero/commit/18fb23bbd72f0d516ea0d2a2a5841ab35cc2d55f) build velero-helper binary for datamover pod
  - [`20d5f51f79ef`](https://github.com/openshift/velero/commit/20d5f51f79ef1f350dfff6887f8107269a60d93d) OADP-2989 Fix CVE-2023-45142 otelhttp
  - [`18fadb3e6e15`](https://github.com/openshift/velero/commit/18fadb3e6e1522b2b797caaf51433cbeae47faec) oadp-1.3 version/branch changes
  - [`463f46035b12`](https://github.com/openshift/velero/commit/463f46035b120f2559a09c11eac7b0883fe9e9ee) update version string for velero 1.12.3 (#307)
  - [`1f8e2588a6fe`](https://github.com/openshift/velero/commit/1f8e2588a6feef1a06724eb3d301993ca76da647) Update to ubi9 builder and base images (#308)
  - [`9773390dc246`](https://github.com/openshift/velero/commit/9773390dc2460fff5b7f8fdad864f4231a980080) update version string for velero 1.12.4
  - [`8c404681b283`](https://github.com/openshift/velero/commit/8c404681b283c18e2e2c182ace2e1fd244f182cd) [oadp-1.3] OADP-3654: fix CVE CVE-2024-24786 (#313)
  - [`e32cf0046cbb`](https://github.com/openshift/velero/commit/e32cf0046cbbbe1d609d6f20671da7ee5eb17d7f) Makefile.prow: envtest (#320)
  - [`4b5cf0787f9d`](https://github.com/openshift/velero/commit/4b5cf0787f9d9601e106b138f667402040e72405) oadp-1.3: OADP-4265 Mark InProgress backup/restore as failed upon requeuing (#315)
  - [`e703a2b9627f`](https://github.com/openshift/velero/commit/e703a2b9627f1164e656564b536d0a4c0fc1733f) oadp-1.3: OADP-4265: Reconcile To Fail: Add backup/restore trackers (#324)
  - [`c1d104b76822`](https://github.com/openshift/velero/commit/c1d104b7682255170b00f47bdd97b5d893b89a0e) Use goimports prior to v1.22.0 bump. (#352)
  - [`d9b36849eabd`](https://github.com/openshift/velero/commit/d9b36849eabd58df67a75bbbf20299d7acd616cc) [oadp-1.3] Downstream only: Rework of Makefile and incusion of lint (#346)
  - [`e87df89aab9b`](https://github.com/openshift/velero/commit/e87df89aab9b0eccd39815b1b97783e4bb5b03b5) Remove mutiple single quotes from Velero backup.status.validationErrors field (#351)
  - [`1f897abf42d9`](https://github.com/openshift/velero/commit/1f897abf42d9f5be229682d68e540934293a2c51) Add Backup warning for inclusion of NS managed by ArgoCD (#354)
  - [`42944e9be912`](https://github.com/openshift/velero/commit/42944e9be912b69fd4c92329daf66ac082f19244) Fix OADP-5111: Backups partially fails when backing up all namespaces (#355)
  - [`920e24715dd8`](https://github.com/openshift/velero/commit/920e24715dd8058f608570c4be0f12a583c0fc27) CVE-2025-22869+CVE-2025-22868+CVE-2025-22870 (#366)
  - [`f26ecdb8814c`](https://github.com/openshift/velero/commit/f26ecdb8814c8d9527252ec92da01e8ecf2003c8) DS Owners (#365)
  - [`926f317d8f75`](https://github.com/openshift/velero/commit/926f317d8f7555037225443f0a0b3f0bba78210d) oadp-1.3: Additional go1.23 updates, controller-gen to v0.14.0 (#371)
  - [`9123420f1bea`](https://github.com/openshift/velero/commit/9123420f1bead4fbe67d0d54bd339f05a02e6a03) OADP-5859: CVE-2025-30204 (#372)
  - [`ef94930c57e0`](https://github.com/openshift/velero/commit/ef94930c57e05790bee9e1e8f37d8379a482743b) Red Hat Konflux update oadp-velero-oadp-1-3 (#420)
  - [`c56f18a099f5`](https://github.com/openshift/velero/commit/c56f18a099f59da72289894042ec9ad60e1bed51) Red Hat Konflux update oadp-velero-restic-restore-helper-oadp-1-3 (#419)
  - [`6dbe3b040c8e`](https://github.com/openshift/velero/commit/6dbe3b040c8e0873766cbdf930fd4ea50bdf3a77) add velero release to container tags (#426)
  - [`e315e52ebaff`](https://github.com/openshift/velero/commit/e315e52ebaff1efc3f4e33b6ff926d94857bac97) oadp-1.3: Update Konflux references (#428)
  - [`3ea0764a6e0c`](https://github.com/openshift/velero/commit/3ea0764a6e0c9d65d8211defcdc3e7f4485c4445) Red Hat Konflux purge oadp-velero-restic-restore-helper-oadp-1-3
  - [`a4ae327ad87e`](https://github.com/openshift/velero/commit/a4ae327ad87e67f7a3acab3648f2e2f02df95a30) Merge pull request #448 from openshift/konflux-purge-oadp-velero-restic-restore-helper-oadp-1-3
  - [`8389e60bd61b`](https://github.com/openshift/velero/commit/8389e60bd61b458abe6b19a0cab2ba618d076d78) Red Hat Konflux purge oadp-velero-oadp-1-3 (#447)
  - [`f1fed09c7480`](https://github.com/openshift/velero/commit/f1fed09c748080719d968daed11166ee4cf26bef) oadp-1.3: Prepare for ART Konflux builds
  - [`de5c55b86417`](https://github.com/openshift/velero/commit/de5c55b864173720ddf94fd58e1fc9eb4259dcfc) Merge pull request #451 from rayfordj/konflux/1.3/art
  - [`0d14443f4122`](https://github.com/openshift/velero/commit/0d14443f41228aeb3fbf99a4255df68cec617481) Konflux: ART: Add LABEL(s)
  - [`a6f2c0373600`](https://github.com/openshift/velero/commit/a6f2c0373600f8827fe1ad4103ab32638476355b) Merge pull request #453 from rayfordj/konflux/1-3/add-labels
  - [`1307ab9fe3e9`](https://github.com/openshift/velero/commit/1307ab9fe3e9035a3e856c5266be74e93fee5c34) OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update x/crypto, x/net, grpc, logrus
  - [`6aaa6c1421e3`](https://github.com/openshift/velero/commit/6aaa6c1421e3bd83e48193d026fc987f8ddadc58) Merge pull request #497 from kaovilai/oadp-13-cve
  - [`7730d4a6bdae`](https://github.com/openshift/velero/commit/7730d4a6bdae685c6031240433cea6b60588e762) OADP-7568: Fix unit-test CI: update setup-envtest to use new artifact location
  - [`9171f65293f3`](https://github.com/openshift/velero/commit/9171f65293f3aefb9fa74dd37d0dbcc6af35886f) OADP-7568: Update restic submodule to include goimports + vet fixes
  - [`e9e81790f1c7`](https://github.com/openshift/velero/commit/e9e81790f1c7c12adb00f9996192233ebefee08f) OADP-7568: Bump controller-gen to v0.17.0 for Go 1.25 compatibility
  - [`7727dfdc834c`](https://github.com/openshift/velero/commit/7727dfdc834c9e2e05dbdfad655c01cb85947b62) OADP-7568: Drop -coverprofile to fix covdata error on Go 1.25
  - [`e74e72558340`](https://github.com/openshift/velero/commit/e74e7255834051178f4e31e344d8e8d4ee9f9329) OADP-7568: Replace deprecated kubebuilder downloads with setup-envtest
  - [`5d3147538650`](https://github.com/openshift/velero/commit/5d3147538650070664ba31f3d00e41881d216a00) make update-crd
  - [`cc7f070aec04`](https://github.com/openshift/velero/commit/cc7f070aec049fd7c78b8c8134de512b7f481cce) UPSTREAM: <drop>: Update golangci-lint to v2.5.0, migrate config, auto-fix lint
  - [`6c52a12cd8ab`](https://github.com/openshift/velero/commit/6c52a12cd8ab0236aab5a110b1d69d5c9e31a018) UPSTREAM: <drop>: Fix goimports ordering for stdlib context import
  - [`d403eb3771ec`](https://github.com/openshift/velero/commit/d403eb3771ec04f7289fe0ad27088503b448a662) UPSTREAM: <drop>: Exclude restic submodule from goimports/gofmt verification
  - [`2d75065f4068`](https://github.com/openshift/velero/commit/2d75065f40682d67dcb18551e0101fc14ca586a8) Merge pull request #498 from kaovilai/oadp-13-fix-envtest
  - [`866183b1157b`](https://github.com/openshift/velero/commit/866183b1157bf3bfea90701f78c61ac6464bbbfb) Bump dependencies to fix CVEs
  - [`b08e19abe5ec`](https://github.com/openshift/velero/commit/b08e19abe5ec3ffa95a6d27a774a935808398d5c) Merge pull request #523 from weshayutin/oadp1310cve
  - [`0d1ebb86fc1c`](https://github.com/openshift/velero/commit/0d1ebb86fc1c3d656f2f662c3c11347af68b9e47) Add joeavaikath to OWNERS
  - [`21733ac177a2`](https://github.com/openshift/velero/commit/21733ac177a2ca6742062f5f9b7312b7a39eb13f) Merge pull request #530 from Joeavaikath/owners-add-joeavaikath-oadp-1.3
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3

## :construction: Wave 5 — Final Dependents (0/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.3](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-3) | [#126](https://github.com/openshift/oadp-must-gather/pull/126) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.3) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/5 | — | [2026-07-06](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.24](https://github.com/openshift/oadp-must-gather/blob/oadp-1.3/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.3): `e7671c0c244a` → `5c795608d93a`
  - [`4642429c6fbe`](https://github.com/openshift/oadp-operator/commit/4642429c6fbeda1ae5539f7df41c1fbf44297f27) Update oadp-must-gather-oadp-1-3 to 47c17e4 (#1859)
  - [`d01a0f54aaae`](https://github.com/openshift/oadp-operator/commit/d01a0f54aaaefda73a1dbd83abe6af52d5e6ea86) Update oadp-must-gather-oadp-1-3 to 6f93f4b (#1864)
  - [`c37f0923504c`](https://github.com/openshift/oadp-operator/commit/c37f0923504cf1d2d71e607daa5a90f7270404f0) Update oadp-openshift-velero-plugin-oadp-1-3 to 2b28647 (#1868)
  - [`dc9af1d96540`](https://github.com/openshift/oadp-operator/commit/dc9af1d96540b748c978542f1896785fd9fb7c31) Update oadp-must-gather-oadp-1-3 to 925de2c (#1875)
  - [`a67c2323d2b0`](https://github.com/openshift/oadp-operator/commit/a67c2323d2b0ca14fc4647220bdb2e06f21453f3) Update oadp-velero-plugin-for-gcp-oadp-1-3 to f82eb78 (#1872)
  - [`d1075291e70a`](https://github.com/openshift/oadp-operator/commit/d1075291e70a6367420bf910c7c29be6edd17ca6) Update oadp-velero-plugin-for-aws-oadp-1-3 to 26d904b (#1878)
  - [`4ba142bcd9ed`](https://github.com/openshift/oadp-operator/commit/4ba142bcd9ed98ef86425e1e32745370b2bb2946) Update oadp-velero-oadp-1-3 to c30da01 (#1881)
  - [`d187fe22520b`](https://github.com/openshift/oadp-operator/commit/d187fe22520b21f3ac0434908e5d939d00b1f1d5) Update oadp-velero-plugin-for-microsoft-azure-oadp-1-3 to e98e447 (#1873)
  - [`d86ab1cf6d36`](https://github.com/openshift/oadp-operator/commit/d86ab1cf6d363d9cb0e555e3e5e893c4985081ab) Update oadp-velero-plugin-for-csi-oadp-1-3 to 4aa70b6 (#1882)
  - [`5e2a4e4b7979`](https://github.com/openshift/oadp-operator/commit/5e2a4e4b79795996506077400c764aabeca8e08c) Update oadp-velero-restic-restore-helper-oadp-1-3 to d9bf8e8 (#1880)
  - [`c7128b054227`](https://github.com/openshift/oadp-operator/commit/c7128b054227a1961fb13b342b742e15eabb986c) Update oadp-kubevirt-velero-plugin-oadp-1-3 to 8d33900 (#1870)
  - [`1ba03bfc105a`](https://github.com/openshift/oadp-operator/commit/1ba03bfc105a0366e3c9621c7911d6bb9d22a132) oadp-1.3: Update konflux refernces (#1890)
  - [`9bf6cc538826`](https://github.com/openshift/oadp-operator/commit/9bf6cc538826f187bcbea1d7c041ac9f9abf2c84) Red Hat Konflux purge oadp-operator-oadp-1-3 (#1950)
  - [`de96a16ac078`](https://github.com/openshift/oadp-operator/commit/de96a16ac07851132c635a1474fab948c57adfab) Red Hat Konflux purge oadp-bundle-oadp-1-3 (#1949)
  - [`6bff9ba0d8e6`](https://github.com/openshift/oadp-operator/commit/6bff9ba0d8e602f60230e4d322ed007980058943) oadp-1.3: Prepare for ART Konflux builds (#1960)
  - [`269a64135b11`](https://github.com/openshift/oadp-operator/commit/269a64135b1168cc1c9001a1f49e17dc57c17a75) Konflux: 1.3: ART updates (#1967)
  - [`a4eb1f32f924`](https://github.com/openshift/oadp-operator/commit/a4eb1f32f9245840acaaaad9fc6031ce1cad6df0) Konflux: ART: Add LABEL(s) (#1981)
  - [`d4aae45e5698`](https://github.com/openshift/oadp-operator/commit/d4aae45e569877ed3858f256a96a2bec8a4d2cf1) [oadp-1.3]update mongo templates to match oadp-dev (#2028)
  - [`78fb1d0efe30`](https://github.com/openshift/oadp-operator/commit/78fb1d0efe30edbea656cf7942292370cb1c6432) Bump version from 1.3.8 to 1.3.9 (#2021)
  - [`3ee601ba609c`](https://github.com/openshift/oadp-operator/commit/3ee601ba609c549f11fc173ff493c6aad5b97636) oadp-1.4:Fix S3 bucket region unit tests by adding mocking support (#2077)
  - [`ef521f4a6171`](https://github.com/openshift/oadp-operator/commit/ef521f4a617191130244b3241628ddd489a7f800) OADP-1.3: remove must-gather from operator repo (#2246)
  - [`2b884d67b737`](https://github.com/openshift/oadp-operator/commit/2b884d67b737d9ecbfb01c05456b7fe5dd6a1fb9) start building oadp-1.3.10 (#2253)
  - [`c6e3c8e77405`](https://github.com/openshift/oadp-operator/commit/c6e3c8e774051b5f2adc0b5632fc90834b6b5a9d) Add joeavaikath to OWNERS
  - [`cf8bc34e2004`](https://github.com/openshift/oadp-operator/commit/cf8bc34e2004028df730ace423f710424a32da05) Merge pull request #2268 from Joeavaikath/owners-add-joeavaikath-oadp-1.3
  - [`64ce6e306bdc`](https://github.com/openshift/oadp-operator/commit/64ce6e306bdc536dc6076fe2238f75863f2cd2b8) Fix non-constant format string errors in controllers
  - [`169075d11426`](https://github.com/openshift/oadp-operator/commit/169075d114263f19e1f914912638953ef6496de6) Fix non-constant format string errors in e2e tests
  - [`5c795608d93a`](https://github.com/openshift/oadp-operator/commit/5c795608d93ac03d741ef0c7dbc389dac57e9cc8) Merge pull request #2274 from Joeavaikath/fix-non-constant-format-strings
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `926f317d8f75` → `3c36f973b6df`
  - [`9123420f1bea`](https://github.com/openshift/velero/commit/9123420f1bead4fbe67d0d54bd339f05a02e6a03) OADP-5859: CVE-2025-30204 (#372)
  - [`ef94930c57e0`](https://github.com/openshift/velero/commit/ef94930c57e05790bee9e1e8f37d8379a482743b) Red Hat Konflux update oadp-velero-oadp-1-3 (#420)
  - [`c56f18a099f5`](https://github.com/openshift/velero/commit/c56f18a099f59da72289894042ec9ad60e1bed51) Red Hat Konflux update oadp-velero-restic-restore-helper-oadp-1-3 (#419)
  - [`6dbe3b040c8e`](https://github.com/openshift/velero/commit/6dbe3b040c8e0873766cbdf930fd4ea50bdf3a77) add velero release to container tags (#426)
  - [`e315e52ebaff`](https://github.com/openshift/velero/commit/e315e52ebaff1efc3f4e33b6ff926d94857bac97) oadp-1.3: Update Konflux references (#428)
  - [`3ea0764a6e0c`](https://github.com/openshift/velero/commit/3ea0764a6e0c9d65d8211defcdc3e7f4485c4445) Red Hat Konflux purge oadp-velero-restic-restore-helper-oadp-1-3
  - [`a4ae327ad87e`](https://github.com/openshift/velero/commit/a4ae327ad87e67f7a3acab3648f2e2f02df95a30) Merge pull request #448 from openshift/konflux-purge-oadp-velero-restic-restore-helper-oadp-1-3
  - [`8389e60bd61b`](https://github.com/openshift/velero/commit/8389e60bd61b458abe6b19a0cab2ba618d076d78) Red Hat Konflux purge oadp-velero-oadp-1-3 (#447)
  - [`f1fed09c7480`](https://github.com/openshift/velero/commit/f1fed09c748080719d968daed11166ee4cf26bef) oadp-1.3: Prepare for ART Konflux builds
  - [`de5c55b86417`](https://github.com/openshift/velero/commit/de5c55b864173720ddf94fd58e1fc9eb4259dcfc) Merge pull request #451 from rayfordj/konflux/1.3/art
  - [`0d14443f4122`](https://github.com/openshift/velero/commit/0d14443f41228aeb3fbf99a4255df68cec617481) Konflux: ART: Add LABEL(s)
  - [`a6f2c0373600`](https://github.com/openshift/velero/commit/a6f2c0373600f8827fe1ad4103ab32638476355b) Merge pull request #453 from rayfordj/konflux/1-3/add-labels
  - [`1307ab9fe3e9`](https://github.com/openshift/velero/commit/1307ab9fe3e9035a3e856c5266be74e93fee5c34) OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update x/crypto, x/net, grpc, logrus
  - [`6aaa6c1421e3`](https://github.com/openshift/velero/commit/6aaa6c1421e3bd83e48193d026fc987f8ddadc58) Merge pull request #497 from kaovilai/oadp-13-cve
  - [`7730d4a6bdae`](https://github.com/openshift/velero/commit/7730d4a6bdae685c6031240433cea6b60588e762) OADP-7568: Fix unit-test CI: update setup-envtest to use new artifact location
  - [`9171f65293f3`](https://github.com/openshift/velero/commit/9171f65293f3aefb9fa74dd37d0dbcc6af35886f) OADP-7568: Update restic submodule to include goimports + vet fixes
  - [`e9e81790f1c7`](https://github.com/openshift/velero/commit/e9e81790f1c7c12adb00f9996192233ebefee08f) OADP-7568: Bump controller-gen to v0.17.0 for Go 1.25 compatibility
  - [`7727dfdc834c`](https://github.com/openshift/velero/commit/7727dfdc834c9e2e05dbdfad655c01cb85947b62) OADP-7568: Drop -coverprofile to fix covdata error on Go 1.25
  - [`e74e72558340`](https://github.com/openshift/velero/commit/e74e7255834051178f4e31e344d8e8d4ee9f9329) OADP-7568: Replace deprecated kubebuilder downloads with setup-envtest
  - [`5d3147538650`](https://github.com/openshift/velero/commit/5d3147538650070664ba31f3d00e41881d216a00) make update-crd
  - [`cc7f070aec04`](https://github.com/openshift/velero/commit/cc7f070aec049fd7c78b8c8134de512b7f481cce) UPSTREAM: <drop>: Update golangci-lint to v2.5.0, migrate config, auto-fix lint
  - [`6c52a12cd8ab`](https://github.com/openshift/velero/commit/6c52a12cd8ab0236aab5a110b1d69d5c9e31a018) UPSTREAM: <drop>: Fix goimports ordering for stdlib context import
  - [`d403eb3771ec`](https://github.com/openshift/velero/commit/d403eb3771ec04f7289fe0ad27088503b448a662) UPSTREAM: <drop>: Exclude restic submodule from goimports/gofmt verification
  - [`2d75065f4068`](https://github.com/openshift/velero/commit/2d75065f40682d67dcb18551e0101fc14ca586a8) Merge pull request #498 from kaovilai/oadp-13-fix-envtest
  - [`866183b1157b`](https://github.com/openshift/velero/commit/866183b1157bf3bfea90701f78c61ac6464bbbfb) Bump dependencies to fix CVEs
  - [`b08e19abe5ec`](https://github.com/openshift/velero/commit/b08e19abe5ec3ffa95a6d27a774a935808398d5c) Merge pull request #523 from weshayutin/oadp1310cve
  - [`0d1ebb86fc1c`](https://github.com/openshift/velero/commit/0d1ebb86fc1c3d656f2f662c3c11347af68b9e47) Add joeavaikath to OWNERS
  - [`21733ac177a2`](https://github.com/openshift/velero/commit/21733ac177a2ca6742062f5f9b7312b7a39eb13f) Merge pull request #530 from Joeavaikath/owners-add-joeavaikath-oadp-1.3
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.3): `ce9801f25513` → `0c3ab0dae450`
  - [`22f19f38be7a`](https://github.com/openshift/restic/commit/22f19f38be7a3ffa0ff039ba5b89ca792bc8205d) OADP-7568+OADP-7571: bump Go 1.25.0, x/crypto, x/net, grpc
  - [`84965fe8be4f`](https://github.com/openshift/restic/commit/84965fe8be4ff3ed8f981c2b46c2b69accf709d2) OADP-7568: Fix goimports ordering in tag_list_test.go
  - [`cf2f1670c638`](https://github.com/openshift/restic/commit/cf2f1670c638006112167b5bf461543cbac8d825) OADP-7568: Fix go vet non-constant format string in cmd_rewrite.go
  - [`f88cc5078ea5`](https://github.com/openshift/restic/commit/f88cc5078ea50645cdd9be1b6696251adc816915) Merge pull request #48 from kaovilai/oadp-13cves
  - [`54b69174c010`](https://github.com/openshift/restic/commit/54b69174c010b9f18cfc3b2a3cfa1ed1499c4471) Fix CVEs in go-jose/v4, x/crypto, x/net, and x/sys
  - [`0c3ab0dae450`](https://github.com/openshift/restic/commit/0c3ab0dae4505c4d52558347004d99ee1eecbadc) Merge pull request #54 from weshayutin/oadp1310cve
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.3): `9ea7d9e265c8` → `e8a1ecd858b7`
  - [`d8b5c97197e9`](https://github.com/migtools/kopia/commit/d8b5c97197e98b7523111d746259cc3204ce1b9c) Fix multiple HIGH/CRITICAL CVEs in Go dependencies
  - [`4ff76885a53b`](https://github.com/migtools/kopia/commit/4ff76885a53bab915ed6deb33663bdda42a58c12) update otel cves
  - [`f545fa19b635`](https://github.com/migtools/kopia/commit/f545fa19b63582af154c13889d3209ed63296cf6) remove old tests
  - [`fc93790d4c95`](https://github.com/migtools/kopia/commit/fc93790d4c954715b6a53aba9e5f310128b2be6a) Merge pull request #38 from migtools/remove13tests
  - [`e8a1ecd858b7`](https://github.com/migtools/kopia/commit/e8a1ecd858b7d9222f2facced30330640014568c) Merge pull request #37 from migtools/oadp1310cve1
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.3): `8389e60bd61b` → `3c36f973b6df`
  - [`f1fed09c7480`](https://github.com/openshift/velero/commit/f1fed09c748080719d968daed11166ee4cf26bef) oadp-1.3: Prepare for ART Konflux builds
  - [`de5c55b86417`](https://github.com/openshift/velero/commit/de5c55b864173720ddf94fd58e1fc9eb4259dcfc) Merge pull request #451 from rayfordj/konflux/1.3/art
  - [`0d14443f4122`](https://github.com/openshift/velero/commit/0d14443f41228aeb3fbf99a4255df68cec617481) Konflux: ART: Add LABEL(s)
  - [`a6f2c0373600`](https://github.com/openshift/velero/commit/a6f2c0373600f8827fe1ad4103ab32638476355b) Merge pull request #453 from rayfordj/konflux/1-3/add-labels
  - [`1307ab9fe3e9`](https://github.com/openshift/velero/commit/1307ab9fe3e9035a3e856c5266be74e93fee5c34) OADP-7568,OADP-7571: Fix CVEs: bump Go to 1.25.8, update x/crypto, x/net, grpc, logrus
  - [`6aaa6c1421e3`](https://github.com/openshift/velero/commit/6aaa6c1421e3bd83e48193d026fc987f8ddadc58) Merge pull request #497 from kaovilai/oadp-13-cve
  - [`7730d4a6bdae`](https://github.com/openshift/velero/commit/7730d4a6bdae685c6031240433cea6b60588e762) OADP-7568: Fix unit-test CI: update setup-envtest to use new artifact location
  - [`9171f65293f3`](https://github.com/openshift/velero/commit/9171f65293f3aefb9fa74dd37d0dbcc6af35886f) OADP-7568: Update restic submodule to include goimports + vet fixes
  - [`e9e81790f1c7`](https://github.com/openshift/velero/commit/e9e81790f1c7c12adb00f9996192233ebefee08f) OADP-7568: Bump controller-gen to v0.17.0 for Go 1.25 compatibility
  - [`7727dfdc834c`](https://github.com/openshift/velero/commit/7727dfdc834c9e2e05dbdfad655c01cb85947b62) OADP-7568: Drop -coverprofile to fix covdata error on Go 1.25
  - [`e74e72558340`](https://github.com/openshift/velero/commit/e74e7255834051178f4e31e344d8e8d4ee9f9329) OADP-7568: Replace deprecated kubebuilder downloads with setup-envtest
  - [`5d3147538650`](https://github.com/openshift/velero/commit/5d3147538650070664ba31f3d00e41881d216a00) make update-crd
  - [`cc7f070aec04`](https://github.com/openshift/velero/commit/cc7f070aec049fd7c78b8c8134de512b7f481cce) UPSTREAM: <drop>: Update golangci-lint to v2.5.0, migrate config, auto-fix lint
  - [`6c52a12cd8ab`](https://github.com/openshift/velero/commit/6c52a12cd8ab0236aab5a110b1d69d5c9e31a018) UPSTREAM: <drop>: Fix goimports ordering for stdlib context import
  - [`d403eb3771ec`](https://github.com/openshift/velero/commit/d403eb3771ec04f7289fe0ad27088503b448a662) UPSTREAM: <drop>: Exclude restic submodule from goimports/gofmt verification
  - [`2d75065f4068`](https://github.com/openshift/velero/commit/2d75065f40682d67dcb18551e0101fc14ca586a8) Merge pull request #498 from kaovilai/oadp-13-fix-envtest
  - [`866183b1157b`](https://github.com/openshift/velero/commit/866183b1157bf3bfea90701f78c61ac6464bbbfb) Bump dependencies to fix CVEs
  - [`b08e19abe5ec`](https://github.com/openshift/velero/commit/b08e19abe5ec3ffa95a6d27a774a935808398d5c) Merge pull request #523 from weshayutin/oadp1310cve
  - [`0d1ebb86fc1c`](https://github.com/openshift/velero/commit/0d1ebb86fc1c3d656f2f662c3c11347af68b9e47) Add joeavaikath to OWNERS
  - [`21733ac177a2`](https://github.com/openshift/velero/commit/21733ac177a2ca6742062f5f9b7312b7a39eb13f) Merge pull request #530 from Joeavaikath/owners-add-joeavaikath-oadp-1.3
  - [`28a1252482ee`](https://github.com/openshift/velero/commit/28a1252482eeebad6a6b997044c77ff4045f9949) UPSTREAM: <drop>: Updating go modules
  - [`85b02692002b`](https://github.com/openshift/velero/commit/85b02692002b8fa1d9a2d193d73c0e6726422141) UPSTREAM: <drop>: update restic @ 0c3ab0dae (branch oadp-1.3)
  - [`3c36f973b6df`](https://github.com/openshift/velero/commit/3c36f973b6df9dfa406bb826d6090d97be9243e0) Merge pull request #534 from oadp-rebasebot/rebase-bot-oadp-1.3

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
