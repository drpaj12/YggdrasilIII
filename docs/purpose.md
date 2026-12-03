# Purpose and research questions

Every piece of Yggdrasil III exists for a stated purpose. Each purpose has research questions under
it, and every experiment and every feature answers one of those questions. The hierarchy runs:

- **Why**: the purpose of the suite and of each piece.
- **What**: the research questions that purpose raises.
- **How**: the experiments and features that answer a question.

A new experiment or feature names the question it answers (for example "Norns Q1.1"). An idea that
answers none of them is a new question: it is added here first, under a purpose, or dropped. The
experiment IDs in the tables (L12, N17, ...) are the ones the piece repositories use.

## The measures

The overarching measures of all CAD and chip design are **area**, **speed** and **power**. Each has
subtleties, and a question says which form it uses:

- **Area**: LUT and cell count, CLB count, grid size, channel width (routing area), hard-block use;
  for ASIC-like flows, gate count and gate area.
- **Speed**: critical-path delay and Fmax; the near-critical paths within a stated margin of the
  critical path; slack per path; hold as well as setup; and runtime of the tools themselves where a
  question is about the CAD flow.
- **Power**: dynamic power (switching activity times capacitance, with routed wirelength as a
  proxy for capacitance), static power, and clock power.

Some purposes serve the measures directly (a better packing gives a smaller or faster chip). Others
serve them through understanding: provenance says why a design came out at its area, speed and
power, and where in the HDL to change it. Each purpose below says which.

## The suite

**Suite purpose S1.** Take a design from HDL to a placed and routed chip and keep, for every object
at every step, where it came from, so that the area, speed and power of the result can be traced
back to the HDL that caused them.

**Suite purpose S2.** Be an open research platform for FPGA and ASIC-like CAD, interfaced with VTR
as one of its paths (not built to be comparable with it), and extended through plugins and tools
that never change the core.

## Odin III (trunk)

**Purpose O1.** A replacement for the top end of VTR's CAD flow, the part Yosys plus Parmys does
today: elaboration and front-end synthesis, handing BLIF to VPR. It is not a complete CAD flow.
Correctness of the front end and elaboration comes first.

**Purpose O2.** Provenance as one two-way granularity DAG over the whole CAD flow. The AST is its
upper layer (module, block, branch, statement, expression) and the netlist its lower layer (word,
gate, LUT, then BLE, CLB and site from VPR). Every step records a refinement (one to many) or a
coarsening (many to one); a coarsening that joins two or more distinct constructs is labelled a
join, with why the constructs were joined and how critical they are. Serves all three measures
through understanding.

**Purpose O3.** A platform that tools extend without core changes: a stable binding, plugins, and
outputs (JSON, dot, provenance maps) that other tools read.

| Question | Measure | Experiments and features |
|---|---|---|
| O Q1.1 Which designs does Odin III take through the VTR flow, and how do its area and speed compare with Parmys? | area, speed | QoR sweeps on the VTR benchmarks |
| O Q1.2 Is elaboration correct on every construct the front end accepts? | correctness | micro goldens, equivalence checks, VerilogEval run |
| O Q2.1 Which HDL statements, modules and words set the critical path and Fmax? | speed | critical-path attribution (V1.1.1); slack walls and critical balls (`odin3-flow --walls`): how many endpoints are nearly as slow as the worst, in which HDL words, through which shared trunk |
| O Q2.2 What is the full chain of origin of every netlist object, at every granularity, and which steps joined which constructs? | all | provenance granularity DAG (ADR D14, V1.2.0) |
| O Q2.3 Which constructs drive area and power, not only speed? | area, power | `wyrd mux-cost` (mux bits and LUTs of each `case`, `if`, `?:` and index; area only so far) |
| O Q2.4 Which optimizations does the end target allow that are not true for a generic target (tech mapping, partial mapping: FSM one-hot recoding, carry chains, hard blocks), and how much area and speed do they give? | area, speed | `fsm` recode, `hardmap`, `partial_map`, `lpmmap`; same HDL per target |
| O Q3.1 What must the binding and outputs expose for the side branches to work without core changes? | | ABI, Python binding, name maps |

## Wyrd III (canopy)

**Purpose W1.** Make every experiment reproducible and every result visible: sweeps of designs,
recipes and architectures under a memory budget, with every run kept and indexed.

**Purpose W2.** Show the provenance answers to a person: which HDL lines set area, speed and power,
in a view next to the source.

**Purpose W3.** Give humans a means to interact with the system and see the CAD: run it, look
inside each step, and change what goes in.

Purpose W2 as a three-dimensional view is carried by Heimdall III (next section); Wyrd III forwards
`wyrd viz` to it.

| Question | Measure | Experiments and features |
|---|---|---|
| W Q1.1 Can a sweep be rerun from its project file and give the same results? | | `wyrd run`, `wyrd.db` |
| W Q2.1 How does a designer see which lines set the critical path, and which constructs were joined? | speed | timing view over the attribution JSON; select lateness of each mux (`wyrd mux-cost`, with a routed run); the slack wall report (`wyrd walls`): why a design will not go faster, and which HDL lines to change |
| W Q3.1 What does a person need to see, at each step of the flow, to follow what the CAD did to their design? | | `wyrd-gui`, report per run |
| W Q3.2 What does a placement look like when every atom carries its HDL origin, pairing class and criticality, so that a person can see what the packer and placer did and why? | area, speed | Wyrd placement atlas over the Norns placement corpus |
| W Q3.3 What does a person need to see to browse the Mímir dataset and compare designs, flows and experiment arms, with how each value was obtained, down to the near-critical paths and the logic cones behind a hot HDL line? | area, speed | Wyrd Mímir browser; HDL heat, path view and fan-in/fan-out cones over Mímir timing paths and the HDL graph |

## Heimdall III (canopy)

**Purpose H1.** Give a teaching and research view of what HDL becomes at every stage of a flow: one
benchmark as a stack of planes (HDL constructs, graph views, Odin III cells, LUTs, clusters, placed
atoms), with every object linked to the HDL line it came from, at every granularity of the provenance.
Planes carry a target (FPGA, ASIC or common), so the silicon flow of Odin III fits the same viewer.
Serves area, speed and power through understanding: any measured parameter can colour or size a plane.

**Purpose H2.** Analyse the structure of a netlist as a graph, linked to the HDL: graphlet and signature
views, and switching activity shown on every plane and per HDL line.

**Purpose H3.** Publish the views as a static site (no server code), so a benchmark can be shared and
each Mímir III catalogue row can link to its page.

| Question | Measure | Experiments and features |
|---|---|---|
| H Q1.1 Can a person follow one benchmark from an HDL line to its LUTs, clusters and placed atoms, and back? | | `heimdall export`, `heimdall serve`, the planes and the click-through column |
| H Q1.2 Does one viewer serve both the FPGA flow and the ASIC flow of Odin III? | | planes with a `target`; ASIC planes from the silicon flow |
| H Q2.1 Which parts of a netlist share structure, and where in the HDL are they? | | graph analytics (`heimdall analytics`): signatures, clusterings, graphlet types and instances |
| H Q2.2 Where does switching activity sit in the design, and which HDL lines carry it? | power | activity overlay (`heimdall activity`) from Bifrost III, Odin III's vectorless pass or ACE 2.0 |
| H Q2.3 Where is the slack wall of a design: which endpoints are nearly as slow as the worst, which HDL words and trunk make it, and where do the critical balls sit? | speed | the slack wall panel and the wall metrics (`heimdall site --walls-panels` for one run per page) |
| H Q3.1 Can a set of benchmark pages be built once and hosted on any web host? | | `heimdall site`, `heimdall refresh` |

## Bifrost III (canopy)

**Purpose B1.** Simulate the Odin III IR cycle by cycle, so that designs can be checked and played
with without leaving the suite. Switching activity from simulation is also the input power
estimation needs.

Simulation has two layers. Odin III holds the engine: the cycle simulator `sim` and its Python API
(set inputs, step, read, reset; the S1 simulation API), and the testbench interpreter `sim_tb` with
`run_testbenches`, waveforms (`--vcd`, `--vcd-all`), long-run feedback (`--progress`, the `--max-time`
WARNING), memories as cells and `read_verilog -P` (see {doc}`features` and the
[Odin III testbench page](https://drpaj12.github.io/odin3/testbench.html)). The vectorless
`activity` pass gives switching activity with no vectors at all. Bifrost III (`wyrd.bifrost`, over the
S1 API) is the bridge that Wyrd III's `wyrd sim`, the Simulate tab, testbench mode, power runs and
Midgard III use.

| Question | Measure | Experiments and features |
|---|---|---|
| B Q1.1 Does the simulated IR match the HDL's behaviour on the designs the suite uses? | correctness | `wyrd sim`, `sim_tb` testbenches compared with iverilog (OpenCores testbenches), VCD output |
| B Q1.2 Can recorded activity feed a power estimate of the placed and routed design? | power | `wyrd power run` (activity from a testbench, Odin III's vectorless `activity` pass or ACE 2.0) |

## Midgard III (canopy)

**Purpose M1.** Teach Verilog through play: the verilogTown game, with each player module compiled
and simulated by Odin III.

| Question | Measure | Experiments and features |
|---|---|---|
| M Q1.1 Does the game run students' modules faithfully and fast enough to play? | | `midgard` |

## Loki III (side branch)

**Purpose L1.** Find out whether we can reverse engineer a circuit.

**Purpose L2.** Go from a low-level, obfuscated, information-lost netlist back to behavioural HDL:
hierarchical, word-level Verilog that is the most readable equivalent of the netlist. Serves
security and understanding rather than a measure.

**Purpose L3.** Say why a construct cannot be recovered: which synthesis or optimisation step fooled
the unmapping, backed by data. Timing-driven and area-driven optimisation are among those steps, so
the answer includes how critical the joined logic was.

| Question | Measure | Experiments and features |
|---|---|---|
| L Q1.1 How much of a circuit's design (function, hierarchy, words, FSMs) can be recovered from its netlist alone? | | L0 to L2 pipeline, experiment rounds 2 and 3 |
| L Q1.2 How much more functional RTL does a language model recover from a netlist when it is given Loki's hints (words, datapath and control, partitions, FSM and register candidates) and told that designers follow HDL patterns? | | Gate-Breaker replica (Faruque et al., IPCCC 2025) with and without Loki hints |
| L Q2.1 What is recoverable in principle, per construct kind and per netlist floor (LUT, gate)? | | L14 identifiability and MDL |
| L Q2.2 Which netlist patterns identify which RTL idioms, learned from our own data? | | L12 corpus, signature dictionary, GNN scaling |
| L Q2.3 What patterns appear only in bigger designs, and do they help recovery? | | L13 bigger designs |
| L Q2.4 Can words, control nets and FSMs be found first, and the rest built around them? | | word-first detector; L9 to L11 |
| L Q2.5 Do a design's measured characteristics (Mímir: structure, size, Rent, reconvergence, structure classes) predict how hard it is to reverse engineer? | | Mímir E7 (RE difficulty), Mímir characteristics against Loki recovery results |
| L Q3.1 For each construct, at which step is it first lost, joined with what, why, and how critical was it? | speed, area | L15 loss audit (on the D14 provenance) |
| L Q3.2 Are constructs on near-critical paths less recoverable than the rest? | speed | L15 loss audit by criticality band |
| L Q3.3 How does a target-specific transformation (FSM one-hot vs binary recoding, carry chains, hard blocks) change a construct's netlist footprint, and does Loki recover more when it speculates which transformation was applied? | | FSM encoding speculation (first), then carry chains and hard blocks |

(mimir-purposes)=

## Mímir III (side branch)

**Purpose Mi1.** Be the circuit knowledge base of Yggdrasil III, and the dataset the other pieces mine.
The core is the dataset, its metrics and how each value was obtained. It holds the characteristics of
designs (structure, Hutton-style statistics, Rent's rule), the provenance relationships of ADR D14
(design intent and lineage are provenance), and the outcomes (quality of result per placer family),
in one tidy table. It also holds the classification of structures in a design with their downstream
mapping, the clusterings (algorithmic partitionings: packing and partitioning algorithms) with their
quality, and the algorithm parameters that change the mapping. Over time the data classifies
circuits, and the characteristics that classify them are what Mímir is for. Serves area, speed and
power through understanding: a classification says which kind of circuit a design is and therefore
what to expect from a flow.

**Purpose Mi2.** Make every number in the table traceable and checkable: each metric has a
registered definition, a unit, a level, a source and a validation, and each measurer is checked
against constructions with known answers (and against published values where the source can be read)
before its values are trusted.

The Mi prefix keeps these questions apart from Midgard III's M Q. Experiment IDs E4 to E11b are the
ones in the Mímir roadmap; the lane 1 questions have none.

| Question | Measure | Experiments and features |
|---|---|---|
| Mi Q1 Which characteristics classify circuits? | area, speed | the schema, the measurers and the classification lanes; E4 classification |
| Mi Q1.1 Is each measurer correct: does it give the known answer on constructions with known structure, and the published value where one is readable? | data | `tests/test_hutton.py`, `tests/test_rent.py`, the validation table of lane 1 |
| Mi Q1.2 How complete is the coverage: for each design and each level (hdl, elab, gate, lut, ble, clb, placed, routed), which metrics exist? | data | `mimir coverage`; MCNC, the Norns netlists and the Loki corpora at the gate and LUT levels in lane 1 |
| Mi Q1.3 Is the import complete: does every row of the existing Norns, Loki and atlas data that carries a number reach the table, and is every skip explained? | data | `mimir import`, the per-source counts |
| Mi Q1.4 Is Rent's exponent repeatable (across partitioner seeds, and across fit ranges) so that it can be a classifying characteristic? | data | test-retest in lane 1; fit-range study in a later lane |
| Mi Q1.5 Do the structural characteristics (depth, edge length, fanout, reconvergence, Rent p) separate the design families we hold (MCNC, VTR designs, Norns synthetic families, Loki micros)? | area, speed | E4 classification lane |
| Mi Q1.6 Are the characteristics stable from the gate to the LUT level of the same design, or does mapping change the class? | area, speed | lane 1 holds both levels for the Loki corpora; analysis in a later lane |
| Mi Q1.7 Which structure classes exist across the corpus, and what does each class map to downstream (LUT cone, carry chain, BLE, CLB, region)? | area, speed | E9 structure to mapping: the structure table from the HDL (ground truth) and from detectors, on MCNC, Norns VTR, Loki and the micros; structure lane (lane 3) |
| Mi Q1.8 Do clusterings (algorithmic partitionings) of designs, or of structures, agree with the known labels and stay stable across algorithms, parameters and seeds? | area, speed | E11 clustering (k-means, agglomerative hierarchical, spectral, HDBSCAN, GMM over structure, Rent, provenance and outcome features; stability by ARI; agreement with design labels); E11b data-mining clustering |
| Mi Q1.9 Is the slack wall a circuit characteristic: how tall is it, how many HDL words and LUTs make it, and how many seeds does each measure need? | speed | `mimir import-walls`, the `walls.*` metrics |
| Mi Q2 Do those characteristics predict QoR and placer sensitivity, across placer families? | area, speed | later lane over the imported Norns outcomes; E5, E6 |
| Mi Q2.1 Do the characteristics predict routed wirelength, channel width and critical-path delay, for the analytic family and for the annealing family separately? | area, speed | E5 QoR prediction per family; Norns rounds 1-7 rows, labelled by family |
| Mi Q2.2 Do they predict how much a design gains or loses when the placer changes (analytic against annealing, and between placers inside a family)? | area, speed | E6 placer sensitivity; Norns placer-families experiments |
| Mi Q2.3 Which algorithm parameters change the mapping of a structure class, and how much result quality (area, speed) follows from that? | area, speed | E10 parameter sweep (Odin ABC script, LUT K, architecture, AAPack unrelated clustering, the five placer arms; MCNC 20 plus Norns 15, seeds 1-3, smallest first) |
| Mi Q3 Can synthetic circuits match a Mímir profile? This follows the generator line of Hutton and of Kundarewich and Rose. | area, speed | E8 generator lane |
| Mi Q3.1 Can a generator reproduce the profile of a real design, to within the measurers' own repeatability? | data | E8; Hutton et al. (DAC 1996, FPGA 1997), Kundarewich and Rose (TCAD 2004), Stroobandt et al. (TCAD 2000) |
| Mi Q3.2 Does a profile-matched synthetic circuit give the same QoR and the same placer response as the real design? | area, speed | E8; later lane |

## The Norns III (side branch)

**Purpose N1.** Find what in the design tells us where to put it on the chip so that it
communicates minimally (wirelength, channel width) and quickly (critical-path delay).

**Purpose N2.** Say what the packer and placer did with the design, and why, in terms of the HDL:
what was clustered together, by which reason, and how critical it was.

**Purpose N3.** Find whether a clustering method built on higher-level ideas (words, statements,
modules, paths that belong together) improves placement.

| Question | Measure | Experiments and features |
|---|---|---|
| N Q1.1 Does seeding the anneal from netlist clusters or from provenance improve placement, and how hot can the anneal start before it destroys the seed? | area, speed | rounds 1 and 2 (after Gharibian et al.) |
| N Q1.3 Do I/O words and stage-by-bit layout tell us where words go? | area, speed | N10, N16 |
| N Q1.4 Does chip size follow HDL hierarchy as designs grow? | area | N13 |
| N Q1.5 Does an RTL-level depth estimate predict which statements set the critical path? | speed | N15 |
| N Q1.6 On designs with a known optimal clustering, how far are the VPR packer and the Norns HDL-aware packer from it, and how does the gap grow with size? | area, speed | known-optimal clustering benchmarks, after the known-optimum placement studies of Cong, Romesis and Xie (ICCAD 2003) |
| N Q1.7 On real designs, how far is the VPR packer from a best-known clustering made with hindsight from good placements, and how much would LUT duplication add? | area, speed | hindsight clustering over the placement corpus; duplication-candidate count (after Schabas and Brown, FPGA 2003) |
| N Q2.1 What gets clustered, for which reason (series, shared input, orthogonal, filler, or a hybrid), and how critical is it? | speed, area | N17 packing census |
| N Q2.2 What is reliably true of placements across designs and seeds? | all | N11, N12 knowns |
| N Q2.4 Mined from many placements linked to the HDL: which HDL relations (word, bit index, statement, module) predict which atoms sit together in good placements, and where does stock packing disagree? | area, speed | Norns placement corpus and mining, data first (after Gharibian, Shannon and Jamieson, TRETS 2013) |
| N Q3.1 Does packing by higher-level ideas keep HDL structure, and does it improve placement area and speed? | area, speed | N8, N9, N14 Norns packer |
| N Q3.2 Which higher-level ideas are worth clustering by, given what the census says gets clustered today? | area, speed | follows N17 |

## Verdandi III (side branch)

**Purpose V1.** Let another designer understand the CAD flow in all its complexities: from the
micro (one pass on one object) to the macro (the whole flow), on the real current code, with the
provenance of every touched object.

**Purpose V2.** Find a way for a human to start understanding complex software.

| Question | Measure | Experiments and features |
|---|---|---|
| V Q1.1 Can a designer follow one design through every pass and see what each did and why? | | record and replay |
| V Q2.1 What first view of a large program lets a newcomer start to understand it, and what order of steps after that? | | |

## Leman Russ III (side branch)

**Purpose R1.** Detect higher-level structure and anomalies in netlists, including hardware
Trojans, using the Odin III IR, its graph and its provenance, next to Loki III.

| Question | Measure | Experiments and features |
|---|---|---|
| R Q1.1 Which structures in a netlist do not belong to the design it claims to be? | | |
