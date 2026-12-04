# Multiagent Multiensemble Factorized World Model Data Comparison

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24833779.svg)](https://doi.org/10.5281/zenodo.24833779)

This repository contains experimental results associated with the paper **“Factorized Ensemble World Models with Multi-Agent Consensus for Model-Based Reinforcement Learning,”** submitted to *IEEE Access* and currently under review.

The paper studies the proposed factorized ensemble world-model and multi-agent consensus method alongside DreamerV3 across four environments: CartPole, Reacher, UR-5 reaching, and Smart Home climate control. The files here are the experiment data used for those comparisons; this repository does not include the training code or the manuscript. The paper's claims and results have not been independently validated by this repository.

## Repository contents

Results are grouped first by method and then by environment:

```text
data/
├── multiagent_multiensemble/
│   └── <environment>/
│       └── multiagent_multiensemble_<environment>_run_<n>.csv
└── dreamerv3/
    └── <environment>/
        └── <seed-directory>/
            └── scores.jsonl
```

The environments are `cartpole`, `reacher`, `ur5`, and `smart_home`. Each method/environment combination contains 50 runs or seeds (numbered 0–49).

## Data license

The datasets in `data/` are available for research and other non-commercial purposes under the [Creative Commons Attribution-NonCommercial 4.0 International License](LICENSE-DATA.md). This license applies to the data only, not to software or other materials. Check the license file for its scope and terms.

### Multiagent Multiensemble

Each CSV is one run. Its columns are:

| Column | Description |
| --- | --- |
| `timesteps` | Training timestep associated with the recorded values |
| `wm_training_rewards` | World-model training rewards |
| `wm_sim_world_rewards` | Rewards from world-model simulation |
| `wm_sim_real_rewards` | Rewards from simulation/evaluation against the real environment |
| `real_training_rewards` | Real-environment training rewards |
| `real_eval_rewards` | Real-environment evaluation rewards |

### DreamerV3

Each seed directory contains a `scores.jsonl` file with one JSON record per line. Records include the training `step` and `episode/score`.

