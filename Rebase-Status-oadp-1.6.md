# OADP Rebase Status: oadp-1.6

_Generated 2026-12-23 09:14 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**14/18 repos ready (77%)** | 5 errors

### :construction: Velero Tag Alignment

10/14 repos at or after `v1.18.5` (`54e8218e0bef`)

Latest `openshift/velero` commit: `7bdf64a48197`

| Repo | Pinned Commit | Tag | Latest |
| --- | --- | :---: | :---: |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [migtools/oadp-cli](https://github.com/migtools/oadp-cli) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure) | [`c15f70524d0e`](https://github.com/openshift/velero/commit/c15f70524d0e) | :x: | :x: |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [migtools/kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [openshift/hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws) | [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a48197) | :white_check_mark: | :white_check_mark: |


### :shield: Open CVE Fix PRs (3)

| Repo | PR | Opened |
| --- | --- | --- |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin) | [#527 fix(deps): Fix CVE-2026-85280](https://github.com/openshift/openshift-velero-plugin/pull/527) | 2026-12-23 |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller) | [#280 fix(deps): Fix CVE-2026-85280, CVE-2026-37236](https://github.com/migtools/kubevirt-datamover-controller/pull/280) | 2026-12-23 |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore) | [#131 fix(deps): Fix CVE-2026-37236](https://github.com/migtools/oadp-vm-file-restore/pull/131) | 2026-12-23 |


## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | ✅ | — | [rhel_9_golang_1.26](https://github.com/migtools/kopia/blob/oadp-1.6/konflux.Dockerfile) |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.23](https://github.com/filebrowser/filebrowser/tree/v2.63.23) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | ✅ | [2026-12-23](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | ✅ | [2026-12-23](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.5](https://github.com/velero-io/velero/tree/v1.18.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (6/7)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.1](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 1/1 | — | [2026-12-23](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.5](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | — | [2026-12-23](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.5](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | diverged | [1.26.0 (tc 1.26.11)](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.5](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | ✅ | [1.26.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | ✅ | [2026-12-23](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `7bdf64a48197`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`1627530ab1ca`](https://github.com/openshift/velero/commit/1627530ab1caa9e64699bd6aab5cea44e3d80cbb) Bump Golang to 1.26.10 and golang.org/x/net to v0.61.0
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`b46d9b3cbba4`](https://github.com/openshift/velero/commit/b46d9b3cbba43b74fe66363008a5832b5a04f81e) Merge pull request #10682 from carole-lavillonniere/fix-cves-1.18-go-xnet
  - [`377ed0a63331`](https://github.com/openshift/velero/commit/377ed0a63331e14e49bc86fea8885fb5bcb8437d) Bump paketobuildpacks/run-jammy-tiny to 0.2.190
  - [`a3f850045fb0`](https://github.com/openshift/velero/commit/a3f850045fb0261c4a9416d10ebeebf70addb5aa) Merge pull request #10690 from kaovilai/bump-jammy-tiny-1.18
  - [`f977ec9d34f5`](https://github.com/openshift/velero/commit/f977ec9d34f586a88af583a3b04ae0a42a6c1296) ignore incomplete PVB for backup sync
  - [`b4d856ae7188`](https://github.com/openshift/velero/commit/b4d856ae7188d893af023fd3105d1a13a3ee0b0f) Merge pull request #10772 from Lyndon-Li/release-1.18
  - [`b8fedad41d84`](https://github.com/openshift/velero/commit/b8fedad41d8470f3cc7f7dd6462600547cfbceea) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10790)
  - [`b7b991283262`](https://github.com/openshift/velero/commit/b7b991283262d209115cc613d7e7c2e7d7b1b0b1) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10802)
  - [`d9b317189ab8`](https://github.com/openshift/velero/commit/d9b317189ab8c5dc9ba157d1cbfca2c6b5173016) [release-1.18] Skip upstream-only workflows on forks (cherry-pick #10001) (#10426)
  - [`39d4a7018afa`](https://github.com/openshift/velero/commit/39d4a7018afa4e6e2da3599f6478409adce749a4) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601) (#10792)
  - [`bf1194bb1461`](https://github.com/openshift/velero/commit/bf1194bb1461146a19a85dd59775ce81fd3524e0) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10830)
  - [`78d34ee8c011`](https://github.com/openshift/velero/commit/78d34ee8c0114a233b99247ea3825cc68dd6c652) fix: defer VGS cleanup until backup finalization (#10612)
  - [`007e5a444581`](https://github.com/openshift/velero/commit/007e5a44458142626ecbaa1711c7b0badd00bffb) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10868)
  - [`5a029f42a568`](https://github.com/openshift/velero/commit/5a029f42a5686d27349a95c097c8e5b2e7803b35) Merge branch 'release-1.18' into backport-10612-to-release-1.18
  - [`953138c27099`](https://github.com/openshift/velero/commit/953138c270995b090f1c2265a1ddc683895ec39a) Merge pull request #10793 from shubham-pampattiwar/backport-10612-to-release-1.18
  - [`0597b8b8965a`](https://github.com/openshift/velero/commit/0597b8b8965aba8c2d91dfbf34507c9016250bb1) [release-1.18] Fix Trivy CVEs in Velero and bundled Restic (#10903)
  - [`dd4c1e10ccb9`](https://github.com/openshift/velero/commit/dd4c1e10ccb97edf7f86b335e0e4c442807259eb) changelog for 1.18.5
  - [`54e8218e0bef`](https://github.com/openshift/velero/commit/54e8218e0bef9cc8795e848689a4c6468b8264a0) Merge pull request #10909 from Lyndon-Li/release-1.18
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`c89156120300`](https://github.com/openshift/velero/commit/c8915612030074f106efab35b3c327584281ee95) merge upstream/v1.18.5 into oadp-1.6
  - [`8460665b861d`](https://github.com/openshift/velero/commit/8460665b861d0901898e20a85a1df93e42849f28) skip subresource in resource discovery (#6688)
  - [`33993c41f8b3`](https://github.com/openshift/velero/commit/33993c41f8b3545643f291c6d241000c476918cd) fix issue 6753
  - [`414cf302e116`](https://github.com/openshift/velero/commit/414cf302e116dec509d4b92dded8e96a96e2b583) Update restore controller logic for restore deletion (#6761)
  - [`45dfadeaa7f1`](https://github.com/openshift/velero/commit/45dfadeaa7f177c5faa511cdb1edaa402c8a22ba) Fix #6752: add namespace exclude check.
  - [`e2cf99df327d`](https://github.com/openshift/velero/commit/e2cf99df327d5958db84bf0ecea158356109248d) add csi snapshot data movement doc
  - [`e2d9c920b1ef`](https://github.com/openshift/velero/commit/e2d9c920b1efa861e0abcbfbe6729674b831088c) Modify changelogs for v1.12
  - [`a6165be46b84`](https://github.com/openshift/velero/commit/a6165be46b84ec09d7cfee826619b66f9a766a3a) issue 6786:always delete VSC regardless of the deletion policy
  - [`d3f8e2085d74`](https://github.com/openshift/velero/commit/d3f8e2085d74dbd0bd077dc13fe31bf28f47857a) issue: move plugin depdending podvolume functions to util pkg
  - [`1c767b1d424b`](https://github.com/openshift/velero/commit/1c767b1d424b1e8d0bfdc4b07a6d44371b4a9aef) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`a2f5a230b7a7`](https://github.com/openshift/velero/commit/a2f5a230b7a737930a54d11d0677e8a802406850) changelog
  - [`b4dc23c6c311`](https://github.com/openshift/velero/commit/b4dc23c6c311bb3aee17bfeae1b986c19733970f) Add support for block volumes (#6680) (#6897)
  - [`2c15108d6131`](https://github.com/openshift/velero/commit/2c15108d613122c70d43b6a371b66ea4c8d9df1d) Replace the base image with paketobuildpacks image
  - [`c4d5ffeb3e7d`](https://github.com/openshift/velero/commit/c4d5ffeb3e7d0427518fdd5eaaaca70e2ed06524) issue 6734: spread backup pod evenly
  - [`c59ce746b76a`](https://github.com/openshift/velero/commit/c59ce746b76ae32364c229b6b7486a20d27c9b36) Add doc links for new features to release note
  - [`65ee0bfe6b36`](https://github.com/openshift/velero/commit/65ee0bfe6b368f6a5e72d4167ddbb42d1258f535) fix issue 6647
  - [`a8b5c98dac08`](https://github.com/openshift/velero/commit/a8b5c98dac086e59ca6f313a7abc5eeea90fa117) Perf improvements for existing resource restore
  - [`0626ba92ab3c`](https://github.com/openshift/velero/commit/0626ba92ab3c8f54de7df1b5bb8992f9fa9e62c3) issue #6807: Retry failed create when using generateName
  - [`8ec76a12ef0a`](https://github.com/openshift/velero/commit/8ec76a12ef0a0a6ca809c5642f094f433e41cd95) Import auth provider plugins
  - [`2abc913430c0`](https://github.com/openshift/velero/commit/2abc913430c01abcde0dda7c84829c9984d55ce2) Add v1.12.1 changelog
  - [`11b5860cbc2a`](https://github.com/openshift/velero/commit/11b5860cbc2a49b3a0bfd13e7fddcbc1ecc5eeb2) Make Windows build skip BlockMode code.
  - [`439e8a762749`](https://github.com/openshift/velero/commit/439e8a76274953c19abce95ee3c2631cfbebd235) udmrepo use region specified in BSL when s3URL is empty
  - [`cc3029e57695`](https://github.com/openshift/velero/commit/cc3029e5769521e01247b05652d5a485789d4458) Change v1.12.1 changelog
  - [`ca65837a2b1b`](https://github.com/openshift/velero/commit/ca65837a2b1b3d264340b300b7d1a1d48b883be9) Dockerfile.ubi/travis local files
  - [`41c6f5bb589c`](https://github.com/openshift/velero/commit/41c6f5bb589ca523812e408d4e10544cd182dceb) Add BZ + Publish automation to repo (#82)
  - [`15b2d2c68d20`](https://github.com/openshift/velero/commit/15b2d2c68d205dc53f0c5ac229206c399c55e8c3) remove dependabot config from fork
  - [`71910c24d95f`](https://github.com/openshift/velero/commit/71910c24d95f11c62e0bcf029df003b80e746709) Create Makefile.prow
  - [`89b61d266c5f`](https://github.com/openshift/velero/commit/89b61d266c5fa746d7e46e52260a7b9f9e878732) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`69d81cee142e`](https://github.com/openshift/velero/commit/69d81cee142ec2224431af0cd88ab362ef439f47) build velero-helper binary for datamover pod
  - [`f8a8be6b3e9e`](https://github.com/openshift/velero/commit/f8a8be6b3e9eaa15d7aebffc858e64af85a0e7d7) restore: Use warning when Create IsAlreadyExist and Get error
  - [`dc6ad1c4644c`](https://github.com/openshift/velero/commit/dc6ad1c4644c776548ed6347e75fa06635538924) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`65425e54ffb2`](https://github.com/openshift/velero/commit/65425e54ffb2038141fd700fdcefc4e945396755) use ubi9-latest to build
  - [`154aaf821b90`](https://github.com/openshift/velero/commit/154aaf821b903a375fac436dd4e454f24e3cbfe8) OADP-4225: add tzdata to Dockerfile.ubi
  - [`cad79851d063`](https://github.com/openshift/velero/commit/cad79851d063686b721b1fdcb7ea41f173445459) fix: CI (#316)
  - [`e27dc4ea6526`](https://github.com/openshift/velero/commit/e27dc4ea652652fbf37533659874de012b47ea00) fix: ARM images (#332)
  - [`6a05b9009e6d`](https://github.com/openshift/velero/commit/6a05b9009e6da386efaf6cd8ba92d0365397b09c) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`e4121180ff60`](https://github.com/openshift/velero/commit/e4121180ff6083ac49b8526072a2c2b264e2197a) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4491c60f6a3f`](https://github.com/openshift/velero/commit/4491c60f6a3fe71411bd2fb1c02cf4b739b93bb4) Downstream only: Rework of Makefile and incusion of lint
  - [`8ae184c4d794`](https://github.com/openshift/velero/commit/8ae184c4d79434e402318af738f4db5d3e15f9a2) Downstream only - fix lint error in downtream change (#343)
  - [`10a2922fe3cc`](https://github.com/openshift/velero/commit/10a2922fe3cca4db85796a6bcb0018f87fc91c95) run oadp-operator e2e test from the velero repo (#353)
  - [`867392b28a2e`](https://github.com/openshift/velero/commit/867392b28a2eb2b8305fce94bf9a9652d5c83aa2) DS Owners
  - [`0ea48d8f4441`](https://github.com/openshift/velero/commit/0ea48d8f444112467b489fef7177ac2ea4b8de72) updated controller-gen version
  - [`8cd0cb5ada76`](https://github.com/openshift/velero/commit/8cd0cb5ada765a12d1c1f59ae5a1e5ec4be59c01) Include velero-restore-helper binary in velero image (#374)
  - [`e5d60376112b`](https://github.com/openshift/velero/commit/e5d60376112b8b39bc62362bcb613343ff7b1db6) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`22b7fac83904`](https://github.com/openshift/velero/commit/22b7fac83904cfb814aa49ed89752272142c8604) UPSTREAM: <drop>: Updating go modules
  - [`f92102c4f185`](https://github.com/openshift/velero/commit/f92102c4f185660cefadc46899009b1b72ee50ab) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`398bb66610e6`](https://github.com/openshift/velero/commit/398bb66610e6a21b86633b4447bde549be149ed3) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`176e6e8780d4`](https://github.com/openshift/velero/commit/176e6e8780d4389bda774de59d428981d701c68c) UPSTREAM: <drop>: Updating go modules
  - [`52c8be8b0c6e`](https://github.com/openshift/velero/commit/52c8be8b0c6ec822cf1a2dafcd96e2dea0eb42a6) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`15908b848255`](https://github.com/openshift/velero/commit/15908b848255539b3b0ef643f5a0125371c68330) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ee7d74e5892c`](https://github.com/openshift/velero/commit/ee7d74e5892caf34e1b2eeca69a06e956f9d016f) add konflux.Dockerfile to oadp-1.6
  - [`eaf8364d3592`](https://github.com/openshift/velero/commit/eaf8364d3592f90f33318cc5be4eab97c39a22ce) update velero version to 1.18.0
  - [`8263fbbfd8f7`](https://github.com/openshift/velero/commit/8263fbbfd8f72f84a56b012c0d94aead6c63f9d9) UPSTREAM: <drop>: Updating go modules
  - [`20084d693369`](https://github.com/openshift/velero/commit/20084d6933693fb098d75fb17deb6632fa58dee2) UPSTREAM: <drop>: Updating go modules
  - [`7087e16cbaff`](https://github.com/openshift/velero/commit/7087e16cbaff3f74ab979aa2d90200f8d509d3e7) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`421b60c457d8`](https://github.com/openshift/velero/commit/421b60c457d8c47cdca9e61f34057be5487c0fb5) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`6cc5a01959e2`](https://github.com/openshift/velero/commit/6cc5a01959e27f41cb2b076e3723523cc5482b23) UPSTREAM: <drop>: Updating go modules
  - [`44f1ee25fe4d`](https://github.com/openshift/velero/commit/44f1ee25fe4d8fd4a9e977c76a5607c43a6f4135) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`aec2f44a3f66`](https://github.com/openshift/velero/commit/aec2f44a3f6678972153e3b2ec1cb864c607a7a5) UPSTREAM: <drop>: Updating go modules
  - [`9e82bc312a7a`](https://github.com/openshift/velero/commit/9e82bc312a7aaf116807da31f52a5aaeba5f6901) Fix CSI snapshot rate limiter context deadline errors
  - [`984bbb58f6e6`](https://github.com/openshift/velero/commit/984bbb58f6e626559127d3e26e9cd8aac0cc4f2a) Fix backup performance regression with includedNamespaces ["*"]
  - [`6a052324b783`](https://github.com/openshift/velero/commit/6a052324b78342483aa26b32ec3b93a981143beb) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`c0f6f11f8d77`](https://github.com/openshift/velero/commit/c0f6f11f8d777334e3950d1813b2b5173881ffac) UPSTREAM: <drop>: Updating go modules
  - [`234cd4440036`](https://github.com/openshift/velero/commit/234cd4440036af20b0f8fee03e650be189c8ef0f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`18251c8e260c`](https://github.com/openshift/velero/commit/18251c8e260cdb84cedcc32b29c56437e95c1bec) Fail fast when golangci-lint version extraction returns empty
  - [`575c390cd6f7`](https://github.com/openshift/velero/commit/575c390cd6f78570b617081ab081887b311b9402) Add joeavaikath to OWNERS
  - [`776cb4e7dc29`](https://github.com/openshift/velero/commit/776cb4e7dc293640388b6ad4bf73537d4b764fb6) UPSTREAM: <drop>: Updating go modules
  - [`9d6b0bcf1b89`](https://github.com/openshift/velero/commit/9d6b0bcf1b897211eafec453c1d8e2d6ca6aa1f7) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`2a9298ac6b4f`](https://github.com/openshift/velero/commit/2a9298ac6b4fe59bdd79445e87a23c882ff2a458) Remove inactive users from OWNERS
  - [`e8580a5217d2`](https://github.com/openshift/velero/commit/e8580a5217d22a3fe41f5a882ed83bf7f5da0951) UPSTREAM: <drop>: Updating go modules
  - [`fdd5fbc2d878`](https://github.com/openshift/velero/commit/fdd5fbc2d878d85dfe308cf14a39ae0b4dafef12) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`934429be6e15`](https://github.com/openshift/velero/commit/934429be6e1543342d1977085fe22d269af313fc) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`7913aa2db932`](https://github.com/openshift/velero/commit/7913aa2db93262525830320164361893d7ec7843) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`f90475e7a594`](https://github.com/openshift/velero/commit/f90475e7a5940922093fbcd0277d17730da6ca29) Add PrasadJoshi12 as approver and reviewer
  - [`220643ae039d`](https://github.com/openshift/velero/commit/220643ae039d0d4f2798588db0eff9d35af827bf) UPSTREAM: <drop>: Updating go modules
  - [`7ee1e0fe0611`](https://github.com/openshift/velero/commit/7ee1e0fe061105aa6bef9cd39e18a12d19e69a78) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`1a6e757813bc`](https://github.com/openshift/velero/commit/1a6e757813bcc860f25df70f9ded5c6a7fb31290) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`f41378913db9`](https://github.com/openshift/velero/commit/f41378913db98708540dc9ad44ecc27e1a939990) Fix 1 CVEs
  - [`599bd6287a0c`](https://github.com/openshift/velero/commit/599bd6287a0c0e6c926db298e37efa3b9a7824dd) UPSTREAM: <drop>: Updating go modules
  - [`f5dd0c5eedbd`](https://github.com/openshift/velero/commit/f5dd0c5eedbd64531e64ec78d889bcb743a896f4) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`78b924ecd0fe`](https://github.com/openshift/velero/commit/78b924ecd0fefb1130456c889c36c14d8f55c4cd) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`5dd46d35be98`](https://github.com/openshift/velero/commit/5dd46d35be983bbf90c501833e040d5804278f66) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`7982be45c184`](https://github.com/openshift/velero/commit/7982be45c184e6dc938e7b7ef076134172d0b421) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`d8a1bb03f9d9`](https://github.com/openshift/velero/commit/d8a1bb03f9d914cb636e5578ff7cf689d689938b) fix: defer VGS cleanup until backup finalization (#10612)
  - [`2befd2145b1d`](https://github.com/openshift/velero/commit/2befd2145b1dacc132ab58bba6e7daa4f7dd7d15) UPSTREAM: <drop>: Updating go modules
  - [`3767038ab614`](https://github.com/openshift/velero/commit/3767038ab61496c46814272e4447a1f575664a93) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`b2733b90faaa`](https://github.com/openshift/velero/commit/b2733b90faaa60546c28bf85eda0ef635c7076f2) Add akarol to OWNERS
  - [`873c1625cfa5`](https://github.com/openshift/velero/commit/873c1625cfa541f9c00baf0893643149bb9cc5ea) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`92b575c9d5d8`](https://github.com/openshift/velero/commit/92b575c9d5d871f6875b5f74b3e029d8eab8de5e) dnf install/reinstall on one line
  - [`19bc153ef180`](https://github.com/openshift/velero/commit/19bc153ef1809675ded1cd91dc800da02097b9bf) UPSTREAM: <drop>: Updating go modules
  - [`ee3fb0d64796`](https://github.com/openshift/velero/commit/ee3fb0d64796a50cfa2d4b188ce141c900d163c6) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`91c3043af28b`](https://github.com/openshift/velero/commit/91c3043af28bdcf3b45d65a43aa11187b5e6d1a0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`2d20c595f054`](https://github.com/openshift/velero/commit/2d20c595f054737bd401510c529f904800b1550d) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`172c77df2f72`](https://github.com/openshift/velero/commit/172c77df2f72f1e39ad9b1c36c2f209a5839e608) UPSTREAM: <drop>: Updating go modules
  - [`73b13c16347c`](https://github.com/openshift/velero/commit/73b13c16347c63be6212485148f7478756e8447a) Merge pull request #623 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3524a59dfccf`](https://github.com/openshift/velero/commit/3524a59dfccfd608d84a627246f94498a1387038) fix(deps): Fix 1 CVEs
  - [`3c04b105b6cb`](https://github.com/openshift/velero/commit/3c04b105b6cbe275f7326325df8cd772a10961ee) Merge pull request #626 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20261222-1
  - [`ce888b59740f`](https://github.com/openshift/velero/commit/ce888b59740f3caf6fe1810e5b9fc869ae9ef92a) UPSTREAM: <drop>: Updating go modules
  - [`4f08067a12cb`](https://github.com/openshift/velero/commit/4f08067a12cb33b1a45c58d9bc83511d759c0590) UPSTREAM: <drop>: update restic @ fcb3cad26 (branch oadp-1.6)
  - [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a4819724677abad59176ff2bfba65be655) Merge pull request #627 from oadp-rebasebot/rebase-bot-oadp-1.6
- :x: upstream https://github.com/velero-io/velero-plugin-for-microsoft-azure:v1.14.5 has 5 commit(s) not in openshift/velero-plugin-for-microsoft-azure:oadp-1.6

## :white_check_mark: Wave 4 — Downstream Controllers (4/4)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 2/2 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | [#527](https://github.com/openshift/openshift-velero-plugin/pull/527) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 2/2 | — | [2026-12-23](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [#280](https://github.com/migtools/kubevirt-datamover-controller/pull/280) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 1/1 | — | [2026-12-23](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [#131](https://github.com/migtools/oadp-vm-file-restore/pull/131) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-12-23)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-12-23)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-12-23)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Upstream | Go | CI | Deps | Drift | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/6 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.26](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | — | [2026-12-23](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | — | [1.26.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | — | [2026-12-23](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.26](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `2367e0fd45af` → `09316dd47195`
  - [`0e6423ac9e22`](https://github.com/migtools/oadp-non-admin/commit/0e6423ac9e226c05464393effded49843c82cb94) Validate NonAdminBackupStorageLocation credentials before syncing
  - [`7fb7d33e604d`](https://github.com/migtools/oadp-non-admin/commit/7fb7d33e604da60462e9994fb510dd0efba2eb2f) Address review: require static keys, effective spec, secret updates
  - [`23a99a5d18be`](https://github.com/migtools/oadp-non-admin/commit/23a99a5d18be24408448fa8fcc932596fc103aaa) Use vmware-tanzu velero module path on oadp-1.6
  - [`d30394306faa`](https://github.com/migtools/oadp-non-admin/commit/d30394306faabf67251a38bd560691498c2ce053) Merge pull request #408 from openshift-cherrypick-robot/cherry-pick-405-to-oadp-1.6
  - [`6b124dad3481`](https://github.com/migtools/oadp-non-admin/commit/6b124dad34814e93170eccaddef15c05ef02b503) UPSTREAM: <drop>: Updating go modules
  - [`c7956fabd3d3`](https://github.com/migtools/oadp-non-admin/commit/c7956fabd3d35d8663f2ed7059fa7b5109d55182) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`09316dd47195`](https://github.com/migtools/oadp-non-admin/commit/09316dd47195c42f748d09867f3c56db62319fb2) Merge pull request #412 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `2d9a5c464972` → `bd4b1972cc99`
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
  - [`40658b2e5120`](https://github.com/openshift/oadp-operator/commit/40658b2e51200441a1ff29b8288a27b4b96ded12) UPSTREAM: <drop>: Updating go modules
  - [`4be15207b8af`](https://github.com/openshift/oadp-operator/commit/4be15207b8af413b0e23b8b3c19ed02fddd14a26) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`b88665785446`](https://github.com/openshift/oadp-operator/commit/b88665785446b60a8eab69ccb49d4fd1329cc922) Merge pull request #2578 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`6497fc53524e`](https://github.com/openshift/oadp-operator/commit/6497fc53524ee3a0d6f37a342bb70ee2b18798c2) Only reconcile OADP CRs in the operator namespace
  - [`564712dd0244`](https://github.com/openshift/oadp-operator/commit/564712dd024444ca3e9eb3c0e30d7ededb5fd69c) Merge pull request #2582 from redhat-chai-bot/oadp-operator-cherrypick-2569-oadp-1.6
  - [`d05640bb6d9a`](https://github.com/openshift/oadp-operator/commit/d05640bb6d9ab2ceb26c9086fbe56150f59e4b9b) fix(deps): Fix 1 CVEs
  - [`09ca0b1471b9`](https://github.com/openshift/oadp-operator/commit/09ca0b1471b97ee21f31830fef188127d3aa86ad) UPSTREAM: <drop>: Updating go modules
  - [`aa526be3166a`](https://github.com/openshift/oadp-operator/commit/aa526be3166a975b90b12f535717a4730c82f5c7) Merge pull request #2585 from oadp-rebasebot/cve-fix/oadp-operator/oadp-1.6/20261222-1
  - [`bd4b1972cc99`](https://github.com/openshift/oadp-operator/commit/bd4b1972cc996de59606d1a4d01f316e4f158781) Merge pull request #2586 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `7bdf64a48197`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`1627530ab1ca`](https://github.com/openshift/velero/commit/1627530ab1caa9e64699bd6aab5cea44e3d80cbb) Bump Golang to 1.26.10 and golang.org/x/net to v0.61.0
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`b46d9b3cbba4`](https://github.com/openshift/velero/commit/b46d9b3cbba43b74fe66363008a5832b5a04f81e) Merge pull request #10682 from carole-lavillonniere/fix-cves-1.18-go-xnet
  - [`377ed0a63331`](https://github.com/openshift/velero/commit/377ed0a63331e14e49bc86fea8885fb5bcb8437d) Bump paketobuildpacks/run-jammy-tiny to 0.2.190
  - [`a3f850045fb0`](https://github.com/openshift/velero/commit/a3f850045fb0261c4a9416d10ebeebf70addb5aa) Merge pull request #10690 from kaovilai/bump-jammy-tiny-1.18
  - [`f977ec9d34f5`](https://github.com/openshift/velero/commit/f977ec9d34f586a88af583a3b04ae0a42a6c1296) ignore incomplete PVB for backup sync
  - [`b4d856ae7188`](https://github.com/openshift/velero/commit/b4d856ae7188d893af023fd3105d1a13a3ee0b0f) Merge pull request #10772 from Lyndon-Li/release-1.18
  - [`b8fedad41d84`](https://github.com/openshift/velero/commit/b8fedad41d8470f3cc7f7dd6462600547cfbceea) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10790)
  - [`b7b991283262`](https://github.com/openshift/velero/commit/b7b991283262d209115cc613d7e7c2e7d7b1b0b1) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10802)
  - [`d9b317189ab8`](https://github.com/openshift/velero/commit/d9b317189ab8c5dc9ba157d1cbfca2c6b5173016) [release-1.18] Skip upstream-only workflows on forks (cherry-pick #10001) (#10426)
  - [`39d4a7018afa`](https://github.com/openshift/velero/commit/39d4a7018afa4e6e2da3599f6478409adce749a4) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601) (#10792)
  - [`bf1194bb1461`](https://github.com/openshift/velero/commit/bf1194bb1461146a19a85dd59775ce81fd3524e0) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10830)
  - [`78d34ee8c011`](https://github.com/openshift/velero/commit/78d34ee8c0114a233b99247ea3825cc68dd6c652) fix: defer VGS cleanup until backup finalization (#10612)
  - [`007e5a444581`](https://github.com/openshift/velero/commit/007e5a44458142626ecbaa1711c7b0badd00bffb) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10868)
  - [`5a029f42a568`](https://github.com/openshift/velero/commit/5a029f42a5686d27349a95c097c8e5b2e7803b35) Merge branch 'release-1.18' into backport-10612-to-release-1.18
  - [`953138c27099`](https://github.com/openshift/velero/commit/953138c270995b090f1c2265a1ddc683895ec39a) Merge pull request #10793 from shubham-pampattiwar/backport-10612-to-release-1.18
  - [`0597b8b8965a`](https://github.com/openshift/velero/commit/0597b8b8965aba8c2d91dfbf34507c9016250bb1) [release-1.18] Fix Trivy CVEs in Velero and bundled Restic (#10903)
  - [`dd4c1e10ccb9`](https://github.com/openshift/velero/commit/dd4c1e10ccb97edf7f86b335e0e4c442807259eb) changelog for 1.18.5
  - [`54e8218e0bef`](https://github.com/openshift/velero/commit/54e8218e0bef9cc8795e848689a4c6468b8264a0) Merge pull request #10909 from Lyndon-Li/release-1.18
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`c89156120300`](https://github.com/openshift/velero/commit/c8915612030074f106efab35b3c327584281ee95) merge upstream/v1.18.5 into oadp-1.6
  - [`8460665b861d`](https://github.com/openshift/velero/commit/8460665b861d0901898e20a85a1df93e42849f28) skip subresource in resource discovery (#6688)
  - [`33993c41f8b3`](https://github.com/openshift/velero/commit/33993c41f8b3545643f291c6d241000c476918cd) fix issue 6753
  - [`414cf302e116`](https://github.com/openshift/velero/commit/414cf302e116dec509d4b92dded8e96a96e2b583) Update restore controller logic for restore deletion (#6761)
  - [`45dfadeaa7f1`](https://github.com/openshift/velero/commit/45dfadeaa7f177c5faa511cdb1edaa402c8a22ba) Fix #6752: add namespace exclude check.
  - [`e2cf99df327d`](https://github.com/openshift/velero/commit/e2cf99df327d5958db84bf0ecea158356109248d) add csi snapshot data movement doc
  - [`e2d9c920b1ef`](https://github.com/openshift/velero/commit/e2d9c920b1efa861e0abcbfbe6729674b831088c) Modify changelogs for v1.12
  - [`a6165be46b84`](https://github.com/openshift/velero/commit/a6165be46b84ec09d7cfee826619b66f9a766a3a) issue 6786:always delete VSC regardless of the deletion policy
  - [`d3f8e2085d74`](https://github.com/openshift/velero/commit/d3f8e2085d74dbd0bd077dc13fe31bf28f47857a) issue: move plugin depdending podvolume functions to util pkg
  - [`1c767b1d424b`](https://github.com/openshift/velero/commit/1c767b1d424b1e8d0bfdc4b07a6d44371b4a9aef) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`a2f5a230b7a7`](https://github.com/openshift/velero/commit/a2f5a230b7a737930a54d11d0677e8a802406850) changelog
  - [`b4dc23c6c311`](https://github.com/openshift/velero/commit/b4dc23c6c311bb3aee17bfeae1b986c19733970f) Add support for block volumes (#6680) (#6897)
  - [`2c15108d6131`](https://github.com/openshift/velero/commit/2c15108d613122c70d43b6a371b66ea4c8d9df1d) Replace the base image with paketobuildpacks image
  - [`c4d5ffeb3e7d`](https://github.com/openshift/velero/commit/c4d5ffeb3e7d0427518fdd5eaaaca70e2ed06524) issue 6734: spread backup pod evenly
  - [`c59ce746b76a`](https://github.com/openshift/velero/commit/c59ce746b76ae32364c229b6b7486a20d27c9b36) Add doc links for new features to release note
  - [`65ee0bfe6b36`](https://github.com/openshift/velero/commit/65ee0bfe6b368f6a5e72d4167ddbb42d1258f535) fix issue 6647
  - [`a8b5c98dac08`](https://github.com/openshift/velero/commit/a8b5c98dac086e59ca6f313a7abc5eeea90fa117) Perf improvements for existing resource restore
  - [`0626ba92ab3c`](https://github.com/openshift/velero/commit/0626ba92ab3c8f54de7df1b5bb8992f9fa9e62c3) issue #6807: Retry failed create when using generateName
  - [`8ec76a12ef0a`](https://github.com/openshift/velero/commit/8ec76a12ef0a0a6ca809c5642f094f433e41cd95) Import auth provider plugins
  - [`2abc913430c0`](https://github.com/openshift/velero/commit/2abc913430c01abcde0dda7c84829c9984d55ce2) Add v1.12.1 changelog
  - [`11b5860cbc2a`](https://github.com/openshift/velero/commit/11b5860cbc2a49b3a0bfd13e7fddcbc1ecc5eeb2) Make Windows build skip BlockMode code.
  - [`439e8a762749`](https://github.com/openshift/velero/commit/439e8a76274953c19abce95ee3c2631cfbebd235) udmrepo use region specified in BSL when s3URL is empty
  - [`cc3029e57695`](https://github.com/openshift/velero/commit/cc3029e5769521e01247b05652d5a485789d4458) Change v1.12.1 changelog
  - [`ca65837a2b1b`](https://github.com/openshift/velero/commit/ca65837a2b1b3d264340b300b7d1a1d48b883be9) Dockerfile.ubi/travis local files
  - [`41c6f5bb589c`](https://github.com/openshift/velero/commit/41c6f5bb589ca523812e408d4e10544cd182dceb) Add BZ + Publish automation to repo (#82)
  - [`15b2d2c68d20`](https://github.com/openshift/velero/commit/15b2d2c68d205dc53f0c5ac229206c399c55e8c3) remove dependabot config from fork
  - [`71910c24d95f`](https://github.com/openshift/velero/commit/71910c24d95f11c62e0bcf029df003b80e746709) Create Makefile.prow
  - [`89b61d266c5f`](https://github.com/openshift/velero/commit/89b61d266c5fa746d7e46e52260a7b9f9e878732) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`69d81cee142e`](https://github.com/openshift/velero/commit/69d81cee142ec2224431af0cd88ab362ef439f47) build velero-helper binary for datamover pod
  - [`f8a8be6b3e9e`](https://github.com/openshift/velero/commit/f8a8be6b3e9eaa15d7aebffc858e64af85a0e7d7) restore: Use warning when Create IsAlreadyExist and Get error
  - [`dc6ad1c4644c`](https://github.com/openshift/velero/commit/dc6ad1c4644c776548ed6347e75fa06635538924) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`65425e54ffb2`](https://github.com/openshift/velero/commit/65425e54ffb2038141fd700fdcefc4e945396755) use ubi9-latest to build
  - [`154aaf821b90`](https://github.com/openshift/velero/commit/154aaf821b903a375fac436dd4e454f24e3cbfe8) OADP-4225: add tzdata to Dockerfile.ubi
  - [`cad79851d063`](https://github.com/openshift/velero/commit/cad79851d063686b721b1fdcb7ea41f173445459) fix: CI (#316)
  - [`e27dc4ea6526`](https://github.com/openshift/velero/commit/e27dc4ea652652fbf37533659874de012b47ea00) fix: ARM images (#332)
  - [`6a05b9009e6d`](https://github.com/openshift/velero/commit/6a05b9009e6da386efaf6cd8ba92d0365397b09c) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`e4121180ff60`](https://github.com/openshift/velero/commit/e4121180ff6083ac49b8526072a2c2b264e2197a) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4491c60f6a3f`](https://github.com/openshift/velero/commit/4491c60f6a3fe71411bd2fb1c02cf4b739b93bb4) Downstream only: Rework of Makefile and incusion of lint
  - [`8ae184c4d794`](https://github.com/openshift/velero/commit/8ae184c4d79434e402318af738f4db5d3e15f9a2) Downstream only - fix lint error in downtream change (#343)
  - [`10a2922fe3cc`](https://github.com/openshift/velero/commit/10a2922fe3cca4db85796a6bcb0018f87fc91c95) run oadp-operator e2e test from the velero repo (#353)
  - [`867392b28a2e`](https://github.com/openshift/velero/commit/867392b28a2eb2b8305fce94bf9a9652d5c83aa2) DS Owners
  - [`0ea48d8f4441`](https://github.com/openshift/velero/commit/0ea48d8f444112467b489fef7177ac2ea4b8de72) updated controller-gen version
  - [`8cd0cb5ada76`](https://github.com/openshift/velero/commit/8cd0cb5ada765a12d1c1f59ae5a1e5ec4be59c01) Include velero-restore-helper binary in velero image (#374)
  - [`e5d60376112b`](https://github.com/openshift/velero/commit/e5d60376112b8b39bc62362bcb613343ff7b1db6) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`22b7fac83904`](https://github.com/openshift/velero/commit/22b7fac83904cfb814aa49ed89752272142c8604) UPSTREAM: <drop>: Updating go modules
  - [`f92102c4f185`](https://github.com/openshift/velero/commit/f92102c4f185660cefadc46899009b1b72ee50ab) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`398bb66610e6`](https://github.com/openshift/velero/commit/398bb66610e6a21b86633b4447bde549be149ed3) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`176e6e8780d4`](https://github.com/openshift/velero/commit/176e6e8780d4389bda774de59d428981d701c68c) UPSTREAM: <drop>: Updating go modules
  - [`52c8be8b0c6e`](https://github.com/openshift/velero/commit/52c8be8b0c6ec822cf1a2dafcd96e2dea0eb42a6) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`15908b848255`](https://github.com/openshift/velero/commit/15908b848255539b3b0ef643f5a0125371c68330) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ee7d74e5892c`](https://github.com/openshift/velero/commit/ee7d74e5892caf34e1b2eeca69a06e956f9d016f) add konflux.Dockerfile to oadp-1.6
  - [`eaf8364d3592`](https://github.com/openshift/velero/commit/eaf8364d3592f90f33318cc5be4eab97c39a22ce) update velero version to 1.18.0
  - [`8263fbbfd8f7`](https://github.com/openshift/velero/commit/8263fbbfd8f72f84a56b012c0d94aead6c63f9d9) UPSTREAM: <drop>: Updating go modules
  - [`20084d693369`](https://github.com/openshift/velero/commit/20084d6933693fb098d75fb17deb6632fa58dee2) UPSTREAM: <drop>: Updating go modules
  - [`7087e16cbaff`](https://github.com/openshift/velero/commit/7087e16cbaff3f74ab979aa2d90200f8d509d3e7) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`421b60c457d8`](https://github.com/openshift/velero/commit/421b60c457d8c47cdca9e61f34057be5487c0fb5) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`6cc5a01959e2`](https://github.com/openshift/velero/commit/6cc5a01959e27f41cb2b076e3723523cc5482b23) UPSTREAM: <drop>: Updating go modules
  - [`44f1ee25fe4d`](https://github.com/openshift/velero/commit/44f1ee25fe4d8fd4a9e977c76a5607c43a6f4135) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`aec2f44a3f66`](https://github.com/openshift/velero/commit/aec2f44a3f6678972153e3b2ec1cb864c607a7a5) UPSTREAM: <drop>: Updating go modules
  - [`9e82bc312a7a`](https://github.com/openshift/velero/commit/9e82bc312a7aaf116807da31f52a5aaeba5f6901) Fix CSI snapshot rate limiter context deadline errors
  - [`984bbb58f6e6`](https://github.com/openshift/velero/commit/984bbb58f6e626559127d3e26e9cd8aac0cc4f2a) Fix backup performance regression with includedNamespaces ["*"]
  - [`6a052324b783`](https://github.com/openshift/velero/commit/6a052324b78342483aa26b32ec3b93a981143beb) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`c0f6f11f8d77`](https://github.com/openshift/velero/commit/c0f6f11f8d777334e3950d1813b2b5173881ffac) UPSTREAM: <drop>: Updating go modules
  - [`234cd4440036`](https://github.com/openshift/velero/commit/234cd4440036af20b0f8fee03e650be189c8ef0f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`18251c8e260c`](https://github.com/openshift/velero/commit/18251c8e260cdb84cedcc32b29c56437e95c1bec) Fail fast when golangci-lint version extraction returns empty
  - [`575c390cd6f7`](https://github.com/openshift/velero/commit/575c390cd6f78570b617081ab081887b311b9402) Add joeavaikath to OWNERS
  - [`776cb4e7dc29`](https://github.com/openshift/velero/commit/776cb4e7dc293640388b6ad4bf73537d4b764fb6) UPSTREAM: <drop>: Updating go modules
  - [`9d6b0bcf1b89`](https://github.com/openshift/velero/commit/9d6b0bcf1b897211eafec453c1d8e2d6ca6aa1f7) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`2a9298ac6b4f`](https://github.com/openshift/velero/commit/2a9298ac6b4fe59bdd79445e87a23c882ff2a458) Remove inactive users from OWNERS
  - [`e8580a5217d2`](https://github.com/openshift/velero/commit/e8580a5217d22a3fe41f5a882ed83bf7f5da0951) UPSTREAM: <drop>: Updating go modules
  - [`fdd5fbc2d878`](https://github.com/openshift/velero/commit/fdd5fbc2d878d85dfe308cf14a39ae0b4dafef12) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`934429be6e15`](https://github.com/openshift/velero/commit/934429be6e1543342d1977085fe22d269af313fc) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`7913aa2db932`](https://github.com/openshift/velero/commit/7913aa2db93262525830320164361893d7ec7843) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`f90475e7a594`](https://github.com/openshift/velero/commit/f90475e7a5940922093fbcd0277d17730da6ca29) Add PrasadJoshi12 as approver and reviewer
  - [`220643ae039d`](https://github.com/openshift/velero/commit/220643ae039d0d4f2798588db0eff9d35af827bf) UPSTREAM: <drop>: Updating go modules
  - [`7ee1e0fe0611`](https://github.com/openshift/velero/commit/7ee1e0fe061105aa6bef9cd39e18a12d19e69a78) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`1a6e757813bc`](https://github.com/openshift/velero/commit/1a6e757813bcc860f25df70f9ded5c6a7fb31290) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`f41378913db9`](https://github.com/openshift/velero/commit/f41378913db98708540dc9ad44ecc27e1a939990) Fix 1 CVEs
  - [`599bd6287a0c`](https://github.com/openshift/velero/commit/599bd6287a0c0e6c926db298e37efa3b9a7824dd) UPSTREAM: <drop>: Updating go modules
  - [`f5dd0c5eedbd`](https://github.com/openshift/velero/commit/f5dd0c5eedbd64531e64ec78d889bcb743a896f4) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`78b924ecd0fe`](https://github.com/openshift/velero/commit/78b924ecd0fefb1130456c889c36c14d8f55c4cd) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`5dd46d35be98`](https://github.com/openshift/velero/commit/5dd46d35be983bbf90c501833e040d5804278f66) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`7982be45c184`](https://github.com/openshift/velero/commit/7982be45c184e6dc938e7b7ef076134172d0b421) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`d8a1bb03f9d9`](https://github.com/openshift/velero/commit/d8a1bb03f9d914cb636e5578ff7cf689d689938b) fix: defer VGS cleanup until backup finalization (#10612)
  - [`2befd2145b1d`](https://github.com/openshift/velero/commit/2befd2145b1dacc132ab58bba6e7daa4f7dd7d15) UPSTREAM: <drop>: Updating go modules
  - [`3767038ab614`](https://github.com/openshift/velero/commit/3767038ab61496c46814272e4447a1f575664a93) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`b2733b90faaa`](https://github.com/openshift/velero/commit/b2733b90faaa60546c28bf85eda0ef635c7076f2) Add akarol to OWNERS
  - [`873c1625cfa5`](https://github.com/openshift/velero/commit/873c1625cfa541f9c00baf0893643149bb9cc5ea) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`92b575c9d5d8`](https://github.com/openshift/velero/commit/92b575c9d5d871f6875b5f74b3e029d8eab8de5e) dnf install/reinstall on one line
  - [`19bc153ef180`](https://github.com/openshift/velero/commit/19bc153ef1809675ded1cd91dc800da02097b9bf) UPSTREAM: <drop>: Updating go modules
  - [`ee3fb0d64796`](https://github.com/openshift/velero/commit/ee3fb0d64796a50cfa2d4b188ce141c900d163c6) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`91c3043af28b`](https://github.com/openshift/velero/commit/91c3043af28bdcf3b45d65a43aa11187b5e6d1a0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`2d20c595f054`](https://github.com/openshift/velero/commit/2d20c595f054737bd401510c529f904800b1550d) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`172c77df2f72`](https://github.com/openshift/velero/commit/172c77df2f72f1e39ad9b1c36c2f209a5839e608) UPSTREAM: <drop>: Updating go modules
  - [`73b13c16347c`](https://github.com/openshift/velero/commit/73b13c16347c63be6212485148f7478756e8447a) Merge pull request #623 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3524a59dfccf`](https://github.com/openshift/velero/commit/3524a59dfccfd608d84a627246f94498a1387038) fix(deps): Fix 1 CVEs
  - [`3c04b105b6cb`](https://github.com/openshift/velero/commit/3c04b105b6cbe275f7326325df8cd772a10961ee) Merge pull request #626 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20261222-1
  - [`ce888b59740f`](https://github.com/openshift/velero/commit/ce888b59740f3caf6fe1810e5b9fc869ae9ef92a) UPSTREAM: <drop>: Updating go modules
  - [`4f08067a12cb`](https://github.com/openshift/velero/commit/4f08067a12cb33b1a45c58d9bc83511d759c0590) UPSTREAM: <drop>: update restic @ fcb3cad26 (branch oadp-1.6)
  - [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a4819724677abad59176ff2bfba65be655) Merge pull request #627 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `7bdf64a48197`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`1627530ab1ca`](https://github.com/openshift/velero/commit/1627530ab1caa9e64699bd6aab5cea44e3d80cbb) Bump Golang to 1.26.10 and golang.org/x/net to v0.61.0
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`b46d9b3cbba4`](https://github.com/openshift/velero/commit/b46d9b3cbba43b74fe66363008a5832b5a04f81e) Merge pull request #10682 from carole-lavillonniere/fix-cves-1.18-go-xnet
  - [`377ed0a63331`](https://github.com/openshift/velero/commit/377ed0a63331e14e49bc86fea8885fb5bcb8437d) Bump paketobuildpacks/run-jammy-tiny to 0.2.190
  - [`a3f850045fb0`](https://github.com/openshift/velero/commit/a3f850045fb0261c4a9416d10ebeebf70addb5aa) Merge pull request #10690 from kaovilai/bump-jammy-tiny-1.18
  - [`f977ec9d34f5`](https://github.com/openshift/velero/commit/f977ec9d34f586a88af583a3b04ae0a42a6c1296) ignore incomplete PVB for backup sync
  - [`b4d856ae7188`](https://github.com/openshift/velero/commit/b4d856ae7188d893af023fd3105d1a13a3ee0b0f) Merge pull request #10772 from Lyndon-Li/release-1.18
  - [`b8fedad41d84`](https://github.com/openshift/velero/commit/b8fedad41d8470f3cc7f7dd6462600547cfbceea) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10790)
  - [`b7b991283262`](https://github.com/openshift/velero/commit/b7b991283262d209115cc613d7e7c2e7d7b1b0b1) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10802)
  - [`d9b317189ab8`](https://github.com/openshift/velero/commit/d9b317189ab8c5dc9ba157d1cbfca2c6b5173016) [release-1.18] Skip upstream-only workflows on forks (cherry-pick #10001) (#10426)
  - [`39d4a7018afa`](https://github.com/openshift/velero/commit/39d4a7018afa4e6e2da3599f6478409adce749a4) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601) (#10792)
  - [`bf1194bb1461`](https://github.com/openshift/velero/commit/bf1194bb1461146a19a85dd59775ce81fd3524e0) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10830)
  - [`78d34ee8c011`](https://github.com/openshift/velero/commit/78d34ee8c0114a233b99247ea3825cc68dd6c652) fix: defer VGS cleanup until backup finalization (#10612)
  - [`007e5a444581`](https://github.com/openshift/velero/commit/007e5a44458142626ecbaa1711c7b0badd00bffb) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10868)
  - [`5a029f42a568`](https://github.com/openshift/velero/commit/5a029f42a5686d27349a95c097c8e5b2e7803b35) Merge branch 'release-1.18' into backport-10612-to-release-1.18
  - [`953138c27099`](https://github.com/openshift/velero/commit/953138c270995b090f1c2265a1ddc683895ec39a) Merge pull request #10793 from shubham-pampattiwar/backport-10612-to-release-1.18
  - [`0597b8b8965a`](https://github.com/openshift/velero/commit/0597b8b8965aba8c2d91dfbf34507c9016250bb1) [release-1.18] Fix Trivy CVEs in Velero and bundled Restic (#10903)
  - [`dd4c1e10ccb9`](https://github.com/openshift/velero/commit/dd4c1e10ccb97edf7f86b335e0e4c442807259eb) changelog for 1.18.5
  - [`54e8218e0bef`](https://github.com/openshift/velero/commit/54e8218e0bef9cc8795e848689a4c6468b8264a0) Merge pull request #10909 from Lyndon-Li/release-1.18
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`c89156120300`](https://github.com/openshift/velero/commit/c8915612030074f106efab35b3c327584281ee95) merge upstream/v1.18.5 into oadp-1.6
  - [`8460665b861d`](https://github.com/openshift/velero/commit/8460665b861d0901898e20a85a1df93e42849f28) skip subresource in resource discovery (#6688)
  - [`33993c41f8b3`](https://github.com/openshift/velero/commit/33993c41f8b3545643f291c6d241000c476918cd) fix issue 6753
  - [`414cf302e116`](https://github.com/openshift/velero/commit/414cf302e116dec509d4b92dded8e96a96e2b583) Update restore controller logic for restore deletion (#6761)
  - [`45dfadeaa7f1`](https://github.com/openshift/velero/commit/45dfadeaa7f177c5faa511cdb1edaa402c8a22ba) Fix #6752: add namespace exclude check.
  - [`e2cf99df327d`](https://github.com/openshift/velero/commit/e2cf99df327d5958db84bf0ecea158356109248d) add csi snapshot data movement doc
  - [`e2d9c920b1ef`](https://github.com/openshift/velero/commit/e2d9c920b1efa861e0abcbfbe6729674b831088c) Modify changelogs for v1.12
  - [`a6165be46b84`](https://github.com/openshift/velero/commit/a6165be46b84ec09d7cfee826619b66f9a766a3a) issue 6786:always delete VSC regardless of the deletion policy
  - [`d3f8e2085d74`](https://github.com/openshift/velero/commit/d3f8e2085d74dbd0bd077dc13fe31bf28f47857a) issue: move plugin depdending podvolume functions to util pkg
  - [`1c767b1d424b`](https://github.com/openshift/velero/commit/1c767b1d424b1e8d0bfdc4b07a6d44371b4a9aef) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`a2f5a230b7a7`](https://github.com/openshift/velero/commit/a2f5a230b7a737930a54d11d0677e8a802406850) changelog
  - [`b4dc23c6c311`](https://github.com/openshift/velero/commit/b4dc23c6c311bb3aee17bfeae1b986c19733970f) Add support for block volumes (#6680) (#6897)
  - [`2c15108d6131`](https://github.com/openshift/velero/commit/2c15108d613122c70d43b6a371b66ea4c8d9df1d) Replace the base image with paketobuildpacks image
  - [`c4d5ffeb3e7d`](https://github.com/openshift/velero/commit/c4d5ffeb3e7d0427518fdd5eaaaca70e2ed06524) issue 6734: spread backup pod evenly
  - [`c59ce746b76a`](https://github.com/openshift/velero/commit/c59ce746b76ae32364c229b6b7486a20d27c9b36) Add doc links for new features to release note
  - [`65ee0bfe6b36`](https://github.com/openshift/velero/commit/65ee0bfe6b368f6a5e72d4167ddbb42d1258f535) fix issue 6647
  - [`a8b5c98dac08`](https://github.com/openshift/velero/commit/a8b5c98dac086e59ca6f313a7abc5eeea90fa117) Perf improvements for existing resource restore
  - [`0626ba92ab3c`](https://github.com/openshift/velero/commit/0626ba92ab3c8f54de7df1b5bb8992f9fa9e62c3) issue #6807: Retry failed create when using generateName
  - [`8ec76a12ef0a`](https://github.com/openshift/velero/commit/8ec76a12ef0a0a6ca809c5642f094f433e41cd95) Import auth provider plugins
  - [`2abc913430c0`](https://github.com/openshift/velero/commit/2abc913430c01abcde0dda7c84829c9984d55ce2) Add v1.12.1 changelog
  - [`11b5860cbc2a`](https://github.com/openshift/velero/commit/11b5860cbc2a49b3a0bfd13e7fddcbc1ecc5eeb2) Make Windows build skip BlockMode code.
  - [`439e8a762749`](https://github.com/openshift/velero/commit/439e8a76274953c19abce95ee3c2631cfbebd235) udmrepo use region specified in BSL when s3URL is empty
  - [`cc3029e57695`](https://github.com/openshift/velero/commit/cc3029e5769521e01247b05652d5a485789d4458) Change v1.12.1 changelog
  - [`ca65837a2b1b`](https://github.com/openshift/velero/commit/ca65837a2b1b3d264340b300b7d1a1d48b883be9) Dockerfile.ubi/travis local files
  - [`41c6f5bb589c`](https://github.com/openshift/velero/commit/41c6f5bb589ca523812e408d4e10544cd182dceb) Add BZ + Publish automation to repo (#82)
  - [`15b2d2c68d20`](https://github.com/openshift/velero/commit/15b2d2c68d205dc53f0c5ac229206c399c55e8c3) remove dependabot config from fork
  - [`71910c24d95f`](https://github.com/openshift/velero/commit/71910c24d95f11c62e0bcf029df003b80e746709) Create Makefile.prow
  - [`89b61d266c5f`](https://github.com/openshift/velero/commit/89b61d266c5fa746d7e46e52260a7b9f9e878732) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`69d81cee142e`](https://github.com/openshift/velero/commit/69d81cee142ec2224431af0cd88ab362ef439f47) build velero-helper binary for datamover pod
  - [`f8a8be6b3e9e`](https://github.com/openshift/velero/commit/f8a8be6b3e9eaa15d7aebffc858e64af85a0e7d7) restore: Use warning when Create IsAlreadyExist and Get error
  - [`dc6ad1c4644c`](https://github.com/openshift/velero/commit/dc6ad1c4644c776548ed6347e75fa06635538924) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`65425e54ffb2`](https://github.com/openshift/velero/commit/65425e54ffb2038141fd700fdcefc4e945396755) use ubi9-latest to build
  - [`154aaf821b90`](https://github.com/openshift/velero/commit/154aaf821b903a375fac436dd4e454f24e3cbfe8) OADP-4225: add tzdata to Dockerfile.ubi
  - [`cad79851d063`](https://github.com/openshift/velero/commit/cad79851d063686b721b1fdcb7ea41f173445459) fix: CI (#316)
  - [`e27dc4ea6526`](https://github.com/openshift/velero/commit/e27dc4ea652652fbf37533659874de012b47ea00) fix: ARM images (#332)
  - [`6a05b9009e6d`](https://github.com/openshift/velero/commit/6a05b9009e6da386efaf6cd8ba92d0365397b09c) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`e4121180ff60`](https://github.com/openshift/velero/commit/e4121180ff6083ac49b8526072a2c2b264e2197a) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4491c60f6a3f`](https://github.com/openshift/velero/commit/4491c60f6a3fe71411bd2fb1c02cf4b739b93bb4) Downstream only: Rework of Makefile and incusion of lint
  - [`8ae184c4d794`](https://github.com/openshift/velero/commit/8ae184c4d79434e402318af738f4db5d3e15f9a2) Downstream only - fix lint error in downtream change (#343)
  - [`10a2922fe3cc`](https://github.com/openshift/velero/commit/10a2922fe3cca4db85796a6bcb0018f87fc91c95) run oadp-operator e2e test from the velero repo (#353)
  - [`867392b28a2e`](https://github.com/openshift/velero/commit/867392b28a2eb2b8305fce94bf9a9652d5c83aa2) DS Owners
  - [`0ea48d8f4441`](https://github.com/openshift/velero/commit/0ea48d8f444112467b489fef7177ac2ea4b8de72) updated controller-gen version
  - [`8cd0cb5ada76`](https://github.com/openshift/velero/commit/8cd0cb5ada765a12d1c1f59ae5a1e5ec4be59c01) Include velero-restore-helper binary in velero image (#374)
  - [`e5d60376112b`](https://github.com/openshift/velero/commit/e5d60376112b8b39bc62362bcb613343ff7b1db6) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`22b7fac83904`](https://github.com/openshift/velero/commit/22b7fac83904cfb814aa49ed89752272142c8604) UPSTREAM: <drop>: Updating go modules
  - [`f92102c4f185`](https://github.com/openshift/velero/commit/f92102c4f185660cefadc46899009b1b72ee50ab) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`398bb66610e6`](https://github.com/openshift/velero/commit/398bb66610e6a21b86633b4447bde549be149ed3) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`176e6e8780d4`](https://github.com/openshift/velero/commit/176e6e8780d4389bda774de59d428981d701c68c) UPSTREAM: <drop>: Updating go modules
  - [`52c8be8b0c6e`](https://github.com/openshift/velero/commit/52c8be8b0c6ec822cf1a2dafcd96e2dea0eb42a6) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`15908b848255`](https://github.com/openshift/velero/commit/15908b848255539b3b0ef643f5a0125371c68330) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ee7d74e5892c`](https://github.com/openshift/velero/commit/ee7d74e5892caf34e1b2eeca69a06e956f9d016f) add konflux.Dockerfile to oadp-1.6
  - [`eaf8364d3592`](https://github.com/openshift/velero/commit/eaf8364d3592f90f33318cc5be4eab97c39a22ce) update velero version to 1.18.0
  - [`8263fbbfd8f7`](https://github.com/openshift/velero/commit/8263fbbfd8f72f84a56b012c0d94aead6c63f9d9) UPSTREAM: <drop>: Updating go modules
  - [`20084d693369`](https://github.com/openshift/velero/commit/20084d6933693fb098d75fb17deb6632fa58dee2) UPSTREAM: <drop>: Updating go modules
  - [`7087e16cbaff`](https://github.com/openshift/velero/commit/7087e16cbaff3f74ab979aa2d90200f8d509d3e7) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`421b60c457d8`](https://github.com/openshift/velero/commit/421b60c457d8c47cdca9e61f34057be5487c0fb5) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`6cc5a01959e2`](https://github.com/openshift/velero/commit/6cc5a01959e27f41cb2b076e3723523cc5482b23) UPSTREAM: <drop>: Updating go modules
  - [`44f1ee25fe4d`](https://github.com/openshift/velero/commit/44f1ee25fe4d8fd4a9e977c76a5607c43a6f4135) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`aec2f44a3f66`](https://github.com/openshift/velero/commit/aec2f44a3f6678972153e3b2ec1cb864c607a7a5) UPSTREAM: <drop>: Updating go modules
  - [`9e82bc312a7a`](https://github.com/openshift/velero/commit/9e82bc312a7aaf116807da31f52a5aaeba5f6901) Fix CSI snapshot rate limiter context deadline errors
  - [`984bbb58f6e6`](https://github.com/openshift/velero/commit/984bbb58f6e626559127d3e26e9cd8aac0cc4f2a) Fix backup performance regression with includedNamespaces ["*"]
  - [`6a052324b783`](https://github.com/openshift/velero/commit/6a052324b78342483aa26b32ec3b93a981143beb) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`c0f6f11f8d77`](https://github.com/openshift/velero/commit/c0f6f11f8d777334e3950d1813b2b5173881ffac) UPSTREAM: <drop>: Updating go modules
  - [`234cd4440036`](https://github.com/openshift/velero/commit/234cd4440036af20b0f8fee03e650be189c8ef0f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`18251c8e260c`](https://github.com/openshift/velero/commit/18251c8e260cdb84cedcc32b29c56437e95c1bec) Fail fast when golangci-lint version extraction returns empty
  - [`575c390cd6f7`](https://github.com/openshift/velero/commit/575c390cd6f78570b617081ab081887b311b9402) Add joeavaikath to OWNERS
  - [`776cb4e7dc29`](https://github.com/openshift/velero/commit/776cb4e7dc293640388b6ad4bf73537d4b764fb6) UPSTREAM: <drop>: Updating go modules
  - [`9d6b0bcf1b89`](https://github.com/openshift/velero/commit/9d6b0bcf1b897211eafec453c1d8e2d6ca6aa1f7) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`2a9298ac6b4f`](https://github.com/openshift/velero/commit/2a9298ac6b4fe59bdd79445e87a23c882ff2a458) Remove inactive users from OWNERS
  - [`e8580a5217d2`](https://github.com/openshift/velero/commit/e8580a5217d22a3fe41f5a882ed83bf7f5da0951) UPSTREAM: <drop>: Updating go modules
  - [`fdd5fbc2d878`](https://github.com/openshift/velero/commit/fdd5fbc2d878d85dfe308cf14a39ae0b4dafef12) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`934429be6e15`](https://github.com/openshift/velero/commit/934429be6e1543342d1977085fe22d269af313fc) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`7913aa2db932`](https://github.com/openshift/velero/commit/7913aa2db93262525830320164361893d7ec7843) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`f90475e7a594`](https://github.com/openshift/velero/commit/f90475e7a5940922093fbcd0277d17730da6ca29) Add PrasadJoshi12 as approver and reviewer
  - [`220643ae039d`](https://github.com/openshift/velero/commit/220643ae039d0d4f2798588db0eff9d35af827bf) UPSTREAM: <drop>: Updating go modules
  - [`7ee1e0fe0611`](https://github.com/openshift/velero/commit/7ee1e0fe061105aa6bef9cd39e18a12d19e69a78) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`1a6e757813bc`](https://github.com/openshift/velero/commit/1a6e757813bcc860f25df70f9ded5c6a7fb31290) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`f41378913db9`](https://github.com/openshift/velero/commit/f41378913db98708540dc9ad44ecc27e1a939990) Fix 1 CVEs
  - [`599bd6287a0c`](https://github.com/openshift/velero/commit/599bd6287a0c0e6c926db298e37efa3b9a7824dd) UPSTREAM: <drop>: Updating go modules
  - [`f5dd0c5eedbd`](https://github.com/openshift/velero/commit/f5dd0c5eedbd64531e64ec78d889bcb743a896f4) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`78b924ecd0fe`](https://github.com/openshift/velero/commit/78b924ecd0fefb1130456c889c36c14d8f55c4cd) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`5dd46d35be98`](https://github.com/openshift/velero/commit/5dd46d35be983bbf90c501833e040d5804278f66) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`7982be45c184`](https://github.com/openshift/velero/commit/7982be45c184e6dc938e7b7ef076134172d0b421) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`d8a1bb03f9d9`](https://github.com/openshift/velero/commit/d8a1bb03f9d914cb636e5578ff7cf689d689938b) fix: defer VGS cleanup until backup finalization (#10612)
  - [`2befd2145b1d`](https://github.com/openshift/velero/commit/2befd2145b1dacc132ab58bba6e7daa4f7dd7d15) UPSTREAM: <drop>: Updating go modules
  - [`3767038ab614`](https://github.com/openshift/velero/commit/3767038ab61496c46814272e4447a1f575664a93) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`b2733b90faaa`](https://github.com/openshift/velero/commit/b2733b90faaa60546c28bf85eda0ef635c7076f2) Add akarol to OWNERS
  - [`873c1625cfa5`](https://github.com/openshift/velero/commit/873c1625cfa541f9c00baf0893643149bb9cc5ea) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`92b575c9d5d8`](https://github.com/openshift/velero/commit/92b575c9d5d871f6875b5f74b3e029d8eab8de5e) dnf install/reinstall on one line
  - [`19bc153ef180`](https://github.com/openshift/velero/commit/19bc153ef1809675ded1cd91dc800da02097b9bf) UPSTREAM: <drop>: Updating go modules
  - [`ee3fb0d64796`](https://github.com/openshift/velero/commit/ee3fb0d64796a50cfa2d4b188ce141c900d163c6) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`91c3043af28b`](https://github.com/openshift/velero/commit/91c3043af28bdcf3b45d65a43aa11187b5e6d1a0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`2d20c595f054`](https://github.com/openshift/velero/commit/2d20c595f054737bd401510c529f904800b1550d) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`172c77df2f72`](https://github.com/openshift/velero/commit/172c77df2f72f1e39ad9b1c36c2f209a5839e608) UPSTREAM: <drop>: Updating go modules
  - [`73b13c16347c`](https://github.com/openshift/velero/commit/73b13c16347c63be6212485148f7478756e8447a) Merge pull request #623 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3524a59dfccf`](https://github.com/openshift/velero/commit/3524a59dfccfd608d84a627246f94498a1387038) fix(deps): Fix 1 CVEs
  - [`3c04b105b6cb`](https://github.com/openshift/velero/commit/3c04b105b6cbe275f7326325df8cd772a10961ee) Merge pull request #626 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20261222-1
  - [`ce888b59740f`](https://github.com/openshift/velero/commit/ce888b59740f3caf6fe1810e5b9fc869ae9ef92a) UPSTREAM: <drop>: Updating go modules
  - [`4f08067a12cb`](https://github.com/openshift/velero/commit/4f08067a12cb33b1a45c58d9bc83511d759c0590) UPSTREAM: <drop>: update restic @ fcb3cad26 (branch oadp-1.6)
  - [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a4819724677abad59176ff2bfba65be655) Merge pull request #627 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/restic](https://github.com/openshift/restic/tree/oadp-1.6): `616512f2dee8` → `fcb3cad26d5d`
  - [`31e761b3436d`](https://github.com/openshift/restic/commit/31e761b3436d1627e607df3d46dace9e9bd15382) ci: disable upstream tests workflow
  - [`e808d4d5a3b2`](https://github.com/openshift/restic/commit/e808d4d5a3b2033a4163cf7b9b97717fc61c0c2a) Merge pull request #76 from kaovilai/ci/disable-tests-workflow-oadp-1.6
  - [`d8ed74e5fbb5`](https://github.com/openshift/restic/commit/d8ed74e5fbb5320a4e4c6a351e03677269d87e4c) Fix 3 CVEs
  - [`30ea6052087d`](https://github.com/openshift/restic/commit/30ea6052087d2915cc61d6a8622941f063d3768e) Merge pull request #83 from oadp-rebasebot/cve-fix/restic/oadp-1.6/20261210-1
  - [`9a6cff94549f`](https://github.com/openshift/restic/commit/9a6cff94549f17ed031b143b427c82a851df511a) Fix 1 CVEs
  - [`ad8af5afc382`](https://github.com/openshift/restic/commit/ad8af5afc382decd513825d613fdbf871a30a5fb) Merge pull request #84 from oadp-rebasebot/cve-fix/restic/oadp-1.6/20261211-1
  - [`a4104553b7f8`](https://github.com/openshift/restic/commit/a4104553b7f800adbf87a50a715143dae94ac48f) fix(deps): Fix 1 CVEs
  - [`fcb3cad26d5d`](https://github.com/openshift/restic/commit/fcb3cad26d5d2c7aa51a4f5b9847f9a7d9e41170) Merge pull request #88 from oadp-rebasebot/cve-fix/restic/oadp-1.6/20261222-1
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `47fc4a34751a` → `3617826146f6`
  - [`c698479f7fda`](https://github.com/migtools/kopia/commit/c698479f7fdaedcd0f884769bf1193e83bf1591d) ci: disable quay binaries push workflow
  - [`f83e62070a5d`](https://github.com/migtools/kopia/commit/f83e62070a5dc7db7b75aa0f571f29bf369012dc) Merge pull request #62 from migtools/ci/disable-quay-push-1.6
  - [`870faaef8bc0`](https://github.com/migtools/kopia/commit/870faaef8bc059aeca12886e30c7b344a0a9b79e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9582f78fbeb0`](https://github.com/migtools/kopia/commit/9582f78fbeb0635925bad9b049a2c38e374cfc74) Merge pull request #69 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`0b8155cc4594`](https://github.com/migtools/kopia/commit/0b8155cc459453bebdc7c23783657c82204ee2f5) Fix 3 CVEs
  - [`3e62d15b4ad9`](https://github.com/migtools/kopia/commit/3e62d15b4ad99ff69dc013100344bb19a3e611be) Merge pull request #71 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261210-1
  - [`214a888b4d62`](https://github.com/migtools/kopia/commit/214a888b4d62d9e3f3235fe93532eb63fadaa334) Fix 1 CVEs
  - [`edc0f1c343b1`](https://github.com/migtools/kopia/commit/edc0f1c343b1238c4ac30c0df150d93195207780) Merge pull request #72 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261211-1
  - [`d3995c339ce3`](https://github.com/migtools/kopia/commit/d3995c339ce3114540b56859049ed4c778e512e6) fix(deps): Fix 1 CVEs
  - [`3617826146f6`](https://github.com/migtools/kopia/commit/3617826146f6e12d4312fdf54feaeb197e21a5c1) Merge pull request #79 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261222-1

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `2367e0fd45af` → `09316dd47195`
  - [`0e6423ac9e22`](https://github.com/migtools/oadp-non-admin/commit/0e6423ac9e226c05464393effded49843c82cb94) Validate NonAdminBackupStorageLocation credentials before syncing
  - [`7fb7d33e604d`](https://github.com/migtools/oadp-non-admin/commit/7fb7d33e604da60462e9994fb510dd0efba2eb2f) Address review: require static keys, effective spec, secret updates
  - [`23a99a5d18be`](https://github.com/migtools/oadp-non-admin/commit/23a99a5d18be24408448fa8fcc932596fc103aaa) Use vmware-tanzu velero module path on oadp-1.6
  - [`d30394306faa`](https://github.com/migtools/oadp-non-admin/commit/d30394306faabf67251a38bd560691498c2ce053) Merge pull request #408 from openshift-cherrypick-robot/cherry-pick-405-to-oadp-1.6
  - [`6b124dad3481`](https://github.com/migtools/oadp-non-admin/commit/6b124dad34814e93170eccaddef15c05ef02b503) UPSTREAM: <drop>: Updating go modules
  - [`c7956fabd3d3`](https://github.com/migtools/oadp-non-admin/commit/c7956fabd3d35d8663f2ed7059fa7b5109d55182) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`09316dd47195`](https://github.com/migtools/oadp-non-admin/commit/09316dd47195c42f748d09867f3c56db62319fb2) Merge pull request #412 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `2d9a5c464972` → `bd4b1972cc99`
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
  - [`40658b2e5120`](https://github.com/openshift/oadp-operator/commit/40658b2e51200441a1ff29b8288a27b4b96ded12) UPSTREAM: <drop>: Updating go modules
  - [`4be15207b8af`](https://github.com/openshift/oadp-operator/commit/4be15207b8af413b0e23b8b3c19ed02fddd14a26) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`b88665785446`](https://github.com/openshift/oadp-operator/commit/b88665785446b60a8eab69ccb49d4fd1329cc922) Merge pull request #2578 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`6497fc53524e`](https://github.com/openshift/oadp-operator/commit/6497fc53524ee3a0d6f37a342bb70ee2b18798c2) Only reconcile OADP CRs in the operator namespace
  - [`564712dd0244`](https://github.com/openshift/oadp-operator/commit/564712dd024444ca3e9eb3c0e30d7ededb5fd69c) Merge pull request #2582 from redhat-chai-bot/oadp-operator-cherrypick-2569-oadp-1.6
  - [`d05640bb6d9a`](https://github.com/openshift/oadp-operator/commit/d05640bb6d9ab2ceb26c9086fbe56150f59e4b9b) fix(deps): Fix 1 CVEs
  - [`09ca0b1471b9`](https://github.com/openshift/oadp-operator/commit/09ca0b1471b97ee21f31830fef188127d3aa86ad) UPSTREAM: <drop>: Updating go modules
  - [`aa526be3166a`](https://github.com/openshift/oadp-operator/commit/aa526be3166a975b90b12f535717a4730c82f5c7) Merge pull request #2585 from oadp-rebasebot/cve-fix/oadp-operator/oadp-1.6/20261222-1
  - [`bd4b1972cc99`](https://github.com/openshift/oadp-operator/commit/bd4b1972cc996de59606d1a4d01f316e4f158781) Merge pull request #2586 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `7bdf64a48197`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`1627530ab1ca`](https://github.com/openshift/velero/commit/1627530ab1caa9e64699bd6aab5cea44e3d80cbb) Bump Golang to 1.26.10 and golang.org/x/net to v0.61.0
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`b46d9b3cbba4`](https://github.com/openshift/velero/commit/b46d9b3cbba43b74fe66363008a5832b5a04f81e) Merge pull request #10682 from carole-lavillonniere/fix-cves-1.18-go-xnet
  - [`377ed0a63331`](https://github.com/openshift/velero/commit/377ed0a63331e14e49bc86fea8885fb5bcb8437d) Bump paketobuildpacks/run-jammy-tiny to 0.2.190
  - [`a3f850045fb0`](https://github.com/openshift/velero/commit/a3f850045fb0261c4a9416d10ebeebf70addb5aa) Merge pull request #10690 from kaovilai/bump-jammy-tiny-1.18
  - [`f977ec9d34f5`](https://github.com/openshift/velero/commit/f977ec9d34f586a88af583a3b04ae0a42a6c1296) ignore incomplete PVB for backup sync
  - [`b4d856ae7188`](https://github.com/openshift/velero/commit/b4d856ae7188d893af023fd3105d1a13a3ee0b0f) Merge pull request #10772 from Lyndon-Li/release-1.18
  - [`b8fedad41d84`](https://github.com/openshift/velero/commit/b8fedad41d8470f3cc7f7dd6462600547cfbceea) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10790)
  - [`b7b991283262`](https://github.com/openshift/velero/commit/b7b991283262d209115cc613d7e7c2e7d7b1b0b1) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10802)
  - [`d9b317189ab8`](https://github.com/openshift/velero/commit/d9b317189ab8c5dc9ba157d1cbfca2c6b5173016) [release-1.18] Skip upstream-only workflows on forks (cherry-pick #10001) (#10426)
  - [`39d4a7018afa`](https://github.com/openshift/velero/commit/39d4a7018afa4e6e2da3599f6478409adce749a4) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601) (#10792)
  - [`bf1194bb1461`](https://github.com/openshift/velero/commit/bf1194bb1461146a19a85dd59775ce81fd3524e0) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10830)
  - [`78d34ee8c011`](https://github.com/openshift/velero/commit/78d34ee8c0114a233b99247ea3825cc68dd6c652) fix: defer VGS cleanup until backup finalization (#10612)
  - [`007e5a444581`](https://github.com/openshift/velero/commit/007e5a44458142626ecbaa1711c7b0badd00bffb) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10868)
  - [`5a029f42a568`](https://github.com/openshift/velero/commit/5a029f42a5686d27349a95c097c8e5b2e7803b35) Merge branch 'release-1.18' into backport-10612-to-release-1.18
  - [`953138c27099`](https://github.com/openshift/velero/commit/953138c270995b090f1c2265a1ddc683895ec39a) Merge pull request #10793 from shubham-pampattiwar/backport-10612-to-release-1.18
  - [`0597b8b8965a`](https://github.com/openshift/velero/commit/0597b8b8965aba8c2d91dfbf34507c9016250bb1) [release-1.18] Fix Trivy CVEs in Velero and bundled Restic (#10903)
  - [`dd4c1e10ccb9`](https://github.com/openshift/velero/commit/dd4c1e10ccb97edf7f86b335e0e4c442807259eb) changelog for 1.18.5
  - [`54e8218e0bef`](https://github.com/openshift/velero/commit/54e8218e0bef9cc8795e848689a4c6468b8264a0) Merge pull request #10909 from Lyndon-Li/release-1.18
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`c89156120300`](https://github.com/openshift/velero/commit/c8915612030074f106efab35b3c327584281ee95) merge upstream/v1.18.5 into oadp-1.6
  - [`8460665b861d`](https://github.com/openshift/velero/commit/8460665b861d0901898e20a85a1df93e42849f28) skip subresource in resource discovery (#6688)
  - [`33993c41f8b3`](https://github.com/openshift/velero/commit/33993c41f8b3545643f291c6d241000c476918cd) fix issue 6753
  - [`414cf302e116`](https://github.com/openshift/velero/commit/414cf302e116dec509d4b92dded8e96a96e2b583) Update restore controller logic for restore deletion (#6761)
  - [`45dfadeaa7f1`](https://github.com/openshift/velero/commit/45dfadeaa7f177c5faa511cdb1edaa402c8a22ba) Fix #6752: add namespace exclude check.
  - [`e2cf99df327d`](https://github.com/openshift/velero/commit/e2cf99df327d5958db84bf0ecea158356109248d) add csi snapshot data movement doc
  - [`e2d9c920b1ef`](https://github.com/openshift/velero/commit/e2d9c920b1efa861e0abcbfbe6729674b831088c) Modify changelogs for v1.12
  - [`a6165be46b84`](https://github.com/openshift/velero/commit/a6165be46b84ec09d7cfee826619b66f9a766a3a) issue 6786:always delete VSC regardless of the deletion policy
  - [`d3f8e2085d74`](https://github.com/openshift/velero/commit/d3f8e2085d74dbd0bd077dc13fe31bf28f47857a) issue: move plugin depdending podvolume functions to util pkg
  - [`1c767b1d424b`](https://github.com/openshift/velero/commit/1c767b1d424b1e8d0bfdc4b07a6d44371b4a9aef) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`a2f5a230b7a7`](https://github.com/openshift/velero/commit/a2f5a230b7a737930a54d11d0677e8a802406850) changelog
  - [`b4dc23c6c311`](https://github.com/openshift/velero/commit/b4dc23c6c311bb3aee17bfeae1b986c19733970f) Add support for block volumes (#6680) (#6897)
  - [`2c15108d6131`](https://github.com/openshift/velero/commit/2c15108d613122c70d43b6a371b66ea4c8d9df1d) Replace the base image with paketobuildpacks image
  - [`c4d5ffeb3e7d`](https://github.com/openshift/velero/commit/c4d5ffeb3e7d0427518fdd5eaaaca70e2ed06524) issue 6734: spread backup pod evenly
  - [`c59ce746b76a`](https://github.com/openshift/velero/commit/c59ce746b76ae32364c229b6b7486a20d27c9b36) Add doc links for new features to release note
  - [`65ee0bfe6b36`](https://github.com/openshift/velero/commit/65ee0bfe6b368f6a5e72d4167ddbb42d1258f535) fix issue 6647
  - [`a8b5c98dac08`](https://github.com/openshift/velero/commit/a8b5c98dac086e59ca6f313a7abc5eeea90fa117) Perf improvements for existing resource restore
  - [`0626ba92ab3c`](https://github.com/openshift/velero/commit/0626ba92ab3c8f54de7df1b5bb8992f9fa9e62c3) issue #6807: Retry failed create when using generateName
  - [`8ec76a12ef0a`](https://github.com/openshift/velero/commit/8ec76a12ef0a0a6ca809c5642f094f433e41cd95) Import auth provider plugins
  - [`2abc913430c0`](https://github.com/openshift/velero/commit/2abc913430c01abcde0dda7c84829c9984d55ce2) Add v1.12.1 changelog
  - [`11b5860cbc2a`](https://github.com/openshift/velero/commit/11b5860cbc2a49b3a0bfd13e7fddcbc1ecc5eeb2) Make Windows build skip BlockMode code.
  - [`439e8a762749`](https://github.com/openshift/velero/commit/439e8a76274953c19abce95ee3c2631cfbebd235) udmrepo use region specified in BSL when s3URL is empty
  - [`cc3029e57695`](https://github.com/openshift/velero/commit/cc3029e5769521e01247b05652d5a485789d4458) Change v1.12.1 changelog
  - [`ca65837a2b1b`](https://github.com/openshift/velero/commit/ca65837a2b1b3d264340b300b7d1a1d48b883be9) Dockerfile.ubi/travis local files
  - [`41c6f5bb589c`](https://github.com/openshift/velero/commit/41c6f5bb589ca523812e408d4e10544cd182dceb) Add BZ + Publish automation to repo (#82)
  - [`15b2d2c68d20`](https://github.com/openshift/velero/commit/15b2d2c68d205dc53f0c5ac229206c399c55e8c3) remove dependabot config from fork
  - [`71910c24d95f`](https://github.com/openshift/velero/commit/71910c24d95f11c62e0bcf029df003b80e746709) Create Makefile.prow
  - [`89b61d266c5f`](https://github.com/openshift/velero/commit/89b61d266c5fa746d7e46e52260a7b9f9e878732) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`69d81cee142e`](https://github.com/openshift/velero/commit/69d81cee142ec2224431af0cd88ab362ef439f47) build velero-helper binary for datamover pod
  - [`f8a8be6b3e9e`](https://github.com/openshift/velero/commit/f8a8be6b3e9eaa15d7aebffc858e64af85a0e7d7) restore: Use warning when Create IsAlreadyExist and Get error
  - [`dc6ad1c4644c`](https://github.com/openshift/velero/commit/dc6ad1c4644c776548ed6347e75fa06635538924) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`65425e54ffb2`](https://github.com/openshift/velero/commit/65425e54ffb2038141fd700fdcefc4e945396755) use ubi9-latest to build
  - [`154aaf821b90`](https://github.com/openshift/velero/commit/154aaf821b903a375fac436dd4e454f24e3cbfe8) OADP-4225: add tzdata to Dockerfile.ubi
  - [`cad79851d063`](https://github.com/openshift/velero/commit/cad79851d063686b721b1fdcb7ea41f173445459) fix: CI (#316)
  - [`e27dc4ea6526`](https://github.com/openshift/velero/commit/e27dc4ea652652fbf37533659874de012b47ea00) fix: ARM images (#332)
  - [`6a05b9009e6d`](https://github.com/openshift/velero/commit/6a05b9009e6da386efaf6cd8ba92d0365397b09c) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`e4121180ff60`](https://github.com/openshift/velero/commit/e4121180ff6083ac49b8526072a2c2b264e2197a) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4491c60f6a3f`](https://github.com/openshift/velero/commit/4491c60f6a3fe71411bd2fb1c02cf4b739b93bb4) Downstream only: Rework of Makefile and incusion of lint
  - [`8ae184c4d794`](https://github.com/openshift/velero/commit/8ae184c4d79434e402318af738f4db5d3e15f9a2) Downstream only - fix lint error in downtream change (#343)
  - [`10a2922fe3cc`](https://github.com/openshift/velero/commit/10a2922fe3cca4db85796a6bcb0018f87fc91c95) run oadp-operator e2e test from the velero repo (#353)
  - [`867392b28a2e`](https://github.com/openshift/velero/commit/867392b28a2eb2b8305fce94bf9a9652d5c83aa2) DS Owners
  - [`0ea48d8f4441`](https://github.com/openshift/velero/commit/0ea48d8f444112467b489fef7177ac2ea4b8de72) updated controller-gen version
  - [`8cd0cb5ada76`](https://github.com/openshift/velero/commit/8cd0cb5ada765a12d1c1f59ae5a1e5ec4be59c01) Include velero-restore-helper binary in velero image (#374)
  - [`e5d60376112b`](https://github.com/openshift/velero/commit/e5d60376112b8b39bc62362bcb613343ff7b1db6) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`22b7fac83904`](https://github.com/openshift/velero/commit/22b7fac83904cfb814aa49ed89752272142c8604) UPSTREAM: <drop>: Updating go modules
  - [`f92102c4f185`](https://github.com/openshift/velero/commit/f92102c4f185660cefadc46899009b1b72ee50ab) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`398bb66610e6`](https://github.com/openshift/velero/commit/398bb66610e6a21b86633b4447bde549be149ed3) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`176e6e8780d4`](https://github.com/openshift/velero/commit/176e6e8780d4389bda774de59d428981d701c68c) UPSTREAM: <drop>: Updating go modules
  - [`52c8be8b0c6e`](https://github.com/openshift/velero/commit/52c8be8b0c6ec822cf1a2dafcd96e2dea0eb42a6) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`15908b848255`](https://github.com/openshift/velero/commit/15908b848255539b3b0ef643f5a0125371c68330) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ee7d74e5892c`](https://github.com/openshift/velero/commit/ee7d74e5892caf34e1b2eeca69a06e956f9d016f) add konflux.Dockerfile to oadp-1.6
  - [`eaf8364d3592`](https://github.com/openshift/velero/commit/eaf8364d3592f90f33318cc5be4eab97c39a22ce) update velero version to 1.18.0
  - [`8263fbbfd8f7`](https://github.com/openshift/velero/commit/8263fbbfd8f72f84a56b012c0d94aead6c63f9d9) UPSTREAM: <drop>: Updating go modules
  - [`20084d693369`](https://github.com/openshift/velero/commit/20084d6933693fb098d75fb17deb6632fa58dee2) UPSTREAM: <drop>: Updating go modules
  - [`7087e16cbaff`](https://github.com/openshift/velero/commit/7087e16cbaff3f74ab979aa2d90200f8d509d3e7) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`421b60c457d8`](https://github.com/openshift/velero/commit/421b60c457d8c47cdca9e61f34057be5487c0fb5) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`6cc5a01959e2`](https://github.com/openshift/velero/commit/6cc5a01959e27f41cb2b076e3723523cc5482b23) UPSTREAM: <drop>: Updating go modules
  - [`44f1ee25fe4d`](https://github.com/openshift/velero/commit/44f1ee25fe4d8fd4a9e977c76a5607c43a6f4135) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`aec2f44a3f66`](https://github.com/openshift/velero/commit/aec2f44a3f6678972153e3b2ec1cb864c607a7a5) UPSTREAM: <drop>: Updating go modules
  - [`9e82bc312a7a`](https://github.com/openshift/velero/commit/9e82bc312a7aaf116807da31f52a5aaeba5f6901) Fix CSI snapshot rate limiter context deadline errors
  - [`984bbb58f6e6`](https://github.com/openshift/velero/commit/984bbb58f6e626559127d3e26e9cd8aac0cc4f2a) Fix backup performance regression with includedNamespaces ["*"]
  - [`6a052324b783`](https://github.com/openshift/velero/commit/6a052324b78342483aa26b32ec3b93a981143beb) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`c0f6f11f8d77`](https://github.com/openshift/velero/commit/c0f6f11f8d777334e3950d1813b2b5173881ffac) UPSTREAM: <drop>: Updating go modules
  - [`234cd4440036`](https://github.com/openshift/velero/commit/234cd4440036af20b0f8fee03e650be189c8ef0f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`18251c8e260c`](https://github.com/openshift/velero/commit/18251c8e260cdb84cedcc32b29c56437e95c1bec) Fail fast when golangci-lint version extraction returns empty
  - [`575c390cd6f7`](https://github.com/openshift/velero/commit/575c390cd6f78570b617081ab081887b311b9402) Add joeavaikath to OWNERS
  - [`776cb4e7dc29`](https://github.com/openshift/velero/commit/776cb4e7dc293640388b6ad4bf73537d4b764fb6) UPSTREAM: <drop>: Updating go modules
  - [`9d6b0bcf1b89`](https://github.com/openshift/velero/commit/9d6b0bcf1b897211eafec453c1d8e2d6ca6aa1f7) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`2a9298ac6b4f`](https://github.com/openshift/velero/commit/2a9298ac6b4fe59bdd79445e87a23c882ff2a458) Remove inactive users from OWNERS
  - [`e8580a5217d2`](https://github.com/openshift/velero/commit/e8580a5217d22a3fe41f5a882ed83bf7f5da0951) UPSTREAM: <drop>: Updating go modules
  - [`fdd5fbc2d878`](https://github.com/openshift/velero/commit/fdd5fbc2d878d85dfe308cf14a39ae0b4dafef12) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`934429be6e15`](https://github.com/openshift/velero/commit/934429be6e1543342d1977085fe22d269af313fc) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`7913aa2db932`](https://github.com/openshift/velero/commit/7913aa2db93262525830320164361893d7ec7843) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`f90475e7a594`](https://github.com/openshift/velero/commit/f90475e7a5940922093fbcd0277d17730da6ca29) Add PrasadJoshi12 as approver and reviewer
  - [`220643ae039d`](https://github.com/openshift/velero/commit/220643ae039d0d4f2798588db0eff9d35af827bf) UPSTREAM: <drop>: Updating go modules
  - [`7ee1e0fe0611`](https://github.com/openshift/velero/commit/7ee1e0fe061105aa6bef9cd39e18a12d19e69a78) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`1a6e757813bc`](https://github.com/openshift/velero/commit/1a6e757813bcc860f25df70f9ded5c6a7fb31290) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`f41378913db9`](https://github.com/openshift/velero/commit/f41378913db98708540dc9ad44ecc27e1a939990) Fix 1 CVEs
  - [`599bd6287a0c`](https://github.com/openshift/velero/commit/599bd6287a0c0e6c926db298e37efa3b9a7824dd) UPSTREAM: <drop>: Updating go modules
  - [`f5dd0c5eedbd`](https://github.com/openshift/velero/commit/f5dd0c5eedbd64531e64ec78d889bcb743a896f4) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`78b924ecd0fe`](https://github.com/openshift/velero/commit/78b924ecd0fefb1130456c889c36c14d8f55c4cd) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`5dd46d35be98`](https://github.com/openshift/velero/commit/5dd46d35be983bbf90c501833e040d5804278f66) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`7982be45c184`](https://github.com/openshift/velero/commit/7982be45c184e6dc938e7b7ef076134172d0b421) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`d8a1bb03f9d9`](https://github.com/openshift/velero/commit/d8a1bb03f9d914cb636e5578ff7cf689d689938b) fix: defer VGS cleanup until backup finalization (#10612)
  - [`2befd2145b1d`](https://github.com/openshift/velero/commit/2befd2145b1dacc132ab58bba6e7daa4f7dd7d15) UPSTREAM: <drop>: Updating go modules
  - [`3767038ab614`](https://github.com/openshift/velero/commit/3767038ab61496c46814272e4447a1f575664a93) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`b2733b90faaa`](https://github.com/openshift/velero/commit/b2733b90faaa60546c28bf85eda0ef635c7076f2) Add akarol to OWNERS
  - [`873c1625cfa5`](https://github.com/openshift/velero/commit/873c1625cfa541f9c00baf0893643149bb9cc5ea) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`92b575c9d5d8`](https://github.com/openshift/velero/commit/92b575c9d5d871f6875b5f74b3e029d8eab8de5e) dnf install/reinstall on one line
  - [`19bc153ef180`](https://github.com/openshift/velero/commit/19bc153ef1809675ded1cd91dc800da02097b9bf) UPSTREAM: <drop>: Updating go modules
  - [`ee3fb0d64796`](https://github.com/openshift/velero/commit/ee3fb0d64796a50cfa2d4b188ce141c900d163c6) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`91c3043af28b`](https://github.com/openshift/velero/commit/91c3043af28bdcf3b45d65a43aa11187b5e6d1a0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`2d20c595f054`](https://github.com/openshift/velero/commit/2d20c595f054737bd401510c529f904800b1550d) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`172c77df2f72`](https://github.com/openshift/velero/commit/172c77df2f72f1e39ad9b1c36c2f209a5839e608) UPSTREAM: <drop>: Updating go modules
  - [`73b13c16347c`](https://github.com/openshift/velero/commit/73b13c16347c63be6212485148f7478756e8447a) Merge pull request #623 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3524a59dfccf`](https://github.com/openshift/velero/commit/3524a59dfccfd608d84a627246f94498a1387038) fix(deps): Fix 1 CVEs
  - [`3c04b105b6cb`](https://github.com/openshift/velero/commit/3c04b105b6cbe275f7326325df8cd772a10961ee) Merge pull request #626 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20261222-1
  - [`ce888b59740f`](https://github.com/openshift/velero/commit/ce888b59740f3caf6fe1810e5b9fc869ae9ef92a) UPSTREAM: <drop>: Updating go modules
  - [`4f08067a12cb`](https://github.com/openshift/velero/commit/4f08067a12cb33b1a45c58d9bc83511d759c0590) UPSTREAM: <drop>: update restic @ fcb3cad26 (branch oadp-1.6)
  - [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a4819724677abad59176ff2bfba65be655) Merge pull request #627 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `47fc4a34751a` → `3617826146f6`
  - [`c698479f7fda`](https://github.com/migtools/kopia/commit/c698479f7fdaedcd0f884769bf1193e83bf1591d) ci: disable quay binaries push workflow
  - [`f83e62070a5d`](https://github.com/migtools/kopia/commit/f83e62070a5dc7db7b75aa0f571f29bf369012dc) Merge pull request #62 from migtools/ci/disable-quay-push-1.6
  - [`870faaef8bc0`](https://github.com/migtools/kopia/commit/870faaef8bc059aeca12886e30c7b344a0a9b79e) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9582f78fbeb0`](https://github.com/migtools/kopia/commit/9582f78fbeb0635925bad9b049a2c38e374cfc74) Merge pull request #69 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`0b8155cc4594`](https://github.com/migtools/kopia/commit/0b8155cc459453bebdc7c23783657c82204ee2f5) Fix 3 CVEs
  - [`3e62d15b4ad9`](https://github.com/migtools/kopia/commit/3e62d15b4ad99ff69dc013100344bb19a3e611be) Merge pull request #71 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261210-1
  - [`214a888b4d62`](https://github.com/migtools/kopia/commit/214a888b4d62d9e3f3235fe93532eb63fadaa334) Fix 1 CVEs
  - [`edc0f1c343b1`](https://github.com/migtools/kopia/commit/edc0f1c343b1238c4ac30c0df150d93195207780) Merge pull request #72 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261211-1
  - [`d3995c339ce3`](https://github.com/migtools/kopia/commit/d3995c339ce3114540b56859049ed4c778e512e6) fix(deps): Fix 1 CVEs
  - [`3617826146f6`](https://github.com/migtools/kopia/commit/3617826146f6e12d4312fdf54feaeb197e21a5c1) Merge pull request #79 from oadp-rebasebot/cve-fix/kopia/oadp-1.6/20261222-1

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `80e27eca886d` → `9926c6b9755e`
  - [`0eb8076ca1aa`](https://github.com/migtools/kubevirt-datamover-controller/commit/0eb8076ca1aa8464ed4af33bd1eb3cac34230ef0) Only reconcile DataUploads/DataDownloads in the OADP namespace
  - [`71c3b945f94c`](https://github.com/migtools/kubevirt-datamover-controller/commit/71c3b945f94c2c301ec0c7fe2432cdba629485a2) [oadp-1.6] Adapt backport: Velero import path and e2e CRD install
  - [`f56b93b2b262`](https://github.com/migtools/kubevirt-datamover-controller/commit/f56b93b2b262cc6455c2ca31db0401ae4efb0130) Merge pull request #277 from shubham-pampattiwar/backport/oadp-1.6-scope-du-dd
  - [`518d2fbefcda`](https://github.com/migtools/kubevirt-datamover-controller/commit/518d2fbefcdaa636cb6f1fcd652e1320dfe4aad7) UPSTREAM: <drop>: Updating go modules
  - [`41143306f166`](https://github.com/migtools/kubevirt-datamover-controller/commit/41143306f1666fb9e0c3f80ef9faa4affccc4077) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`9926c6b9755e`](https://github.com/migtools/kubevirt-datamover-controller/commit/9926c6b9755e923f5380d9eb63bb9d3b33d28d1a) Merge pull request #279 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `c15f70524d0e` → `7bdf64a48197`
  - [`0bb356af76ef`](https://github.com/openshift/velero/commit/0bb356af76ef89d10248a7bff0528792728e97eb) Add akarol to OWNERS
  - [`063f21d581fe`](https://github.com/openshift/velero/commit/063f21d581fe71ed5cfdb769f5684d41a1fd4298) Merge pull request #597 from redhat-chai-bot/add-akarol-owners-oadp-1.6
  - [`1627530ab1ca`](https://github.com/openshift/velero/commit/1627530ab1caa9e64699bd6aab5cea44e3d80cbb) Bump Golang to 1.26.10 and golang.org/x/net to v0.61.0
  - [`65f25b4d1b23`](https://github.com/openshift/velero/commit/65f25b4d1b237d997f459833a1d8805ae54e3ff8) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`6ec33ac9e956`](https://github.com/openshift/velero/commit/6ec33ac9e956d7b0c40d31e8b0f488e3d8f195ed) Merge pull request #600 from kaovilai/OADP-8895-9792-oadp-1.6
  - [`b46d9b3cbba4`](https://github.com/openshift/velero/commit/b46d9b3cbba43b74fe66363008a5832b5a04f81e) Merge pull request #10682 from carole-lavillonniere/fix-cves-1.18-go-xnet
  - [`377ed0a63331`](https://github.com/openshift/velero/commit/377ed0a63331e14e49bc86fea8885fb5bcb8437d) Bump paketobuildpacks/run-jammy-tiny to 0.2.190
  - [`a3f850045fb0`](https://github.com/openshift/velero/commit/a3f850045fb0261c4a9416d10ebeebf70addb5aa) Merge pull request #10690 from kaovilai/bump-jammy-tiny-1.18
  - [`f977ec9d34f5`](https://github.com/openshift/velero/commit/f977ec9d34f586a88af583a3b04ae0a42a6c1296) ignore incomplete PVB for backup sync
  - [`b4d856ae7188`](https://github.com/openshift/velero/commit/b4d856ae7188d893af023fd3105d1a13a3ee0b0f) Merge pull request #10772 from Lyndon-Li/release-1.18
  - [`b8fedad41d84`](https://github.com/openshift/velero/commit/b8fedad41d8470f3cc7f7dd6462600547cfbceea) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10790)
  - [`b7b991283262`](https://github.com/openshift/velero/commit/b7b991283262d209115cc613d7e7c2e7d7b1b0b1) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10802)
  - [`d9b317189ab8`](https://github.com/openshift/velero/commit/d9b317189ab8c5dc9ba157d1cbfca2c6b5173016) [release-1.18] Skip upstream-only workflows on forks (cherry-pick #10001) (#10426)
  - [`39d4a7018afa`](https://github.com/openshift/velero/commit/39d4a7018afa4e6e2da3599f6478409adce749a4) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601) (#10792)
  - [`bf1194bb1461`](https://github.com/openshift/velero/commit/bf1194bb1461146a19a85dd59775ce81fd3524e0) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10830)
  - [`78d34ee8c011`](https://github.com/openshift/velero/commit/78d34ee8c0114a233b99247ea3825cc68dd6c652) fix: defer VGS cleanup until backup finalization (#10612)
  - [`007e5a444581`](https://github.com/openshift/velero/commit/007e5a44458142626ecbaa1711c7b0badd00bffb) [release-1.18]: bump paketobuildpacks/run-jammy-tiny (#10868)
  - [`5a029f42a568`](https://github.com/openshift/velero/commit/5a029f42a5686d27349a95c097c8e5b2e7803b35) Merge branch 'release-1.18' into backport-10612-to-release-1.18
  - [`953138c27099`](https://github.com/openshift/velero/commit/953138c270995b090f1c2265a1ddc683895ec39a) Merge pull request #10793 from shubham-pampattiwar/backport-10612-to-release-1.18
  - [`0597b8b8965a`](https://github.com/openshift/velero/commit/0597b8b8965aba8c2d91dfbf34507c9016250bb1) [release-1.18] Fix Trivy CVEs in Velero and bundled Restic (#10903)
  - [`dd4c1e10ccb9`](https://github.com/openshift/velero/commit/dd4c1e10ccb97edf7f86b335e0e4c442807259eb) changelog for 1.18.5
  - [`54e8218e0bef`](https://github.com/openshift/velero/commit/54e8218e0bef9cc8795e848689a4c6468b8264a0) Merge pull request #10909 from Lyndon-Li/release-1.18
  - [`6962606d14b4`](https://github.com/openshift/velero/commit/6962606d14b457eac534872bf0be17a01dae1917) dnf install/reinstall on one line
  - [`e4866c4b7981`](https://github.com/openshift/velero/commit/e4866c4b7981ad9671633ec57e458af49a10c1c6) Merge pull request #614 from openshift-cherrypick-robot/cherry-pick-611-to-oadp-1.6
  - [`b5f3a4152df0`](https://github.com/openshift/velero/commit/b5f3a4152df0c7dfd4f752dbbd827ae0c594f472) UPSTREAM: <drop>: Updating go modules
  - [`9201212de527`](https://github.com/openshift/velero/commit/9201212de5271ea8be2cab168486de3900ae4911) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`83ba8f1c2996`](https://github.com/openshift/velero/commit/83ba8f1c2996f56fcb65e5abea1f8d63ed5ec5db) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ae4c1d24fc99`](https://github.com/openshift/velero/commit/ae4c1d24fc99f23c176c9d70c7e773178776624e) Merge pull request #622 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`c89156120300`](https://github.com/openshift/velero/commit/c8915612030074f106efab35b3c327584281ee95) merge upstream/v1.18.5 into oadp-1.6
  - [`8460665b861d`](https://github.com/openshift/velero/commit/8460665b861d0901898e20a85a1df93e42849f28) skip subresource in resource discovery (#6688)
  - [`33993c41f8b3`](https://github.com/openshift/velero/commit/33993c41f8b3545643f291c6d241000c476918cd) fix issue 6753
  - [`414cf302e116`](https://github.com/openshift/velero/commit/414cf302e116dec509d4b92dded8e96a96e2b583) Update restore controller logic for restore deletion (#6761)
  - [`45dfadeaa7f1`](https://github.com/openshift/velero/commit/45dfadeaa7f177c5faa511cdb1edaa402c8a22ba) Fix #6752: add namespace exclude check.
  - [`e2cf99df327d`](https://github.com/openshift/velero/commit/e2cf99df327d5958db84bf0ecea158356109248d) add csi snapshot data movement doc
  - [`e2d9c920b1ef`](https://github.com/openshift/velero/commit/e2d9c920b1efa861e0abcbfbe6729674b831088c) Modify changelogs for v1.12
  - [`a6165be46b84`](https://github.com/openshift/velero/commit/a6165be46b84ec09d7cfee826619b66f9a766a3a) issue 6786:always delete VSC regardless of the deletion policy
  - [`d3f8e2085d74`](https://github.com/openshift/velero/commit/d3f8e2085d74dbd0bd077dc13fe31bf28f47857a) issue: move plugin depdending podvolume functions to util pkg
  - [`1c767b1d424b`](https://github.com/openshift/velero/commit/1c767b1d424b1e8d0bfdc4b07a6d44371b4a9aef) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`a2f5a230b7a7`](https://github.com/openshift/velero/commit/a2f5a230b7a737930a54d11d0677e8a802406850) changelog
  - [`b4dc23c6c311`](https://github.com/openshift/velero/commit/b4dc23c6c311bb3aee17bfeae1b986c19733970f) Add support for block volumes (#6680) (#6897)
  - [`2c15108d6131`](https://github.com/openshift/velero/commit/2c15108d613122c70d43b6a371b66ea4c8d9df1d) Replace the base image with paketobuildpacks image
  - [`c4d5ffeb3e7d`](https://github.com/openshift/velero/commit/c4d5ffeb3e7d0427518fdd5eaaaca70e2ed06524) issue 6734: spread backup pod evenly
  - [`c59ce746b76a`](https://github.com/openshift/velero/commit/c59ce746b76ae32364c229b6b7486a20d27c9b36) Add doc links for new features to release note
  - [`65ee0bfe6b36`](https://github.com/openshift/velero/commit/65ee0bfe6b368f6a5e72d4167ddbb42d1258f535) fix issue 6647
  - [`a8b5c98dac08`](https://github.com/openshift/velero/commit/a8b5c98dac086e59ca6f313a7abc5eeea90fa117) Perf improvements for existing resource restore
  - [`0626ba92ab3c`](https://github.com/openshift/velero/commit/0626ba92ab3c8f54de7df1b5bb8992f9fa9e62c3) issue #6807: Retry failed create when using generateName
  - [`8ec76a12ef0a`](https://github.com/openshift/velero/commit/8ec76a12ef0a0a6ca809c5642f094f433e41cd95) Import auth provider plugins
  - [`2abc913430c0`](https://github.com/openshift/velero/commit/2abc913430c01abcde0dda7c84829c9984d55ce2) Add v1.12.1 changelog
  - [`11b5860cbc2a`](https://github.com/openshift/velero/commit/11b5860cbc2a49b3a0bfd13e7fddcbc1ecc5eeb2) Make Windows build skip BlockMode code.
  - [`439e8a762749`](https://github.com/openshift/velero/commit/439e8a76274953c19abce95ee3c2631cfbebd235) udmrepo use region specified in BSL when s3URL is empty
  - [`cc3029e57695`](https://github.com/openshift/velero/commit/cc3029e5769521e01247b05652d5a485789d4458) Change v1.12.1 changelog
  - [`ca65837a2b1b`](https://github.com/openshift/velero/commit/ca65837a2b1b3d264340b300b7d1a1d48b883be9) Dockerfile.ubi/travis local files
  - [`41c6f5bb589c`](https://github.com/openshift/velero/commit/41c6f5bb589ca523812e408d4e10544cd182dceb) Add BZ + Publish automation to repo (#82)
  - [`15b2d2c68d20`](https://github.com/openshift/velero/commit/15b2d2c68d205dc53f0c5ac229206c399c55e8c3) remove dependabot config from fork
  - [`71910c24d95f`](https://github.com/openshift/velero/commit/71910c24d95f11c62e0bcf029df003b80e746709) Create Makefile.prow
  - [`89b61d266c5f`](https://github.com/openshift/velero/commit/89b61d266c5fa746d7e46e52260a7b9f9e878732) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`69d81cee142e`](https://github.com/openshift/velero/commit/69d81cee142ec2224431af0cd88ab362ef439f47) build velero-helper binary for datamover pod
  - [`f8a8be6b3e9e`](https://github.com/openshift/velero/commit/f8a8be6b3e9eaa15d7aebffc858e64af85a0e7d7) restore: Use warning when Create IsAlreadyExist and Get error
  - [`dc6ad1c4644c`](https://github.com/openshift/velero/commit/dc6ad1c4644c776548ed6347e75fa06635538924) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`65425e54ffb2`](https://github.com/openshift/velero/commit/65425e54ffb2038141fd700fdcefc4e945396755) use ubi9-latest to build
  - [`154aaf821b90`](https://github.com/openshift/velero/commit/154aaf821b903a375fac436dd4e454f24e3cbfe8) OADP-4225: add tzdata to Dockerfile.ubi
  - [`cad79851d063`](https://github.com/openshift/velero/commit/cad79851d063686b721b1fdcb7ea41f173445459) fix: CI (#316)
  - [`e27dc4ea6526`](https://github.com/openshift/velero/commit/e27dc4ea652652fbf37533659874de012b47ea00) fix: ARM images (#332)
  - [`6a05b9009e6d`](https://github.com/openshift/velero/commit/6a05b9009e6da386efaf6cd8ba92d0365397b09c) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`e4121180ff60`](https://github.com/openshift/velero/commit/e4121180ff6083ac49b8526072a2c2b264e2197a) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4491c60f6a3f`](https://github.com/openshift/velero/commit/4491c60f6a3fe71411bd2fb1c02cf4b739b93bb4) Downstream only: Rework of Makefile and incusion of lint
  - [`8ae184c4d794`](https://github.com/openshift/velero/commit/8ae184c4d79434e402318af738f4db5d3e15f9a2) Downstream only - fix lint error in downtream change (#343)
  - [`10a2922fe3cc`](https://github.com/openshift/velero/commit/10a2922fe3cca4db85796a6bcb0018f87fc91c95) run oadp-operator e2e test from the velero repo (#353)
  - [`867392b28a2e`](https://github.com/openshift/velero/commit/867392b28a2eb2b8305fce94bf9a9652d5c83aa2) DS Owners
  - [`0ea48d8f4441`](https://github.com/openshift/velero/commit/0ea48d8f444112467b489fef7177ac2ea4b8de72) updated controller-gen version
  - [`8cd0cb5ada76`](https://github.com/openshift/velero/commit/8cd0cb5ada765a12d1c1f59ae5a1e5ec4be59c01) Include velero-restore-helper binary in velero image (#374)
  - [`e5d60376112b`](https://github.com/openshift/velero/commit/e5d60376112b8b39bc62362bcb613343ff7b1db6) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`22b7fac83904`](https://github.com/openshift/velero/commit/22b7fac83904cfb814aa49ed89752272142c8604) UPSTREAM: <drop>: Updating go modules
  - [`f92102c4f185`](https://github.com/openshift/velero/commit/f92102c4f185660cefadc46899009b1b72ee50ab) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`398bb66610e6`](https://github.com/openshift/velero/commit/398bb66610e6a21b86633b4447bde549be149ed3) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`176e6e8780d4`](https://github.com/openshift/velero/commit/176e6e8780d4389bda774de59d428981d701c68c) UPSTREAM: <drop>: Updating go modules
  - [`52c8be8b0c6e`](https://github.com/openshift/velero/commit/52c8be8b0c6ec822cf1a2dafcd96e2dea0eb42a6) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`15908b848255`](https://github.com/openshift/velero/commit/15908b848255539b3b0ef643f5a0125371c68330) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ee7d74e5892c`](https://github.com/openshift/velero/commit/ee7d74e5892caf34e1b2eeca69a06e956f9d016f) add konflux.Dockerfile to oadp-1.6
  - [`eaf8364d3592`](https://github.com/openshift/velero/commit/eaf8364d3592f90f33318cc5be4eab97c39a22ce) update velero version to 1.18.0
  - [`8263fbbfd8f7`](https://github.com/openshift/velero/commit/8263fbbfd8f72f84a56b012c0d94aead6c63f9d9) UPSTREAM: <drop>: Updating go modules
  - [`20084d693369`](https://github.com/openshift/velero/commit/20084d6933693fb098d75fb17deb6632fa58dee2) UPSTREAM: <drop>: Updating go modules
  - [`7087e16cbaff`](https://github.com/openshift/velero/commit/7087e16cbaff3f74ab979aa2d90200f8d509d3e7) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`421b60c457d8`](https://github.com/openshift/velero/commit/421b60c457d8c47cdca9e61f34057be5487c0fb5) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`6cc5a01959e2`](https://github.com/openshift/velero/commit/6cc5a01959e27f41cb2b076e3723523cc5482b23) UPSTREAM: <drop>: Updating go modules
  - [`44f1ee25fe4d`](https://github.com/openshift/velero/commit/44f1ee25fe4d8fd4a9e977c76a5607c43a6f4135) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`aec2f44a3f66`](https://github.com/openshift/velero/commit/aec2f44a3f6678972153e3b2ec1cb864c607a7a5) UPSTREAM: <drop>: Updating go modules
  - [`9e82bc312a7a`](https://github.com/openshift/velero/commit/9e82bc312a7aaf116807da31f52a5aaeba5f6901) Fix CSI snapshot rate limiter context deadline errors
  - [`984bbb58f6e6`](https://github.com/openshift/velero/commit/984bbb58f6e626559127d3e26e9cd8aac0cc4f2a) Fix backup performance regression with includedNamespaces ["*"]
  - [`6a052324b783`](https://github.com/openshift/velero/commit/6a052324b78342483aa26b32ec3b93a981143beb) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`c0f6f11f8d77`](https://github.com/openshift/velero/commit/c0f6f11f8d777334e3950d1813b2b5173881ffac) UPSTREAM: <drop>: Updating go modules
  - [`234cd4440036`](https://github.com/openshift/velero/commit/234cd4440036af20b0f8fee03e650be189c8ef0f) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`18251c8e260c`](https://github.com/openshift/velero/commit/18251c8e260cdb84cedcc32b29c56437e95c1bec) Fail fast when golangci-lint version extraction returns empty
  - [`575c390cd6f7`](https://github.com/openshift/velero/commit/575c390cd6f78570b617081ab081887b311b9402) Add joeavaikath to OWNERS
  - [`776cb4e7dc29`](https://github.com/openshift/velero/commit/776cb4e7dc293640388b6ad4bf73537d4b764fb6) UPSTREAM: <drop>: Updating go modules
  - [`9d6b0bcf1b89`](https://github.com/openshift/velero/commit/9d6b0bcf1b897211eafec453c1d8e2d6ca6aa1f7) Bump velero version to v1.18.2-rc.2-OADP in konflux.Dockerfile
  - [`2a9298ac6b4f`](https://github.com/openshift/velero/commit/2a9298ac6b4fe59bdd79445e87a23c882ff2a458) Remove inactive users from OWNERS
  - [`e8580a5217d2`](https://github.com/openshift/velero/commit/e8580a5217d22a3fe41f5a882ed83bf7f5da0951) UPSTREAM: <drop>: Updating go modules
  - [`fdd5fbc2d878`](https://github.com/openshift/velero/commit/fdd5fbc2d878d85dfe308cf14a39ae0b4dafef12) UPSTREAM: <drop>: update restic @ 990719ca5 (branch oadp-1.6)
  - [`934429be6e15`](https://github.com/openshift/velero/commit/934429be6e1543342d1977085fe22d269af313fc) ci: gate upstream-only workflows to velero-io/velero on oadp-1.6
  - [`7913aa2db932`](https://github.com/openshift/velero/commit/7913aa2db93262525830320164361893d7ec7843) ci: gate pr-ci-check to upstream main on oadp-1.6
  - [`f90475e7a594`](https://github.com/openshift/velero/commit/f90475e7a5940922093fbcd0277d17730da6ca29) Add PrasadJoshi12 as approver and reviewer
  - [`220643ae039d`](https://github.com/openshift/velero/commit/220643ae039d0d4f2798588db0eff9d35af827bf) UPSTREAM: <drop>: Updating go modules
  - [`7ee1e0fe0611`](https://github.com/openshift/velero/commit/7ee1e0fe061105aa6bef9cd39e18a12d19e69a78) UPSTREAM: <carry>: Pin e2e third-party clones to reviewed commits
  - [`1a6e757813bc`](https://github.com/openshift/velero/commit/1a6e757813bcc860f25df70f9ded5c6a7fb31290) UPSTREAM: <carry>: Bump Go builder image to 1.26 for go.mod compatibility
  - [`f41378913db9`](https://github.com/openshift/velero/commit/f41378913db98708540dc9ad44ecc27e1a939990) Fix 1 CVEs
  - [`599bd6287a0c`](https://github.com/openshift/velero/commit/599bd6287a0c0e6c926db298e37efa3b9a7824dd) UPSTREAM: <drop>: Updating go modules
  - [`f5dd0c5eedbd`](https://github.com/openshift/velero/commit/f5dd0c5eedbd64531e64ec78d889bcb743a896f4) UPSTREAM: <drop>: update restic @ 32bd46f3e (branch oadp-1.6)
  - [`78b924ecd0fe`](https://github.com/openshift/velero/commit/78b924ecd0fefb1130456c889c36c14d8f55c4cd) Fix backup queue permanently stuck when a dequeued backup completes during the patch (#10521)
  - [`5dd46d35be98`](https://github.com/openshift/velero/commit/5dd46d35be983bbf90c501833e040d5804278f66) Detect VolumeGroupSnapshot API version at runtime (v1/v1beta2/v1beta1) (#10601)
  - [`7982be45c184`](https://github.com/openshift/velero/commit/7982be45c184e6dc938e7b7ef076134172d0b421) UPSTREAM: <carry>: Use v1beta2 VGS structs to stay on external-snapshotter v8.4.0
  - [`d8a1bb03f9d9`](https://github.com/openshift/velero/commit/d8a1bb03f9d914cb636e5578ff7cf689d689938b) fix: defer VGS cleanup until backup finalization (#10612)
  - [`2befd2145b1d`](https://github.com/openshift/velero/commit/2befd2145b1dacc132ab58bba6e7daa4f7dd7d15) UPSTREAM: <drop>: Updating go modules
  - [`3767038ab614`](https://github.com/openshift/velero/commit/3767038ab61496c46814272e4447a1f575664a93) UPSTREAM: <drop>: update restic @ 616512f2d (branch oadp-1.6)
  - [`b2733b90faaa`](https://github.com/openshift/velero/commit/b2733b90faaa60546c28bf85eda0ef635c7076f2) Add akarol to OWNERS
  - [`873c1625cfa5`](https://github.com/openshift/velero/commit/873c1625cfa541f9c00baf0893643149bb9cc5ea) Reject restores from backups not in a completed or partially failed phase (#9792)
  - [`92b575c9d5d8`](https://github.com/openshift/velero/commit/92b575c9d5d871f6875b5f74b3e029d8eab8de5e) dnf install/reinstall on one line
  - [`19bc153ef180`](https://github.com/openshift/velero/commit/19bc153ef1809675ded1cd91dc800da02097b9bf) UPSTREAM: <drop>: Updating go modules
  - [`ee3fb0d64796`](https://github.com/openshift/velero/commit/ee3fb0d64796a50cfa2d4b188ce141c900d163c6) UPSTREAM: <drop>: update restic @ ad8af5afc (branch oadp-1.6)
  - [`91c3043af28b`](https://github.com/openshift/velero/commit/91c3043af28bdcf3b45d65a43aa11187b5e6d1a0) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`2d20c595f054`](https://github.com/openshift/velero/commit/2d20c595f054737bd401510c529f904800b1550d) UPSTREAM: <drop>: reconcile go.mod versions with upstream
  - [`172c77df2f72`](https://github.com/openshift/velero/commit/172c77df2f72f1e39ad9b1c36c2f209a5839e608) UPSTREAM: <drop>: Updating go modules
  - [`73b13c16347c`](https://github.com/openshift/velero/commit/73b13c16347c63be6212485148f7478756e8447a) Merge pull request #623 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`3524a59dfccf`](https://github.com/openshift/velero/commit/3524a59dfccfd608d84a627246f94498a1387038) fix(deps): Fix 1 CVEs
  - [`3c04b105b6cb`](https://github.com/openshift/velero/commit/3c04b105b6cbe275f7326325df8cd772a10961ee) Merge pull request #626 from oadp-rebasebot/cve-fix/velero/oadp-1.6/20261222-1
  - [`ce888b59740f`](https://github.com/openshift/velero/commit/ce888b59740f3caf6fe1810e5b9fc869ae9ef92a) UPSTREAM: <drop>: Updating go modules
  - [`4f08067a12cb`](https://github.com/openshift/velero/commit/4f08067a12cb33b1a45c58d9bc83511d759c0590) UPSTREAM: <drop>: update restic @ fcb3cad26 (branch oadp-1.6)
  - [`7bdf64a48197`](https://github.com/openshift/velero/commit/7bdf64a4819724677abad59176ff2bfba65be655) Merge pull request #627 from oadp-rebasebot/rebase-bot-oadp-1.6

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
