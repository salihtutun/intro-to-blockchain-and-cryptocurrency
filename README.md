# ACCT 5105 — Intro to Blockchain & Cryptocurrency

Course materials and legacy redirects for **ACCT 5105** at WashU Olin.

## What

This repository holds notebooks (`notebooks/`), requirements, and a `site/` folder that **redirects** to the live course page. Student-facing navigation and grades live on the faculty site / Canvas — not the old in-repo grade tables.

**Live course page:** [https://salihtutun.github.io/acct5105/](https://salihtutun.github.io/acct5105/)

## Why

Blockchain / crypto courses change tooling and Canvas links often. Keeping a stable GitHub repo for notebooks while the **canonical syllabus and “Start here”** stay on the GitHub Pages course hub avoids broken Canvas bookmarks.

## How to run

1. Open **[salihtutun.github.io/acct5105](https://salihtutun.github.io/acct5105/)** → **Start here**.
2. Download the session notebook from **Canvas** (authoritative for the current term).
3. Optional — explore archived notebooks in this repo:

```bash
git clone https://github.com/salihtutun/intro-to-blockchain-and-cryptocurrency.git
cd intro-to-blockchain-and-cryptocurrency
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/
```

Quizzes stay on Canvas. Use **testnet only** for any on-chain exercises.

---

> Maintained by [Salih Tutun, PhD](https://github.com/salihtutun) · [Cobsmind](https://cobsmind.com/en/) · [WashU Olin](https://olin.wustl.edu)
