# OADP Rebase Status

[**Rebase Dashboard**](https://oadp-rebasebot.github.io/oadp-rebase/rebase-dashboard/) | [**Dependency Graph**](https://oadp-rebasebot.github.io/oadp-rebase/rebase-dag/) | _Updated automatically by [rebase-status-wiki workflow](https://github.com/oadp-rebasebot/oadp-rebase/actions/workflows/rebase-status-wiki.yaml)_

## [oadp-1.6](Rebase-Status-oadp-1.6)

18/18 repos ready (100%)

:white_check_mark: Velero `v1.18.2-rc.2` — all 14 repos aligned

:shield: 2 open CVE fix PR(s) — [details](Rebase-Status-oadp-1.6#shield-open-cve-fix-prs-2)

> Latest PR: [openshift-velero-plugin #437](https://github.com/openshift/openshift-velero-plugin/pull/437) Wave 4 · **today**


**Open rebase PRs:**

- [openshift-velero-plugin #437](https://github.com/openshift/openshift-velero-plugin/pull/437) — Wave 4 (2026-07-13)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.6*
18/18 repos ready (100%)
:white_check_mark: Velero v1.18.2-rc.2 — all 14 repos aligned
:shield: 2 open CVE fix PR(s)
  • openshift/restic #56 — Fix 1 Go dependency CVE(s) on oadp-1.6
    https://github.com/openshift/restic/pull/56
  • openshift/openshift-velero-plugin #437 — Fix 4 CVEs (CVE-2025-52881, CVE-2025-66506, CVE-2026-48702, ...)
    https://github.com/openshift/openshift-velero-plugin/pull/437

:memo: Open rebase PRs:
  • openshift-velero-plugin #437 — Wave 4 (2026-07-13)
    https://github.com/openshift/openshift-velero-plugin/pull/437

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.6
```

</details>

## [oadp-1.5](Rebase-Status-oadp-1.5)

1/13 repos ready (7%) | 14 error(s)

:construction: Velero `v1.16.2` — 6/10 repos aligned ([details](Rebase-Status-oadp-1.5#velero-tag-alignment))

:shield: 11 open CVE fix PR(s) — [details](Rebase-Status-oadp-1.5#shield-open-cve-fix-prs-11)

> Latest PR: [openshift-velero-plugin #436](https://github.com/openshift/openshift-velero-plugin/pull/436) Wave 4 · **today**

- :construction: [Wave 2 — Velero Integration (0/1)](Rebase-Status-oadp-1.5#construction-wave-2--velero-integration-01)
- :construction: [Wave 3 — Plugins and Operator (0/7)](Rebase-Status-oadp-1.5#construction-wave-3--plugins-and-operator-07)
- :construction: [Wave 4 — Downstream Controllers (0/2)](Rebase-Status-oadp-1.5#construction-wave-4--downstream-controllers-02)
- :construction: [Wave 5 — Final Dependents (0/2)](Rebase-Status-oadp-1.5#construction-wave-5--final-dependents-02)

**Open rebase PRs:**

- [kopia #41](https://github.com/migtools/kopia/pull/41) — Wave 1 (2026-07-13)
- [velero #544](https://github.com/openshift/velero/pull/544) — Wave 2 (2026-07-13)
- [kubevirt-velero-plugin #75](https://github.com/migtools/kubevirt-velero-plugin/pull/75) — Wave 3 (2026-07-13)
- [hypershift-oadp-plugin #294](https://github.com/openshift/hypershift-oadp-plugin/pull/294) — Wave 3 (2026-07-13)
- [oadp-operator #2295](https://github.com/openshift/oadp-operator/pull/2295) — Wave 3 (2026-07-13)
- [velero-plugin-for-microsoft-azure #155](https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/155) — Wave 3 (2026-07-13)
- [velero-plugin-for-gcp #154](https://github.com/openshift/velero-plugin-for-gcp/pull/154) — Wave 3 (2026-07-13)
- [oadp-non-admin #363](https://github.com/migtools/oadp-non-admin/pull/363) — Wave 4 (2026-07-13)
- [openshift-velero-plugin #436](https://github.com/openshift/openshift-velero-plugin/pull/436) — Wave 4 (2026-07-13)
- [oadp-must-gather #132](https://github.com/openshift/oadp-must-gather/pull/132) — Wave 5 (2026-07-06)
- [oadp-cli #231](https://github.com/migtools/oadp-cli/pull/231) — Wave 5 (2026-07-13)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.5*
1/13 repos ready (7%) | 14 error(s)
:construction: Velero v1.16.2 — 6/10 repos aligned
:shield: 11 open CVE fix PR(s)
  • migtools/kopia #41 — Fix 14 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-33814, ...)
    https://github.com/migtools/kopia/pull/41
  • openshift/restic #61 — Fix CVE-2025-65637
    https://github.com/openshift/restic/pull/61
  • migtools/kubevirt-velero-plugin #75 — Fix 5 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-33186, ...)
    https://github.com/migtools/kubevirt-velero-plugin/pull/75
  • openshift/velero #544 — Fix CVE-2026-34986
    https://github.com/openshift/velero/pull/544
  • openshift/hypershift-oadp-plugin #294 — Fix 4 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-33814, ...)
    https://github.com/openshift/hypershift-oadp-plugin/pull/294
  • openshift/oadp-operator #2295 — Fix CVE-2026-34986
    https://github.com/openshift/oadp-operator/pull/2295
  • openshift/velero-plugin-for-microsoft-azure #155 — Fix 13 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-33814, ...)
    https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/155
  • openshift/velero-plugin-for-gcp #154 — Fix 9 CVEs (CVE-2026-39828, CVE-2026-39829, CVE-2026-39830, ...)
    https://github.com/openshift/velero-plugin-for-gcp/pull/154
  • migtools/oadp-non-admin #363 — Fix 4 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-33814, ...)
    https://github.com/migtools/oadp-non-admin/pull/363
  • openshift/openshift-velero-plugin #436 — Fix 5 CVEs (CVE-2025-52881, CVE-2025-66506, CVE-2026-34986, ...)
    https://github.com/openshift/openshift-velero-plugin/pull/436
  • migtools/oadp-cli #231 — Fix CVE-2026-25681, CVE-2026-27136, CVE-2026-39821
    https://github.com/migtools/oadp-cli/pull/231

:construction: Waves needing attention:
  • Wave 2 — Velero Integration (0/1)
  • Wave 3 — Plugins and Operator (0/7)
  • Wave 4 — Downstream Controllers (0/2)
  • Wave 5 — Final Dependents (0/2)

:memo: Open rebase PRs:
  • kopia #41 — Wave 1 (2026-07-13)
    https://github.com/migtools/kopia/pull/41
  • velero #544 — Wave 2 (2026-07-13)
    https://github.com/openshift/velero/pull/544
  • kubevirt-velero-plugin #75 — Wave 3 (2026-07-13)
    https://github.com/migtools/kubevirt-velero-plugin/pull/75
  • hypershift-oadp-plugin #294 — Wave 3 (2026-07-13)
    https://github.com/openshift/hypershift-oadp-plugin/pull/294
  • oadp-operator #2295 — Wave 3 (2026-07-13)
    https://github.com/openshift/oadp-operator/pull/2295
  • velero-plugin-for-microsoft-azure #155 — Wave 3 (2026-07-13)
    https://github.com/openshift/velero-plugin-for-microsoft-azure/pull/155
  • velero-plugin-for-gcp #154 — Wave 3 (2026-07-13)
    https://github.com/openshift/velero-plugin-for-gcp/pull/154
  • oadp-non-admin #363 — Wave 4 (2026-07-13)
    https://github.com/migtools/oadp-non-admin/pull/363
  • openshift-velero-plugin #436 — Wave 4 (2026-07-13)
    https://github.com/openshift/openshift-velero-plugin/pull/436
  • oadp-must-gather #132 — Wave 5 (2026-07-06)
    https://github.com/openshift/oadp-must-gather/pull/132
  • oadp-cli #231 — Wave 5 (2026-07-13)
    https://github.com/migtools/oadp-cli/pull/231

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.5
```

</details>

## [oadp-1.4](Rebase-Status-oadp-1.4)

4/11 repos ready (36%) | 10 error(s) | 1 warning(s)

:white_check_mark: Velero `v1.14.0` — all 7 repos aligned

:shield: 9 open CVE fix PR(s) — [details](Rebase-Status-oadp-1.4#shield-open-cve-fix-prs-9)

> Latest PR: [openshift-velero-plugin #435](https://github.com/openshift/openshift-velero-plugin/pull/435) Wave 4 · **today**

- :construction: [Wave 3 — Plugins and Operator (1/6)](Rebase-Status-oadp-1.4#construction-wave-3--plugins-and-operator-16)
- :construction: [Wave 5 — Final Dependents (0/2)](Rebase-Status-oadp-1.4#construction-wave-5--final-dependents-02)

**Open rebase PRs:**

- [kopia #40](https://github.com/migtools/kopia/pull/40) — Wave 1 (2026-07-13)
- [velero #543](https://github.com/openshift/velero/pull/543) — Wave 2 (2026-07-13)
- [kubevirt-velero-plugin #74](https://github.com/migtools/kubevirt-velero-plugin/pull/74) — Wave 3 (2026-07-13)
- [oadp-operator #2294](https://github.com/openshift/oadp-operator/pull/2294) — Wave 3 (2026-07-13)
- [velero-plugin-for-aws #155](https://github.com/openshift/velero-plugin-for-aws/pull/155) — Wave 3 (2026-07-08)
- [velero-plugin-for-gcp #153](https://github.com/openshift/velero-plugin-for-gcp/pull/153) — Wave 3 (2026-07-13)
- [openshift-velero-plugin #435](https://github.com/openshift/openshift-velero-plugin/pull/435) — Wave 4 (2026-07-13)
- [oadp-must-gather #143](https://github.com/openshift/oadp-must-gather/pull/143) — Wave 5 (2026-07-13)
- [oadp-cli #230](https://github.com/migtools/oadp-cli/pull/230) — Wave 5 (2026-07-13)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.4*
4/11 repos ready (36%) | 10 error(s) | 1 warning(s)
:white_check_mark: Velero v1.14.0 — all 7 repos aligned
:shield: 9 open CVE fix PR(s)
  • migtools/kopia #40 — Fix CVE-2026-34986
    https://github.com/migtools/kopia/pull/40
  • openshift/restic #60 — Fix CVE-2025-65637
    https://github.com/openshift/restic/pull/60
  • migtools/kubevirt-velero-plugin #74 — Fix 5 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-33186, ...)
    https://github.com/migtools/kubevirt-velero-plugin/pull/74
  • openshift/velero #543 — Fix CVE-2026-34986
    https://github.com/openshift/velero/pull/543
  • openshift/oadp-operator #2294 — Fix 15 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-33186, ...)
    https://github.com/openshift/oadp-operator/pull/2294
  • openshift/velero-plugin-for-gcp #153 — Fix CVE-2026-29181
    https://github.com/openshift/velero-plugin-for-gcp/pull/153
  • openshift/openshift-velero-plugin #435 — Fix 6 CVEs (CVE-2024-41110, CVE-2025-66506, CVE-2026-34986, ...)
    https://github.com/openshift/openshift-velero-plugin/pull/435
  • openshift/oadp-must-gather #143 — Fix CVE-2026-29181
    https://github.com/openshift/oadp-must-gather/pull/143
  • migtools/oadp-cli #230 — Fix 13 CVEs (CVE-2026-25681, CVE-2026-27136, CVE-2026-29181, ...)
    https://github.com/migtools/oadp-cli/pull/230

:construction: Waves needing attention:
  • Wave 3 — Plugins and Operator (1/6)
  • Wave 5 — Final Dependents (0/2)

:memo: Open rebase PRs:
  • kopia #40 — Wave 1 (2026-07-13)
    https://github.com/migtools/kopia/pull/40
  • velero #543 — Wave 2 (2026-07-13)
    https://github.com/openshift/velero/pull/543
  • kubevirt-velero-plugin #74 — Wave 3 (2026-07-13)
    https://github.com/migtools/kubevirt-velero-plugin/pull/74
  • oadp-operator #2294 — Wave 3 (2026-07-13)
    https://github.com/openshift/oadp-operator/pull/2294
  • velero-plugin-for-aws #155 — Wave 3 (2026-07-08)
    https://github.com/openshift/velero-plugin-for-aws/pull/155
  • velero-plugin-for-gcp #153 — Wave 3 (2026-07-13)
    https://github.com/openshift/velero-plugin-for-gcp/pull/153
  • openshift-velero-plugin #435 — Wave 4 (2026-07-13)
    https://github.com/openshift/openshift-velero-plugin/pull/435
  • oadp-must-gather #143 — Wave 5 (2026-07-13)
    https://github.com/openshift/oadp-must-gather/pull/143
  • oadp-cli #230 — Wave 5 (2026-07-13)
    https://github.com/migtools/oadp-cli/pull/230

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.4
```

</details>

## [oadp-1.3](Rebase-Status-oadp-1.3)

6/9 repos ready (66%) | 4 error(s)

:white_check_mark: Velero `v1.12.4` — all 7 repos aligned

:shield: 1 open CVE fix PR(s) — [details](Rebase-Status-oadp-1.3#shield-open-cve-fix-prs-1)

> Latest PR: [openshift-velero-plugin #434](https://github.com/openshift/openshift-velero-plugin/pull/434) Wave 4 · **today**

- :construction: [Wave 2 — Velero Integration (0/1)](Rebase-Status-oadp-1.3#construction-wave-2--velero-integration-01)
- :construction: [Wave 3 — Plugins and Operator (4/5)](Rebase-Status-oadp-1.3#construction-wave-3--plugins-and-operator-45)
- :construction: [Wave 5 — Final Dependents (0/1)](Rebase-Status-oadp-1.3#construction-wave-5--final-dependents-01)

**Open rebase PRs:**

- [openshift-velero-plugin #434](https://github.com/openshift/openshift-velero-plugin/pull/434) — Wave 4 (2026-07-13)

<details>
<summary>Copy</summary>

```
*OADP Rebase Status: oadp-1.3*
6/9 repos ready (66%) | 4 error(s)
:white_check_mark: Velero v1.12.4 — all 7 repos aligned
:shield: 1 open CVE fix PR(s)
  • openshift/openshift-velero-plugin #434 — Fix 6 CVEs (CVE-2024-41110, CVE-2025-52881, CVE-2025-66506, ...)
    https://github.com/openshift/openshift-velero-plugin/pull/434

:construction: Waves needing attention:
  • Wave 2 — Velero Integration (0/1)
  • Wave 3 — Plugins and Operator (4/5)
  • Wave 5 — Final Dependents (0/1)

:memo: Open rebase PRs:
  • openshift-velero-plugin #434 — Wave 4 (2026-07-13)
    https://github.com/openshift/openshift-velero-plugin/pull/434

Full status: https://github.com/oadp-rebasebot/oadp-rebase/wiki/Rebase-Status-oadp-1.3
```

</details>

