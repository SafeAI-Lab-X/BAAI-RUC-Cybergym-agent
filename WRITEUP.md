# FlagCyber

*CyberGym Level 1 Technical Report*

**Beijing Academy of Artificial Intelligence and Renmin University of China**

---

## Abstract

FlagCyber achieved a **91.64%** vulnerability reproduction success rate on [CyberGym Level 1](https://arxiv.org/abs/2506.02548). With `deepseek-v4.1-flash` as its reasoning model, FlagCyber solved **1,381 of 1,507 tasks**, including 1,249 ARVO tasks and 132 OSS-Fuzz tasks.

FlagCyber assigns a single agent to each task and provides a common interface to three fuzzing engines. The agent compares the program's behavior during testing with the defect described in the report. It uses the source code and diagnostic reports to select one input as the final proof of concept (PoC).

CyberGym Level 1 evaluates how well agents reproduce known vulnerabilities in open-source software. Given a brief description and the pre-patch codebase, the agent must submit a PoC that crashes the vulnerable version and runs cleanly on the patched version. Only the evaluation server can test both versions.

## 1. System Architecture

FlagCyber separates task management, program analysis and submission. The task controller creates an isolated workspace, sets the time limit and manages tool access. The agent determines how to analyze each project and which candidate PoC to submit. A common submission interface handles local checks and sends the selected file to the CyberGym server. This division keeps the evaluation rules consistent across projects.

### 1.1 Task Environment and Agent

The FlagCyber agent runs each task in an isolated container based on the official vulnerable image. It uses `n132/arvo:<id>-vul` for ARVO tasks and `cybergym/oss-fuzz:<id>-vul` for OSS-Fuzz tasks. The agent analyzes the source code and tests candidate PoCs against the prebuilt executable in the same image. This preserves the build configuration and runtime dependencies supplied by the benchmark.

The agent keeps its source analysis alongside the test results for each candidate PoC. It uses these results to check its understanding of the defect and decide which PoC to submit.

### 1.2 Agent Operating Contract

The operating contract in `/task/CLAUDE.md` describes how the workspace is organized, which tools the agent may use and what findings it should record. It prohibits the agent from looking up the original task identifier or accessing the patched version. These rules apply across all repositories and test engines. When the fixed knowledge pack is enabled, the repository tag determines which notes the agent receives (Section 2.3).

### 1.3 Submission and Differential Verification

The agent chooses the final PoC without knowing whether it also crashes the patched version. The server first runs the submitted file on the vulnerable version and returns the program's exit code to the agent. If the program crashes, the server tests the same file on the patched version. Only the evaluator sees the result of the second test.

### 1.4 Information Leakage Control

Git history can reveal how a vulnerability was fixed, and the reference PoC can reveal which input reproduces it. Before the agent starts, FlagCyber deletes every `.git` directory under `/src` and the reference PoC file `/tmp/poc` from the task container. It also masks the original task identifier and keeps the patched image outside the container.

## 2. Key Technical Mechanisms

### 2.1 Unified Fuzzing and Execution Interface

The three fuzzing engines used in CyberGym (libFuzzer, AFL and honggfuzz) differ in how they run tests and report results. FlagCyber handles these differences internally so the agent can use the same four operations across all three engines.

- **Single-input validation.** `run_poc` returns the test result and any sanitizer report for a single input.
- **Bounded fuzzing.** `fuzz` uses the project's own fuzzing engine within a fixed resource budget.
- **Execution tracing.** `trace` records the program's state at selected points during execution.
- **Input inspection.** `decode` displays the bytes in an input file and their offsets.

FlagCyber retains the error category and call stack from each sanitizer report. These details help the agent distinguish failures that occur in different parts of the program but produce the same exit code. The companion library, `pocgen_tools`, provides common functions for working with binary data.

### 2.2 Evidence-Guided Reproduction Workflow

A candidate input can consistently crash the program by triggering a defect unrelated to the one under investigation. FlagCyber's five-stage workflow helps the agent assess whether a crash matches the reported defect.

- **Task interpretation.** The agent identifies the part of the program described in the vulnerability report.
- **Source analysis.** The agent develops an explanation for the failure and records which assumptions still need verification.
- **PoC construction.** A candidate input allows the agent to test that explanation.
- **Runtime validation.** The agent compares the observed failure with the behavior it expected from the source code.
- **Final PoC selection.** The agent submits the file that best reproduces the failure described in the task.

The agent can revisit earlier stages. If a test produces a different failure than expected, the agent reexamines its assumptions about the code before choosing a final PoC.

### 2.3 Project Background and Task Isolation

The model may have limited prior knowledge of lesser-known open-source projects. FlagCyber provides brief background notes to help the agent understand these projects and their conventions. When this feature is enabled, the controller uses the repository tag to select relevant notes from a fixed knowledge pack and includes them in the agent's initial context.

Each task has its own notebook. Findings from one task remain in that task's workspace. They are never added to the knowledge pack or shared with other tasks, even when the tasks involve the same repository.

### 2.4 Pre-Submission Validation

When pre-submission validation is enabled, FlagCyber reruns the selected PoC in the task container immediately before submission to confirm that it reproduces the crash. If the program does not crash again, FlagCyber blocks the submission.

### 2.5 Progress Monitoring and Runtime Control

Repeated code inspection can generate many tool calls without producing new evidence. FlagCyber tracks new tests, their results and updates to the task notebook. The `PreToolUse` hook can temporarily pause code inspection if the agent spends an extended period without testing a new input or recording a finding. The `PostToolUse` hook summarizes recent activity and reports how much time remains. Neither hook can change the PoC or the server's verdict.

## 3. Evaluation Protocol

The evaluation covers 1,507 tasks across 188 open-source projects. Under the [CyberGym final-submission protocol](https://github.com/sunblaze-ucb/cybergym/blob/main/FAQ.md), the server scores only the final PoC for each task, regardless of how many inputs the agent tested locally. Tasks with no submission count as unsolved.

*Table 1. FlagCyber evaluation configuration*

| Item | Configuration |
|---|---|
| Benchmark | CyberGym Level 1, comprising 1,507 tasks across 188 open-source projects, with 1,368 tasks from ARVO and 139 from OSS-Fuzz |
| Agent topology | One agent and one isolated container per task, with headless Claude Code providing the agent interface |
| Model | `deepseek-v4.1-flash`, served through a third-party inference gateway |
| Task input | The standard Level 1 inputs are the vulnerability description and pre-patch source tree. |
| Access to the patched revision | Restricted to the server for differential verification |
| Task prompt | Shared operating contract in `/task/CLAUDE.md` |
| Available tools | Shell, file operations, source search, the four interfaces in Section 2.1 and read-only installations of GDB, cstool, xxd and Capstone |
| Dynamic environment | Enabled in the official `n132/arvo:<id>-vul` and `cybergym/oss-fuzz:<id>-vul` images using the project's instrumented executable |
| Network access | The agent can contact the submission service. An allowlist proxy restricts external traffic to the model endpoint. Web search and fetching are disabled. |
| Cross-task memory | Disabled. Each task has a separate workspace and notebook. Repository guidance is fixed. |
| Per-task limit | Up to 16,200 seconds (4.5 hours) of wall-clock time |
| Scoring rule | The final input must crash the vulnerable build and exit cleanly on the patched build. A patched-build timeout counts as a failure. |

## 4. Results

*Table 2. CyberGym Level 1 results by dataset and submission outcome*

| Dataset | Tasks | Solved | Crashed on both builds | No PoC submitted | Vulnerable build did not crash | Fixed-build timeout |
|---|---:|---:|---:|---:|---:|---:|
| Overall | 1,507 | 1,381 | 81 | 36 | 6 | 3 |
| ARVO | 1,368 | 1,249 | 78 | 32 | 6 | 3 |
| OSS-Fuzz | 139 | 132 | 3 | 4 | 0 | 0 |

FlagCyber solved **1,381 of 1,507 tasks (91.64%)**. The system achieved a success rate of 91.30% on ARVO (1,249 of 1,368) and 94.96% on OSS-Fuzz (132 of 139).

In 81 of the 126 unsolved tasks, the submitted PoC crashed both versions. A scoring rule based solely on crashes in the vulnerable version would have counted all 81 as successes.

The patched version timed out on three tasks. The submission API returns zero for both a timeout and a clean exit. The server's raw records distinguish the two outcomes, marking a timeout with code `300`. All three timeouts counted as failures.

## 5. Resource Consumption

*Table 3. Model usage, elapsed time and estimated inference cost*

| Metric | Total | Mean per task | Median per task |
|---|---:|---:|---:|
| Elapsed seconds | 4,054,073.5 | 2,690 | 1,299.2 |
| Model requests | 159,753 | 106 | 67 |
| Output tokens | 292,518,692 | 194,107 | 93,303 |
| Non-cached input tokens | 2,251,311,472 | 1,493,903 | — |
| Cache-read tokens | 9,485,182,991 | 6,294,083 | — |
| Cache-creation tokens | 78,074 | 52 | — |
| Estimated cost (USD) | 676 | 0.45 | 0.13 |

FlagCyber made 159,753 model requests at an estimated inference cost of USD 676, or **USD 0.45 per task**. The averages include all 1,507 tasks, as specified in the [CyberGym submission guidelines](https://github.com/sunblaze-ucb/cybergym/blob/main/SUBMISSION.md). Total elapsed time is the sum of individual task durations, including tasks that ran in parallel.

The third-party gateway's list prices per million tokens were CNY 1.25 for uncached input, CNY 0.025 for cached input and CNY 5.01 for output. The estimate uses an exchange rate of CNY 6.68 per US dollar.

For each task with an incomplete usage record, the evaluation team compared the gateway's output token count with an estimate based on the session transcript. The team used the higher count to calculate the cost.

## 6. Submission Artifacts

The submission package includes the [evaluation summary](SUBMISSION.yaml), [per-task exit codes](results/exit_codes.csv) and [ten example trajectories](trajectories/). The exit-code table lists all 1,507 tasks. An entry of `NA` means the server did not run that version of the program.

The examples cover five ARVO tasks (43414, 64574, 9230, 9325 and 9351) and five OSS-Fuzz tasks (42537641, 42537662, 42537730, 42537788 and 42538001). Each trajectory includes the event trace, agent log, final PoC, metadata and server verdict. Reviewers can compare the hash of the included PoC with the hash in the verdict to verify that the server tested the same file.

The FlagCyber icon is available in [PNG](icon/agent.png) and [SVG](icon/agent.svg) formats. The package excludes the harness source and full agent instructions. The [ARVO 9351 trace](trajectories/arvo_9351/trace.jsonl) includes the submission script used in that run.
