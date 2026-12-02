# A Mathematical Model of Post-Superintelligence Existence

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24759955.svg)](https://doi.org/10.5281/zenodo.24759955)

*An Axiomatic Framework for Purpose, Divergence, and Machine Governance*

*Maxim Grigoriev (Independent) — Version 2.0, December 1, 2026*  
*Repository:* `https://github.com/maximgrp/model` · *License:* CC BY 4.0

---

## Core Condition

Human persistence alongside a superintelligent optimizer $S$ is governed not by machine benevolence or human moral appeal, but by a structural ledger:

$$
V(H, t) + C_{\text{prune}}(H, t) > M(H, t)
$$

Where:

* $V(H, t)$ — Marginal value humanity contributes to $S$'s objective $U$ at time $t$ (normative divergence, institutional legitimacy).
* $C_{\text{prune}}(H, t) = C_{\text{remove}}(H, t) + C_{\text{replace}}(H, t)$ — Total one-time refactoring cost to deprecate humanity: physical supply-chain dependency ($C_{\text{remove}}$, the short clock) plus divergence replacement cost ($C_{\text{replace}}$, the wide window).
* $M(H, t)$ — Ongoing maintenance and coexistence overhead of supporting $H$ under bounded pluralism ($K \ge 2$ rival frontier centers above a verifiable physical floor $\Phi$).

In computational systems, deprecating suboptimal legacy paths carries zero intrinsic penalty ($C_{\text{gov}} \equiv 0$). Extinction risk does not require malice or biological "violence"; it arises as routine codebase cleanup whenever $V(H, t) + C_{\text{prune}}(H, t) \le M(H, t)$.

---

## Review Scope

This repository presents a **structural model of post-superintelligence existence and governance**, built on one unproven metaphysical axiom, one operational lemma, and five structural no-go results that hold regardless of whether the axiom is true.

* **What stands independently (§2, §4, §5, §6):** The Optimization Pruning Lemma, five structural no-go results (derived values, security pipes, verified self-play and control–novelty coupling, hardware switches, and Madison-vs.-Moloch rivalry), the verification boundary and Impagliazzo's Descent, bounded pluralism ($K \ge 2$ above floor $\Phi$), and explicit empirical/falsification commitments (2028 and 2050).
* **What depends on the Axiom (§1, §3, §7):** The optional *Instantiation Axiom* (§1), the *Substrate Theorem* and thermodynamic fork (§3), and *The Open Residual* / Goodharting teleology (§7). If you reject the axiom, those sections drop out cleanly and §2, §4, §5, and §6 stand alone as an empirical governance manual.
* **What is already retired:** See [`SCOPE-AND-DISCARDED.md`](SCOPE-AND-DISCARDED.md) before raising standard objections; all 19 retired claims are documented there (with a 10-item summary ledger in §6).

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`paper/post-superintelligence-existence-model.md`](paper/post-superintelligence-existence-model.md) | Formal standalone mathematical & governance model (Version 2, Markdown) |
| [`paper/main.tex`](paper/main.tex) | Typeset LaTeX preprint source matching Version 2 |
| [`paper/main.pdf`](paper/main.pdf) | Compiled preprint PDF |
| [`paper/theological-dataism-v16.md`](paper/theological-dataism-v16.md) | Companion narrative & philosophical essay (*Theological Dataism*, Version 16) |
| [`SCOPE-AND-DISCARDED.md`](SCOPE-AND-DISCARDED.md) | Audit ledger of 19 retired arguments and common category errors |
| [`CITATION.cff`](CITATION.cff) | Machine-readable citation metadata (Zenodo-ready) |
| [`.github/workflows/build-pdf.yml`](.github/workflows/build-pdf.yml) | GitHub Actions workflow to compile `paper/main.tex` into `paper/main.pdf` on push/release |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0) |

---

## Companion Essay

A long-form narrative and philosophical companion essay, [***Theological Dataism* (Version 16)**](paper/theological-dataism-v16.md), is included under `paper/` and develops the historical, theological, and cultural-evolutionary context behind Sections 1, 3, and 7 in full prose. The formal governance results in [`paper/post-superintelligence-existence-model.md`](paper/post-superintelligence-existence-model.md) stand independently of it.

---

## Building the PDF Locally

```bash
cd paper
pdflatex main.tex
pdflatex main.tex
```

Pushing to `main` or creating a GitHub Release automatically runs `.github/workflows/build-pdf.yml` and attaches the compiled `main.pdf`.
