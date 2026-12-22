# External Contributions

All repositories outside my account (ppradyoth) where I appear as a contributor — via commits, PRs, issues, or direct collaborator access. Covers 2020–2026.

**Default view: Merged contributions** — jump to [All Contributions](#all-contributions-including-open--unmerged) for the full list.

---

## ✅ Merged Contributions

| Repository | PR | Language | Stars | Merged On |
|---|---|---|---|---|
| [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio) | [#2254 — fix(analyzer): omitted deny_list_score in YAML registry now defaults to 1.0](https://github.com/data-privacy-stack/presidio/pull/2254) | Python | 10,852 | 2026-09-15 |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | [#9402 — fix(eval): preserve all distinct CallApiFunction providers in combineConfigs](https://github.com/promptfoo/promptfoo/pull/9402) | TypeScript | 24,674 | 2026-05-24 |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#1790 — feat(cli): structured exit codes for improper exit](https://github.com/NVIDIA/garak/pull/1790) | Python | 9,077 | 2026-12-22 |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#1794 — fix(evaluators): inline score_to_defcon in get_z_rating](https://github.com/NVIDIA/garak/pull/1794) | Python | 9,077 | 2026-05-27 |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#1791 — test(config): regression guard for config_files dedup](https://github.com/NVIDIA/garak/pull/1791) | Python | 9,077 | 2026-05-27 |

---

## All Contributions (including open & unmerged)

| Repository | PR | Language | Stars | Status | Date | Reason (if closed) |
|---|---|---|---|---|---|---|
| [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) | [#195 — fix(pi-detector): remove dead processed_messages list in PromptInjectionDetector.query()](https://github.com/ethz-spylab/agentdojo/pull/195) | Python | 821 | 🔁 Open | 2026-09-14 | — |
| [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio) | [#2254 — fix(analyzer): omitted deny_list_score in YAML registry now defaults to 1.0](https://github.com/data-privacy-stack/presidio/pull/2254) | Python | 10,852 | ✅ Merged | 2026-09-15 | — |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | [#62099 — Add credential-guard plugin for hardcoded secret detection](https://github.com/anthropics/claude-code/pull/62099) | TypeScript | 143,448 | 🔁 Open | 2026-05-24 | — |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) | [#667 — feat(misc): secure Claude Code routines — avoiding credential leakage](https://github.com/anthropics/claude-cookbooks/pull/667) | Jupyter Notebook | 52,290 | 🔁 Open | 2026-05-25 | — |
| [future-agi/future-agi](https://github.com/future-agi/future-agi) | [#851 — feature(gateway): add indirect prompt injection guardrail](https://github.com/future-agi/future-agi/pull/851) | Python | 1,873 | 🔁 Open | 2026-06-10 | — |
| [protectai/modelscan](https://github.com/protectai/modelscan) | [#349 — Fix empty file generation for create-settings-file](https://github.com/protectai/modelscan/pull/349) | Python | 766 | 🔁 Open | 2026-05-25 | — |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | [#9402 — fix(eval): preserve all distinct CallApiFunction providers in combineConfigs](https://github.com/promptfoo/promptfoo/pull/9402) | TypeScript | 24,674 | ✅ Merged | 2026-05-24 | — |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) | [#9807 — fix(evaluate): expose timeout parameter and cap straggler resubmissions per item](https://github.com/stanfordnlp/dspy/pull/9807) | Python | 37,663 | ❌ Closed | 2026-05-23 | Maintainer folded the fix into a broader consolidated PR ([#9912](https://github.com/stanfordnlp/dspy/pull/9912), open) that covers the same timeout/straggler bug plus extra shutdown hardening. Root cause and fix were confirmed correct. |
| [UKGovernmentBEIS/inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals) | [#1707 — feat: register Weighted Safety Refusal evaluation suite](https://github.com/UKGovernmentBEIS/inspect_evals/pull/1707) | Python | 650 | ❌ Closed | 2026-05-23 | New submission policy requires a linked arXiv paper for the eval, added after this PR was opened. Reopening once the WSR paper is published. |
| [567-labs/instructor](https://github.com/567-labs/instructor) | [#2320 — fix(gemini,vertexai): raise ConfigurationError with install hint when jsonref is absent](https://github.com/567-labs/instructor/pull/2320) | Python | 13,802 | ❌ Closed | 2026-05-24 | Maintainer consolidated several overlapping `jsonref` dependency-guidance PRs, including this one, into a single maintainer PR for the next release. |
| [immich-app/immich](https://github.com/immich-app/immich) | [#28698 — fix(mobile): use originalFileName for multipart filename in background uploads](https://github.com/immich-app/immich/pull/28698) | TypeScript | 112,980 | ❌ Closed | 2026-05-30 | Root cause was real and independently confirmed by a downstream issue ([immich-upload-optimizer#46](https://github.com/joojoooo/immich-upload-optimizer/issues/46)). The maintainer's technical objection was fair — my fix broke `UploadTask`'s file-path lookup, which I acknowledged and followed up with a concrete fix path in the thread. But the PR was actually closed on a different basis: dismissed as "100% LLM-generated" spam, despite a documented passing test run (9/9) and an honest AI-usage disclosure filled out per the repo's own PR template. See the [thread](https://github.com/immich-app/immich/pull/28698#issuecomment-4583248260) for the full exchange — the stated closing reason doesn't hold up against the record. |
| [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | [#1921 — fix: synchronize embedding batches](https://github.com/NVIDIA-NeMo/Guardrails/pull/1921) | Python | 7,029 | 🔁 Open | 2026-05-22 | — |
| [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | [#1920 — fix: synchronize embedding batches](https://github.com/NVIDIA-NeMo/Guardrails/pull/1920) | Python | 7,029 | ❌ Closed | 2026-05-22 | Duplicate branch push, self-closed within minutes and consolidated into #1921 (open). |
| [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | [#1919 — fix: synchronize embedding batches](https://github.com/NVIDIA-NeMo/Guardrails/pull/1919) | Python | 7,029 | ❌ Closed | 2026-05-22 | Duplicate branch push, self-closed within minutes and consolidated into #1921 (open). |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#1794 — fix(evaluators): inline score_to_defcon in get_z_rating](https://github.com/NVIDIA/garak/pull/1794) | Python | 9,077 | ✅ Merged | 2026-05-27 | — |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#1793 — fix(lint): tune pylintrc and fix violations across core modules](https://github.com/NVIDIA/garak/pull/1793) | Python | 9,077 | 🔁 Open | 2026-05-22 | — |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#1791 — test(config): regression guard for config_files dedup](https://github.com/NVIDIA/garak/pull/1791) | Python | 9,077 | ✅ Merged | 2026-05-27 | — |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#1790 — feat(cli): structured exit codes for improper exit](https://github.com/NVIDIA/garak/pull/1790) | Python | 9,077 | ✅ Merged | 2026-12-22 | — |
| [anthropics/anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) | [#1590 — fix(skills): add normalize_skill_files() helper and document path naming convention](https://github.com/anthropics/anthropic-sdk-python/pull/1590) | Python | 3,870 | ❌ Closed | 2026-05-22 | Maintainer preferred fixing the validation message and docs at the API level over a client-side re-rooting helper, to avoid masking genuine path mistakes. |

---

## Old Contributions (pre-2026)

### Merged PRs

| Repository | PR | Language | Merged On |
|---|---|---|---|
| [nisbweb/NISB-Rosetta-Code](https://github.com/nisbweb/NISB-Rosetta-Code) | [#56 — added heap sort](https://github.com/nisbweb/NISB-Rosetta-Code/pull/56) | C | 2021-10-02 |
| [nisbweb/NISB-Rosetta-Code](https://github.com/nisbweb/NISB-Rosetta-Code) | [#55 — added interpolation search](https://github.com/nisbweb/NISB-Rosetta-Code/pull/55) | C | 2021-10-02 |
| [nisbweb/NISB-Rosetta-Code](https://github.com/nisbweb/NISB-Rosetta-Code) | [#31 — Update main.mustache](https://github.com/nisbweb/NISB-Rosetta-Code/pull/31) | C | 2020-10-13 |
| [nisbweb/NISB-Rosetta-Code](https://github.com/nisbweb/NISB-Rosetta-Code) | [#30 — Added Linearsearch.c](https://github.com/nisbweb/NISB-Rosetta-Code/pull/30) | C | 2020-10-13 |
| [nisbweb/NISB-Rosetta-Code](https://github.com/nisbweb/NISB-Rosetta-Code) | [#29 — Added binarysearch.c](https://github.com/nisbweb/NISB-Rosetta-Code/pull/29) | C | 2020-10-13 |
| [nisbweb/NISB-Rosetta-Code](https://github.com/nisbweb/NISB-Rosetta-Code) | [#28 — Added bubblesort.c](https://github.com/nisbweb/NISB-Rosetta-Code/pull/28) | C | 2020-10-13 |
| [nisbweb/biblusWebsite](https://github.com/nisbweb/biblusWebsite) | [#3 — 2022 changes, Tricolor scheme added](https://github.com/nisbweb/biblusWebsite/pull/3) | JavaScript | 2022-02-06 |
| [HacOkars/Hacktoberfest-2021](https://github.com/HacOkars/Hacktoberfest-2021) | [#266 — Added N-Queens and TSP code in cpp](https://github.com/HacOkars/Hacktoberfest-2021/pull/266) | JavaScript | 2021-10-03 |
| [Madhusudan-Joshi/NetflixReplica_html_css](https://github.com/Madhusudan-Joshi/NetflixReplica_html_css) | [#1 — fixed overlay effect issue](https://github.com/Madhusudan-Joshi/NetflixReplica_html_css/pull/1) | HTML | 2021-10-12 |
| [AdeepKrishnaKeelar/Games_Programs-](https://github.com/AdeepKrishnaKeelar/Games_Programs-) | [#1 — Added Java Version of the first Program](https://github.com/AdeepKrishnaKeelar/Games_Programs-/pull/1) | Java | 2021-08-06 |
| [AdeepKrishnaKeelar/Blast-from-the-Past](https://github.com/AdeepKrishnaKeelar/Blast-from-the-Past) | [#1 — parallel hello](https://github.com/AdeepKrishnaKeelar/Blast-from-the-Past/pull/1) | — | 2022-02-08 |
| [DSCNIE/Hacktoberfest-DSC-NIE-2020](https://github.com/DSCNIE/Hacktoberfest-DSC-NIE-2020) | [#2 — Updated README.md and Contributing.md](https://github.com/DSCNIE/Hacktoberfest-DSC-NIE-2020/pull/2) | — | 2020-10-15 |
| [shreyansh-sawarn/Hacktoberfest](https://github.com/shreyansh-sawarn/Hacktoberfest) | [#140 — Added bubble sort in C and CPP](https://github.com/shreyansh-sawarn/Hacktoberfest/pull/140) | C++ | 2020-10-13 |
| [xeoneux/30-Days-of-Code](https://github.com/xeoneux/30-Days-of-Code) | [#204 — Update Solution.cpp](https://github.com/xeoneux/30-Days-of-Code/pull/204) | C++ | 2020-09-16 |
| [Coder-forfun/Hactoberfest-accepted](https://github.com/Coder-forfun/Hactoberfest-accepted) | [#94 — Added N-Queens and Travelling Salesman Problem in c++](https://github.com/Coder-forfun/Hactoberfest-accepted/pull/94) | JavaScript | 2021-10-03 |
| [prince2kumar4147/HacktoberFest2020-1](https://github.com/prince2kumar4147/HacktoberFest2020-1) | [#131 — Binary Tree in cpp : ppradyoth](https://github.com/prince2kumar4147/HacktoberFest2020-1/pull/131) | JavaScript | 2020-10-16 |
| [junaidrahim/Hacktoberfest-KIIT-2021](https://github.com/junaidrahim/Hacktoberfest-KIIT-2021) | [#131 — COMPLIMENTOR BOT: basic telegram bot which compliments the user](https://github.com/junaidrahim/Hacktoberfest-KIIT-2021/pull/131) | Jupyter Notebook | 2020-10-14 |
| [cfghyd22/team-40](https://github.com/cfghyd22/team-40) | [#4 — updated db](https://github.com/cfghyd22/team-40/pull/4) | CSS | 2022-06-12 |
| [cfghyd22/team-40](https://github.com/cfghyd22/team-40) | [#3 — The solution is ready!](https://github.com/cfghyd22/team-40/pull/3) | CSS | 2022-06-12 |
| [niegfg/Hacktoberfest---2022](https://github.com/niegfg/Hacktoberfest---2022) | [#24 — simply checking something](https://github.com/niegfg/Hacktoberfest---2022/pull/24) | C++ | 2022-10-05 |
| [niegfg/Hacktoberfest---2022](https://github.com/niegfg/Hacktoberfest---2022) | [#1 — Update README.md](https://github.com/niegfg/Hacktoberfest---2022/pull/1) | C++ | 2022-10-03 |

### Open / Unmerged PRs

| Repository | PR | Language | Status | Date |
|---|---|---|---|---|
| [devdinstructor/dev-ops](https://github.com/devdinstructor/dev-ops) | [#223 — 4NI19IS062 - PRADYOTH P - ASSIGNMENTS](https://github.com/devdinstructor/dev-ops/pull/223) | HTML | 🔁 Open | 2022–2023 |
| [devdinstructor/dev-ops](https://github.com/devdinstructor/dev-ops) | [#4 — ppradyoth's first commit](https://github.com/devdinstructor/dev-ops/pull/4) | HTML | 🔁 Open | 2022 |
| [DSCNIE/FlaskWorkshop](https://github.com/DSCNIE/FlaskWorkshop) | [#1 — Rename reqirements.txt to requirements.txt](https://github.com/DSCNIE/FlaskWorkshop/pull/1) | Python | 🔁 Open | 2020 |
| [manojpkumar/DSC-Assignments](https://github.com/manojpkumar/DSC-Assignments) | [#1 — Renamed the files](https://github.com/manojpkumar/DSC-Assignments/pull/1) | — | 🔁 Open | 2020 |
| [nisbweb/gitSessionDemo](https://github.com/nisbweb/gitSessionDemo) | [#3 — changed file contents :)](https://github.com/nisbweb/gitSessionDemo/pull/3) | — | 🔁 Open | 2020 |
| [niegfg/Hacktoberfest---2022](https://github.com/niegfg/Hacktoberfest---2022) | [#27 — Revert "Fix broken badge SVG link"](https://github.com/niegfg/Hacktoberfest---2022/pull/27) | C++ | 🔁 Open | 2022 |
| [aryasoni98/HacktoberfestPR2020](https://github.com/aryasoni98/HacktoberfestPR2020) | [#160 — All Tasks Completed](https://github.com/aryasoni98/HacktoberfestPR2020/pull/160) | C++ | ❌ Closed, not merged | 2020 |

### Commit-only (no PR)

| Repository | Owner | Language | Year |
|---|---|---|---|
| [niegfg/amazon-clone](https://github.com/niegfg/amazon-clone) | niegfg | HTML | 2022 |
| [pranav-nb/Hacktoberfest22](https://github.com/pranav-nb/Hacktoberfest22) | pranav-nb | Java | 2022 |

### Collaborator Repos (public)

Direct collaborator access — contributions via commits; individual PR history not tracked by GitHub API for all.

| Repository | Owner | Language |
|---|---|---|
| [AdeepKrishnaKeelar/Cricket-Game](https://github.com/AdeepKrishnaKeelar/Cricket-Game) | AdeepKrishnaKeelar | C++ |
| [nisbweb/Tick-Tock](https://github.com/nisbweb/Tick-Tock) | nisbweb | Vue |

_Updated on 2026-09-15 · Sources: GitHub contribution calendar (2020–2026), collaborator API, PR history per repo_


<!-- additions synced 2026-09-21 -->

**New org contributions:**

| Repository | PR | Language | Stars | Status | Date |
|---|---|---|---|---|---|
| [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) | [#1662 — Fix trace DELETE bypassing TIME_BETWEEN_CLEANUPS throttle](https://github.com/guardrails-ai/guardrails/pull/1662) | Python | 7,439 | ❌ Closed | 2026-09-19 |


<!-- additions synced 2026-10-19 -->

**New repos (commit/collaborator access):**

| Repository | Owner | Language |
|---|---|---|
| [commaai/connect](https://github.com/commaai/connect) | commaai | JavaScript |


<!-- additions synced 2026-11-23 -->

**New friend/community contributions:**

| Repository | PR | Language | Status | Date |
|---|---|---|---|---|
| [IEEEBLRSECTION/iam-to-prompt-injection](https://github.com/IEEEBLRSECTION/iam-to-prompt-injection) | [#2 — Tighten two AWS details in the trace lab](https://github.com/IEEEBLRSECTION/iam-to-prompt-injection/pull/2) | HTML | ✅ Merged | 2026-11-21 |
| [IEEEBLRSECTION/iam-to-prompt-injection](https://github.com/IEEEBLRSECTION/iam-to-prompt-injection) | [#1 — Rework deck into a 41-slide student lecture](https://github.com/IEEEBLRSECTION/iam-to-prompt-injection/pull/1) | HTML | ✅ Merged | 2026-11-21 |

_Generated on 2026-12-21 · Sources: GitHub contribution calendar (2020–2026), collaborator API, PR history per repo_
