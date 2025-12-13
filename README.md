# Solver-Checker Logic (SCL) 🧠⚡

**An Epistemic Framework for Computational Complexity**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## 🌟 Core Insight

Traditional complexity theory asks: **"How much time?"**  
SCL asks: **"How do solver and checker relate?"**

We reframe computation as an epistemic process between:
- **🧩 Solver** - constructs candidate solutions  
- **✅ Checker** - verifies correctness  

## 🔄 Three Relational Modes

| Mode | Solver ↔ Checker | Computational Analogy |
|------|-----------------|----------------------|
| **Equal** | Same entity | P problems (PATH, sorting) |
| **Dependent** | Interact during computation | Interactive proofs |
| **Independent** | Operate separately | NP-complete (3-SAT, TSP) |

## 🎯 Key Hypothesis

**Problems in P** admit protocols operating entirely in **Equal mode**.  
**NP-complete problems** force **Independent mode** episodes in any correct protocol.

If this hypothesis holds, it offers a new pathway to understanding **P vs NP**.

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/talktowahadti/scl.git
cd scl

# Install dependencies
pip install -r requirements.txt

# Run examples
python src/examples/path_vs_sat.py
python src/examples/visualize_modes.py Solver-checker-logic
Program on computational complexity,( NP vs P type) from scl import Protocol

# Analyze PATH (P problem)
path = Protocol("PATH")
print(path.analyze_modes())  # Shows ['EQUAL', 'EQUAL', ...]

# Analyze 3-SAT (NP-complete)
sat = Protocol("3-SAT")  
print(sat.analyze_modes())  # Shows ['DEPENDENT', 'INDEPENDENT', ...]https://github.com/talktowahadti-cloud/Solver-checker-logic.git

#\documentclass[conference]{IEEEtran}
\usepackage{amsmath,amssymb,amsfonts}
\usepackage{algorithmic}
\usepackage{graphicx}
\usepackage{textcomp}
\usepackage{xcolor}
\usepackage{stmaryrd}

\title{Solver-Checker Logic: An Epistemic Framework for Computational Complexity}
\author{\IEEEauthorblockN{Your Name}
\IEEEauthorblockA{\textit{Your Affiliation} \\
\textit{Optional: Co-author names} \\
Email: your.email@example.com}}

\begin{document}
\maketitle

\begin{abstract}
We introduce Solver-Checker Logic (SCL), a novel epistemic framework that refines computational complexity theory by making explicit the relational dynamics between problem-solving agents. Traditional complexity classes like P and NP are defined via time bounds and existential quantification; SCL instead characterizes problems by the necessary \emph{knowledge relationships} between a \emph{Solver} (which constructs candidate solutions) and a \emph{Checker} (which verifies them). We define three fundamental relational modes: \textbf{Independent} (no interaction), \textbf{Dependent} (interactive guidance), and \textbf{Equal} (unified role). 

Through formal analysis, we demonstrate that problems in \textbf{P} admit protocols operating entirely in Equal mode, where the Solver maintains polynomial-time knowledge of solution feasibility. In contrast, we prove that \textbf{NP-complete} problems force Independent-mode episodes in any correct protocol—the Solver encounters choice points where it cannot determine feasibility without exponential exploration, creating an epistemic separation from the Checker. We formalize SCL as a multi-agent epistemic logic with temporal and dynamic modalities, provide a model-checking algorithm, and establish connections to descriptive complexity, interactive proof systems, and circuit lower bounds. 

This framework recasts the P versus NP question as an inquiry into necessary knowledge separation rather than pure time complexity, suggesting new proof strategies and offering intuitive bridges to epistemology, algorithmic design, and computational education.
\end{abstract}

\begin{IEEEkeywords}
Computational Complexity, Epistemic Logic, P vs NP, Interactive Computation, Formal Verification, Knowledge Representation
\end{IEEEkeywords}
