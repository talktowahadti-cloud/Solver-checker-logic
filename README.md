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


