# AnyPro

Official code repository for the USENIX NSDI 2026 paper:

> **AnyPro: Preference-Preserving Anycast Optimization based on Strategic AS-Path Prepending**

- Venue: **USENIX NSDI 2026**
- Paper PDF: https://www.usenix.org/system/files/nsdi26-zhou-minyuan.pdf

---

## Citation

If you find this repository useful in your research, please cite:

```bibtex
@inproceedings{zhou2026anypro,
  title={AnyPro: Preference-Preserving Anycast Optimization based on Strategic AS-Path Prepending},
  author={Zhou, Minyuan and Chen, Yuning and Xu, Yifei and Zheng, Jiaqi and Chen, Guihai and Dou, Wanchun and Hu, Pan and Tang, Yongping and Yin, Wendong and Lin, Jie and Yu, Qingyan and Su, Yuanchao and Lu, Songwu and Du, Wan},
  booktitle={USENIX NSDI},
  year={2026}
}
```

---

# Overview

AnyPro is a proactive anycast catchment optimization system based on strategic AS-path prepending (ASPP).

Instead of exhaustively enumerating the exponential ASPP configuration space, AnyPro efficiently infers routing preference constraints through proactive measurements and solves optimized prepend assignments using constraint-based optimization.

The system enables scalable optimization of client-to-PoP mappings while preserving operational feasibility in real-world anycast deployments.

---


# Code Pipeline

The notebook follows the same workflow as the AnyPro system described in the paper.

### Step 1: Load Measurement Data

The notebook first loads proactive probing measurements collected under different ASPP configurations.

The input data contains:

- client IP addresses,

- ingress identifiers,

- prepend configurations,

- RTT measurements,

- and routing metadata.

The parser converts raw probing logs into structured client-ingress mapping tables.

---

### Step 2: Build Baseline and Candidate Mappings

For each ASPP configuration, the notebook constructs:

- observed client-ingress mappings,

- candidate ingress sets,

- and RTT statistics.

The code groups clients with identical routing behaviors into client groups to significantly reduce optimization complexity.

---

### Step 3: Max-Min Polling Analysis

The notebook implements the max-min polling procedure proposed in the paper.

For each ingress:

1. all ingresses are first initialized with maximum prepending;

2. one ingress is then switched to minimum prepending;

3. routing changes are measured through proactive probing.

This process identifies ASPP-sensitive clients and derives preliminary routing preference constraints.

---

### Step 4: Constraint Construction

The notebook converts routing observations into preference-preserving constraints.

Each constraint captures relative ingress preference relationships inferred from routing behavior.

Example:

```text

s(A) <= s(B) - Δ

```

where:

- `s(A)` and `s(B)` are prepend lengths,

- and `Δ` represents the required prepend gap.

The notebook aggregates all inferred constraints into a global optimization problem.

---

### Step 5: Contradiction Detection and Resolution

Since constraints from different client groups may conflict, the notebook detects contradictory constraint pairs.

The implementation follows the binary refinement algorithm described in the paper:

- contradiction pairs are identified,

- feasible prepend intervals are refined,

- and unresolved conflicts are filtered out.

This step substantially reduces the search space while preserving routing correctness.

---

### Step 6: Optimization Solving

The notebook formulates the final optimization problem using OR-Tools.

The solver searches for prepend assignments that maximize alignment between:

- desired client-ingress mappings,

- and observed routing behavior.

The optimization outputs finalized ingress-level ASPP configurations.

---

### Step 7: Evaluation

Finally, the notebook evaluates optimized configurations using:

- RTT distributions,

- normalized objective,

- routing accuracy,

- and country-level statistics.

The evaluation reproduces the main results reported in the paper.

---

# Input Data

The notebook expects proactive probing measurements containing:

- Client IPs
- Ingress identifiers
- ASPP configurations
- RTT measurements
- Routing metadata

Typical data sources include ICMP probing logs and ingress-level routing records.

---

# Output

The notebook produces:

- Parsed client-ingress mappings
- Preference-preserving constraint sets
- Contradiction analysis results
- Optimized ASPP configurations
- RTT and normalized-objective evaluation metrics

---

# Dependencies

Main dependencies include:

```bash
pandas
numpy
ortools
matplotlib
networkx
```

Optional utilities:

```bash
scipy
pickle
json
```

---

# Installation

Example environment setup:

```bash
pip install pandas numpy ortools matplotlib networkx scipy
```

---

# Usage

Run the notebook sequentially:

1. Load measurement datasets
2. Parse proactive probing results
3. Build routing preference constraints
4. Resolve contradictory constraints
5. Solve ASPP optimization
6. Evaluate optimized configurations

Main notebook:

```bash
anypro_parser_solver.ipynb
```

---

# Key Insight

Traditional anycast optimization approaches often rely on exhaustive pairwise probing or coarse-grained PoP enablement strategies.

AnyPro instead:

- proactively infers routing preferences,
- constructs sufficient preference-preserving constraints,
- and efficiently solves optimized ASPP assignments,

thereby avoiding the exponential complexity of brute-force configuration search.

---

# Operational Notes

- Consecutive ASPP adjustments are spaced apart to allow BGP convergence before probing.
- The optimization workflow is designed as an offline bounded process rather than a continuously reactive controller.
- Periodic re-optimization is recommended to adapt to long-term routing and topology changes.
- The system is designed to minimize routing churn while preserving optimization correctness.

---

# License

This repository is released for academic and research purposes.

---
