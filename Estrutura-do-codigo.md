This codebase is best described as a research/optimization notebook library, not a conventional application with a single app entrypoint.

High-level architecture

- Primary composition:
  - Jupyter notebooks dominate the repo.
  - A few Python scripts and Markdown/HTML documentation support the modeling work.
  - The repo is organized around optimization case studies and domain modules rather than a shared production package.

- Core architectural pattern:
  - Each notebook is a self-contained experiment or scenario model.
  - The “modeling workflow” is usually:
    1. Define the energy system problem
    2. Build a MILP/LP formulation with Pyomo or Gurobi-style logic
    3. Add operational constraints (grid limits, battery SOC, PV output, tariff assumptions)
    4. Run scenarios and sensitivity analyses
    5. Interpret results and document assumptions

Main organization by area

- Top-level documentation:
  - EstadodaArte.md
  - GUIA_PESQUISA_CODE_FIRST_MILP.md
  - MAPA_Estruturante_EX.md
  - These act as research methodology docs and design guidance, not runtime code.

- Domain folders:
  - power_generation
    - focused on generation cost and dispatch optimization
  - battery_scheduling
    - battery charge/discharge scheduling and storage operation
  - electrical_power_generation
    - electrical generation planning and related optimization studies
  - economic_planning
    - cost-oriented planning and policy/scheduling scenarios
  - offshore_wind_farming
    - expansion into wind-driven generation / larger energy system planning
  - Linear
    - contains a more reusable MILP script, especially lucas-linearization-v2.py
  - notebooks
    - likely a structured home for notebook-based workflows

- Scenario-based notebook naming:
  - files like:
    - optimize_power_schedule.ipynb
    - battery_scheduling.ipynb
    - Modelagem_3Sistemas_de_Energia.ipynb
    - Modelagem_de_Recarga_de_Veículo_Elétrico.ipynb
    - Economia_de_Energia_EVE_Usinas_GN_e_PV.ipynb
  - This indicates the repo is built around multiple independent use cases rather than one centralized model.

The “real” software architecture

- There is no monolithic backend/service structure.
- Instead, the architecture is closer to:
  - data/model notebooks
  - domain-specific optimization cases
  - documentation and methodology
  - repeated scenario testing
  - result interpretation

- The reusable Python code in Linear/lucas-linearization-v2.py shows the more structured pattern:
  - dataclass-based input definitions
  - CSV/JSON data loading
  - MILP construction with PuLP
  - scenario generation
  - sensitivity analysis
  - JSON output export
  - This is the closest thing to a proper “core module” in the repo.

Technology stack

- Python is the core language.
- Jupyter Notebook is the dominant interface.
- Optimization libraries are central:
  - Pyomo
  - Gurobi
  - PuLP/CBC (in the script)
- For research workflows, the repo relies on:
  - pandas and numerical analysis
  - scenario configuration
  - optimization model generation
  - notebook-driven analysis

How to think about it

This is essentially a research repository for:
- energy systems optimization
- microgrids
- EV charging
- battery scheduling
- generation dispatch and cost minimization

Its architecture is “case-study driven” rather than “product driven”:
- model notebook per problem
- shared optimization ideas across cases
- docs explain assumptions and research methodology
- a few reusable patterns and scripts support the common logic

If you want, I can also give you:
- a repo map by folder and purpose
- a “component diagram” view of the project
- or a “how the optimization workflow flows from notebook to result” breakdown.