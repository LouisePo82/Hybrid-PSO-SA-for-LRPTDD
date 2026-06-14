# A Hybrid PSO–SA Approach for the Location–Routing Problem with Time-Dependent Demands

This repository contains the source code, course documents, retained experimental results, and reproducibility materials developed for the **Metaheuristics** course at the National Taiwan University of Science and Technology.

The project studies the **Location–Routing Problem with Time-Dependent Demands (LRPTDD)**. In this problem, customer demand accumulates over time, the pickup quantity depends on vehicle arrival time, customers may require multiple visits, and depot-selection and routing decisions jointly affect total operating cost.

The work was developed through two connected course stages:

1. a paper presentation analyzing the original LRPTDD study, its mathematical model, and its SA-based solution methods; and
2. a final project proposing and evaluating a **Hybrid Particle Swarm Optimization–Simulated Annealing (PSO–SA)** framework.

The submitted report and presentation are retained unchanged under `docs/` as course-project evidence.

## Course context

- **Course:** Metaheuristics
- **Project type:** Paper presentation and final algorithm-development project
- **Institution:** National Taiwan University of Science and Technology

The project developed progressively from academic-paper analysis to the implementation and evaluation of a proposed hybrid metaheuristic.

## Stage 1 — Reference-paper analysis

The selected reference paper was:

> Yu, V. F., Redi, A. A. N. P., Yulianto, A., & Tsai, P.-C. (2021). *Location-routing problem with time-dependent demands: Models and algorithms*. Computers & Industrial Engineering, 156, 107241.

During the paper-presentation stage, the group:

- explained the classical Location–Routing Problem and the effect of time-dependent demand;
- reviewed the integrated Mixed-Integer Nonlinear Programming formulation;
- examined depot selection, customer assignment, vehicle routing, time windows, and capacity constraints;
- explained the time-dependent pickup constraint and multi-sequence demand collection;
- reviewed the paper’s baseline Simulated Annealing and SA with Local Search methods;
- discussed the computational limitations of exact optimization for larger instances;
- identified limited global exploration and possible search stagnation as motivations for a hybrid approach; and
- proposed combining PSO-based global exploration with SA-based local refinement.

## Stage 2 — Final project

The final project transformed the proposed hybrid concept into an executable LRPTDD optimization implementation.

The project work included:

- reconstructing the LRPTDD data structure and evaluation logic from the paper;
- implementing customer and depot data loading;
- implementing Euclidean route-cost calculations;
- implementing greedy initialization, capacity splitting, and 2-opt improvement;
- implementing time-dependent demand accumulation and multi-sequence pickup evaluation;
- implementing SA neighborhood operations and acceptance behavior;
- implementing the SALS refinement path;
- representing PSO solutions through continuous priority keys;
- combining global-search and local-refinement concepts in the proposed Hybrid PSO–SA framework;
- comparing SA, SALS, and Hybrid PSO–SA;
- generating convergence plots, route visualizations, and summary CSV files; and
- preserving the result artifacts used in the submitted report.

## Project development path

```text
Paper selection
        ↓
Analysis of the LRPTDD model
        ↓
Review of MINLP, SA, and SALS
        ↓
Identification of limited global exploration
        ↓
Proposal of a Hybrid PSO–SA method
        ↓
Paper-based LRPTDD reconstruction
        ↓
Priority-key representation and route decoding
        ↓
SA-based local refinement
        ↓
Benchmark and scenario experiments
        ↓
Cost, convergence, and route analysis
        ↓
Final report and retained evidence
```

The original LRPTDD formulation, time-dependent pickup behavior, and SA/SALS foundations come from the reference paper. The Hybrid PSO–SA design and the associated computational study are the project-specific extension.

## Main project objective

The main objective is to investigate whether adding PSO-based global exploration to an SA-based LRPTDD framework can improve solution exploration, convergence behavior, and final routing cost while retaining local refinement capability.

The project addresses the following questions:

- How can continuous PSO positions represent discrete customer-routing sequences?
- How can priority-key solutions be decoded into depot-based routes?
- How can SA refine promising solutions generated during the global-search process?
- How do SA, SALS, and Hybrid PSO–SA compare in cost, runtime, convergence, and route structure?
- How does time-dependent demand affect route feasibility and repeated pickup requirements?

## Main project contribution

| Contribution level | Project contribution |
|---|---|
| Problem reconstruction | Paper-based implementation of LRPTDD routing, timing, demand accumulation, capacity, and multi-sequence evaluation |
| Algorithmic extension | Proposed Hybrid PSO–SA framework combining priority-key global exploration with SA local refinement |
| Experimental evidence | Retained benchmark and scenario results with summary tables, convergence figures, and route visualizations |
| Reproducibility | Documented source code, reference configurations, frozen report evidence, and isolated timestamped outputs for new runs |

## Team members

### 1. Dong Boi Thi

**Main responsibilities:**

- reference-paper analysis;
- LRPTDD problem interpretation;
- mathematical-model and constraint analysis;
- final-project direction and formulation planning;
- paper-based SA and SALS reconstruction;
- Hybrid PSO–SA design and implementation;
- priority-key representation and decoding logic;
- time-dependent demand and multi-sequence evaluation implementation;
- experiment setup and execution;
- result analysis;
- convergence and route visualization;
- report evidence preparation;
- repository structure and reproducibility preparation;
- final report and presentation development.

### 2. I Wayan Kintara Anggara Putra

**Main responsibilities:**

- reference-paper analysis;
- methodological review;
- review of the connection between the original paper and the proposed Hybrid PSO–SA method;
- result checking and verification;
- documentation review;
- report proofreading;
- presentation preparation; and
- presentation proofreading.

## LRPTDD problem overview

The LRPTDD extends the classical Location–Routing Problem by allowing customer demand to increase over time.

The optimization process must determine:

- which depots to open;
- which depot serves each customer;
- the customer-visit order;
- the timing of each pickup;
- the load collected at each visit;
- whether additional pickup sequences are required; and
- how to minimize travel, depot-opening, and vehicle-utilization costs.

A route that is geometrically short may still be infeasible because:

- the vehicle capacity is exceeded;
- the depot capacity is exceeded;
- a customer or depot time window is violated;
- accumulated demand is not completely collected; or
- additional time-dependent pickup sequences are required.

## Original solution approaches

The reference study proposed two SA-based approaches.

### Baseline Simulated Annealing

The baseline SA explores neighboring solutions through operations such as:

- swap;
- insertion; and
- 2-opt.

Improving moves are accepted directly, while deteriorating moves may be accepted probabilistically according to the current temperature.

### Simulated Annealing with Local Search

SALS supplements the baseline SA with additional local refinement. It repeatedly applies swap and insertion operations around promising solutions to improve local exploitation.

## Proposed Hybrid PSO–SA framework

The submitted project proposes combining two complementary search behaviors.

### PSO as global exploration

Each particle is represented by continuous priority keys. Sorting the key values produces a customer permutation, allowing the continuous PSO search process to generate different discrete routing structures.

### Route decoding

A particle is decoded through:

1. customer ordering from priority keys;
2. depot selection and assignment;
3. route ordering and 2-opt improvement;
4. capacity-based route splitting; and
5. LRPTDD objective evaluation.

### SA as local refinement

SA refines promising encoded solutions through neighborhood moves and probabilistic acceptance. This provides local exploitation around the regions identified during broader exploration.

## Experimental scope

The submitted experiments compare:

- SA;
- SALS; and
- Hybrid PSO–SA.

The retained evidence covers:

- the paper/benchmark configuration;
- Scenario 1;
- Scenario 2; and
- Scenario 3.

Performance was evaluated through:

- total routing cost;
- execution time;
- relative iteration behavior;
- convergence history; and
- route visualization.

For the complete submitted interpretation and conclusions, refer to the final project report in `docs/`.

## Repository structure

```text
.
├── main.py
├── requirements.txt
├── README.md
├── CODE_PRESERVATION.md
├── configs/
│   ├── benchmark.yaml
│   ├── scenario_1.yaml
│   ├── scenario_2.yaml
│   └── scenario_3.yaml
├── data/
│   ├── customers.csv
│   └── depots.csv
├── docs/
│   ├── Metaheuristics_Group7_Final_Project_Report.pdf
│   └── Metaheuristics_Group7_Paper_Presentation.pdf
└── results/
    ├── frozen_report_results/
    │   └── 2025-12-06/
    │       ├── benchmark/
    │       ├── scenario_1/
    │       ├── scenario_2/
    │       └── scenario_3/
    └── reproduced/
        └── YYYY-MM-DD_HH-MM-SS/
```

## Main repository components

### `main.py`

Primary executable file containing:

- configuration values;
- data loading;
- distance and route utilities;
- initialization and route decoding;
- time-dependent demand evaluation;
- SA and SALS logic;
- priority-key solution representation;
- Hybrid PSO–SA execution;
- result export; and
- plotting functions.

The source has been documented extensively with design comments. The optimization formulas, parameter values, function names, and main algorithm flow remain based on the submitted Scenario 1 implementation.

A small repository-management update was added so that every new run writes to a separate timestamped folder under `results/reproduced/`.

### `configs/`

Contains readable YAML records for the benchmark and three retained scenario parameter sets.

The current implementation uses the `CONFIG` dictionary inside `main.py`. The YAML files are retained as reference presets for inspection and manual customization.

### `data/`

Contains the customer and depot input CSV files used by the implementation.

### `docs/`

Contains:

- the submitted final project report; and
- the original paper presentation.

### `results/frozen_report_results/2025-12-06/`

Contains historical result artifacts used in the submitted project report.

These files are frozen evidence and are not used as the output destination for new runs.

### `results/reproduced/`

Contains newly generated experiments. Each execution creates a folder such as:

```text
results/reproduced/2026-06-14_15-30-20/
```

This prevents new experiments from overwriting previous runs or the frozen report evidence.

## Installation

Python 3.10 or newer is recommended.

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Windows PowerShell

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Running the project

From the repository root:

```bash
python main.py
```

The default source configuration corresponds to **Scenario 1**.

The LRPTDD evaluator may require substantial runtime because each candidate can require repeated arrival-time, accumulated-demand, capacity, and multi-sequence calculations.

## Customizing an experiment

Edit the `CONFIG` dictionary near the top of `main.py`.

The principal settings are:

- customer and depot files;
- vehicle capacity;
- vehicle cost;
- SA initial and final temperatures;
- cooling coefficient;
- inner-loop iteration factor;
- non-improving threshold;
- local-search steps;
- PSO swarm size;
- PSO iteration limit;
- inertia weight;
- cognitive and social coefficients; and
- SA-refinement interval.

The YAML files under `configs/` provide the retained benchmark and scenario parameter values as convenient references.

## Output structure

A typical execution produces:

```text
results/reproduced/YYYY-MM-DD_HH-MM-SS/
├── summary_results.csv
├── SA_routes.png
├── SALS_routes.png
├── PSO_routes.png
├── SA_convergence.png
├── SALS_convergence.png
└── PSO_convergence.png
```

`summary_results.csv` records:

- algorithm name;
- best cost;
- execution time; and
- reconstructed final solution.

The terminal also prints the total cost, runtime, and routes generated for each method.

## Frozen report evidence

The retained project date is stored in ISO format:

```text
2025-12-06
```

This corresponds to **06 December 2025**.

The frozen folders preserve the available summary CSV files, convergence figures, route figures, and supporting artifacts used in the submitted course project.

New runs are written only under `results/reproduced/` and do not overwrite these folders.

## Interpretation notes

- The implementation was reconstructed from the published formulation and pseudocode rather than from the original authors’ source code.
- LRPTDD objective evaluation is computationally heavier than a classical fixed-demand LRP because demand and feasibility depend on arrival time.
- Metaheuristic results may vary across repeated executions because random neighborhood operations are used.
- Execution time depends on the machine, Python environment, and selected parameter settings.
- The retained result folders represent the evidence used in the submitted report; newly reproduced values may differ.
- The project should be interpreted as a course-project algorithmic extension and computational study.

## Project scope

The repository focuses on:

- location and routing decisions;
- time-dependent demand accumulation;
- repeated pickup sequences;
- depot and vehicle capacities;
- customer and depot time windows;
- greedy initialization;
- 2-opt route improvement;
- simulated annealing;
- local search;
- particle-swarm priority keys;
- hybrid global–local metaheuristics;
- convergence analysis;
- route visualization; and
- reproducibility and artifact preservation.

## Limitations and future work

The submitted report identifies several possible extensions:

- testing additional global metaheuristics such as GA, ACO, or Differential Evolution;
- evaluating larger multi-depot and multi-vehicle instances;
- introducing stochastic demand and travel times;
- using parallel or GPU-based computation; and
- applying the method to real waste-collection, food-harvesting, or return-logistics cases.

## Main learning outcomes

The project involved:

- optimization-problem interpretation;
- nonlinear routing-problem analysis;
- metaheuristic design;
- Simulated Annealing;
- local-search neighborhoods;
- Particle Swarm Optimization;
- continuous-to-discrete priority-key encoding;
- route decoding;
- time-dependent feasibility evaluation;
- experimental design;
- runtime and convergence analysis;
- route visualization;
- academic report preparation; and
- reproducibility documentation.

## Academic-use note

This repository preserves a course-project implementation built from a published optimization study.

It demonstrates the development path from:

```text
Paper analysis
+
Identification of an algorithmic limitation
+
Proposed Hybrid PSO–SA improvement
+
Paper-based LRPTDD implementation
+
Computational experiments
+
Retained evidence and reproducibility materials
```

The repository is intended for learning, experimentation, and future extension of LRPTDD metaheuristics.
