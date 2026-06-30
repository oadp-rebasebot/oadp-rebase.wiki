# OADP Rebase Status: oadp-1.6

_Generated 2026-06-30 14:44 UTC_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**12/18 repos ready (66%)** | 6 errors

## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch:?Missing KOPIA_UPSTREAM_TAG from versions env}](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch:?Missing KOPIA_UPSTREAM_TAG from versions env}) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.5](https://github.com/filebrowser/filebrowser/tree/v2.63.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-06-30](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-06-30](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.2-rc.2:?Missing VELERO_UPSTREAM_TAG from versions env}](https://github.com/velero-io/velero/tree/v1.18.2-rc.2:?Missing VELERO_UPSTREAM_TAG from versions env}) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 2/2 | [2026-06-30](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (6/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0:?Missing KUBEVIRT_PLUGIN_TAG from versions env}](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0:?Missing KUBEVIRT_PLUGIN_TAG from versions env}) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/hypershift-oadp-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/hypershift-oadp-plugin) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [#2261](https://github.com/openshift/oadp-operator/pull/2261) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | [2026-06-30](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1:?Missing AWS_PLUGIN_TAG from versions env}](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1:?Missing AWS_PLUGIN_TAG from versions env}) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1:?Missing AZURE_PLUGIN_TAG from versions env}](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1:?Missing AZURE_PLUGIN_TAG from versions env}) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1:?Missing GCP_PLUGIN_TAG from versions env}](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1:?Missing GCP_PLUGIN_TAG from versions env}) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `3da6a7a30d21` → `30af95b19e2d`
  - [`246dbc3c3367`](https://github.com/openshift/velero/commit/246dbc3c3367c8531089222dc9371d072743a709) Fix DataUploadDeleteAction creating CMs for foreign DataUploads
  - [`14733d889264`](https://github.com/openshift/velero/commit/14733d8892646ea2d98950832a186182dcb6d55b) Warn instead of silently skipping foreign DataUploads
  - [`2309e98e86c6`](https://github.com/openshift/velero/commit/2309e98e86c68bab8899b86fc9d9004dd01715ae) Also skip snapshot-info CM when DataUpload has no owner label
  - [`8f565d495e0c`](https://github.com/openshift/velero/commit/8f565d495e0c3ad81d8768c710740bcacb8f4cf4) Add changelog for unreleased version 9791
  - [`a43a13b6ecd5`](https://github.com/openshift/velero/commit/a43a13b6ecd5ddd65cde814cda409ac6f5b49e88) Merge pull request #9842 from Lyndon-Li/release-1.18
  - [`ff20d670d171`](https://github.com/openshift/velero/commit/ff20d670d1713718f0d6725f335c4b093a6bc4f9) Modify the e2e upgrade test to support n-1 upgrade.
  - [`81757c272bb7`](https://github.com/openshift/velero/commit/81757c272bb70c2151e56db7396aa692be96858a) Merge pull request #9857 from blackpiglet/jxun/1.18_n-3_upgrade_test
  - [`80067a8863f8`](https://github.com/openshift/velero/commit/80067a8863f8d9f287e064a949a9995fda75a22d) Fix unknown containerd config version error in run-e2e-test action (#9883)
  - [`c7c749bda88b`](https://github.com/openshift/velero/commit/c7c749bda88b36989eb2b476902a273152b76447) Skip VGS cleanup when backup did not use VolumeGroupSnapshots
  - [`8f9f9cc745c9`](https://github.com/openshift/velero/commit/8f9f9cc745c963177c672b12ea7bde2c585f1939) Add changelog for PR #9900
  - [`f90a37302e58`](https://github.com/openshift/velero/commit/f90a37302e58ae38fd7a1e5460919ba3681b689a) Merge pull request #9884 from blackpiglet/jxun/1.18/bump_dependency_packages
  - [`8c7f70312e0e`](https://github.com/openshift/velero/commit/8c7f70312e0ea65c18c172b096e611000f21f72a) Merge branch 'release-1.18' into cherry-pick/9896-release-1.18
  - [`7ffef7609e8a`](https://github.com/openshift/velero/commit/7ffef7609e8a6bc7f864d2f02d433ede30798071) Merge pull request #9900 from shubham-pampattiwar/cherry-pick/9896-release-1.18
  - [`ea1f23f3f6a2`](https://github.com/openshift/velero/commit/ea1f23f3f6a23a76581b22c5a03ab46757e561ad) Fix backup performance regression with includedNamespaces ["*"]
  - [`a5e3c25fc92e`](https://github.com/openshift/velero/commit/a5e3c25fc92ef68924f83b2342dcd3951648cd8c) Fix excluded namespace objects leaking into backup with cross-namespace listing
  - [`b0d1e36ac10f`](https://github.com/openshift/velero/commit/b0d1e36ac10fb0834eebfbab245cb34015bb59e2) Merge pull request #9870 from shubham-pampattiwar/fix-wildcard-ns-perf-regression
  - [`d0c74b477e3c`](https://github.com/openshift/velero/commit/d0c74b477e3cb33639146e71e2e119d2a2608a92) Add external-snapshotter version requirement to VGS docs (#9909)
  - [`c8ca0670d229`](https://github.com/openshift/velero/commit/c8ca0670d229b2d54ec937f182cfcd6f0fcc57cc) Bump depedencies to fix CVEs for v1.18.2 (#9919)
  - [`bb8160a4b183`](https://github.com/openshift/velero/commit/bb8160a4b183ad635e35f39ed799932bcbfa4d8e) 1.18.2 change-log
  - [`35afb23ba1e2`](https://github.com/openshift/velero/commit/35afb23ba1e2a2db51b421a38c54a5e0254417f5) Merge pull request #9929 from Lyndon-Li/release-1.18
  - [`821415cb7042`](https://github.com/openshift/velero/commit/821415cb7042d6227b95e63d7676e40d9edaaccd) Bump golang.org/x/crypto to v0.52.0 for Restic.
  - [`c253c7fe37d7`](https://github.com/openshift/velero/commit/c253c7fe37d78c9b7e55c68544f7c5b2608712d8) Merge pull request #9940 from blackpiglet/jxun/1.18/bump_crypto_for_restic
  - [`95ff3620dc19`](https://github.com/openshift/velero/commit/95ff3620dc1903604bc61de17a1201d9232422d3) merge upstream/v1.18.2-rc.2 into oadp-1.6
  - [`d57149d03620`](https://github.com/openshift/velero/commit/d57149d03620710b0a81529c1cc457b33246ce4e) skip subresource in resource discovery (#6688)
  - [`8a5a85c87846`](https://github.com/openshift/velero/commit/8a5a85c87846fc9711c3f18eb287cd8309c116c8) fix issue 6753
  - [`c38f49ba2036`](https://github.com/openshift/velero/commit/c38f49ba2036567195841a53f3cd5106f9443c8b) Update restore controller logic for restore deletion (#6761)
  - [`16c53a64e376`](https://github.com/openshift/velero/commit/16c53a64e3768b47874e93e0e8a1260867fee1fe) Fix #6752: add namespace exclude check.
  - [`55d2ee62e754`](https://github.com/openshift/velero/commit/55d2ee62e7544c013e53955599195d1c2b4870d3) add csi snapshot data movement doc
  - [`7ce182480844`](https://github.com/openshift/velero/commit/7ce182480844c4b05c4e4cdfdfaf23851fe7167b) Modify changelogs for v1.12
  - [`34e54dc85d03`](https://github.com/openshift/velero/commit/34e54dc85d034176c0305b0b22084c76666a2a77) issue 6786:always delete VSC regardless of the deletion policy
  - [`f0f160517195`](https://github.com/openshift/velero/commit/f0f160517195a1e073c0d2b46c21222b4f200842) issue: move plugin depdending podvolume functions to util pkg
  - [`b263a598c88d`](https://github.com/openshift/velero/commit/b263a598c88df77f0bd9aa0c7a563d4beaa90294) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`c814759aac4b`](https://github.com/openshift/velero/commit/c814759aac4b404cb6feb3267ba9445b723826a0) changelog
  - [`7effd73823c2`](https://github.com/openshift/velero/commit/7effd73823c26242465484452036ead579e84488) Add support for block volumes (#6680) (#6897)
  - [`a65dcd34c65f`](https://github.com/openshift/velero/commit/a65dcd34c65f6b9c72bbbeaf69f16d8c3537b6c3) Replace the base image with paketobuildpacks image
  - [`8f1d6e92d07b`](https://github.com/openshift/velero/commit/8f1d6e92d07b3eaf6b7f9e95b0409d5723d8f727) issue 6734: spread backup pod evenly
  - [`de1387d2d3e0`](https://github.com/openshift/velero/commit/de1387d2d3e00f36452c4a42f5b04df0e450baca) Add doc links for new features to release note
  - [`91d49ad2ef07`](https://github.com/openshift/velero/commit/91d49ad2ef070f44e2da3e2b4ba3b7001485c61c) fix issue 6647
  - [`22ad3226e68e`](https://github.com/openshift/velero/commit/22ad3226e68e9a0abfc9edbb3014820b6984a5f1) Perf improvements for existing resource restore
  - [`be21b9de4f65`](https://github.com/openshift/velero/commit/be21b9de4f65e7a92a3c53b2ed56b9b38653cc35) issue #6807: Retry failed create when using generateName
  - [`1ad69f14ecad`](https://github.com/openshift/velero/commit/1ad69f14ecad4166b0bd03b3f6cbae1a7cfaed25) Import auth provider plugins
  - [`c55898d43ae8`](https://github.com/openshift/velero/commit/c55898d43ae82ea8a1e2d870563cf0c44b687ea7) Add v1.12.1 changelog
  - [`3dcb8c549ca4`](https://github.com/openshift/velero/commit/3dcb8c549ca4f0f47ebb623ee4953a6ab4309a06) Make Windows build skip BlockMode code.
  - [`03badfae72bd`](https://github.com/openshift/velero/commit/03badfae72bdeb7da394bb7d9c9f4ae270b1ff82) udmrepo use region specified in BSL when s3URL is empty
  - [`51812e7b917b`](https://github.com/openshift/velero/commit/51812e7b917ba2405054386e813a78f7f5e175d0) Change v1.12.1 changelog
  - [`bf163ed9b231`](https://github.com/openshift/velero/commit/bf163ed9b23137cb1539988698772114041ba66b) Dockerfile.ubi/travis local files
  - [`e85fc3ab4866`](https://github.com/openshift/velero/commit/e85fc3ab48661124fb5afd132fa6160ee56d895b) Add BZ + Publish automation to repo (#82)
  - [`5071056247ad`](https://github.com/openshift/velero/commit/5071056247ade6b308aebdf5c44931195944d49a) remove dependabot config from fork
  - [`c1f209ea1919`](https://github.com/openshift/velero/commit/c1f209ea19198f5c553a81f578fd36b1485b3cb8) Create Makefile.prow
  - [`bf87fedbe567`](https://github.com/openshift/velero/commit/bf87fedbe567b4107952eb5916fd18ea795719c1) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`1c7d25e47d2b`](https://github.com/openshift/velero/commit/1c7d25e47d2b08962fede083da12489c02501a2e) build velero-helper binary for datamover pod
  - [`f511c638f5a4`](https://github.com/openshift/velero/commit/f511c638f5a433541806818768e29f7cf0583cbe) restore: Use warning when Create IsAlreadyExist and Get error
  - [`a721c7b6dd43`](https://github.com/openshift/velero/commit/a721c7b6dd43f5e413412ddb4144f9297a1b7982) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`2f435a38eda3`](https://github.com/openshift/velero/commit/2f435a38eda3196495c42f140bc67b4864ce78f5) use ubi9-latest to build
  - [`8d26dfa14740`](https://github.com/openshift/velero/commit/8d26dfa147408abe206286a5a66306bee668fa7f) OADP-4225: add tzdata to Dockerfile.ubi
  - [`17b62099304b`](https://github.com/openshift/velero/commit/17b62099304b29c15970ac48ba146795ea3eae57) fix: CI (#316)
  - [`8dc515543919`](https://github.com/openshift/velero/commit/8dc515543919a43901b7eed9a36829d164963a2b) fix: ARM images (#332)
  - [`f557370de9cd`](https://github.com/openshift/velero/commit/f557370de9cd275cefe16c4d5904219b91c779b2) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`8af77790901f`](https://github.com/openshift/velero/commit/8af77790901f93718f43d482886f89d4e9014768) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4b3eb9d9ce5d`](https://github.com/openshift/velero/commit/4b3eb9d9ce5db9839f7da6970ebbe4d6770bda0f) Downstream only: Rework of Makefile and incusion of lint
  - [`b53e933dc568`](https://github.com/openshift/velero/commit/b53e933dc568d7a4cbf889908a86a14128e92741) Downstream only - fix lint error in downtream change (#343)
  - [`0ce369c2f19e`](https://github.com/openshift/velero/commit/0ce369c2f19ea26c1ca05fa14db5526a1d75bdf6) run oadp-operator e2e test from the velero repo (#353)
  - [`503ceabddf36`](https://github.com/openshift/velero/commit/503ceabddf36b0400870a4a05298951fefddfccd) DS Owners
  - [`e5239458e8d4`](https://github.com/openshift/velero/commit/e5239458e8d487296f425e6d86f7ca5b8e6a63ca) updated controller-gen version
  - [`aee1ea51eac4`](https://github.com/openshift/velero/commit/aee1ea51eac4fadf991fed9547e4fd017cf25914) Include velero-restore-helper binary in velero image (#374)
  - [`5536b0f8efe2`](https://github.com/openshift/velero/commit/5536b0f8efe2f00e4dccb4f5ac4704d86510a834) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`70a3ee826f8d`](https://github.com/openshift/velero/commit/70a3ee826f8dc1f2d8a9c7de91a14d983f471165) UPSTREAM: <drop>: Updating go modules
  - [`a5c2d59799ce`](https://github.com/openshift/velero/commit/a5c2d59799ce4ade6b0f3c6dd869a8ecd63c8d74) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`5291f96f1f9d`](https://github.com/openshift/velero/commit/5291f96f1f9dd64fb07855bbe1f629833660f6a7) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`425cdab44cc0`](https://github.com/openshift/velero/commit/425cdab44cc0dd7425ca5efaab6e4ea6a5d1e7a2) UPSTREAM: <drop>: Updating go modules
  - [`eb96d451b053`](https://github.com/openshift/velero/commit/eb96d451b05306e71308df67698ff017517b0e3b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a2bbe13f69fc`](https://github.com/openshift/velero/commit/a2bbe13f69fce2dccba2de4bb5c678d428a8b427) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`cb582b9b0d81`](https://github.com/openshift/velero/commit/cb582b9b0d81114da9c50ca8257bdc27339997dd) add konflux.Dockerfile to oadp-1.6
  - [`3c4047e89e06`](https://github.com/openshift/velero/commit/3c4047e89e06f79e837df85a2d5cb5f34ec67c8e) update velero version to 1.18.0
  - [`86ff492272fe`](https://github.com/openshift/velero/commit/86ff492272fef3a5f1d7a9aec2917ae7b6f2259b) UPSTREAM: <drop>: Updating go modules
  - [`f0653191ab03`](https://github.com/openshift/velero/commit/f0653191ab039081cfc77dde1f2a17a0dd967805) UPSTREAM: <drop>: Updating go modules
  - [`e147103868ca`](https://github.com/openshift/velero/commit/e147103868ca3994de84264bf4f840a7bbf59f1d) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`63cef83e7c4a`](https://github.com/openshift/velero/commit/63cef83e7c4a5b90bbeb9e06ac672a1966cfbbe8) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`902b788e4459`](https://github.com/openshift/velero/commit/902b788e4459fcf40273f5f55e00a689f368f196) UPSTREAM: <drop>: Updating go modules
  - [`3881acfbb6a1`](https://github.com/openshift/velero/commit/3881acfbb6a177bbfdae1b2eecfd041d0c4026bc) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`df6106d99f4d`](https://github.com/openshift/velero/commit/df6106d99f4d2e47c0ac3d221e7e4e11974fb7c9) UPSTREAM: <drop>: Updating go modules
  - [`feee6dcac44e`](https://github.com/openshift/velero/commit/feee6dcac44efae091a0d1875e465b3285d04449) Fix CSI snapshot rate limiter context deadline errors
  - [`32c98abc4849`](https://github.com/openshift/velero/commit/32c98abc4849280b8483b79ccab3bfec6e48de7f) Fix backup performance regression with includedNamespaces ["*"]
  - [`7073b19ed955`](https://github.com/openshift/velero/commit/7073b19ed955ff6a452b38f9ce7209d5c8da2fbc) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`06047ddc696c`](https://github.com/openshift/velero/commit/06047ddc696cdae1aadcb9487e514b34f58b0e45) UPSTREAM: <drop>: Updating go modules
  - [`06a975d4227b`](https://github.com/openshift/velero/commit/06a975d4227ba802e25dca0dfd7aa9a15b0b3b73) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`c330f1288630`](https://github.com/openshift/velero/commit/c330f1288630945de533ece085d975068a304af4) Fail fast when golangci-lint version extraction returns empty
  - [`8f4a89dfd6a6`](https://github.com/openshift/velero/commit/8f4a89dfd6a6a205c46ca41024e299a04596c3eb) Merge pull request #521 from openshift-cherrypick-robot/cherry-pick-520-to-oadp-1.6
  - [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d5d22b0c147510b2d2df3853a0df2) Merge pull request #518 from oadp-rebasebot/rebase-bot-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (2/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [#354](https://github.com/migtools/oadp-non-admin/pull/354) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 1/2 | [2026-06-30](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [#90](https://github.com/migtools/kubevirt-datamover-controller/pull/90) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | [2026-06-30](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | [2026-06-30](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `157bce88a195` → `e24d0499119f`
  - [`f214b01d65cd`](https://github.com/openshift/oadp-operator/commit/f214b01d65cd491ffe3c8d15501a89cda2191ddb) disable fedora vm test while it's debugged (#2257)
  - [`e24d0499119f`](https://github.com/openshift/oadp-operator/commit/e24d0499119fcbdbf2a50e1059e34311c417c5df) UPSTREAM: <drop>: Updating go modules (#2251)

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `3da6a7a30d21` → `30af95b19e2d`
  - [`246dbc3c3367`](https://github.com/openshift/velero/commit/246dbc3c3367c8531089222dc9371d072743a709) Fix DataUploadDeleteAction creating CMs for foreign DataUploads
  - [`14733d889264`](https://github.com/openshift/velero/commit/14733d8892646ea2d98950832a186182dcb6d55b) Warn instead of silently skipping foreign DataUploads
  - [`2309e98e86c6`](https://github.com/openshift/velero/commit/2309e98e86c68bab8899b86fc9d9004dd01715ae) Also skip snapshot-info CM when DataUpload has no owner label
  - [`8f565d495e0c`](https://github.com/openshift/velero/commit/8f565d495e0c3ad81d8768c710740bcacb8f4cf4) Add changelog for unreleased version 9791
  - [`a43a13b6ecd5`](https://github.com/openshift/velero/commit/a43a13b6ecd5ddd65cde814cda409ac6f5b49e88) Merge pull request #9842 from Lyndon-Li/release-1.18
  - [`ff20d670d171`](https://github.com/openshift/velero/commit/ff20d670d1713718f0d6725f335c4b093a6bc4f9) Modify the e2e upgrade test to support n-1 upgrade.
  - [`81757c272bb7`](https://github.com/openshift/velero/commit/81757c272bb70c2151e56db7396aa692be96858a) Merge pull request #9857 from blackpiglet/jxun/1.18_n-3_upgrade_test
  - [`80067a8863f8`](https://github.com/openshift/velero/commit/80067a8863f8d9f287e064a949a9995fda75a22d) Fix unknown containerd config version error in run-e2e-test action (#9883)
  - [`c7c749bda88b`](https://github.com/openshift/velero/commit/c7c749bda88b36989eb2b476902a273152b76447) Skip VGS cleanup when backup did not use VolumeGroupSnapshots
  - [`8f9f9cc745c9`](https://github.com/openshift/velero/commit/8f9f9cc745c963177c672b12ea7bde2c585f1939) Add changelog for PR #9900
  - [`f90a37302e58`](https://github.com/openshift/velero/commit/f90a37302e58ae38fd7a1e5460919ba3681b689a) Merge pull request #9884 from blackpiglet/jxun/1.18/bump_dependency_packages
  - [`8c7f70312e0e`](https://github.com/openshift/velero/commit/8c7f70312e0ea65c18c172b096e611000f21f72a) Merge branch 'release-1.18' into cherry-pick/9896-release-1.18
  - [`7ffef7609e8a`](https://github.com/openshift/velero/commit/7ffef7609e8a6bc7f864d2f02d433ede30798071) Merge pull request #9900 from shubham-pampattiwar/cherry-pick/9896-release-1.18
  - [`ea1f23f3f6a2`](https://github.com/openshift/velero/commit/ea1f23f3f6a23a76581b22c5a03ab46757e561ad) Fix backup performance regression with includedNamespaces ["*"]
  - [`a5e3c25fc92e`](https://github.com/openshift/velero/commit/a5e3c25fc92ef68924f83b2342dcd3951648cd8c) Fix excluded namespace objects leaking into backup with cross-namespace listing
  - [`b0d1e36ac10f`](https://github.com/openshift/velero/commit/b0d1e36ac10fb0834eebfbab245cb34015bb59e2) Merge pull request #9870 from shubham-pampattiwar/fix-wildcard-ns-perf-regression
  - [`d0c74b477e3c`](https://github.com/openshift/velero/commit/d0c74b477e3cb33639146e71e2e119d2a2608a92) Add external-snapshotter version requirement to VGS docs (#9909)
  - [`c8ca0670d229`](https://github.com/openshift/velero/commit/c8ca0670d229b2d54ec937f182cfcd6f0fcc57cc) Bump depedencies to fix CVEs for v1.18.2 (#9919)
  - [`bb8160a4b183`](https://github.com/openshift/velero/commit/bb8160a4b183ad635e35f39ed799932bcbfa4d8e) 1.18.2 change-log
  - [`35afb23ba1e2`](https://github.com/openshift/velero/commit/35afb23ba1e2a2db51b421a38c54a5e0254417f5) Merge pull request #9929 from Lyndon-Li/release-1.18
  - [`821415cb7042`](https://github.com/openshift/velero/commit/821415cb7042d6227b95e63d7676e40d9edaaccd) Bump golang.org/x/crypto to v0.52.0 for Restic.
  - [`c253c7fe37d7`](https://github.com/openshift/velero/commit/c253c7fe37d78c9b7e55c68544f7c5b2608712d8) Merge pull request #9940 from blackpiglet/jxun/1.18/bump_crypto_for_restic
  - [`95ff3620dc19`](https://github.com/openshift/velero/commit/95ff3620dc1903604bc61de17a1201d9232422d3) merge upstream/v1.18.2-rc.2 into oadp-1.6
  - [`d57149d03620`](https://github.com/openshift/velero/commit/d57149d03620710b0a81529c1cc457b33246ce4e) skip subresource in resource discovery (#6688)
  - [`8a5a85c87846`](https://github.com/openshift/velero/commit/8a5a85c87846fc9711c3f18eb287cd8309c116c8) fix issue 6753
  - [`c38f49ba2036`](https://github.com/openshift/velero/commit/c38f49ba2036567195841a53f3cd5106f9443c8b) Update restore controller logic for restore deletion (#6761)
  - [`16c53a64e376`](https://github.com/openshift/velero/commit/16c53a64e3768b47874e93e0e8a1260867fee1fe) Fix #6752: add namespace exclude check.
  - [`55d2ee62e754`](https://github.com/openshift/velero/commit/55d2ee62e7544c013e53955599195d1c2b4870d3) add csi snapshot data movement doc
  - [`7ce182480844`](https://github.com/openshift/velero/commit/7ce182480844c4b05c4e4cdfdfaf23851fe7167b) Modify changelogs for v1.12
  - [`34e54dc85d03`](https://github.com/openshift/velero/commit/34e54dc85d034176c0305b0b22084c76666a2a77) issue 6786:always delete VSC regardless of the deletion policy
  - [`f0f160517195`](https://github.com/openshift/velero/commit/f0f160517195a1e073c0d2b46c21222b4f200842) issue: move plugin depdending podvolume functions to util pkg
  - [`b263a598c88d`](https://github.com/openshift/velero/commit/b263a598c88df77f0bd9aa0c7a563d4beaa90294) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`c814759aac4b`](https://github.com/openshift/velero/commit/c814759aac4b404cb6feb3267ba9445b723826a0) changelog
  - [`7effd73823c2`](https://github.com/openshift/velero/commit/7effd73823c26242465484452036ead579e84488) Add support for block volumes (#6680) (#6897)
  - [`a65dcd34c65f`](https://github.com/openshift/velero/commit/a65dcd34c65f6b9c72bbbeaf69f16d8c3537b6c3) Replace the base image with paketobuildpacks image
  - [`8f1d6e92d07b`](https://github.com/openshift/velero/commit/8f1d6e92d07b3eaf6b7f9e95b0409d5723d8f727) issue 6734: spread backup pod evenly
  - [`de1387d2d3e0`](https://github.com/openshift/velero/commit/de1387d2d3e00f36452c4a42f5b04df0e450baca) Add doc links for new features to release note
  - [`91d49ad2ef07`](https://github.com/openshift/velero/commit/91d49ad2ef070f44e2da3e2b4ba3b7001485c61c) fix issue 6647
  - [`22ad3226e68e`](https://github.com/openshift/velero/commit/22ad3226e68e9a0abfc9edbb3014820b6984a5f1) Perf improvements for existing resource restore
  - [`be21b9de4f65`](https://github.com/openshift/velero/commit/be21b9de4f65e7a92a3c53b2ed56b9b38653cc35) issue #6807: Retry failed create when using generateName
  - [`1ad69f14ecad`](https://github.com/openshift/velero/commit/1ad69f14ecad4166b0bd03b3f6cbae1a7cfaed25) Import auth provider plugins
  - [`c55898d43ae8`](https://github.com/openshift/velero/commit/c55898d43ae82ea8a1e2d870563cf0c44b687ea7) Add v1.12.1 changelog
  - [`3dcb8c549ca4`](https://github.com/openshift/velero/commit/3dcb8c549ca4f0f47ebb623ee4953a6ab4309a06) Make Windows build skip BlockMode code.
  - [`03badfae72bd`](https://github.com/openshift/velero/commit/03badfae72bdeb7da394bb7d9c9f4ae270b1ff82) udmrepo use region specified in BSL when s3URL is empty
  - [`51812e7b917b`](https://github.com/openshift/velero/commit/51812e7b917ba2405054386e813a78f7f5e175d0) Change v1.12.1 changelog
  - [`bf163ed9b231`](https://github.com/openshift/velero/commit/bf163ed9b23137cb1539988698772114041ba66b) Dockerfile.ubi/travis local files
  - [`e85fc3ab4866`](https://github.com/openshift/velero/commit/e85fc3ab48661124fb5afd132fa6160ee56d895b) Add BZ + Publish automation to repo (#82)
  - [`5071056247ad`](https://github.com/openshift/velero/commit/5071056247ade6b308aebdf5c44931195944d49a) remove dependabot config from fork
  - [`c1f209ea1919`](https://github.com/openshift/velero/commit/c1f209ea19198f5c553a81f578fd36b1485b3cb8) Create Makefile.prow
  - [`bf87fedbe567`](https://github.com/openshift/velero/commit/bf87fedbe567b4107952eb5916fd18ea795719c1) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`1c7d25e47d2b`](https://github.com/openshift/velero/commit/1c7d25e47d2b08962fede083da12489c02501a2e) build velero-helper binary for datamover pod
  - [`f511c638f5a4`](https://github.com/openshift/velero/commit/f511c638f5a433541806818768e29f7cf0583cbe) restore: Use warning when Create IsAlreadyExist and Get error
  - [`a721c7b6dd43`](https://github.com/openshift/velero/commit/a721c7b6dd43f5e413412ddb4144f9297a1b7982) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`2f435a38eda3`](https://github.com/openshift/velero/commit/2f435a38eda3196495c42f140bc67b4864ce78f5) use ubi9-latest to build
  - [`8d26dfa14740`](https://github.com/openshift/velero/commit/8d26dfa147408abe206286a5a66306bee668fa7f) OADP-4225: add tzdata to Dockerfile.ubi
  - [`17b62099304b`](https://github.com/openshift/velero/commit/17b62099304b29c15970ac48ba146795ea3eae57) fix: CI (#316)
  - [`8dc515543919`](https://github.com/openshift/velero/commit/8dc515543919a43901b7eed9a36829d164963a2b) fix: ARM images (#332)
  - [`f557370de9cd`](https://github.com/openshift/velero/commit/f557370de9cd275cefe16c4d5904219b91c779b2) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`8af77790901f`](https://github.com/openshift/velero/commit/8af77790901f93718f43d482886f89d4e9014768) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4b3eb9d9ce5d`](https://github.com/openshift/velero/commit/4b3eb9d9ce5db9839f7da6970ebbe4d6770bda0f) Downstream only: Rework of Makefile and incusion of lint
  - [`b53e933dc568`](https://github.com/openshift/velero/commit/b53e933dc568d7a4cbf889908a86a14128e92741) Downstream only - fix lint error in downtream change (#343)
  - [`0ce369c2f19e`](https://github.com/openshift/velero/commit/0ce369c2f19ea26c1ca05fa14db5526a1d75bdf6) run oadp-operator e2e test from the velero repo (#353)
  - [`503ceabddf36`](https://github.com/openshift/velero/commit/503ceabddf36b0400870a4a05298951fefddfccd) DS Owners
  - [`e5239458e8d4`](https://github.com/openshift/velero/commit/e5239458e8d487296f425e6d86f7ca5b8e6a63ca) updated controller-gen version
  - [`aee1ea51eac4`](https://github.com/openshift/velero/commit/aee1ea51eac4fadf991fed9547e4fd017cf25914) Include velero-restore-helper binary in velero image (#374)
  - [`5536b0f8efe2`](https://github.com/openshift/velero/commit/5536b0f8efe2f00e4dccb4f5ac4704d86510a834) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`70a3ee826f8d`](https://github.com/openshift/velero/commit/70a3ee826f8dc1f2d8a9c7de91a14d983f471165) UPSTREAM: <drop>: Updating go modules
  - [`a5c2d59799ce`](https://github.com/openshift/velero/commit/a5c2d59799ce4ade6b0f3c6dd869a8ecd63c8d74) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`5291f96f1f9d`](https://github.com/openshift/velero/commit/5291f96f1f9dd64fb07855bbe1f629833660f6a7) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`425cdab44cc0`](https://github.com/openshift/velero/commit/425cdab44cc0dd7425ca5efaab6e4ea6a5d1e7a2) UPSTREAM: <drop>: Updating go modules
  - [`eb96d451b053`](https://github.com/openshift/velero/commit/eb96d451b05306e71308df67698ff017517b0e3b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a2bbe13f69fc`](https://github.com/openshift/velero/commit/a2bbe13f69fce2dccba2de4bb5c678d428a8b427) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`cb582b9b0d81`](https://github.com/openshift/velero/commit/cb582b9b0d81114da9c50ca8257bdc27339997dd) add konflux.Dockerfile to oadp-1.6
  - [`3c4047e89e06`](https://github.com/openshift/velero/commit/3c4047e89e06f79e837df85a2d5cb5f34ec67c8e) update velero version to 1.18.0
  - [`86ff492272fe`](https://github.com/openshift/velero/commit/86ff492272fef3a5f1d7a9aec2917ae7b6f2259b) UPSTREAM: <drop>: Updating go modules
  - [`f0653191ab03`](https://github.com/openshift/velero/commit/f0653191ab039081cfc77dde1f2a17a0dd967805) UPSTREAM: <drop>: Updating go modules
  - [`e147103868ca`](https://github.com/openshift/velero/commit/e147103868ca3994de84264bf4f840a7bbf59f1d) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`63cef83e7c4a`](https://github.com/openshift/velero/commit/63cef83e7c4a5b90bbeb9e06ac672a1966cfbbe8) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`902b788e4459`](https://github.com/openshift/velero/commit/902b788e4459fcf40273f5f55e00a689f368f196) UPSTREAM: <drop>: Updating go modules
  - [`3881acfbb6a1`](https://github.com/openshift/velero/commit/3881acfbb6a177bbfdae1b2eecfd041d0c4026bc) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`df6106d99f4d`](https://github.com/openshift/velero/commit/df6106d99f4d2e47c0ac3d221e7e4e11974fb7c9) UPSTREAM: <drop>: Updating go modules
  - [`feee6dcac44e`](https://github.com/openshift/velero/commit/feee6dcac44efae091a0d1875e465b3285d04449) Fix CSI snapshot rate limiter context deadline errors
  - [`32c98abc4849`](https://github.com/openshift/velero/commit/32c98abc4849280b8483b79ccab3bfec6e48de7f) Fix backup performance regression with includedNamespaces ["*"]
  - [`7073b19ed955`](https://github.com/openshift/velero/commit/7073b19ed955ff6a452b38f9ce7209d5c8da2fbc) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`06047ddc696c`](https://github.com/openshift/velero/commit/06047ddc696cdae1aadcb9487e514b34f58b0e45) UPSTREAM: <drop>: Updating go modules
  - [`06a975d4227b`](https://github.com/openshift/velero/commit/06a975d4227ba802e25dca0dfd7aa9a15b0b3b73) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`c330f1288630`](https://github.com/openshift/velero/commit/c330f1288630945de533ece085d975068a304af4) Fail fast when golangci-lint version extraction returns empty
  - [`8f4a89dfd6a6`](https://github.com/openshift/velero/commit/8f4a89dfd6a6a205c46ca41024e299a04596c3eb) Merge pull request #521 from openshift-cherrypick-robot/cherry-pick-520-to-oadp-1.6
  - [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d5d22b0c147510b2d2df3853a0df2) Merge pull request #518 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-06-30)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-06-30)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-06-30)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [#111](https://github.com/openshift/oadp-must-gather/pull/111) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.8](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 5/6 | [2026-06-30](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [#211](https://github.com/migtools/oadp-cli/pull/211) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | [2026-06-30](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [#25](https://github.com/migtools/kubevirt-datamover-plugin/pull/25) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | [2026-06-30](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `157bce88a195` → `e24d0499119f`
  - [`f214b01d65cd`](https://github.com/openshift/oadp-operator/commit/f214b01d65cd491ffe3c8d15501a89cda2191ddb) disable fedora vm test while it's debugged (#2257)
  - [`e24d0499119f`](https://github.com/openshift/oadp-operator/commit/e24d0499119fcbdbf2a50e1059e34311c417c5df) UPSTREAM: <drop>: Updating go modules (#2251)

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `c965753509ba` → `92e77f840530`
  - [`ea7e7b00ec7e`](https://github.com/migtools/oadp-non-admin/commit/ea7e7b00ec7efb76dc7848462d963f0fcd43293c) UPSTREAM: <drop>: Updating go modules
  - [`92e77f840530`](https://github.com/migtools/oadp-non-admin/commit/92e77f84053013d492feaebabb8116b85da1437d) Merge pull request #353 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `157bce88a195` → `e24d0499119f`
  - [`f214b01d65cd`](https://github.com/openshift/oadp-operator/commit/f214b01d65cd491ffe3c8d15501a89cda2191ddb) disable fedora vm test while it's debugged (#2257)
  - [`e24d0499119f`](https://github.com/openshift/oadp-operator/commit/e24d0499119fcbdbf2a50e1059e34311c417c5df) UPSTREAM: <drop>: Updating go modules (#2251)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `3da6a7a30d21` → `30af95b19e2d`
  - [`246dbc3c3367`](https://github.com/openshift/velero/commit/246dbc3c3367c8531089222dc9371d072743a709) Fix DataUploadDeleteAction creating CMs for foreign DataUploads
  - [`14733d889264`](https://github.com/openshift/velero/commit/14733d8892646ea2d98950832a186182dcb6d55b) Warn instead of silently skipping foreign DataUploads
  - [`2309e98e86c6`](https://github.com/openshift/velero/commit/2309e98e86c68bab8899b86fc9d9004dd01715ae) Also skip snapshot-info CM when DataUpload has no owner label
  - [`8f565d495e0c`](https://github.com/openshift/velero/commit/8f565d495e0c3ad81d8768c710740bcacb8f4cf4) Add changelog for unreleased version 9791
  - [`a43a13b6ecd5`](https://github.com/openshift/velero/commit/a43a13b6ecd5ddd65cde814cda409ac6f5b49e88) Merge pull request #9842 from Lyndon-Li/release-1.18
  - [`ff20d670d171`](https://github.com/openshift/velero/commit/ff20d670d1713718f0d6725f335c4b093a6bc4f9) Modify the e2e upgrade test to support n-1 upgrade.
  - [`81757c272bb7`](https://github.com/openshift/velero/commit/81757c272bb70c2151e56db7396aa692be96858a) Merge pull request #9857 from blackpiglet/jxun/1.18_n-3_upgrade_test
  - [`80067a8863f8`](https://github.com/openshift/velero/commit/80067a8863f8d9f287e064a949a9995fda75a22d) Fix unknown containerd config version error in run-e2e-test action (#9883)
  - [`c7c749bda88b`](https://github.com/openshift/velero/commit/c7c749bda88b36989eb2b476902a273152b76447) Skip VGS cleanup when backup did not use VolumeGroupSnapshots
  - [`8f9f9cc745c9`](https://github.com/openshift/velero/commit/8f9f9cc745c963177c672b12ea7bde2c585f1939) Add changelog for PR #9900
  - [`f90a37302e58`](https://github.com/openshift/velero/commit/f90a37302e58ae38fd7a1e5460919ba3681b689a) Merge pull request #9884 from blackpiglet/jxun/1.18/bump_dependency_packages
  - [`8c7f70312e0e`](https://github.com/openshift/velero/commit/8c7f70312e0ea65c18c172b096e611000f21f72a) Merge branch 'release-1.18' into cherry-pick/9896-release-1.18
  - [`7ffef7609e8a`](https://github.com/openshift/velero/commit/7ffef7609e8a6bc7f864d2f02d433ede30798071) Merge pull request #9900 from shubham-pampattiwar/cherry-pick/9896-release-1.18
  - [`ea1f23f3f6a2`](https://github.com/openshift/velero/commit/ea1f23f3f6a23a76581b22c5a03ab46757e561ad) Fix backup performance regression with includedNamespaces ["*"]
  - [`a5e3c25fc92e`](https://github.com/openshift/velero/commit/a5e3c25fc92ef68924f83b2342dcd3951648cd8c) Fix excluded namespace objects leaking into backup with cross-namespace listing
  - [`b0d1e36ac10f`](https://github.com/openshift/velero/commit/b0d1e36ac10fb0834eebfbab245cb34015bb59e2) Merge pull request #9870 from shubham-pampattiwar/fix-wildcard-ns-perf-regression
  - [`d0c74b477e3c`](https://github.com/openshift/velero/commit/d0c74b477e3cb33639146e71e2e119d2a2608a92) Add external-snapshotter version requirement to VGS docs (#9909)
  - [`c8ca0670d229`](https://github.com/openshift/velero/commit/c8ca0670d229b2d54ec937f182cfcd6f0fcc57cc) Bump depedencies to fix CVEs for v1.18.2 (#9919)
  - [`bb8160a4b183`](https://github.com/openshift/velero/commit/bb8160a4b183ad635e35f39ed799932bcbfa4d8e) 1.18.2 change-log
  - [`35afb23ba1e2`](https://github.com/openshift/velero/commit/35afb23ba1e2a2db51b421a38c54a5e0254417f5) Merge pull request #9929 from Lyndon-Li/release-1.18
  - [`821415cb7042`](https://github.com/openshift/velero/commit/821415cb7042d6227b95e63d7676e40d9edaaccd) Bump golang.org/x/crypto to v0.52.0 for Restic.
  - [`c253c7fe37d7`](https://github.com/openshift/velero/commit/c253c7fe37d78c9b7e55c68544f7c5b2608712d8) Merge pull request #9940 from blackpiglet/jxun/1.18/bump_crypto_for_restic
  - [`95ff3620dc19`](https://github.com/openshift/velero/commit/95ff3620dc1903604bc61de17a1201d9232422d3) merge upstream/v1.18.2-rc.2 into oadp-1.6
  - [`d57149d03620`](https://github.com/openshift/velero/commit/d57149d03620710b0a81529c1cc457b33246ce4e) skip subresource in resource discovery (#6688)
  - [`8a5a85c87846`](https://github.com/openshift/velero/commit/8a5a85c87846fc9711c3f18eb287cd8309c116c8) fix issue 6753
  - [`c38f49ba2036`](https://github.com/openshift/velero/commit/c38f49ba2036567195841a53f3cd5106f9443c8b) Update restore controller logic for restore deletion (#6761)
  - [`16c53a64e376`](https://github.com/openshift/velero/commit/16c53a64e3768b47874e93e0e8a1260867fee1fe) Fix #6752: add namespace exclude check.
  - [`55d2ee62e754`](https://github.com/openshift/velero/commit/55d2ee62e7544c013e53955599195d1c2b4870d3) add csi snapshot data movement doc
  - [`7ce182480844`](https://github.com/openshift/velero/commit/7ce182480844c4b05c4e4cdfdfaf23851fe7167b) Modify changelogs for v1.12
  - [`34e54dc85d03`](https://github.com/openshift/velero/commit/34e54dc85d034176c0305b0b22084c76666a2a77) issue 6786:always delete VSC regardless of the deletion policy
  - [`f0f160517195`](https://github.com/openshift/velero/commit/f0f160517195a1e073c0d2b46c21222b4f200842) issue: move plugin depdending podvolume functions to util pkg
  - [`b263a598c88d`](https://github.com/openshift/velero/commit/b263a598c88df77f0bd9aa0c7a563d4beaa90294) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`c814759aac4b`](https://github.com/openshift/velero/commit/c814759aac4b404cb6feb3267ba9445b723826a0) changelog
  - [`7effd73823c2`](https://github.com/openshift/velero/commit/7effd73823c26242465484452036ead579e84488) Add support for block volumes (#6680) (#6897)
  - [`a65dcd34c65f`](https://github.com/openshift/velero/commit/a65dcd34c65f6b9c72bbbeaf69f16d8c3537b6c3) Replace the base image with paketobuildpacks image
  - [`8f1d6e92d07b`](https://github.com/openshift/velero/commit/8f1d6e92d07b3eaf6b7f9e95b0409d5723d8f727) issue 6734: spread backup pod evenly
  - [`de1387d2d3e0`](https://github.com/openshift/velero/commit/de1387d2d3e00f36452c4a42f5b04df0e450baca) Add doc links for new features to release note
  - [`91d49ad2ef07`](https://github.com/openshift/velero/commit/91d49ad2ef070f44e2da3e2b4ba3b7001485c61c) fix issue 6647
  - [`22ad3226e68e`](https://github.com/openshift/velero/commit/22ad3226e68e9a0abfc9edbb3014820b6984a5f1) Perf improvements for existing resource restore
  - [`be21b9de4f65`](https://github.com/openshift/velero/commit/be21b9de4f65e7a92a3c53b2ed56b9b38653cc35) issue #6807: Retry failed create when using generateName
  - [`1ad69f14ecad`](https://github.com/openshift/velero/commit/1ad69f14ecad4166b0bd03b3f6cbae1a7cfaed25) Import auth provider plugins
  - [`c55898d43ae8`](https://github.com/openshift/velero/commit/c55898d43ae82ea8a1e2d870563cf0c44b687ea7) Add v1.12.1 changelog
  - [`3dcb8c549ca4`](https://github.com/openshift/velero/commit/3dcb8c549ca4f0f47ebb623ee4953a6ab4309a06) Make Windows build skip BlockMode code.
  - [`03badfae72bd`](https://github.com/openshift/velero/commit/03badfae72bdeb7da394bb7d9c9f4ae270b1ff82) udmrepo use region specified in BSL when s3URL is empty
  - [`51812e7b917b`](https://github.com/openshift/velero/commit/51812e7b917ba2405054386e813a78f7f5e175d0) Change v1.12.1 changelog
  - [`bf163ed9b231`](https://github.com/openshift/velero/commit/bf163ed9b23137cb1539988698772114041ba66b) Dockerfile.ubi/travis local files
  - [`e85fc3ab4866`](https://github.com/openshift/velero/commit/e85fc3ab48661124fb5afd132fa6160ee56d895b) Add BZ + Publish automation to repo (#82)
  - [`5071056247ad`](https://github.com/openshift/velero/commit/5071056247ade6b308aebdf5c44931195944d49a) remove dependabot config from fork
  - [`c1f209ea1919`](https://github.com/openshift/velero/commit/c1f209ea19198f5c553a81f578fd36b1485b3cb8) Create Makefile.prow
  - [`bf87fedbe567`](https://github.com/openshift/velero/commit/bf87fedbe567b4107952eb5916fd18ea795719c1) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`1c7d25e47d2b`](https://github.com/openshift/velero/commit/1c7d25e47d2b08962fede083da12489c02501a2e) build velero-helper binary for datamover pod
  - [`f511c638f5a4`](https://github.com/openshift/velero/commit/f511c638f5a433541806818768e29f7cf0583cbe) restore: Use warning when Create IsAlreadyExist and Get error
  - [`a721c7b6dd43`](https://github.com/openshift/velero/commit/a721c7b6dd43f5e413412ddb4144f9297a1b7982) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`2f435a38eda3`](https://github.com/openshift/velero/commit/2f435a38eda3196495c42f140bc67b4864ce78f5) use ubi9-latest to build
  - [`8d26dfa14740`](https://github.com/openshift/velero/commit/8d26dfa147408abe206286a5a66306bee668fa7f) OADP-4225: add tzdata to Dockerfile.ubi
  - [`17b62099304b`](https://github.com/openshift/velero/commit/17b62099304b29c15970ac48ba146795ea3eae57) fix: CI (#316)
  - [`8dc515543919`](https://github.com/openshift/velero/commit/8dc515543919a43901b7eed9a36829d164963a2b) fix: ARM images (#332)
  - [`f557370de9cd`](https://github.com/openshift/velero/commit/f557370de9cd275cefe16c4d5904219b91c779b2) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`8af77790901f`](https://github.com/openshift/velero/commit/8af77790901f93718f43d482886f89d4e9014768) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4b3eb9d9ce5d`](https://github.com/openshift/velero/commit/4b3eb9d9ce5db9839f7da6970ebbe4d6770bda0f) Downstream only: Rework of Makefile and incusion of lint
  - [`b53e933dc568`](https://github.com/openshift/velero/commit/b53e933dc568d7a4cbf889908a86a14128e92741) Downstream only - fix lint error in downtream change (#343)
  - [`0ce369c2f19e`](https://github.com/openshift/velero/commit/0ce369c2f19ea26c1ca05fa14db5526a1d75bdf6) run oadp-operator e2e test from the velero repo (#353)
  - [`503ceabddf36`](https://github.com/openshift/velero/commit/503ceabddf36b0400870a4a05298951fefddfccd) DS Owners
  - [`e5239458e8d4`](https://github.com/openshift/velero/commit/e5239458e8d487296f425e6d86f7ca5b8e6a63ca) updated controller-gen version
  - [`aee1ea51eac4`](https://github.com/openshift/velero/commit/aee1ea51eac4fadf991fed9547e4fd017cf25914) Include velero-restore-helper binary in velero image (#374)
  - [`5536b0f8efe2`](https://github.com/openshift/velero/commit/5536b0f8efe2f00e4dccb4f5ac4704d86510a834) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`70a3ee826f8d`](https://github.com/openshift/velero/commit/70a3ee826f8dc1f2d8a9c7de91a14d983f471165) UPSTREAM: <drop>: Updating go modules
  - [`a5c2d59799ce`](https://github.com/openshift/velero/commit/a5c2d59799ce4ade6b0f3c6dd869a8ecd63c8d74) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`5291f96f1f9d`](https://github.com/openshift/velero/commit/5291f96f1f9dd64fb07855bbe1f629833660f6a7) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`425cdab44cc0`](https://github.com/openshift/velero/commit/425cdab44cc0dd7425ca5efaab6e4ea6a5d1e7a2) UPSTREAM: <drop>: Updating go modules
  - [`eb96d451b053`](https://github.com/openshift/velero/commit/eb96d451b05306e71308df67698ff017517b0e3b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a2bbe13f69fc`](https://github.com/openshift/velero/commit/a2bbe13f69fce2dccba2de4bb5c678d428a8b427) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`cb582b9b0d81`](https://github.com/openshift/velero/commit/cb582b9b0d81114da9c50ca8257bdc27339997dd) add konflux.Dockerfile to oadp-1.6
  - [`3c4047e89e06`](https://github.com/openshift/velero/commit/3c4047e89e06f79e837df85a2d5cb5f34ec67c8e) update velero version to 1.18.0
  - [`86ff492272fe`](https://github.com/openshift/velero/commit/86ff492272fef3a5f1d7a9aec2917ae7b6f2259b) UPSTREAM: <drop>: Updating go modules
  - [`f0653191ab03`](https://github.com/openshift/velero/commit/f0653191ab039081cfc77dde1f2a17a0dd967805) UPSTREAM: <drop>: Updating go modules
  - [`e147103868ca`](https://github.com/openshift/velero/commit/e147103868ca3994de84264bf4f840a7bbf59f1d) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`63cef83e7c4a`](https://github.com/openshift/velero/commit/63cef83e7c4a5b90bbeb9e06ac672a1966cfbbe8) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`902b788e4459`](https://github.com/openshift/velero/commit/902b788e4459fcf40273f5f55e00a689f368f196) UPSTREAM: <drop>: Updating go modules
  - [`3881acfbb6a1`](https://github.com/openshift/velero/commit/3881acfbb6a177bbfdae1b2eecfd041d0c4026bc) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`df6106d99f4d`](https://github.com/openshift/velero/commit/df6106d99f4d2e47c0ac3d221e7e4e11974fb7c9) UPSTREAM: <drop>: Updating go modules
  - [`feee6dcac44e`](https://github.com/openshift/velero/commit/feee6dcac44efae091a0d1875e465b3285d04449) Fix CSI snapshot rate limiter context deadline errors
  - [`32c98abc4849`](https://github.com/openshift/velero/commit/32c98abc4849280b8483b79ccab3bfec6e48de7f) Fix backup performance regression with includedNamespaces ["*"]
  - [`7073b19ed955`](https://github.com/openshift/velero/commit/7073b19ed955ff6a452b38f9ce7209d5c8da2fbc) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`06047ddc696c`](https://github.com/openshift/velero/commit/06047ddc696cdae1aadcb9487e514b34f58b0e45) UPSTREAM: <drop>: Updating go modules
  - [`06a975d4227b`](https://github.com/openshift/velero/commit/06a975d4227ba802e25dca0dfd7aa9a15b0b3b73) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`c330f1288630`](https://github.com/openshift/velero/commit/c330f1288630945de533ece085d975068a304af4) Fail fast when golangci-lint version extraction returns empty
  - [`8f4a89dfd6a6`](https://github.com/openshift/velero/commit/8f4a89dfd6a6a205c46ca41024e299a04596c3eb) Merge pull request #521 from openshift-cherrypick-robot/cherry-pick-520-to-oadp-1.6
  - [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d5d22b0c147510b2d2df3853a0df2) Merge pull request #518 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `779bb0664fac` → `78bd83bfd3ed`
  - [`f18c6633dde7`](https://github.com/migtools/kubevirt-datamover-controller/commit/f18c6633dde7ff5d4bb678c37cf2542b294cb62a) UPSTREAM: <drop>: Updating go modules
  - [`78bd83bfd3ed`](https://github.com/migtools/kubevirt-datamover-controller/commit/78bd83bfd3edf5d28f6e0be285848a879d3a1480) Merge pull request #85 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `af1b4409d3db` → `30af95b19e2d`
  - [`246dbc3c3367`](https://github.com/openshift/velero/commit/246dbc3c3367c8531089222dc9371d072743a709) Fix DataUploadDeleteAction creating CMs for foreign DataUploads
  - [`14733d889264`](https://github.com/openshift/velero/commit/14733d8892646ea2d98950832a186182dcb6d55b) Warn instead of silently skipping foreign DataUploads
  - [`2309e98e86c6`](https://github.com/openshift/velero/commit/2309e98e86c68bab8899b86fc9d9004dd01715ae) Also skip snapshot-info CM when DataUpload has no owner label
  - [`8f565d495e0c`](https://github.com/openshift/velero/commit/8f565d495e0c3ad81d8768c710740bcacb8f4cf4) Add changelog for unreleased version 9791
  - [`a43a13b6ecd5`](https://github.com/openshift/velero/commit/a43a13b6ecd5ddd65cde814cda409ac6f5b49e88) Merge pull request #9842 from Lyndon-Li/release-1.18
  - [`ff20d670d171`](https://github.com/openshift/velero/commit/ff20d670d1713718f0d6725f335c4b093a6bc4f9) Modify the e2e upgrade test to support n-1 upgrade.
  - [`81757c272bb7`](https://github.com/openshift/velero/commit/81757c272bb70c2151e56db7396aa692be96858a) Merge pull request #9857 from blackpiglet/jxun/1.18_n-3_upgrade_test
  - [`80067a8863f8`](https://github.com/openshift/velero/commit/80067a8863f8d9f287e064a949a9995fda75a22d) Fix unknown containerd config version error in run-e2e-test action (#9883)
  - [`c7c749bda88b`](https://github.com/openshift/velero/commit/c7c749bda88b36989eb2b476902a273152b76447) Skip VGS cleanup when backup did not use VolumeGroupSnapshots
  - [`8f9f9cc745c9`](https://github.com/openshift/velero/commit/8f9f9cc745c963177c672b12ea7bde2c585f1939) Add changelog for PR #9900
  - [`f90a37302e58`](https://github.com/openshift/velero/commit/f90a37302e58ae38fd7a1e5460919ba3681b689a) Merge pull request #9884 from blackpiglet/jxun/1.18/bump_dependency_packages
  - [`8c7f70312e0e`](https://github.com/openshift/velero/commit/8c7f70312e0ea65c18c172b096e611000f21f72a) Merge branch 'release-1.18' into cherry-pick/9896-release-1.18
  - [`7ffef7609e8a`](https://github.com/openshift/velero/commit/7ffef7609e8a6bc7f864d2f02d433ede30798071) Merge pull request #9900 from shubham-pampattiwar/cherry-pick/9896-release-1.18
  - [`ea1f23f3f6a2`](https://github.com/openshift/velero/commit/ea1f23f3f6a23a76581b22c5a03ab46757e561ad) Fix backup performance regression with includedNamespaces ["*"]
  - [`a5e3c25fc92e`](https://github.com/openshift/velero/commit/a5e3c25fc92ef68924f83b2342dcd3951648cd8c) Fix excluded namespace objects leaking into backup with cross-namespace listing
  - [`b0d1e36ac10f`](https://github.com/openshift/velero/commit/b0d1e36ac10fb0834eebfbab245cb34015bb59e2) Merge pull request #9870 from shubham-pampattiwar/fix-wildcard-ns-perf-regression
  - [`d0c74b477e3c`](https://github.com/openshift/velero/commit/d0c74b477e3cb33639146e71e2e119d2a2608a92) Add external-snapshotter version requirement to VGS docs (#9909)
  - [`c8ca0670d229`](https://github.com/openshift/velero/commit/c8ca0670d229b2d54ec937f182cfcd6f0fcc57cc) Bump depedencies to fix CVEs for v1.18.2 (#9919)
  - [`bb8160a4b183`](https://github.com/openshift/velero/commit/bb8160a4b183ad635e35f39ed799932bcbfa4d8e) 1.18.2 change-log
  - [`35afb23ba1e2`](https://github.com/openshift/velero/commit/35afb23ba1e2a2db51b421a38c54a5e0254417f5) Merge pull request #9929 from Lyndon-Li/release-1.18
  - [`0ab3b97f5770`](https://github.com/openshift/velero/commit/0ab3b97f577019ec783e102b812a7d6bcbfc9ba7) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`3da6a7a30d21`](https://github.com/openshift/velero/commit/3da6a7a30d21953142a3cc0d0bebf87b5551de98) Merge pull request #516 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`821415cb7042`](https://github.com/openshift/velero/commit/821415cb7042d6227b95e63d7676e40d9edaaccd) Bump golang.org/x/crypto to v0.52.0 for Restic.
  - [`c253c7fe37d7`](https://github.com/openshift/velero/commit/c253c7fe37d78c9b7e55c68544f7c5b2608712d8) Merge pull request #9940 from blackpiglet/jxun/1.18/bump_crypto_for_restic
  - [`95ff3620dc19`](https://github.com/openshift/velero/commit/95ff3620dc1903604bc61de17a1201d9232422d3) merge upstream/v1.18.2-rc.2 into oadp-1.6
  - [`d57149d03620`](https://github.com/openshift/velero/commit/d57149d03620710b0a81529c1cc457b33246ce4e) skip subresource in resource discovery (#6688)
  - [`8a5a85c87846`](https://github.com/openshift/velero/commit/8a5a85c87846fc9711c3f18eb287cd8309c116c8) fix issue 6753
  - [`c38f49ba2036`](https://github.com/openshift/velero/commit/c38f49ba2036567195841a53f3cd5106f9443c8b) Update restore controller logic for restore deletion (#6761)
  - [`16c53a64e376`](https://github.com/openshift/velero/commit/16c53a64e3768b47874e93e0e8a1260867fee1fe) Fix #6752: add namespace exclude check.
  - [`55d2ee62e754`](https://github.com/openshift/velero/commit/55d2ee62e7544c013e53955599195d1c2b4870d3) add csi snapshot data movement doc
  - [`7ce182480844`](https://github.com/openshift/velero/commit/7ce182480844c4b05c4e4cdfdfaf23851fe7167b) Modify changelogs for v1.12
  - [`34e54dc85d03`](https://github.com/openshift/velero/commit/34e54dc85d034176c0305b0b22084c76666a2a77) issue 6786:always delete VSC regardless of the deletion policy
  - [`f0f160517195`](https://github.com/openshift/velero/commit/f0f160517195a1e073c0d2b46c21222b4f200842) issue: move plugin depdending podvolume functions to util pkg
  - [`b263a598c88d`](https://github.com/openshift/velero/commit/b263a598c88df77f0bd9aa0c7a563d4beaa90294) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`c814759aac4b`](https://github.com/openshift/velero/commit/c814759aac4b404cb6feb3267ba9445b723826a0) changelog
  - [`7effd73823c2`](https://github.com/openshift/velero/commit/7effd73823c26242465484452036ead579e84488) Add support for block volumes (#6680) (#6897)
  - [`a65dcd34c65f`](https://github.com/openshift/velero/commit/a65dcd34c65f6b9c72bbbeaf69f16d8c3537b6c3) Replace the base image with paketobuildpacks image
  - [`8f1d6e92d07b`](https://github.com/openshift/velero/commit/8f1d6e92d07b3eaf6b7f9e95b0409d5723d8f727) issue 6734: spread backup pod evenly
  - [`de1387d2d3e0`](https://github.com/openshift/velero/commit/de1387d2d3e00f36452c4a42f5b04df0e450baca) Add doc links for new features to release note
  - [`91d49ad2ef07`](https://github.com/openshift/velero/commit/91d49ad2ef070f44e2da3e2b4ba3b7001485c61c) fix issue 6647
  - [`22ad3226e68e`](https://github.com/openshift/velero/commit/22ad3226e68e9a0abfc9edbb3014820b6984a5f1) Perf improvements for existing resource restore
  - [`be21b9de4f65`](https://github.com/openshift/velero/commit/be21b9de4f65e7a92a3c53b2ed56b9b38653cc35) issue #6807: Retry failed create when using generateName
  - [`1ad69f14ecad`](https://github.com/openshift/velero/commit/1ad69f14ecad4166b0bd03b3f6cbae1a7cfaed25) Import auth provider plugins
  - [`c55898d43ae8`](https://github.com/openshift/velero/commit/c55898d43ae82ea8a1e2d870563cf0c44b687ea7) Add v1.12.1 changelog
  - [`3dcb8c549ca4`](https://github.com/openshift/velero/commit/3dcb8c549ca4f0f47ebb623ee4953a6ab4309a06) Make Windows build skip BlockMode code.
  - [`03badfae72bd`](https://github.com/openshift/velero/commit/03badfae72bdeb7da394bb7d9c9f4ae270b1ff82) udmrepo use region specified in BSL when s3URL is empty
  - [`51812e7b917b`](https://github.com/openshift/velero/commit/51812e7b917ba2405054386e813a78f7f5e175d0) Change v1.12.1 changelog
  - [`bf163ed9b231`](https://github.com/openshift/velero/commit/bf163ed9b23137cb1539988698772114041ba66b) Dockerfile.ubi/travis local files
  - [`e85fc3ab4866`](https://github.com/openshift/velero/commit/e85fc3ab48661124fb5afd132fa6160ee56d895b) Add BZ + Publish automation to repo (#82)
  - [`5071056247ad`](https://github.com/openshift/velero/commit/5071056247ade6b308aebdf5c44931195944d49a) remove dependabot config from fork
  - [`c1f209ea1919`](https://github.com/openshift/velero/commit/c1f209ea19198f5c553a81f578fd36b1485b3cb8) Create Makefile.prow
  - [`bf87fedbe567`](https://github.com/openshift/velero/commit/bf87fedbe567b4107952eb5916fd18ea795719c1) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`1c7d25e47d2b`](https://github.com/openshift/velero/commit/1c7d25e47d2b08962fede083da12489c02501a2e) build velero-helper binary for datamover pod
  - [`f511c638f5a4`](https://github.com/openshift/velero/commit/f511c638f5a433541806818768e29f7cf0583cbe) restore: Use warning when Create IsAlreadyExist and Get error
  - [`a721c7b6dd43`](https://github.com/openshift/velero/commit/a721c7b6dd43f5e413412ddb4144f9297a1b7982) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`2f435a38eda3`](https://github.com/openshift/velero/commit/2f435a38eda3196495c42f140bc67b4864ce78f5) use ubi9-latest to build
  - [`8d26dfa14740`](https://github.com/openshift/velero/commit/8d26dfa147408abe206286a5a66306bee668fa7f) OADP-4225: add tzdata to Dockerfile.ubi
  - [`17b62099304b`](https://github.com/openshift/velero/commit/17b62099304b29c15970ac48ba146795ea3eae57) fix: CI (#316)
  - [`8dc515543919`](https://github.com/openshift/velero/commit/8dc515543919a43901b7eed9a36829d164963a2b) fix: ARM images (#332)
  - [`f557370de9cd`](https://github.com/openshift/velero/commit/f557370de9cd275cefe16c4d5904219b91c779b2) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`8af77790901f`](https://github.com/openshift/velero/commit/8af77790901f93718f43d482886f89d4e9014768) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`4b3eb9d9ce5d`](https://github.com/openshift/velero/commit/4b3eb9d9ce5db9839f7da6970ebbe4d6770bda0f) Downstream only: Rework of Makefile and incusion of lint
  - [`b53e933dc568`](https://github.com/openshift/velero/commit/b53e933dc568d7a4cbf889908a86a14128e92741) Downstream only - fix lint error in downtream change (#343)
  - [`0ce369c2f19e`](https://github.com/openshift/velero/commit/0ce369c2f19ea26c1ca05fa14db5526a1d75bdf6) run oadp-operator e2e test from the velero repo (#353)
  - [`503ceabddf36`](https://github.com/openshift/velero/commit/503ceabddf36b0400870a4a05298951fefddfccd) DS Owners
  - [`e5239458e8d4`](https://github.com/openshift/velero/commit/e5239458e8d487296f425e6d86f7ca5b8e6a63ca) updated controller-gen version
  - [`aee1ea51eac4`](https://github.com/openshift/velero/commit/aee1ea51eac4fadf991fed9547e4fd017cf25914) Include velero-restore-helper binary in velero image (#374)
  - [`5536b0f8efe2`](https://github.com/openshift/velero/commit/5536b0f8efe2f00e4dccb4f5ac4704d86510a834) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`70a3ee826f8d`](https://github.com/openshift/velero/commit/70a3ee826f8dc1f2d8a9c7de91a14d983f471165) UPSTREAM: <drop>: Updating go modules
  - [`a5c2d59799ce`](https://github.com/openshift/velero/commit/a5c2d59799ce4ade6b0f3c6dd869a8ecd63c8d74) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`5291f96f1f9d`](https://github.com/openshift/velero/commit/5291f96f1f9dd64fb07855bbe1f629833660f6a7) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`425cdab44cc0`](https://github.com/openshift/velero/commit/425cdab44cc0dd7425ca5efaab6e4ea6a5d1e7a2) UPSTREAM: <drop>: Updating go modules
  - [`eb96d451b053`](https://github.com/openshift/velero/commit/eb96d451b05306e71308df67698ff017517b0e3b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a2bbe13f69fc`](https://github.com/openshift/velero/commit/a2bbe13f69fce2dccba2de4bb5c678d428a8b427) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`cb582b9b0d81`](https://github.com/openshift/velero/commit/cb582b9b0d81114da9c50ca8257bdc27339997dd) add konflux.Dockerfile to oadp-1.6
  - [`3c4047e89e06`](https://github.com/openshift/velero/commit/3c4047e89e06f79e837df85a2d5cb5f34ec67c8e) update velero version to 1.18.0
  - [`86ff492272fe`](https://github.com/openshift/velero/commit/86ff492272fef3a5f1d7a9aec2917ae7b6f2259b) UPSTREAM: <drop>: Updating go modules
  - [`f0653191ab03`](https://github.com/openshift/velero/commit/f0653191ab039081cfc77dde1f2a17a0dd967805) UPSTREAM: <drop>: Updating go modules
  - [`e147103868ca`](https://github.com/openshift/velero/commit/e147103868ca3994de84264bf4f840a7bbf59f1d) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`63cef83e7c4a`](https://github.com/openshift/velero/commit/63cef83e7c4a5b90bbeb9e06ac672a1966cfbbe8) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`902b788e4459`](https://github.com/openshift/velero/commit/902b788e4459fcf40273f5f55e00a689f368f196) UPSTREAM: <drop>: Updating go modules
  - [`3881acfbb6a1`](https://github.com/openshift/velero/commit/3881acfbb6a177bbfdae1b2eecfd041d0c4026bc) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`df6106d99f4d`](https://github.com/openshift/velero/commit/df6106d99f4d2e47c0ac3d221e7e4e11974fb7c9) UPSTREAM: <drop>: Updating go modules
  - [`feee6dcac44e`](https://github.com/openshift/velero/commit/feee6dcac44efae091a0d1875e465b3285d04449) Fix CSI snapshot rate limiter context deadline errors
  - [`32c98abc4849`](https://github.com/openshift/velero/commit/32c98abc4849280b8483b79ccab3bfec6e48de7f) Fix backup performance regression with includedNamespaces ["*"]
  - [`7073b19ed955`](https://github.com/openshift/velero/commit/7073b19ed955ff6a452b38f9ce7209d5c8da2fbc) UPSTREAM: <drop>: update restic @ 6accd0985 (branch oadp-1.6)
  - [`06047ddc696c`](https://github.com/openshift/velero/commit/06047ddc696cdae1aadcb9487e514b34f58b0e45) UPSTREAM: <drop>: Updating go modules
  - [`06a975d4227b`](https://github.com/openshift/velero/commit/06a975d4227ba802e25dca0dfd7aa9a15b0b3b73) UPSTREAM: <carry>: Fix golangci-lint version extraction for go install format
  - [`c330f1288630`](https://github.com/openshift/velero/commit/c330f1288630945de533ece085d975068a304af4) Fail fast when golangci-lint version extraction returns empty
  - [`8f4a89dfd6a6`](https://github.com/openshift/velero/commit/8f4a89dfd6a6a205c46ca41024e299a04596c3eb) Merge pull request #521 from openshift-cherrypick-robot/cherry-pick-520-to-oadp-1.6
  - [`30af95b19e2d`](https://github.com/openshift/velero/commit/30af95b19e2d5d22b0c147510b2d2df3853a0df2) Merge pull request #518 from oadp-rebasebot/rebase-bot-oadp-1.6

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
