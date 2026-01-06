# AI-Supported Decision System Under Uncertainty

**Author:** Elijah Ross  
**Date:** January 2026  

This repository showcases a modular decision-support system built to simulate strategic decision-making under uncertainty using AI-enabled components. The goal is not to predict outcomes with certainty, but to enhance clarity, responsiveness, and judgment when operating with incomplete or noisy signals.

---

## System Overview

The system is composed of three modular nodes, each responsible for a specific stage in the decision-making process:

### 1. ESG Intel Node
- **Purpose:** Detect early warning signals in open-source ESG, labor, and compliance datasets.
- **Functionality:** Scrapes structured data (e.g., SAM.gov, USAJobs) and applies GPT-enhanced anomaly detection.
- **Output:** Flagged entities or regions with abnormal signal behavior.

### 2. Scenario Simulation Node
- **Purpose:** Model decision outcomes under variable conditions (e.g., policy shifts, market timing).
- **Functionality:** Accepts user-defined inputs and runs decision paths through a logic-based simulator.
- **Output:** Structured scenarios with risk/ROI scoring.

### 3. Report Writer Node
- **Purpose:** Translate structured outputs into clear, usable reports.
- **Functionality:** Ingests CSVs/JSON and uses LLM templates to generate executive briefs or strategy memos.
- **Output:** Final PDF report or plaintext memo.

---

## Repository Structure

```plaintext
/
├── README.md
├── capstone_memo.pdf              # Full strategy memo (executive brief)
├── /configs
│   └── sample_scenario.yaml       # Scenario parameters for simulation
├── /data
│   └── esg_sample.csv             # ESG dataset input (sample)
├── /esg_intel_node
│   └── esg_flagger.py
├── /scenario_simulation_node
│   └── simulate.py
├── /report_writer_node
│   └── generate_report.py
├── /outputs
│   ├── simulation_output.json
│   └── strategy_report.pdf
└── LICENSE
