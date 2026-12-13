# Search method and coverage

[Overview](../README.md) · [Review log](review-log.md) · [Related collections](related-collections.md)

## Launch review: 2026-10-28

The launch contains **83 unique works: 69 papers, 5 surveys, and 9 benchmark papers**. Of these, 53 are core and 30 are adjacent. Twenty-four entries include selected full-text inspection; 59 were reviewed at the primary-abstract/metadata level. Dates span 2017–2026, with most coverage focused on language-model agents from 2022 onward. Counts describe this collection, not coverage of the entire field.

This was a structured, multi-pass curation exercise. It is not a systematic review with a preregistered search strategy, an exhaustive database export, or an estimated recall rate. The search and annotation process was AI-assisted. Source inspection, peer review, artifact release, and independent reproduction remain separate facts.

## Search procedure

1. Read the maintainer's Text-to-SQL and AI Co-Scientist collections to reuse their annotated, source-aware format.
2. Map the topic through primary surveys and established anchors, then search four complementary areas: foundations/evaluation, memory/skills, agent architecture, and model-level learning.
3. Expand with recent mechanism-specific queries through the review date and citation trails from primary papers. Related collections supplied discovery leads only.
4. Open primary abstract records to verify titles, identifiers, dates, mechanisms, and reported evaluation. Inspect selected methods/evaluation/limitations sections for central works.
5. Verify publication against official proceedings or journal records where accessible. Inspect official project/repository links separately from paper claims.
6. Merge by work identity, review annotations for scope and persistence, audit publication-status uncertainties, and run catalog/navigation/source-link checks.

Representative queries and anchors:

| Area | Queries and starting points |
| --- | --- |
| Foundations and terminology | `self evolving agents survey`, `Self-Improvements in Modern Agentic Systems`, `self correction external feedback`, ReAct, Self-Refine |
| Memory and skills | Voyager, ExpeL, Agent Workflow Memory, `ReasoningBank`, `Memory-R1`, `MemRL`, `skill self-evolution 2026`, `experience reuse agent` |
| Prompts and architecture | DSPy, OPRO, Promptbreeder, TextGrad, ADAS, AFlow, AgentSquare, GEPA, `agent harness self-improvement 2026`, DGM, Hyperagents, ModularRSI |
| Model learning | STaR, Self-Instruct, ReST, Self-Rewarding LMs, `self play curricula`, Absolute Zero, R-Zero, Agent0, Dr. Zero, SEAL |
| Evaluation and failure | `self improving agents benchmark held out`, LifelongAgentBench, AgentStream, SkillFlow, PAST-Bench, GDPevo, `experience faithfulness`, `Phantom Gains`, `model collapse accumulating data` |
| Publication checks | Exact titles restricted to official ACL, AAAI, ICML/PMLR, ICLR, NeurIPS, COLM, ACM, Nature, and TMLR records |

The main source families were arXiv, official proceedings and journals, author project pages, and official repositories. Aggregator summaries, social posts, and search snippets were not treated as sufficient evidence for catalog annotations. No restricted workplace material was used. No linked code was executed, no paid model experiments were run, and no paper result was reproduced.

## Inclusion decisions

Core entries study reusable agent changes or their evaluation. Adjacent entries clarify necessary foundations and boundaries. AlphaGo Zero is a historical self-play reference; generic tool use, within-task correction, factual memory, and model-only training are included selectively rather than relabeled as full self-evolving agents.

One record represents each work, even when a preprint and publication use different titles. Surveys and benchmark papers are counted separately from other papers. We do not multiply counts by code repositories or by the number of topic tags. Dates are recorded source dates: usually a first arXiv submission, otherwise a publication date with explicit year-only precision.

The publication audit upgraded ReAct, the what/when/how survey, ReasoningBank, and Generative Agents after accessible official venue records were located. A repository acceptance badge alone remains insufficient; SkillRL's author-reported NeurIPS 2026 acceptance is retained as a note pending an independent proceedings check.

## Coverage limits and follow-up leads

The collection emphasizes modern LLM-based agents. It does not exhaust classical reinforcement learning, meta-learning, artificial life, robotics, or continual-learning theory. Within the modern literature, discovery depends on indexing, terminology, citation trails, and source access. Recent work and full-text coverage will need continuing review.

At launch, leads awaiting full source triage included Memento, AgeMem, G-Memory, TroVE, AutoSkill, Agent-R, RAGEN, Re-ReST, SPIRAL, SPICE, Socratic-Zero, and additional longitudinal/robotics benchmarks. The breadth of a related list is not evidence that every lead meets this collection's scope. Additional passes should prioritize mechanisms and missing evaluation settings rather than a target count.

Ordinary fixed agent frameworks, unverified third-party implementations, commercial claims without a research source, and papers encountered only in aggregator snippets were excluded. Missing official code links mean availability was not established, not that no code exists.

Link-check limitations and restricted responses are recorded in [link checks](link-checks.md). Later corrections should update the affected record, review date, and changelog while preserving what was actually inspected.

## Systems expansion: 2026-10-28

Added 23 official software records after separate README, documentation, and license inspection. They are not added to the 83-work literature count. See the [systems source review](systems-review.md) for selection, current-source differences, and execution limits. Research implementations, optimization frameworks, memory libraries, training frameworks, and applications are labeled separately.

## Literature expansion: 2026-10-29

Added **26 works** after primary-source review: 25 papers and one survey. The collection now contains **109 research works** (94 papers, six surveys, nine benchmark papers) and 23 separately counted software projects. Twenty-five additions received selected full-text inspection; the workflow survey has an abstract/metadata review. All eleven explicitly named launch leads have now been reviewed and admitted, with important qualifications retained.

The search targeted 31 July–29 October 2026, supplemented by older omissions and recent publication records. Mechanism-specific variants covered memory and experience reuse, skill/tool acquisition, context optimization, harness evolution, model updates, self-play, continual learning, and evaluation/integrity. Discovery combined arXiv records and revisions with ACL Anthology, ICLR, ICML/PMLR, NeurIPS, COLM, and author-linked artifacts. The COLM table of contents and reference trails supplied additional leads beyond initial search results. This remains a partial catch-up, not a complete enumeration of the window or a claim of exhaustive coverage.

Recent additions include [ASCENT](papers.md#ascent), [LifeMem](papers.md#lifemem), [MemComposer](papers.md#memcomposer), [REM](papers.md#rem-experience-memory), [StepLearn](papers.md#steplearn), [AIDE²](papers.md#aide2), [SelfOp](papers.md#selfop), [VERSE](papers.md#verse), [SED](papers.md#self-evolving-defense), and two studies of learning/evaluation limits. Older additions recover memory, tools, reflection training, and self-play anchors. [PACE](papers.md#pace) adds statistical acceptance under noisy feedback. Four reading routes now include relevant new evaluation or online-learning perspectives.

Publication metadata also resolves ELL / StuLife to Findings of EMNLP 2026 under a revised title. Its earlier full-text inspection is retained separately from the newly inspected publication abstract; experiment equivalence between versions is not assumed.

Remaining high-priority gaps include PEAM and other continual robot-learning studies; ProactAgent, MASkills, APEX-EM, and the value of memory; SAGE and memory-security diagnostics; and additional harness/skill systems found in current proceedings. Some primary-page fetches failed, and broad journal/proceedings enumeration remains incomplete. New artifacts were inspected only to the depth stated per paper; no new software entry or executed result is implied.

## Literature expansion: 2026-10-30

Added **20 works** after selected primary full-text review: 19 papers and one benchmark paper. The catalog now contains **129 research works** (113 papers, six surveys, ten benchmark papers), with 23 separately counted software records. The additions cover memory selection and governance, skill/workflow optimization, agent harnesses, continual robotics, graph-grounded self-play, and evaluation limits.

Discovery used overlapping 22–30 October queries alongside unresolved leads from the first 90-day catch-up. Multiple mechanism variants searched arXiv and official proceedings, with targeted TMLR, TACL, AAAI, and NAACL checks and author-source follow-up. TMLR and COLM listings were inspected beyond opening results. Journal listings supplied useful leads, but several linked OpenReview pages were access-restricted. A successful query or listing check is not a complete venue audit; pending full-text reviews remain open.

Recent additions include [AgentMemRec](papers.md#agentmemrec), [EoG](papers.md#evolve-on-graph), [SciValidityBench](papers.md#scivaliditybench), [The Value of Memory](papers.md#value-of-memory), and [MemoryTax](papers.md#memorytax). Earlier omissions include ProactAgent, MASkills, APEX-EM, PRISM, control–data separation, FlowEvo, Meta-Harness, Harness², SAGE, TAME, Memory Anchors, CIDER, PEAM, and EmbodiedRSI. An additional code-edit selection study distinguishes a fixed learned predictor from an evolving improver. The continual-learning route now includes robot replay selection.

Annotations preserve important comparison limits: supplied rewards and demonstrations, frozen versus online memory, manual validation tuning, limited task sequences, model-judged correctness, unequal scoring paths, and unclear checkpoint-selection separation. No research code was executed. Existing ASCENT, MemComposer, LifeMem, SPIRAL, PACE, and RSI-audit records were spot-checked without changes; this is not a systematic withdrawal audit.

Remaining priorities include GameSmith and search distillation, ReSight, recent multi-agent memory/configuration methods, MLE-World, additional safety benchmarks, and unresolved journal articles. PEAM's publication-title alias and the reviewed preprint version are documented separately. The 90-day catch-up and broader venue enumeration remain incomplete.

## Literature expansion: 2026-10-31

Added **12 works** after selected full-text review: ten papers and two benchmark papers. The collection now contains **141 research works** (123 papers, six surveys, twelve benchmark papers) and 23 separately counted software records.

Discovery covered overlapping 23–31 October queries across memory/experience, skills/tools, prompts/harnesses, model learning, self-play, continual learning, and evaluation/safety. arXiv, official ACL and ICML records, and author artifacts supplied complementary evidence. Multiple query variants and citation trails broadened the initial results; result totals and cursor pagination were unavailable in the indexed search route, so neither saturation nor complete coverage is claimed. The earlier 90-day catch-up remains open.

Recent additions include DiscernMem, CaliMem, MLE-World, CEPO, EvolveMAS, and ReSight. GameSmith and SPSD add qualified self-play/training perspectives; ExpRAG distinguishes retrieval-aware training from inference-only reuse. A-MemGuard, MemoryArena, and COLLABMEM close evaluation/security gaps. COLLABMEM's previously inaccessible proceedings PDF was read successfully in this pass.

The annotations distinguish within-task optimization, persistent memory changes, offline model training, and fixed surrogate-assisted search. They retain model/benchmark-dependent outcomes, inherited baselines, training-corpus access differences, and attack-stage distinctions. Selected existing records were checked without changing their historical inspection dates. No linked research code was executed, and no result was reproduced.

Unresolved leads include Skill∞, MultiEvoSkill, MiniWeb, obsolete-fact memory evaluation, additional harness studies, and broader journal/venue coverage. Discovery records remain leads until their primary evidence is reviewed; recent-date search results alone do not establish publication dates or completeness.

## Monthly coverage audit: 2026-11-01

Added **12 works** after selected full-text review: eleven papers and one benchmark paper. The catalog now contains **153 research works** (134 papers, six surveys, thirteen benchmark papers) and 23 separately counted software records. Daily discovery used an overlapping 24 October–1 November window; the monthly audit targeted publications listed from November 2025 through October 2026 and followed older foundational citation trails.

This pass screened the full returned title listings below with mechanism-specific keywords, then compared candidate identities with the catalog and prioritized original-paper reading. Counts describe fetched metadata and filters, not eligible studies, confirmed omissions, independent findings, or recall. Different source families used different topic filters; cross-venue versions and event-volume headers may overlap.

| Listing screened | Parsed title records/anchors | Keyword candidates |
| --- | ---: | ---: |
| [ACL 2026 event volumes](https://aclanthology.org/events/acl-2026/) | 6,419 | 290 |
| [EMNLP 2026 event volumes](https://aclanthology.org/events/emnlp-2026/) | 7,070 | 414 |
| [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026) | 5,351 | 187 |
| [ICML 2026](https://proceedings.mlr.press/v306/) | 6,553 | 206 |
| [NeurIPS 2025 main conference](https://proceedings.neurips.cc/paper_files/paper/2025/vol38-main-conference) | 5,823 | 159 |
| [COLM 2026](https://proceedings.colm.cc/paper_files/paper/2026) | 856 | 170 |
| [TMLR, November 2025–October 2026](https://jmlr.org/tmlr/papers/) | 2,041 | 107 |
| [TACL 2026](https://aclanthology.org/volumes/2026.tacl-1/) | 118 | 8 |
| [AAAI 2026, 48 listed issues](https://ojs.aaai.org/index.php/AAAI/issue/archive) | 4,920 | 371 |

The fetched Anthology index listed NAACL 2025 as its latest NAACL event; the requested 2026 route was unavailable. No 2026 volume was invented. Large-page tool limits were resolved through ordinary public HTTP access where possible. Candidate eligibility and full-text review remain incomplete, and mechanisms absent from titles can still be missed.

The audit also compared selected references from [Learning to Remember](https://arxiv.org/abs/2610.35089), the existing safety survey, and related survey collections. The safety-survey companion's 683 metadata records supplied a broader comparison set; year-only and unresolved identities remain leads. MemEvolve, MemSkill, SkillOpt, optimize_anything, EMMA, and Combee address memory and optimization gaps. METTA and OPST clarify temporary adaptation versus reusable model training. RoboCat was recovered as an older embodied-learning anchor, with its original 2023 date retained. Three safety works add bounded evidence about benign experience, contrastive guards, and personalized memory risks.

Remaining priorities include Skill∞, AgentEvolver, MARSHAL, Search Self-Play, SiriuS, UI-Genie, additional harness methods, and unreviewed metadata candidates. Title inventories are preserved for follow-up rather than treated as automatic admissions. This completes the stated listing-screen operations and selected reviews, not an exhaustive twelve-month literature review or a complete correction/withdrawal audit. No linked research code was executed.

## Monday catch-up: 2026-11-02

Added **12 works** after selected full-text review: eleven papers and one benchmark paper. The catalog now contains **165 research works** (145 papers, six surveys, fourteen benchmark papers) and 23 separately counted software records. Group-Evolving Agents also received a publication-status correction from an official COLM 2026 record; its original abstract-review depth and scientific annotation were preserved.

Daily discovery overlapped 25 October–2 November, with a deeper 4 August–2 November catch-up. This rotation emphasized web/GUI skill acquisition, scientific and coding harnesses, embodied failure analysis, and negative/evaluation results. Multiple arXiv query variants, official ACL/ICML/COLM records, author artifacts, and backward citation trails supplied complementary evidence. Search ranking and date filters remain imperfect; no full ninety-day enumeration or absence-of-new-papers claim is made.

The monthly inventories were used for bounded follow-up rather than regenerated: 24 EMNLP web/GUI/skill titles, 30 ICLR training-related titles, and the 26-title priority COLM slice received triage. These are metadata decisions, not new full-text reviews or independent-study counts. Unresolved relevance, identities, and body reviews remain queued. The COLM slice recovered the missing Group-Evolving Agents publication record.

Skill∞, MultiEvoSkill, and MiniWeb broaden skill-learning coverage. CoHARL, the retrospective harness study, and policy–harness geometry distinguish joint training, human-selected adaptations, and interface analysis. Reasoning Cache and the self-evolution generalization study clarify model-training limits, while a 123-round robotics case study preserves negative results. Memory Tax, the quadruped-curriculum benchmark, and REUSE add controls for memory value, easier starting distributions, and adaptive benchmark reuse.

Existing SkillOpt, MemSkill, METTA, OPST, VERSE, and Harness² versions were spot-checked without timestamp-only edits. Remaining priorities include primary review of Search Self-Play/MARSHAL, scientific harnesses, skill-evaluation studies, and the unreviewed inventory tails. All coverage limits and access failures remain distinct from negative scientific evidence. No linked research code was executed or result reproduced.

## Recent work and unresolved-lead follow-up: 2026-11-04

Added **five papers**, bringing the collection to **170 research works** (150 papers, six surveys, fourteen benchmark papers) and 23 separately counted software records. Three additions cover new memory control, skill routing, and continual harness evaluation; two close earlier leads on obsolete facts and search self-play.

Discovery revisited 26 October–4 November with multiple mechanism terms across memory, skills/tools, prompts/context, workflows/harnesses, parameter adaptation, self-play/curricula, lifelong learning, recursive improvement, and evaluation/safety. Indexed arXiv searches were complemented by official proceedings and journal searches, current version records, author repositories, and citation trails. Empty revision-specific or forward-citation queries are inconclusive; version checks were record-specific, not a complete revision or withdrawal census.

Follow-up also screened positions 31–45 of the preserved 93-title training inventory filter, extending the earlier 30-title slice. This was title triage only; relevance and full-text decisions remain queued. Search Self-Play was recovered from the existing ICLR lead, retaining its older first-public date. Backward references supplied Self-Harness and skill-interference leads, while newer work citing Search Self-Play supplied additional search-training candidates.

Priority follow-ups include MARSHAL, SELF-HARMONY, CUA-Master, LIFE, MUSE, AgentPRO, CLR-Bench, and the effects of recursive self-training on confidence. Search snippets and related lists were used only for discovery. Remaining inventory tails, the unfinished ninety-day audit, and source-access limits remain open; no exhaustive coverage claim is made.

## Daily discovery and version follow-up: 2026-11-05

Added five papers and one research implementation: **175 research works** (155 papers, six surveys, fourteen benchmark papers) and **24 software records**. Hyperagents also received a substantive v2 annotation update. Two reading routes were extended.

Discovery overlapped 28 October–5 November across all nine mechanism families, using arXiv and independent official proceedings/journal searches. Narrower variants followed empty or noisy harness, self-play, and safety queries. Current primary records, author repositories, and backward/forward citation trails supplied follow-up evidence. Search date filters are imperfect, and empty revision searches do not imply an absence of revised work: a direct Hyperagents record check found v2, which was then inspected.

Artifact-to-Capability adds controlled negative findings; MUSE and LIFE extend scientific and embodied coverage; Exo clarifies runtime changes and fixed activation controls. MARSHAL closes an older self-play lead with its first 2025 date retained. The existing ReSight record was checked to keep LIFE’s inherited results explicit. ACE’s current version metadata was spot-checked without relabeling its prior full-text review.

Unresolved leads include Meta², SelfImprove-Bench, EVOLVE guardrail evolution, MemHarmBench, EpiAgent, CUA-Master, SELF-HARMONY, and outstanding venue-inventory candidates. Citation expansion recovered additional artifact-use and scientific-memory leads. Complete ninety-day coverage, venue-tail eligibility, and a full correction/withdrawal census remain unfinished; no exhaustive coverage claim is made.

## Daily discovery and retained-state follow-up: 2026-11-06

Added **five works**: four papers and Continual AutoResearch as a benchmark paper. The collection now contains **180 research works** (159 papers, six surveys, fifteen benchmark papers) and 24 software records. Two reading routes were extended.

The discovery window overlapped 29 October–6 November. Multiple mechanism terms covered memory/experience, skills/tools, prompts/context, harnesses/workflows, parameter adaptation, self-play/curricula, lifelong learning, recursive improvement, and evaluation/safety. arXiv searches were complemented by official proceedings/journal records, primary version checks, and author artifacts. Focused harness and weight-memory variants reduced noise in broader queries. Empty revision and citation searches remain inconclusive.

The preserved training inventory received a further title screen of positions 46–60 of its 93-title filter; candidate eligibility and full-text work remain open. This continues the earlier slices rather than treating a listing as a completed literature review. Meta² and Self-Harmony closed queued leads. New research-learning, memory, and benign-skill safety papers supplied complementary evidence, including negative findings.

Memento, MemRL, ReasoningBank, and the safety survey received metadata/version spot checks without timestamp-only catalog edits. References from the new papers connect them to existing survey themes and anchors, and supply leads on procedural distillation, compiled memory, and continual research. Priority follow-ups include ScienceCUA, WASP-Mem, Reglos, MDSKILL, Harness-S, TinyAstral, and unresolved evaluation studies. Complete date-window recall, venue-tail reviews, and a full revision/withdrawal census remain unfinished.

## Daily discovery and skill/revision evidence: 2026-11-07

Added **six papers**, bringing the collection to **186 research works** (165 papers, six surveys, fifteen benchmark papers) and 24 software records. Three reading routes were extended.

The overlapping discovery window was 30 October–7 November. Mechanism variants covered memory reuse, skill/tool acquisition, context optimization, harness/workflow evolution, parameter learning, self-play/curricula, continual learning, recursive improvement, and evaluation/safety. arXiv records were complemented by official proceedings/journal searches and author repositories. Newly indexed IJCNLP-AACL records supplied additional leads; their venue-wide review remains unfinished.

BASM and SkillRubricsRL add published evidence about skill boundaries and credit assignment. Coalition-Aware Skill Reliability, recovered through related-work discovery and verified in its primary manuscript, explicitly studies joint skill effects and transfer masking. MemoRepair and StateGraph distinguish recorded dependency repair from inferred dependency revision. Beneath the Surface adds recent evidence about harness regressions, component interactions and transfer. Older first-public dates were retained.

MemSkill, SkillRL, the continual harness-forgetting study and the what/when/how survey received primary version checks without changing historical inspection dates. Backward references and newer work around these anchors supplied further leads. Remaining priorities include targeted agent-training guidance, HarnessFlow, RSI-Env, SCOPE web exploration, skill-shift evaluation and unreviewed venue-inventory tails. Indexed queries have no reliable result-total or pagination guarantee; this is bounded discovery, not exhaustive date-window coverage or a complete correction/withdrawal census.

## Continued discovery and Monday catch-up: 2026-11-08–09

Four further works bring the collection to **190 research works** (168 papers, six surveys, sixteen benchmark papers), with 24 separately counted software records. The ten additions reviewed on 7–9 November include both recent work and recovered earlier omissions.

Discovery continued over the overlapping 30 October–9 November window across all nine mechanism families. The Monday pass additionally targeted 11 August–9 November, rotating toward continual robotics, demonstration and human-feedback learning, scientific verification, and negative results. Indexed arXiv queries were complemented by official proceedings/journal records, author artifacts and citation trails. These bounded checks do not establish complete ninety-day coverage.

Positions 61–75 of the preserved 93-title training inventory received title triage, leaving eighteen positions in that filtered inventory. Candidate eligibility and body reviews remain unfinished. DexFlyWheel's official NeurIPS 2025 record and SkillShift-Bench's EMNLP 2026 record were inspected as follow-up leads; neither was automatically admitted from metadata.

Targeted guidance and HarnessFlow close queued training and architecture leads. ReScopeBench and RIFAR add experience-maintenance and robot-replay perspectives. Current CIDER, Memory Anchors, PEAM and Meta-Harness records were spot-checked without changing their historical review dates. Unresolved source identities, venue tails, artifact availability and full correction/withdrawal coverage remain open.

## 2026-11-09 — Existing-catalog full-text review

Revisited the primary arXiv records and complete article bodies for A-MEM, ADAS, AgentDevel and AgentSquare, including relevant appendices and PDF evidence objects. This is a depth audit of existing works, not a new-release search; it does not advance discovery coverage or add publications. The [review log](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-1) records inspected versions, remaining collection-wide scope and interpretation changes.

The second detailed-reading batch covers DSPy, MemGPT, ReAct and Self-Refine at pinned arXiv versions, including their methods, results and appendices. See the [second review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-2). It changes existing annotations and method classifications, without adding works or advancing discovery coverage.

The third detailed-reading batch revisits AlphaGo Zero, Constitutional AI, Generative Agents and Toolformer. An author-linked public PDF resolved AlphaGo Zero body access after publisher and institutional failures; the official UIST proceedings reconfirmed Generative Agents' publication identity. The [third review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-3) records the inspection boundaries. This remains existing-work review, not new-release discovery.

The fourth depth-audit batch covers Mem0, MemoryBank, LongMemEval and the ACL LoCoMo paper, with a targeted A-MEM v5/v11 comparison prompted by conflicting table labels. LoCoMo's preprint metadata resolves its first-public date; benchmark statistics remain attached to their source versions. See the [fourth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-4). No new-release coverage date was advanced.

The fifth depth-audit batch reads OPRO, the published ICML Promptbreeder paper, TextGrad v1 and GEPA v2 beyond their abstracts. Primary PDFs clarify selection rules, budget accounting and version-specific evidence. TextGrad's later journal body remains an access gap. See the [fifth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-5). Discovery coverage dates and frozen weekly issues are unchanged.

The sixth depth-audit batch reads Self-Instruct and the two ICML training papers alongside the intrinsic self-correction evaluation. Primary records recover two earlier first-public dates; the [sixth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-6) separates synthetic reference data, retained human/external supervision, metric definitions and theoretical assumptions. This adds no new works and does not advance discovery coverage.

The seventh depth-audit batch covers tool creation/reuse and externally rewarded model training: CREATOR, LLMs as Tool Makers, ReST and SCoRe. The [seventh review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-7) records exact versions, appendix evidence and distinctions between transfer, dispatch, reward optimization and reasoning validity. No new works or successful discovery windows are claimed.

The eighth depth-audit batch reads four recursive/evolutionary-learning works and follows full-paper artifact links for STOP and OpenSIR. Public source inspection distinguishes actual evaluator files from simplified paper descriptions, and separates model changes, score proxies and budget units. See the [eighth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-8). No new papers or discovery-window completion is claimed.

The ninth depth-audit batch follows memory construction and reuse from Memp through Mem-α, Memory-R1 and MemRL. The [ninth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-9) distinguishes externally rewarded policy training from fixed-weight memory updates, repeated-instance gains from held-out transfer, and estimator assumptions from retention guarantees. No new works or discovery-window completion is claimed.

The tenth depth-audit batch appraises four evaluation resources, including negative findings, with the same scrutiny used for positive methods. Primary-source follow-up recovers three official artifact links and a precise first-release date. The [tenth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-10) preserves measurement assumptions, task resets, scoring limitations and paper-level reporting errors. No new works or completed discovery window is claimed.

The eleventh depth-audit batch reviews prompt/workflow optimization and runtime or collaborative harness adaptation. The [eleventh review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-11) distinguishes evaluated tool changes from proposed self-modification, integration from new algorithms, and conditional composition theory from measured retention. Two artifact links were recovered; no new works or completed discovery windows are claimed.

The twelfth depth-audit batch reviews budgeted memory access and skill creation/reuse, retaining both favorable results and counterexamples. The [twelfth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-12) records feedback provenance, prospective versus development evidence, coverage denominators and family-local evaluation. Three artifact links were recovered; no new works or completed discovery windows are claimed.

The thirteenth depth-audit batch examines self-generated curricula and process supervision. The [thirteenth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-13) distinguishes consensus, proposer labels, oracle answers and executable checks, retaining iteration regressions and verification limits. Two official artifact links were recovered. No new works or completed discovery window is claimed.

The fourteenth depth-audit batch reviews hierarchical code adaptation, temporal preference training and a critical self-correction survey. The [fourteenth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-14) records implementation boundaries, alternative explanations and historical scope. A first-release date was recovered; no new works or completed discovery window is claimed.

The fifteenth depth-audit batch reads the safety and workflow surveys through their methodology and substantive appendices. The [fifteenth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-15) distinguishes corpus inventories from close appraisal, proposed evaluation contracts from experiments, and per-run variation from persistent learning. One official literature artifact was recovered; no discovery coverage window was advanced.

The sixteenth depth-audit batch completes broader reading of the sixty entries originally based only on abstracts/metadata. The [sixteenth review map](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-16) records the final three surveys' scope, protocol and source limitations. The remaining 130 earlier selected-section reviews still require broader appraisal; their dates and execution boundaries are unchanged. No new research works or completed discovery window is claimed.

The [seventeenth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-17) expands four prior selected-section memory reviews. It separates reward proxies, repeated-task learning, transfer, scaling and aggregate-score qualifications. Broader appraisal is now 64/190; this is not a newly completed discovery window.

The [eighteenth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-18) revisits ACE, AWM, ExpeL and A-MemGuard through their substantive appendices and current official artifacts. Final-paper additions and negative results are retained, and ACE's official code link was recovered. Broader appraisal is 68/190; discovery coverage dates are unchanged.

The [nineteenth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-19) revisits Reflexion, Voyager, TroVE and AutoSkill through methods, experiments, limitations and substantive appendices. Broader appraisal is 72/190, with same-task retries, skill reuse, tool selection and instruction extraction kept distinct. No new works or discovery-coverage window is claimed.

The [twentieth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-20) covers Agent-R, Re-ReST, RAGEN and RISE, including final-paper additions and explicit source/version limits. Two official code links were recovered. Broader appraisal is 76/190; new leads remain queued and discovery-coverage dates are unchanged.

The [twenty-first depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-21) revisits STaR and SEAL through their complete substantive appendices, including negative findings and stronger controls. Broader appraisal is 78/190; no research works were added and no discovery-coverage date advanced.

The [twenty-second depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-22) covers Absolute Zero and RoboCat through methods, full substantive appendices and negative results. Source versions and publication-date discrepancies are explicit. Broader appraisal is 80/190; no works were added or discovery-coverage windows advanced.

The [twenty-third depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-23) reviews SPICE, Socratic-Zero, SPIRAL and Agent0 through complete substantive appendices, retaining positive controls and unresolved evidence limits. Broader appraisal is 84/190; no new works or discovery-coverage completion is claimed.

The [twenty-fourth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-24) reviews SICA and AFlow through complete substantive appendices and selected artifact checks. It distinguishes reused-benchmark optimization from held-out tests, inference from search cost, and theoretical discussion from guarantees. Broader appraisal is 86/190; discovery-coverage dates remain unchanged.

The [twenty-fifth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-25) appraises DGM's revised full paper, including all substantive code and safety appendices. Broader appraisal is 87/190, with fixed diagnostic components, transfer controls and objective-hacking evidence made explicit. No new works or discovery-window completion is claimed.

The [twenty-sixth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-26) appraises Hyperagents v2 and its substantive appendices, including component transfer, parent-selection experiments and a read-only statistical-source follow-up. Broader appraisal is 88/190. No new works, research executions or completed discovery windows are claimed.

The [twenty-seventh depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-27) reads the final ICML versions of MemEvolve and MCE through their substantive appendices and artifact documentation. Broader appraisal is 90/190; new evidence controls, subset overlap and negative component findings are retained. No new publications, research executions or completed discovery windows are claimed.

The [twenty-eighth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-28) appraises Meta-Harness and Meta² through all substantive appendices, retaining model-transfer distinctions, scaffolding confounds, unfavorable ablations and artifact limitations. Broader appraisal is 92/190; no new works, research executions or completed discovery windows are claimed.

The [twenty-ninth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-29) reviews MemoryTax and The Value of Memory through their substantive appendices. It adds the former's official artifact and retry-accounting boundary, and separates the latter's conditional theory, diagnostics and proposed hypotheses. Broader appraisal is 94/190; the separate Memory Tax: net value paper remains queued. No new works, research executions or discovery-window completion are claimed.

The [thirtieth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-30) completes MemoryArena's final-publication review and the separate Memory Tax: net value study. It aligns MemoryArena's full title with the venue record and adds the net-value paper's official artifact links with release limits. Broader appraisal is 96/190; no new works, research executions or completed discovery windows are claimed.

The [thirty-first depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-31) reads the accumulation study's full arXiv v2 and the corrected Nature collapse article with its complete substantive supplement. It corrects COLM publication metadata, the Nature work's first-public date and artifact availability, and retains version/access limits. Broader appraisal is 98/190; no new works, research executions or completed discovery windows are claimed.

The [thirty-second detailed-review batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-32) covers MARSHAL, Search Self-Play and Self-Harmony in full, including substantive appendices, negative controls, raw results and proofs. It clarifies replay/supervision and transductive evaluation, and records a bounded curator check of a mathematical equivalence. Broader appraisal is 101/190; discovery coverage dates are unchanged.

The [thirty-third depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-33) completes StuLife's final Findings publication, including its added learning/context experiments and complete substantive appendices. It aligns the published title and adds verified official artifact links with explicit metric/version differences. Broader appraisal is 102/190; no new works or research executions are claimed.

The [thirty-fourth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-34) completes AgentMemRec and COLLABMEM, qualifying conditional ranking theory, compared protocols, inference cost, memory-diagnostic attribution and an empty promised artifact repository. Broader appraisal is 104/190; no discovery window or execution claim is advanced.

The [thirty-fifth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-35) completes AgentStream's full v2, including every substantive appendix, adaptation prompt, per-seed result and cumulative plot. It clarifies fixed task/domain-order coverage and cost-run limits, and links the paper's current Sico project location. Broader appraisal is 105/190; discovery coverage remains unchanged.

The [thirty-sixth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-36) completes MemSkill v3, SkillRL v2 and the final SkillRubricsRL publication, including all substantive appendices and disclosures. Individual official NeurIPS records resolve the two earlier acceptance uncertainties. Broader appraisal is 108/190; no discovery window, model run or reproduction is claimed.

The [thirty-seventh depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-37) completes HarnessFlow and ReScopeBench v1, including complete substantive appendices and metric/cost definitions. Broader appraisal is 110/190; this deepens existing entries without advancing discovery coverage or changing the frozen weekly edition.

The [thirty-eighth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-38) completes Beneath the Surface v1, Route to Remember v1 and Targeted Guidance v2, including every substantive appendix and visual result. This finishes detailed appraisal of all five pilot picks while preserving their historical snapshots. Broader appraisal is 113/190; no discovery watermark advances.

The [thirty-ninth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-39) completes Benign Skill Safety, Harness Forgetting and Continual AutoResearch v1, including all substantive appendices and results. It adds the paper-associated runtime configuration and qualifies safety denominators, reused benchmark subsets and research-efficiency controls. Broader appraisal is 116/190; discovery coverage is unchanged.

The [fortieth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-40) completes Artifact-to-Capability and StateGraph v1, including all substantive appendices and formal/visual material. It clarifies diagnostic definitions, state/game comparisons, cascade metric denominators and explicitly incomplete evaluation records. Broader appraisal is 118/190; discovery coverage remains unchanged.

The [forty-first depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-41) completes OMCE and Skill++ v1 with all substantive appendices, proofs, construction details and visual results. It distinguishes routing, cumulative success and task execution, and qualifies theory and comparison boundaries. Broader appraisal is 120/190; discovery coverage is unchanged.

The [forty-second depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-42) completes Exo v1, including its preservation proof, negative result, all visual measurements and pinned/current artifact distinction. Broader appraisal is 121/190; no new discovery coverage or production validation is claimed.

The [forty-third depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-43) completes LIFE v2 and ReSight v1, including all appendices, visual evidence and shared-experiment provenance. LIFE’s official component release is now accessible. Broader appraisal is 123/190; no new discovery-window coverage or execution is claimed.

The [forty-fourth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-44) completes the quadruped curriculum benchmark and MUSE scientific memory, including all appendices, statistical definitions, prompts and visual evidence. Broader appraisal is 125/190; no new discovery coverage or replication is claimed.

The [forty-fifth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-45) completes CoHARL and DiscernMem, including proofs, full protocols, prompts and visual evidence. It records the disclosed DiscernMem zero-injection/baseline difference and separates CoHARL historical diagnostics from main experiments. Broader appraisal is 127/190; discovery coverage is unchanged.

The [forty-sixth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-46) completes policy–harness geometry v2 and MLE-World v1, including all proofs, appendices, evaluation protocols and visual results. It separates formal guarantees from teacher proxies and predictive gains from task familiarity and execution-cost accounting. Broader appraisal is 129/190; discovery coverage remains unchanged.

The [forty-seventh depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-47) completes CEPO, the retrospective harness study and EoG, preserving negative cases and distinguishing model checks from symbolic guarantees. CEPO’s repository is a code-coming-soon placeholder; the retrospective study’s Zenodo metadata is now accessible. Broader appraisal is 132/190; discovery coverage remains unchanged.

The [forty-eighth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-48) completes Obsolete facts and Skill∞, including full appendices, scoring audits and meta-skill instructions. It preserves exploratory/excluded-run boundaries, negative domain outcomes and incomplete meta-training provenance. Broader appraisal is 134/190; discovery coverage remains unchanged.

The [forty-ninth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-49) completes SciValidityBench and MiniWeb, including full appendices, control populations, prompts and artifacts. It distinguishes supplied validity compilation from learning, isolated skills from task composition, and paper results from inconsistent release metadata. Broader appraisal is 136/190; discovery coverage remains unchanged.

The [fiftieth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-50) completes CaliMem and EMMA, including full appendices, training/evaluation splits, guards and case artifacts. It records unequal gene-selection permissions, repeated-feedback selection, retained unsuccessful edits and limits of structural safety checks. Broader appraisal is 138/190; discovery coverage remains unchanged.

The [fifty-first depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-51) completes EvolveMAS and MultiEvoSkill, including full appendices, metrics, negative ablations and release boundaries. It retains the incorrect stored logic example, distinguishes plan F1 from task success, and qualifies graph/jury guarantees. Broader appraisal is 140/190; discovery coverage remains unchanged.

The [fifty-second depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-52) completes OPST and METTA, including complete appendices and algorithms. It records OPST’s printed-divergence inconsistency and non-monotonic retention, and METTA’s episode/trial resets, visible-goal ablation and episode-count complexity. Broader appraisal is 142/190; discovery coverage remains unchanged.

The [fifty-third depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-53) completes the code-edit readout and RSI evaluation audit, including proofs, all study-code tables and reliability checks. It separates equal checker counts from total cost, qualifying designs from successful demonstrations, and AI-assisted coding from independent human appraisal. Broader review is 144/190; discovery coverage remains unchanged.

The [fifty-fourth depth-audit batch](review-log.md#2026-11-09--detailed-review-of-existing-entries-batch-54) completes REM and the continual-learning study, including full appendices and run accounting. It separates retrieval-schema results from end-task evaluation and frozen-checkpoint repeats from independent learning runs; REM’s CLEA workshop acceptance is now primary-source verified. Broader appraisal is 146/190; discovery coverage remains unchanged.

The [fifty-fifth depth-audit batch](review-log.md#2026-11-10--detailed-review-of-existing-entries-batch-55) completes MemComposer and Harness², including all appendices and official release documentation. It distinguishes executor-memory token savings from total cost, retrospective library reuse from online improvement, and release-validation rubric access from historical experiment contamination. Broader appraisal is 148/190; unfinished discovery coverage is retained.

The [fifty-sixth depth-audit batch](review-log.md#2026-11-10--detailed-review-of-existing-entries-batch-56) completes ASCENT and reads all publicly supplied EmbodiedRSI pages. ASCENT’s default-branch release contains only a license file; EmbodiedRSI’s cited supplement is absent from the inspected PDF and source archive. The audit distinguishes 149 complete-source appraisals, one supplement gap and forty works still awaiting detail. The supplement and remaining discovery leads are retained.

The [fifty-seventh depth-audit batch](review-log.md#2026-11-10--detailed-review-of-existing-entries-batch-57) completes RIFAR v3, including all appendices and its metric definitions. It distinguishes generated termination from executed success, replay slots from distinct samples, and checkpoint-weighted AUC from terminal retention. The audit has 150 complete-source appraisals, one supplement gap and 39 works awaiting detail; discovery coverage is unchanged.

The [fifty-eighth depth-audit batch](review-log.md#2026-11-10--detailed-review-of-existing-entries-batch-58) addresses all 39 remaining works: 38 complete inspected-source appraisals and an available-text CASS review with missing supplements. Across 190 works, 188 have complete source-version appraisals; CASS and EmbodiedRSI retain supplementary gaps, and SkillOpt retains an unread newer final-body lead. The audit updates version-specific evidence, reporting qualifications, official artifact links and publication aliases without claiming reproduction. No work remains wholly unreviewed. This depth audit does not advance broad discovery-coverage dates or close unresolved venue/citation searches.

## 2026-11-11 — Recent proceedings and overlapping discovery pass

Queried memory/experience, skills/tools, prompt/context optimization, workflow/harness evolution, parameter adaptation, self-play/curricula, continual learning/forgetting, recursion and evaluation/safety terminology across arXiv-indexed records, official ACL proceedings and OpenReview leads. Paginated 600 updated arXiv records over a November 2–11 overlap; the newest returned record is November 9, so this does not establish coverage of every later submission or revision. Broader venue tails, citation trails and withdrawals remain incomplete.

Added one complete-final-paper review from the new IJCNLP-AACL proceedings: complementary episodic/relational memory and offline consolidation. This is an October 29 first release discovered during this pass, not a newly submitted November 11 paper. Retained the embodied criteria-exposure evaluation, INMS and the post-deployment tutorial as primary-source leads awaiting further review. The previously completed 190-work depth audit and its two missing-supplement boundaries remain historical; no discovery completeness or independent reproduction is claimed.

## 2026-11-12 — Agent-memory evaluation and overlapping discovery

Continued mechanism variants across memory/experience, skill/tool acquisition, prompt/context optimization, workflow/harness evolution, model adaptation, self-play/curricula, continual learning/forgetting, recursive improvement and evaluation/safety. Queried arXiv-indexed work and official ACL proceedings, and paginated 750 latest-updated arXiv records over the November 2–12 overlap. The latest returned update is November 10; indexing lag and the unexhausted tail prevent a complete-window claim. Venue inventories, withdrawals and wider citation follow-up remain unfinished.

Added one complete-source review of a November 9 preprint on hidden-reference agreement versus certified visible evidence. Extended the evaluation reading route with deterministic evaluator controls. Followed its older sufficiency reference to the official ICLR 2025 record and retained that foundational context study as a separate eligibility/full-text lead. Recent scientific, embodied, skill-security and replication leads remain queued rather than being admitted from metadata. No research code was executed.

## 2026-11-13 — Context learning, revision follow-up and cost evidence

Ran mechanism variants across all nine families using arXiv-indexed records, official proceedings/journal records and author sources. The broad updated arXiv query was paginated to 1,200 unique records, past its November 2 boundary; 988 updates fall within the requested November 2–13 overlap, including 238 beyond the former 750-record cutoff. The newest returned update remains November 10. Index caps, unreliable date filters, November 11–13 freshness, venue tails and a rate-limited bulk revision/withdrawal check remain incomplete; no exhaustive coverage is claimed. Selected survey/reference trails recovered additional older leads alongside recent continual, embodied, skill-security and replication work. Unreviewed bodies remain pending.

Added complete source-version reviews of Context Language Models and The RSI Tax, and replaced the current Value of Memory appraisal with a full v4 review while preserving its historical v2 record. CLM is an important September discovery, not a new November 13 release; RSI Tax first appeared November 10 and Value of Memory v4 is a November 10 revision. Separately documented the official CLM software release. No research code or model experiments were executed.

## 2026-11-14 — Overlapping discovery and review completion

Searched November 2–14 with overlapping mechanism variants across nine families, arXiv records/revisions, official proceedings indexes and selected author/reference trails. Eight pages of one broad arXiv query yielded 1,200 unique records, 1,150 updated inside the requested window. Compared with the prior inventory, 162 records were new and thirty-eight passed a fresh lexical title screen; these are discovery leads, not admission counts. Indexed search used forty-eight query strings across twelve calls. The newest returned API update is November 12, so November 13–14 freshness remains unverified.

Added complete-source reviews of [Continual-ARC](papers.md#continual-arc), [Peer Memory](papers.md#peer-memory-consultation) and [Task-Conditioned Utility](papers.md#task-conditioned-memory-utility): **197 works, 25 separately counted systems and eight routes**. Their first submissions are November 10, November 2 and November 2 UTC respectively; this inspection date is not a release date. Reviewed [EmbodiedRSI v2](papers.md#embodiedrsi) now includes its formerly missing appendices, preserving the historical v1 access record. [LIFE v3](papers.md#life-embodied) was flagged as a newer, unread body without replacing its v2 conclusions.

Priority full-text leads include [CoReMem](https://arxiv.org/abs/2611.17316), [program-evolved memory designs](https://arxiv.org/abs/2611.17068), an [audited migration-learning study](https://arxiv.org/abs/2611.16143), [MemCredit](https://arxiv.org/abs/2611.15600) and [Top-k Retrieval](https://arxiv.org/abs/2611.03289). Official venue records and backward references also recovered older skill-use and memory-program work. These candidates remain unadmitted until their relevant full texts and identities are reconciled.

The query's pagination crosses the overlap boundary, but does not enumerate all work in nine mechanisms. Venue tails, forward citation trails, older catch-up audits, current indexing and a catalog-wide correction/withdrawal census remain incomplete. Successful full-window coverage dates were not advanced. Existing weekly editions remain unchanged; the current Monday–Sunday week is still open. No research implementation, model or benchmark was executed.

## 2026-11-16 — Memory value, learning audits and weekly reading

Searched the November 2–16 overlap across nine mechanisms and two primary-source families, with sixty-four indexed queries in twenty-five groups. The updated-record API returned HTTP 429 twice. A first-announcement search fallback paginated 1,400 unique records, yielding 228 lexical candidates and forty-two absent from the prior narrower inventory. These are query-expansion recoveries, not forty-two new publications. November 13–16 freshness and a complete revision stream remain unverified.

Monday's partial August 18–November 16 catch-up rotated scientific skill learning, embodied memory/control and negative results/replication. Selected primary venue records, forward survey citations and backward skill-survey references supplied further leads. Wider inventories, older tails, corrections/withdrawals and full-window coverage remain incomplete; successful coverage dates were not advanced.

Added full-source appraisals of [CoReMem](papers.md#coremem) and [Migration Agent Audit](papers.md#self-learning-migration-audit): **199 works and 25 systems**. Both first appeared November 12 UTC. Compared LIFE v3 against its appraised v2 and clarified RSI Tax's averaging while preserving historical inspections. The [November 9–15 weekly edition](weekly/2026-11-09.md), published November 16, freezes five verified in-window selections. Earlier editions remain unchanged. Unreviewed candidates remain queued; no research code, models, benchmarks or datasets were executed or downloaded.

## 2026-11-17 — Program and scientific-skill evolution

Continued the November 2–17 overlap across nine mechanisms and two primary-source families: forty-six indexed query strings in twenty-three groups. The arXiv updated-record API recovered; seven pages yielded 1,400 unique records, 1,233 updated inside the requested window. Relative to the identical November 14 query, eighty-three IDs were additional and thirteen passed a fresh lexical screen. These are discovery counts, not admission counts. The newest update remains November 13; November 14–17 freshness is unverified.

Selected official venue records, a verified forward citation to Mem0 and backward workflow-survey references supplied further leads. Twenty-two catalog stream matches showed no new title/version/withdrawal-title flags, without constituting a catalog-wide census. AutoRL, ModHarness-RL, ESI and a revised controlled-harness study remain prioritized body reviews. Wider venue/citation coverage and earlier catch-up tails remain incomplete; successful coverage dates were not advanced.

Added complete-source appraisals of [MAPE](papers.md#mape) and [EasyFoam](papers.md#easyfoam), plus the separately counted [MAPE framework](systems.md#system-mape): **201 works, 26 systems and eight routes**. MAPE first appeared November 12; EasyFoam's primary submission is September 27 despite its November identifier. November 17 is their inspection date. Added one agent-design reading connection and preserved all earlier paper/system inspections. No weekly edition was due; existing snapshots remain unchanged. No research implementation, model, simulation or benchmark was executed.

## 2026-11-18 — Memory attribution, RL supervision and revision follow-up

Searched the November 2–18 overlap across nine mechanisms and two primary-source families, logging forty-seven indexed queries in twelve combined calls and eighteen source/theme attempt rows. Eight updated-record API pages yielded 1,600 unique records, 1,447 updated inside the window and 213 additional IDs versus the prior identical query. A broader lexical filter produced 404 candidates and fifty-five fresh hits; these filter counts are not directly comparable with the preceding pass or counts of new publications. The newest returned update is November 16, leaving November 17–18 freshness unverified.

Primary venue/journal records and forward/backward citation trails recovered additional leads, including CLAM, test-time adaptation comparisons, experience drift and older MEMORYLLM/M+ papers. Twenty-seven catalog stream matches produced one genuine revision flag, Continual-ARC v3; no title change or withdrawal was established. The two LEDGER-named works were distinguished by primary title, authors and mechanism rather than merged by acronym. Wider inventories, complete revision/withdrawal checks and earlier catch-up tails remain unfinished; successful coverage dates were not advanced.

Added complete-source appraisals of [Top-k Retrieval/LEDGER](papers.md#topk-memory-value) and [AutoRL](papers.md#autorl): **203 works and 26 systems**. Their first releases are November 2 and November 13, not this inspection date. Reviewed changed material in [Continual-ARC v3](papers.md#continual-arc), preserving its prior v2 record, and appended a dated [weekly clarification](weekly/2026-11-09.md). Original editorial bodies and citation snapshots remain unchanged. Causal-memory, new adaptation and other unreviewed leads remain queued. No research implementation, model, benchmark or dataset was executed or downloaded.

## 2026-11-18 — Optimizer-memory follow-up and a recall correction

A direct primary lead recovered [SIM](papers.md#self-improvement-memory), absent from the prior catalog, queue and broad feed. Controlled current API intersections retrieve it by ID and with `all:memory`, but not with `all:agent`; AutoRL passes the latter positive control. The mandatory-agent metadata filter therefore excludes this work. This establishes a current query blind spot, not the sole historical cause of every omission or an indexing-time reconstruction.

Added twelve complementary mechanism queries without the mandatory token, recovering SIM and five older abstract-level leads. Their full bodies remain queued. Future discovery retains both prior and mechanism-only branches and deduplicates their union; no exhaustive-recall claim or successful coverage-date advancement follows.

After complete primary review, added SIM and one reading-route connection: **204 works and 26 systems**. Its first release is November 13 UTC (November 14 Sydney), not the November 18 inspection date. Existing weekly bodies, citation snapshots and the separately dated ARC clarification remain unchanged.

## 2026-11-19 — Consolidation, adaptation and stale experience

Continued the November 2–19 overlap across nine mechanism families and arXiv plus official venue records, retaining eighteen source/theme attempt rows and multiple query variants. Eight pages of the prior broad API expression returned 1,600 unique records, 1,561 updated inside the window; 114 IDs were additional versus the previous pass. Sixty-two passed a lexical screen, without establishing relevance or admission. The complementary agent-free branch adds fourteen window records, for a 1,575-record union, and recovers the known SIM control. A separate prompt branch found another work absent from both API branches, so the union remains incomplete. The newest observed update is November 17; November 18–19 freshness remains unverified.

Selected official proceedings records and forward/backward citation contexts supplied further leads. Twenty-six catalog stream matches showed no new title/version or explicit withdrawal flag; this is not a complete correction census. Seventeen new prioritized leads remain pending body review alongside earlier unresolved work. Full venue/journal inventories, older catch-up tails and missing supplements/artifacts remain incomplete; successful coverage dates were not advanced.

Added complete-source appraisals of [CLAM](papers.md#clam), [Context–Weight Adaptation](papers.md#context-weight-agent-adaptation) and [Experience Rot](papers.md#experience-rot): **207 works, 26 systems and eight routes**. Their primary first releases are November 15–16, not this inspection date. Three reading routes connect the new evidence. No completed weekly issue is outstanding; existing bodies and citation snapshots remain unchanged. No research implementation, model, service, benchmark or dataset was executed or downloaded.

## 2026-11-20 — Selection reliability, autonomous practice and maintenance

Continued the November 2–20 overlap across nine mechanisms and arXiv plus official venue/journal sources, preserving eighteen source/theme attempt rows and multiple query variants. Nine pages of the unchanged broad API expression returned 1,800 unique records, 1,685 updated within the window. Compared with the prior pass, 125 IDs were additional and 83 passed a lexical screen; these are discovery counts, not new-paper or admission counts. Three complementary branches, including prompt optimization without a mandatory agent token, expand the four-branch union to 1,848 window records. Both known recall controls are recovered; much of the additional material is outside scope.

Thirty-nine catalog stream matches showed no new title/version or explicit withdrawal flags. Selected official records, artifact follow-ups and forward/backward primary citation contexts supplied further leads. Twenty-six newly prioritized leads join the unresolved queue; disappearance from a query alone was not treated as withdrawal. The newest observed update is November 18, leaving November 19–20 freshness unverified. Complete venue/journal inventories and older audit tails remain incomplete, so successful coverage dates were not advanced.

Added complete-source appraisals of [Resolution Hypothesis](papers.md#resolution-hypothesis), [Self-Organized Learning](papers.md#self-organized-context-learning) and [Skill Staleness](papers.md#skill-state-maintenance): **210 works, 26 systems and eight routes**. All first appeared November 17 UTC; Sydney dates differ for the two late-UTC submissions. This inspection date is not their release date. Three routes connect the new evidence; existing weekly snapshots remain unchanged and no completed issue is outstanding. No research code, model, environment or benchmark was executed; no models, datasets or archives were downloaded.

## 2026-11-21 — Prompt controls, memory actions and update gates

Attempted the November 2–21 overlap across nine mechanisms and arXiv-indexed plus official venue/journal sources, retaining eighteen source/theme rows and forty indexed queries in ten batches. All four metadata-API branches returned HTTP 429 at their first page, as did one paced retry. No current pagination, union count or feed-recall success is claimed, and earlier counts were not reused. Thirty-two selected original records and venue pages supplement the indexed search; these bounded checks do not replace a new/revised-paper stream.

Twelve named/anchor title/version checks produced no new flags. Primary citation trails and artifact follow-ups recovered further candidates, including three verified November 19 submissions; twenty-one newly prioritized leads remain queued for substantive reading. November 20–21 freshness, complete venue/journal inventories and older audit tails remain unverified. Successful coverage dates were not advanced.

Added complete-source appraisals of [DCPS](papers.md#dcps), [BRIDGE](papers.md#rag-in-a-trenchcoat) and [Safe Personal RSI](papers.md#safe-personal-rsi): **213 works, 26 systems and eight routes**. DCPS and Safe Personal RSI have November 17–18 first preprint submissions. BRIDGE's verified NeurIPS record has earlier publication metadata, so its November arXiv date is not treated as first-ever public release or an established weekly event. Three reading routes connect the new evidence. No completed weekly issue is outstanding; original editions remain unchanged. No research code, model, database, service or benchmark was executed; no datasets, archives or model weights were downloaded.

## 2026-11-22 — Execution evidence, infrastructure and robot learning

Attempted the November 2–22 overlap across nine mechanisms and two primary-source families, retaining eighteen theme/source rows and forty indexed query variants. The initial metadata-API request returned HTTP 429; other branches were skipped without retry or alternate-host requests. Current feed, union and recall-control counts remain unavailable rather than inherited from earlier passes. Thirty-four selected original records and official venue pages supplement the indexed search. One workflow batch has incomplete full-response capture, with query/title/URL metadata and selected primary evidence retained.

Thirteen named/anchor title/version checks showed no new flags. Primary forward/backward citation trails and selected artifact reviews supplied further leads; seventeen newly prioritized candidates remain queued for full appraisal. An older original Gödel-machine theory record was recovered through a survey, retaining its 2003 first submission and later versions; proofs and publication aliases remain unreviewed. November 20–22 freshness, full venue/journal inventories and earlier catch-up tails remain incomplete. Failed or skipped checks did not advance successful coverage dates.

Added complete-source appraisals of [GRAFT](papers.md#graft), [RSIBench-Infra](papers.md#rsibench-infra) and [RoboCoEvo](papers.md#robocoevo): **216 works, 26 systems and eight routes**. Their first linked preprints are November 14–18, not today's inspection date. Three reading routes connect the new evidence. No completed weekly issue is outstanding, and existing editorial snapshots remain unchanged. No research code, model, simulator, robot, infrastructure or benchmark was executed; no datasets, archives or weights were downloaded.

## 2026-11-23 — Recovered discovery, foundational theory and weekly reading

Searched the November 2–23 overlap across nine mechanisms and arXiv plus official venue/journal sources. The metadata API recovered: thirteen pages across four query branches include 2,000 broad-query records and a deduplicated union of 1,977 records updated from November 2 UTC. Agent-free branches supply 172 records absent from the broad query, including both recall controls. The unchanged broad expression recovers 120 IDs absent from its November 20 snapshot; this is an indexing/query comparison, not a count of releases since yesterday. The newest observed update is November 19, leaving November 20–23 freshness unverified.

Fifty-two documented indexed queries include forty daily variants and twelve Monday catch-up variants. Eighteen daily source/theme rows and eight catch-up rows retain their individual boundaries; two catch-up rows lack saved results and remain incomplete. The 90-day rotation examined parameter learning/forgetting, scientific applications and embodied learning through selected primary records. Thirty-eight overlapping stream matches, sixteen direct catalog records and two official venue aliases establish no new title/version discrepancy. Citation trails and artifact checks add leads; two public artifact metadata requests were rate-limited and one survey HTML endpoint was unavailable, without a dead-source claim. Twenty-four new prioritized candidates await full-text appraisal. Complete venue/journal inventories and older audit tails remain pending; successful coverage dates were not advanced.

Added the original [Gödel Machine](papers.md#goedel-machine) after complete arXiv v5 theory/proof appraisal: **217 works, 26 systems and eight routes**. Its 2003 first release and later publication variants remain separate from this inspection date. Published the [November 16–22 weekly edition](weekly/2026-11-16.md) with five previously source-reviewed new papers, verified event timestamps and original review dates. Prior issue bodies and citation snapshots remain unchanged. No research code, prover, model, simulator or benchmark was executed; no datasets, archives or weights were downloaded.

## 2026-11-24 — Memory access and the value of skill revisions

Continued the November 2–24 overlap across nine mechanisms and arXiv plus official venue/journal sources, with forty indexed query variants and eighteen source/theme rows. Thirteen successful metadata-API pages include 2,000 broad-query records, 1,914 updated from November 2 UTC, and a four-branch union of 2,090 window records. Agent-free branches supply 176 absent from the broad query, including both recall controls. The union adds 113 IDs versus the preceding pass, comprising 75 currently first-version records and 38 revisions; these are query/index differences, not releases since yesterday. The newest observed update is November 20 UTC, leaving later freshness unverified.

Twenty-five selected primary landing/venue fetches and four versioned bodies supplement discovery. Ten direct catalog checks and thirty-eight overlapping stream matches produce no title flags and one newer-version flag, Safe Personal RSI v2. Complete normalized HTML text differs only in authorship/front matter and Appendix K; this is not an independent image/layout comparison. Historical scientific appraisals and weekly v1 snapshots remain unchanged. Forward/backward citation contexts and eighteen newly prioritized pending leads are retained. Complete venue/journal inventories, earlier monthly tails and unfinished deeper safety checks remain open; successful coverage dates were not advanced.

Added complete-source appraisals of [GrepMem](papers.md#grepmem), [SkillPlumber](papers.md#skillplumber) and [SkillDiff](papers.md#skilldiff): **220 works, 26 systems and eight routes**. Their first preprints appeared November 18–19, not on this inspection date. Two routes connect lossless memory, guided repair and feedback-free erosion. No completed weekly issue is outstanding, and every earlier issue remains unchanged. Source inspection and local catalog checks did not execute linked research code, models, training, datasets or benchmarks.

## 2026-11-25 — Co-development, revised records and embodied learning

Continued the November 2–25 overlap across nine mechanisms and two primary-source families with forty-four indexed query variants, eighteen daily source/theme rows and selected application queries. Fifteen successful metadata-API pages cross the cutoff in all four branches: 2,200 broad-query records include 2,157 updated from November 2 UTC, and the union contains 2,366 window records. Agent-free variants add 209 absent from the broad query, including both recall controls. There are 277 IDs absent from the preceding union, with 199 currently at v1 and 78 revised; one preceding ID is not retrieved now. These are indexing/query differences, not counts of new releases or evidence of withdrawal. Newest observed update is November 23 UTC; later freshness remains unverified.

Twenty-six selected primary fetches, forty-one overlapping catalog stream matches and eleven direct catalog checks identify RSIBench-Infra's newer title and two other version flags. The Infra v2 title/header change is verified by full text and scientific-page comparison; ReScopeBench v2 is front-matter-only at normalized-text depth; Safe Personal RSI v2 was already triaged. Nineteen newly prioritized pending leads and bounded forward/backward citation contexts are retained. Full venue/version/withdrawal inventories and older monthly/90-day tails, including incomplete deeper safety checks, remain open. Successful coverage dates were not advanced.

Added complete-source appraisals of [CoEvoBench](papers.md#coevobench), [Acting to Learning](papers.md#acting-to-learning) and [Embodied-Harness](papers.md#embodied-harness), and updated [RSIBench-Infra's](papers.md#rsibench-infra) authoritative title: **223 works, including twenty benchmarks, 26 systems and eight routes**. New entries retain their November 20 first-preprint dates; Embodied-Harness's current v2 was reviewed separately from its unversioned project PDF. Three routes connect the evidence. No completed weekly issue is outstanding; all historical weekly bodies/citation snapshots and per-entry scientific inspection dates remain intact. No research code, model, dataset, simulator or robot was executed.

## 2026-11-26 — When agents need to act on past evidence

The November 2–26 search covered nine mechanism families across arXiv and official conference and journal sources. Sixteen arXiv API pages yielded 2,534 distinct records updated since November 2 UTC. Queries without a mandatory “agent” term supplied 230 of them, including SIM and DCPS. Compared with the previous search, 169 identifiers appeared and one dropped out. The latest returned update was November 24 at 18:58 UTC. Later indexing and older venue inventories still have gaps. Twelve new leads await primary full-text and version review.

The [Detection Gap study](papers.md#detection-gap) cites earlier program-revision work, including STOP. Following [Leto](papers.md#leto) back to [Memory-R1](papers.md#memory-r1) recovered its July ACL publication record. A comparison of two fresh v2 records also clarified how [Acting to Learning](papers.md#acting-to-learning) counts reserved checkpoints. Both new papers are in the reading routes. The catalog now contains **225 research works and 26 systems**.

## 2026-11-27 — Skill revision, scientific transfer and benchmark reanalysis

The November 2–27 search used forty indexed query variants across arXiv, official publication sources, nine mechanisms and application settings. Eight pages of the broad arXiv query returned 1,600 records. The oldest update retrieved was November 9 and the newest was November 25 UTC. Rate limiting interrupted pagination before the overlap cutoff and the three complementary queries. Records absent from the preceding search may reflect indexing or search coverage. The remaining interval, revisions and venue inventories are still open.

[VISE](papers.md#vise) connects skill revision to earlier work on [SkillOpt](papers.md#skillopt). [RecurSciBench](papers.md#recurscibench) tests the transfer of changes made by scientific agents, including [Hyperagents](papers.md#hyperagents). The [Skill Lift Audit](papers.md#skill-lift-audit) re-examines decisions drawn from sparse SkillsBench trials. All three annotations draw on the versioned full papers. The catalog contains **228 works, including 21 benchmarks, and 26 systems**.

## 2026-11-30 — Where does an agent’s experience transfer?

Seventeen arXiv metadata pages across four query families returned 2,679 distinct records updated since November 2 UTC. Queries that did not require the word “agent” added 242 records beyond the broad search. The latest returned update was November 25 UTC. The November 26 announcement lists provide a separate date check, but indexing for later days remains uncertain. Forty indexed query variants covered nine mechanisms and application settings across arXiv and official venue sources. The 90-day catch-up also examined multilingual transfer, embodied and scientific tasks, and evaluation of regressions. Older venue inventories and unreviewed leads remain open.

The [weekly issue for November 23–29](weekly/2026-11-23.md) features four first releases with versioned full-text reviews. [IRTIQA](papers.md#irtiqa) adds a multilingual evaluation of English-evolved agents. [StreamMemBench](papers.md#streammembench) evaluates [A-Mem](papers.md#a-mem) and seven other memory systems and retrieval baselines. Its first preprint appeared in June and its Findings of EMNLP publication in October. It joins the catalog as an older discovery. The EmbodiedRSI v2 record and PEAM proceedings entry still match their catalog reviews.

## 2026-12-01 — Monthly venue and revision review

The December review screened conference and journal title lists for work published or listed from December 2025 through November 2026. Sources included ACL, EMNLP, AAAI, ICML, ICLR, COLM, TACL, TMLR and the NeurIPS program. The NeurIPS poster list led to two paper-level venue updates. Program listings can precede final proceedings. Keyword screens can miss renamed works, and the candidate backlog still requires paper-level review.

The overlapping arXiv search returned 2,903 distinct identifiers updated since November 2 UTC across four query families. The newest returned update was November 27 UTC. Relative to the November 30 search, 225 identifiers entered the results and one dropped out. These are retrieval differences. Indexed searches also covered nine learning mechanisms and coding, tool-use, scientific and embodied applications. Checks of survey bibliographies and companion collections supplied leads, including the older forgetting measures that [RECAP](papers.md#recap) adapts to prompt updates. [HoMe](papers.md#home-memory-harness) connects memory evaluation to external harness optimization. The catalog now contains **232 works, including 24 benchmarks, and 26 systems**.

## 2026-12-02 — Regression tests, training feedback and revised evidence

Indexed searches across arXiv and official venue sources covered nine mechanism families and application settings. The arXiv metadata API returned HTTP 403 for all four query families. As a fallback, the November title lists for cs.AI, cs.CL, cs.LG and cs.RO yielded 12,805 distinct identifiers. These monthly lists include records outside the November 2 overlap start and cannot recover every revision. Current category announcements supplied additional replacement records, including the revised Skill Lift Audit and IRTIQA papers. The full overlap window for revisions remains open.

[MemRSI](papers.md#memrsi) follows work on learned memory writers including [Memory-R1](papers.md#memory-r1). [Self-Regression-Test](papers.md#self-regression-test) adds persistent behavioral tests to four skill-editing methods, including [SkillRL](papers.md#skillrl). [Self-Rewarded Exploration](papers.md#self-rewarded-exploration) tests what a single simulated user judgment can teach a policy when the environment supports replay. These additions bring the catalog to **235 works and 26 systems**.

## 2026-12-03 — Rechecking the revision window

The arXiv metadata API again returned results for all four overlapping queries. Twenty pages reached the November 2 cutoff and yielded 3,408 distinct identifiers updated in the window. The newest timestamp returned was December 1 UTC. Relative to the December 1 API search, 506 identifiers appeared and one dropped out. Current category announcements and indexed queries across nine mechanisms and application settings supplied additional leads. These checks do not settle later indexing, publication changes or older unresolved leads.

[Memory Loop Failures](papers.md#memory-loop-failures) follows the question-level effects of memory optimization, including GEPA. [LifecycleSkillBench](papers.md#lifecycleskillbench) separates a successful patch from a successful final task. [Executable Skill Learning](papers.md#continuous-executable-learning) asks whether verified practice transfers to independently written examinations. [DC-Bench](papers.md#dc-bench) holds a task and current observation fixed while changing earlier evidence. The catalog now contains **239 works, including 26 benchmarks, and 26 systems**.

## 2026-12-04 — Policy revision and experience reuse

The arXiv metadata query returned HTTP 429 on the first page, including a paced retry. Public category listings for November and December in cs.AI, cs.CL, cs.LG and cs.RO returned 14,090 distinct paper identifiers. Monthly titles cover a wider span than the November 2 overlap start and do not identify all revisions. The current new, cross-listed and replacement announcements, indexed searches across nine mechanism families, and direct version-history checks supplied additional evidence. The full revision window remains open.

[ReBranch](papers.md#rebranch) compares learned recovery with revisiting earlier actions and with Reflexion. [Continual Orchestration Bench](papers.md#continual-orchestration-bench) tests reuse when the policy governing a workflow changes. Its workshop program also confirmed [HyperSkill’s](papers.md#hyperskill) poster acceptance. [VideoCoEvo](papers.md#videocoevo) evaluates updates to an editor’s diagnostic guidance. [CogArch](papers.md#cogarch) compares a trained answer selector with and without episodic memory. The catalog now contains **243 works, including 27 benchmarks, and 26 systems**.

## 2026-12-07 — Experience reuse and the weekly issue

The [November 30–December 6 issue](weekly/2026-11-30.md) follows the evidence an agent carries into its next decision, from a fact that changes the correct action to a strategy that transfers between simulator tasks. All four picks have first arXiv submissions within the covered Sydney week. The results and limitations refer to the cited versions.

Daily searches covered nine mechanisms and application settings across arXiv and official venue sources. An overlapping metadata search recovered after an interrupted page and returned 3,689 distinct identifiers updated since November 2 UTC. The newest returned update was December 3 UTC. Separate category announcements and direct submission histories supplemented the search. Later indexing, aliases and older venue inventories remain open.

The 90-day catch-up revisited embodied adaptation, scientific confirmation and learning from user corrections. It brought the November [Amortizing Self-Correction](papers.md#amortizing-self-correction) proceedings paper into the catalog alongside the more recent [EmbodiEvo](papers.md#embodievo), [SC2SE](papers.md#sc2se) and [EvidenceTree](papers.md#evidencetree). SC2SE compares with Self-Refine, while EvidenceTree situates its approach alongside sequential falsification of scientific hypotheses. The catalog contains **247 works, including 27 benchmark papers, and 26 systems**.

## 2026-12-08 — Editor comparisons and persistent memory

Twenty-two pages across four arXiv query families returned 3,805 distinct identifiers updated since November 2 UTC. Compared with the preceding search, 116 additional identifiers appeared. The latest returned update was December 4 UTC. New and replacement announcements, indexed queries across the nine mechanisms and application settings, and targeted venue and version checks supplemented this screen. Indexing after the latest returned timestamp and older unresolved leads remain open.

[Waiting for Gödel](papers.md#waiting-for-godel) revisits the editor comparison in Hyperagents. The [embodied RSI survey](papers.md#embodied-rsi-evidence-survey) led back to [Grounded RSI](papers.md#grounded-rsi), whose first preprint appeared November 29 and whose December 2 revision was reviewed. [Pass-Critic](papers.md#pass-critic) and [Evolving Belief Memory](papers.md#evolving-belief-memory) use matched controls to test whether keeping evidence changes later behavior. The catalog now contains **252 works, including seven surveys and 27 benchmark papers, and 26 systems**.

## 2026-12-09 — Matching names, versions and research artifacts

Twenty-three arXiv metadata pages across four overlapping query families returned 4,114 identifiers updated since November 2 UTC. Relative to the previous pass, 311 identifiers entered the results and two dropped out. The latest update returned was December 7 UTC. Current category announcements and indexed searches across nine mechanisms and application settings supplemented the search. The replacement listings surfaced new versions of HoMe, SC2SE, MemRSI and CogArch. Later indexing and older unresolved leads remain open.

Tracing a repository name recovered two distinct primary studies. [CoEvoX](papers.md#coevo-rsi-su) is the name now used by the authors of the October CoEvo-RSI preprint. [CoEvo-RSI by Wu et al.](papers.md#coevo-rsi-wu) is a separate December study. [CoMem](papers.md#comem-memory-control), the [Harness Sensitivity Audit](papers.md#harness-sensitivity-audit) and [StreamAPD](papers.md#streamapd) extend coverage of memory control, evaluation reliability and policy distillation. The catalog contains **257 works, including 28 benchmarks, and 26 systems**.

## 2026-12-10 — Harness revision and candidate selection

Across four overlapping arXiv searches, 24 pages yielded 4,253 distinct identifiers updated since November 2 UTC. The most recent returned update was December 8 UTC. The new, cross-listed and replacement announcements across four categories contained 955 distinct identifiers. Indexed venue searches and citation checks supplemented those results. Later indexing and older leads remain open.

[HER-Bench](papers.md#her-bench) tests whether a revised executor program transfers to tasks from unseen papers. [Retrospective Verifier Distillation](papers.md#retrospective-verifier-distillation) tests how often a selector recovers a correct answer from a fixed pool. Its references connect the replay experiment to earlier [work on execution-based verification](https://proceedings.mlr.press/v202/ni23b.html). Replacement announcements led to a substantive correction for [SC2SE](papers.md#sc2se). The catalog contains **259 works, including 29 benchmarks, and 26 systems**.

## 2026-12-11 — Learning from failures and checking what persists

The arXiv metadata search returned 1,400 records updated between November 28 and December 9 UTC before a rate limit interrupted pagination. A separate screen of November and December submission lists returned 17,588 distinct identifiers across four categories. Current new, cross-listed and replacement announcements contained 850 distinct identifiers. These listings and searches of official venue indexes supplement the interrupted search. Revision coverage back to November 2 remains incomplete.

[Forth-and-Back](papers.md#forth-and-back), [SOMem](papers.md#somem-schema-memory) and [EvoSkillQA](papers.md#evoskillqa) study which skill or memory edits help on later tasks. [Robot Daily Exam](papers.md#robot-daily-exam) follows the same question across simulated workdays. Its citations connect workspace persistence to Reflexion and Voyager. Version checks for the Harness Sensitivity Audit and StreamAPD found no change to their cataloged results. The catalog contains **263 works, including 30 benchmarks, and 26 systems**.

## 2026-12-14 — Training budgets, harness evaluation and robot retention

The [December 7–13 weekly issue](weekly/2026-12-07.md) features three first releases verified against their arXiv submission histories. The weight-update meta-analysis revisits STaR and related training methods, HarnessWorld checks predictions against task executions, and PACE tests whether individual robot episodes still succeed after a policy update. The three additions bring the catalog to **266 works, including eight surveys and 30 benchmarks, alongside 26 systems**.

The catch-up searched back to September 15, with additional checks on embodied retention, training-loop comparisons and continual tool use. The arXiv metadata search returned nine pages before rate limiting interrupted revision coverage. A separate announcement screen yielded 817 distinct identifiers, supplemented by monthly category listings and searches of official venue indexes. The ACL Anthology records for [continual tool documentation adaptation](https://aclanthology.org/2026.findings-acl.1082/) and [ToolCPT](https://aclanthology.org/2026.findings-acl.776/) are leads for full-text review. Later indexing and the incomplete revision window remain open.
