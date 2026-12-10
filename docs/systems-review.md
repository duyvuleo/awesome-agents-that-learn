# Systems source review

[Overview](../README.md) · [Systems catalog](systems.md) · [Paper-review notes](review-log.md)

Reviewed 2026-10-28. This pass adds **23 software records** alongside the existing 83 research works: 13 research implementations, three optimization frameworks, three memory libraries, two training frameworks, and two agent applications. Paper–software links describe relationships, not additional independent findings.

## Method and inspection boundary

Start with the author repositories linked by the literature, then inspect official README/setup documentation, related official product docs, and the repository license file. Add standalone projects only when their documentation establishes a relevant persistent-memory, skill, optimization, or training mechanism. Source URLs are retained per entry.

The review inspected public source documentation and licensing metadata. No project was installed, no research code or model training was run, no checkpoints were downloaded, and no published benchmark was reproduced. Observations concern current official sources on the review date; they are not pinned paper-reproduction environments. Missing software release dates were not inferred from paper dates, repository creation, or inspection time.

## Material distinctions

| Systems | What the review preserves |
| --- | --- |
| Voyager, ExpeL, Agent Workflow Memory, ReasoningBank, MemRL | Research integrations and environment-specific learning loops, with model feedback and setup constraints. Memory-utility reinforcement learning in MemRL is separate from training the reasoning model. |
| DSPy, GEPA, EvoAgentX | Configurable optimization frameworks. Task data, evaluation functions, and an externally configured search process still determine what improves. |
| ADAS, AFlow | Externally specified search over agents/workflows. AFlow's README notes possible operator bugs after migration from MetaGPT. |
| Darwin Gödel Machine, HyperAgents, SICA | Released research implementations of code/agent evolution, with fixed outer evaluation constraints. HyperAgents' source license is CC-BY-NC-SA-4.0; no external experiment-log audit was performed. |
| SEAL, SkillRL, Agent0, Absolute Zero | Actual model-training/adaptation pipelines with documented runtime and compute requirements. Agent0's language subproject differs from Agent0-VL; its workflow includes manual checkpoint selection. Absolute Zero distinguishes a paper branch from newer development. |
| Letta Code | Current Letta source and a MemGPT-lineage successor. The older Letta V1 server is retired; current memory, skill, and mod behavior is not the original MemGPT experiment. |
| Mem0 | Public SDK/server and managed-platform capabilities remain distinct. Current headline scores include proprietary platform optimizations and should not be attributed unchanged to the SDK. |
| A-MEM | Reusable memory library distinguished from the separate repository used for paper-result reproduction. |
| LangMem | Memory/consolidation and prompt-optimization support, with storage configuration affecting durability. The quickstart's in-process store does not survive restart. |
| Hermes Agent | Upstream application with documented persistent skills/memory. It is not the experimental Hermes+ modification in PAST-Bench. |
| Agent Lightning v1.0 | Current training architecture differs from legacy v0.x. Its linked v1.0 report remains a literature lead; no nonexistent catalog paper ID is invented. |

These observations are supported by the primary links attached to each [system entry](systems.md). Marketing claims of universal improvement, perfect recall, or production readiness were not adopted.

## Licensing and availability

License labels come from inspected repository license files, including public GitHub license metadata/content where useful. They concern those source files. Model checkpoints, datasets, dependencies, and hosted services may have separate terms. This is not a license-compatibility audit.

A code repository, an installable package, a working local setup, a replicated paper score, and deployment validation are different facts. All entries currently use `review_depth: project` and `execution_status: not-run`. Public-source checks assess reachability separately from scientific or runtime validation.

## Coverage and maintenance

This is a focused software companion to the literature rather than an exhaustive agent-platform directory. Generic fixed agent frameworks are not included merely because they can use tools or memory. Revisit repository redirects, current architecture, licensing, runtime requirements, and paper relationships during later maintenance. Update the existing system record when its source moves; do not create a duplicate to inflate coverage.

## 2026-11-05 — Exo research snapshot

Added one [Exo software record](systems.md#system-exo), bringing the software catalog to 24. The paper-cited c5c1963 snapshot’s README and MIT license were inspected alongside current official documentation. Requirements describe that research snapshot; current docs identify its self-evolving harness as an earlier experiment and warn that installation documentation remains incomplete.

The record distinguishes documented code editing and recovery from tested safety: the paper’s default guardian checks builds, and its protection argument assumes authority boundaries not enforced by the broadly writable development setup. No software was installed or executed. All 23 earlier inspection dates and execution records were preserved.

## 2026-11-09 — ReasoningBank artifact clarification

Re-read the official README and Apache-2.0 license at the current repository revision `ed80611788292ea739f1effd31f16c53823b8a0d`. The release documents WebArena and SWE-Bench integrations, provider access, BrowserGym/Docker requirements, and a vendored WebArena harness with shopping-annotation, wishlist-evaluation and interaction fixes. Updated the relationship note to distinguish this current release from the paper's evaluated revision. This remains source inspection only; no install, benchmark run or independent reproduction. The 2026-10-28 inspection record remains historical.

## 2026-11-09 — ExpeL memory-path correction

Re-read ExpeL's official README and Apache-2.0 license alongside the full paper. Corrected the software description: the studied inference path retrieves similar successful trajectories and supplies the entire extracted insight list; extra insight retrieval is a proposed extension for larger stores. Recorded the paper's stronger insight model and environment feedback. This is source inspection only; no installation, data download, model execution or result reproduction. The earlier inspection remains historical.

## 2026-11-13 — Context Language Models research implementation

Added one [CLM software record](systems.md#system-context-language-models), bringing the software catalog to 25. The author-linked source at 483198229ab7b90c0eed4651306ab3b3505aaf50 provides a mirrored-context Harbor harness and a reusable skill-evolution workflow with candidate validation, development-set selection, archives and resume. Its top-level license is CC BY-NC 4.0, distinct from the paper license; Python 3.12–3.13, Harbor and model/tool-serving requirements were checked in primary documentation.

Current serving adapters and defaults differ from the v1 experiment descriptions, and RL integration is partial. The inspected release is not a pinned reproduction of every paper result. Preserved all 24 earlier source-inspection dates and execution records. No software, model, training pipeline or benchmark was installed or executed.

## 2026-11-17 — MAPE memory-program evolution framework

Added the [official MAPE framework](systems.md#system-mape), bringing software records to 26, separately from 201 research works. The author-linked source at `9d356362094b1048a05655002059a191c8ff3d22` documents a reusable memory lifecycle, program search/archive, repair, diagnosis, Pareto selection, baseline adapters and experiment runners. The paper and software are one research program, not independent findings.

The actual license identifies Apache-2.0 for project-owned code; NOTICE and third-party notes retain separate upstream terms. Python 3.12+, uv, Linux/Singularity, model endpoints and search-specific Claude Code/API requirements were inspected. The root environment is an application rather than a buildable package. Current documentation discloses three historical prompt passages rewritten for release; only one selected final program is bundled, without results, retrieval traces or caches. Runtime isolation, exact historical execution and paper-result reproduction were not verified. All 25 earlier source-inspection dates and execution records remain unchanged; nothing was installed or executed.

## 2026-11-19 — Artifact availability follow-up

Full primary-source reviews of CLAM, Context–Weight Adaptation and Experience Rot did not establish author-linked research implementations with inspectable licenses and installation manifests. Their paper records retain unknown artifact status; no additional software record was inferred from a framework description, cited dependency or article license. All twenty-six historical system inspections and execution statuses remain unchanged. No software or model was installed or executed.

## 2026-11-20 — Research-artifact boundaries

Inspected the author-linked Self-Organized Learning repository at `882f6c70dc483aee396c4fe9d63f89253fbbb877`, including README, setup and requirements. Its public research implementation has an unresolved code license and no independently established mapping to every historical paper run; these limits are recorded in the paper's artifact note. Resolution Hypothesis and Skill Staleness did not establish paper-specific executable releases with inspectable licenses and setup. No new software record was added. All twenty-six existing system records retain their inspection dates and not-run status; no software or dataset was installed or executed.

## 2026-11-21 — Licensed research bundles and runtime boundaries

Inspected DCPS's MIT license, notices, audit documentation and setup manifests at `1a4e51cd8df766aa269496e409648e971be9f6c5`, and BRIDGE's Apache-2.0 license, README, requirements and multi-turn runner source at `e9652c4984880787599df3117fde8fd5a0c0af46`. Both are linked as paper artifacts; current documentation and source do not establish exact historical execution or result reproduction. Safe Personal RSI did not establish an official executable release, license or installation manifest. No additional system record was added, and all twenty-six existing inspections and not-run statuses remain unchanged. No software was installed or executed.

## 2026-11-22 — Infrastructure and recovery-program artifact boundaries

GRAFT's author-linked anonymous page returned an HTTP-200 application shell without verified repository files, license or setup. RSIBench-Infra's official project marks code as coming soon; RoboCoEvo did not establish an official executable release. No system record or runtime validation was inferred from paper descriptions, open-weight dependencies, OCI submission design or simulator experiments. All twenty-six existing system inspections and execution records remain unchanged. No software, container, model, kernel or robot was installed or executed.

## 2026-11-23 — Formal specification and historical implementations

The original Gödel-machine report and author page describe a formal architecture and separately link later implementation papers. They do not establish an executable artifact, code license, installable requirements or reproduction for the reviewed arXiv v5. Those later implementations remain separate leads. No new system record was added; all twenty-six existing system inspections and not-run statuses remain unchanged. No software or prover was installed or executed.

## 2026-11-24 — Memory and skill research artifacts

Inspected GrepMem's actual MIT license, third-party notices, README, method/setup documentation and requirements at `b7e3744c2f7489feac4060b379be6936960dc7bd`. Client, GPU-serving/training and dense-retrieval dependencies remain separate; its quickstart uses the base policy and trained-checkpoint links are not public in the inspected docs. Inspected SkillDiff's MIT license, requirements, README, experiment setup and selected pipeline source at `db2cdbde29e752ebc9cc81817f17400b64056c40`. Plotting supplied curve values does not reconstruct the unbundled original skills, raw judgments or agent runs. SkillPlumber promises a later release without establishing an official executable artifact. These are paper-specific artifact notes, not additional independent software records. All twenty-six existing system inspections and not-run statuses remain unchanged; nothing was installed or executed.

## 2026-11-25 — Benchmark release and robotic project boundaries

Inspected CoEvoBench's actual MIT license, retained third-party notices, Python manifest, README, protocol and operations documentation at `d39a924c8985806933c94777d8e969d6e756262c`. Python 3.11+, uv, separate Docker/NVIDIA serving/training environments, benchmark engines/data and model weights are required beyond its core package. Current documentation explicitly records unfinished final replay/comparison, metric/preset mismatches, operator-enforced teacher budget and incomplete checkpoint hashing. These are public release limits, not verified historical execution failures. Embodied-Harness's project supplies a distinct paper PDF but no linked implementation/license/setup; Acting to Learning establishes none. RSIBench-Infra still labels code as coming soon. No new system record was inferred, and all twenty-six existing inspection dates and not-run statuses remain unchanged. No software, model, simulator or robot was installed or executed.

## 2026-11-26 — Artifact availability

The Detection Gap paper describes frozen results and registration files. Leto names repositories for comparison systems. Neither source established a public, paper-specific implementation with a verifiable license and setup. Both entries therefore link the reviewed papers. The software catalog counts 26 projects.

## 2026-11-27 — Skill audit release and scientific benchmark access

The [Skill Lift Audit release](https://github.com/rrrrr4788/skillsbench-lift-reanalysis/tree/eef0fae38200676cee61ae345a057793bb668b78) documents analysis from normalized tables and identifies upstream inputs needed for the grader checks. Its software has an MIT license and requires Python 3.10+ with NumPy, pandas, SciPy, Matplotlib and openpyxl. Upstream materials retain their own terms. The review covered the README, license and requirements. RecurSciBench names a hosted platform whose entry page returned an application shell. VISE identifies comparison tools. The latter two checks did not establish paper-specific code releases with a license and runnable configuration. No research software was executed.

## 2026-11-30 — StreamMemBench release and IRTIQA availability

The [StreamMemBench release](https://github.com/landian60/StreamMemBench/tree/b32965525da5f982599af9794954c616ddeb34ff) links the preprint. Its README lists 8,107 anchors and 16,214 tasks, while the proceedings paper reports 7,760 and 15,520. The MIT license covers project software. The benchmark data retain separate EgoLife terms. The Python manifest requires Python 3.10+ and PyYAML. Third-party memory adapters also need upstream packages, checkouts or configured services. IRTIQA describes public generation and evaluation materials, but the PDF links and project searches did not establish an attributable release, license or setup. Both artifact checks were documentation-only.

## 2026-12-01 — HoMe’s implementation in ReMe

The [ReMe README at af597d5](https://github.com/agentscope-ai/ReMe/blob/af597d5d57c1441b9fc7136aa0dbc41d3946546c/README.md) identifies HoMe as a plugin and links the paper. The inspected repository has an Apache-2.0 license, a Python 3.11+ manifest and a LongMemEval harness configuration. The [plugin guide](https://reme.agentscope.io/en/plugins/home) describes a model endpoint, a benchmark workspace and Linux sandbox requirements for optimization. The checkout establishes an implementation link. Its identity with the experimental revision remains unverified. RECAP supplies schedules and evaluation details in the proceedings appendix. A separate runnable RECAP artifact was not established. These were documentation inspections.

## 2026-12-02 — Release evidence for skill tests and deployment-time learning

Appendix V of the SRT preprint describes an artifact prepared for review. The [paper-linked public repository](https://github.com/xinjian-Yi/SRT/tree/712526d8bb1f89fa9509181a48d05512af2b9cad) contained one placeholder README. That snapshot did not supply the described tests, logs, license or setup. The [SRE repository](https://github.com/trxcc/SRE/tree/16cfbb27b387728f11b2c6c9aceeba207b5caf5a) contains an Apache-2.0 license and documents task streams, checkpoints, training and evaluation. Its README specifies Linux x86-64, Python 3.12, CUDA 12.9 and separate judge requirements. MemRSI describes checkpoints and revision diagnostics in its appendix. A public paper-specific implementation was not established. The checks covered public documentation without running the research software.

The [IRTIQA manifest](https://github.com/Hashmat02/IRTIQA/blob/81d77999c973d918ec3970cb45df2fb743e22890/MANIFEST.md) lists the annotation interface, generation scripts, a dataset index and framework runners. It excludes checkpoints, external datasets, logs and results. The actual license covers the code under MIT. The [updated Skill Lift Audit README](https://github.com/rrrrr4788/skillsbench-lift-reanalysis/blob/d2899e556c420a96af7c3d86074676d1a900c24d/README.md) describes including unscored timeouts as failures. Neither release was executed.

## 2026-12-03 — What the released materials can verify

The [LifecycleSkillBench ancillary archive](https://arxiv.org/src/2611.39662v1/anc/supplementary.zip) documents standard-library checks for Python 3.10+ that replay stored outputs and exercise the packaged parser and controller. Its README specifies third-party notices and grants no additional redistribution license for project-owned material. The [executable-learning materials](https://github.com/swedishembedded/continuous-learning-materials/tree/b6ef00a64cce5dca67bedac3e2db78d6323d5e3e) contain recipes, verification logic and analysis under GPL-3.0-only. The manifest requires Python 3.12+. The README documents uv and headless Vim. Appendix A identifies private training records and states that the iterative Vim adapters were not retained.

The [DC-Bench repository](https://github.com/dc-bench-memory/dc-bench/tree/ccd5fca193e3a46cee8efc6b01b6244ac179dd36) separates analysis of saved outputs from new inference via model endpoints. It uses an MIT software license and lists PyYAML for its core scripts. The benchmark and recorded outputs are hosted separately. Memory Loop Failures promises a later release of its question-level evidence. The review inspected public documentation and archive contents. No research software was executed.

## 2026-12-04 — Availability of implementations and benchmark records

Continual Orchestration Bench describes a planned release of workflow compilers, validation cases, reference workflows and experiment bundles in Appendix H. VideoCoEvo names external editor and OCR tools and plans to release evaluation splits. ReBranch links a demonstration model. CogArch references training and evaluation libraries. The primary-source checks did not establish paper-specific public implementations with licenses and runnable setups for these four studies. Their entries link the reviewed papers. No research software was executed.

## 2026-12-07 — Public evidence for three implementations

The [EvidenceTree release](https://github.com/carbonforgeAI/EvidenceTree/tree/45020cb8c6f51b8ff745a432df2cd2c6bdf0697a) includes an Apache-2.0 license, a Python 3.10+ manifest, demonstrations and statistical audit materials. The [SC2SE repository](https://github.com/TicusFFF/SC2SE/tree/ee13c955d62d6f3a5b934b5df2e237f9b344ffe7) contains its solver and skill-update pipeline, model-client and Jupyter dependencies, and third-party notices. No project-wide license file appeared in the inspected root. The [ASC authors’ repository](https://github.com/kwk2696/ASC/tree/afe2699d02c9661fb9057fe3c15b8bb0d2a1de87) provides an MIT license, pinned training dependencies, simulator setup and adapter training instructions. EmbodiEvo supplies prompts and evaluation details in the paper. No attributable public implementation with a license and setup was verified for it. These were documentation checks.

## 2026-12-08 — Deployment requirements and release checks

The [Pass-Critic repository](https://github.com/dreamkeeperhu/Pass-Critic/tree/b8683687ff59c6a544f3bfc9d3701da528833a8f) includes an MIT license, a Python 3.10+ manifest and configuration files. The README requires an OpenPI policy checkpoint, benchmark environments and critic training and calibration data. It describes the work as an AAAI 2027 paper. A paper-level venue record remains unverified.

The repositories named by Evolving Belief Memory and Grounded RSI both returned HTTP 404 during the public metadata check. Their papers remain accessible. [Inherent’s research page](https://inherentlabs.ai/research/waiting-for-godel) links the Waiting for Gödel paper. These checks verify the reported artifact boundaries and do not reproduce the experiments.

## 2026-12-09 — Disambiguating releases and their contents

The [CoEvoX README](https://github.com/SuJQ0722/CoEvo-RSI/blob/b9928a973af68781f0ea7fccfbb8a6ee7af0f3f1/README.md) identifies Su et al.’s October paper by its arXiv identifier. It documents checkpoint inheritance, fine-tuning and separate domain checkpoints. The package requires Python 3.10 to below 3.14. Its root did not establish a project-wide license. The similarly named December paper by Wu et al. did not establish a link to this implementation.

The [CoMem release](https://github.com/Nemophilist117/CoMem/tree/00ac915438aba24bd8e597167daa7e75aeb3612b) documents Python 3.10+ and a 240-scenario subset with two runnable comparison methods. Its license notice attributes the LongMemEval-derived material. The [StreamAPD release](https://github.com/Alexios-hub/StreamAPD/tree/a6741695a9e54fdc7cd176d950f9db72fe93fc8d) includes an Apache-2.0 license, installation metadata, inference and training instructions. HSA describes a future code release.

The [MemRSI repository](https://github.com/Litong-Liu/MemRSI/tree/c294fbe0f6236469a53ce9d9f27b3901942e189d) includes an MIT license and documents a Python 3.12 setup, manager training and the 9B evolution audit trail. The [CogArch adapter card](https://huggingface.co/duvi-ai/cogarch-adapters) identifies the final-cycle adapters and their base model. The [run-data card](https://huggingface.co/datasets/duvi-ai/cogarch-runs) documents the release scope and CC BY-SA 4.0 terms. The preregistration is described as available on request. These checks inspected release metadata, documentation and licensing. No model, dataset or research code was run.

## 2026-12-10 — HER-Bench release

The [HER-Bench README](https://github.com/kekekawaii2839/her-bench/blob/e70c669350837a13a50714f6a825f81179afa4e6/README.md) documents a Python 3.10+ package, Docker, model-provider access, task packages distributed separately and a literature library fetched from arXiv. The [license](https://github.com/kekekawaii2839/her-bench/blob/e70c669350837a13a50714f6a825f81179afa4e6/LICENSE) covers the repository under MIT terms. We inspected the release documentation without running benchmark tasks or fetching the dataset.

## 2026-12-11 — Artifact checks for skill reuse and robot learning

The [Forth-and-Back repository snapshot](https://github.com/plusnli/Forth-and-Back/tree/4eba0647e763327bd954f60f2335955d776e46ff) contains a release announcement and an Apache-2.0 license. Its README says the authors are organizing the code. The catalog therefore links the announcement as evidence and leaves the implementation field empty.

The [Robot Daily Exam release](https://github.com/tapeo-ai/robot-daily-exam/blob/97a381a01ce398979ee573a61b05dd87454312b7/README.md) documents six simulated workplaces packaged as Harbor tasks, three simulator images, and model access. The [MIT license](https://github.com/tapeo-ai/robot-daily-exam/blob/97a381a01ce398979ee573a61b05dd87454312b7/LICENSE) applies to the repository’s own files. The README gives separate conditions for the scene assets and rendered images. We inspected repository metadata and documentation without downloading the simulator images or running tasks.
