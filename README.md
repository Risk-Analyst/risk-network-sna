# 🕸️ risk-network-sna

**Social Network Analysis (SNA) of interdependent risks: find the risks that drive other risks.**

![status](https://img.shields.io/badge/status-in%20development-yellow) ![axis](https://img.shields.io/badge/AI%20for%20Risk-blue) ![license](https://img.shields.io/badge/license-MIT-green)

## 🎯 Why

Risk registers treat risks as independent, but in reality a supplier delay triggers cost overruns, which trigger scope cuts. Modelling the register as a **directed weighted network** reveals hub risks, risk clusters and propagation paths.

## 🧩 Planned features

- [ ] Build a risk network from a register + interdependency matrix (DSM)
- [ ] Centrality measures: degree, betweenness, eigenvector, PageRank → *systemic risk ranking*
- [ ] Community detection (Louvain) → risk clusters for joint treatment
- [ ] Risk propagation simulation (independent cascade / SIR-style)
- [ ] Comparison of SNA-based ranking vs. classic P×I ranking

## 🛠️ Stack

Python · NetworkX · pandas · matplotlib / pyvis

## 🔗 Part of the Risk × AI portfolio

This repository is one module of a toolkit covering **AI for Risk** and **Risk for AI**. See the [profile](https://github.com/CyberSecurityDeveloper) for the full list.

---
**Author:** Mohammad Sadegh Khatibpour · [ORCID](https://orcid.org/0009-0007-4285-3035) · [LinkedIn](https://www.linkedin.com/in/chief-risk-officer/) · [All projects](https://github.com/CyberSecurityDeveloper)
