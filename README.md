<div align="center">

# Luca Celebrano

**Independent Computational Oncology Researcher · AI Tooling, Scientific Verification & Open-Source Builder**  
*Naples, Italy · Creator of [CiteGuard](https://lucacelebrano.me/citeguard/), [MedTerminal SSM](https://medterminal-ssm.vercel.app/), [Paper Pulse](https://github.com/Lukecele/paper-pulse), [AccessGuard](https://github.com/Lukecele/accessguard-eaa) & [GEO/AEO Audit](https://github.com/Lukecele/geo-aeo-llms-audit)*

[![Portfolio](https://img.shields.io/badge/Portfolio-lucacelebrano.me-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://lucacelebrano.me/)
[![CiteGuard Web](https://img.shields.io/badge/SaaS-CiteGuard_Web-10b981?style=flat-square)](https://lucacelebrano.me/citeguard/)
[![MedTerminal SSM](https://img.shields.io/badge/PWA-MedTerminal_SSM_2027-0d9488?style=flat-square)](https://medterminal-ssm.vercel.app/)
[![Apex Mech Survivor 3D](https://img.shields.io/badge/Play_on_GamePix-Apex_Mech_Survivor_3D-22d3ee?style=flat-square)](https://www.gamepix.com/play/apex-mech-survivor-3d)
[![Apify Store](https://img.shields.io/badge/Apify_Store-4_Cloud_APIs-00a67e?style=flat-square&logo=apify&logoColor=white)](https://apify.com/accessguard-eaa)
[![PyPI](https://img.shields.io/pypi/v/citeguard-mcp?style=flat-square&label=citeguard-mcp&logo=pypi&logoColor=white)](https://pypi.org/project/citeguard-mcp/)
[![AI-Atlas](https://img.shields.io/badge/AI--Atlas-82.5%2F100_%C2%B7_%239_Global_%C2%B7_%231_Italy-6366f1?style=flat-square)](https://aiatlas.site/u/Lukecele)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--0931--3555-a6ce39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0007-0931-3555)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=-zijMuQAAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Luca_Celebrano-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luca-celebrano/)

</div>

I build deterministic verification tools, cloud APIs, and computational oncology software — combining **AI search & citation integrity**, **biomedical literature intelligence**, **accessibility auditing**, and **biophysical PDE modeling** (6 packages on [Bioconda](https://anaconda.org/bioconda) · 9 modules in [nf-core/modules](https://github.com/nf-core/modules) · 69 merged upstream PRs across 27 repos).

---

## Live Products & Cloud APIs

### CiteGuard — Forensic Citation Integrity Ecosystem
Zero-hallucination citation verification across **Crossref, DataCite/Zenodo, PubMed (NCBI), OpenAlex, and arXiv** — catching fabricated DOIs, Chimera metadata mismatches, orphan LaTeX keys, and retracted papers.

- **Web SaaS:** [**CiteGuard Web**](https://lucacelebrano.me/citeguard/) ([Repo](https://github.com/Lukecele/citeguard-web)) — drag-and-drop two-column `.pdf`, `.docx`, `.tex`, Overleaf `.zip`, `.bib`, `.ris`, `.nbib` & `.enw` with Clean `.bib`/`.ris` and Vector PDF Citation Integrity Certificates.
  - Direct tools: [DOI Checker](https://lucacelebrano.me/citeguard/doi-checker/) · [BibTeX Verifier](https://lucacelebrano.me/citeguard/bibtex-verifier/) · [Retraction Checker](https://lucacelebrano.me/citeguard/retraction-checker/) · [For Labs & Medical Writers](https://lucacelebrano.me/citeguard/for-labs/)
- **MCP Server & CLI:** [**`citeguard-mcp`**](https://github.com/Lukecele/citeguard-mcp) (`uvx citeguard-mcp serve`) — zero-dependency Python core on [PyPI](https://pypi.org/project/citeguard-mcp/), Official MCP Registry, [ELIXIR bio.tools](https://bio.tools/citeguard-mcp), [Glama (Grade A)](https://glama.ai/mcp/servers/Lukecele/citeguard-mcp) & Zenodo ([`10.5281/zenodo.24553129`](https://doi.org/10.5281/zenodo.24553129)).

### MedTerminal SSM 2027 — Italian Medical Specialty Exam PWA
Mobile-first medical education web app for Italy's national residency exam (**Concorso SSM 2027**): **19 complete clinical manuals** (169 chapters updated to 2025–2027 guidelines, 100% free), **1,134 FSRS-4.5 flashcards**, **1,134 clinical vignettes** (`+1/-0.25`), **Ripasso Fast Top 42**, specialty & university seat score calibration, **12 interactive ECGs**, ABG interpreter, clinical calculators, Cloud Sync, and Anki `.tsv` export.

- **Live Web App:** [**MedTerminal SSM 2027**](https://medterminal-ssm.vercel.app/) *(proprietary web product — source private)*

### Apify Store — Deterministic Cloud APIs (`MCP`, `n8n` & `Make` Ready)
Fast, zero-browser Python Actors (`256 MB` RAM) with fair Pay-per-Event billing (failed URLs are logged to KV Store `ERRORS` and never charged):

| Cloud Actor | What It Does | Apify Store & Live Examples | Repository |
| :--- | :--- | :--- | :--- |
| **GEO & AEO Audit** | Audits AI Search Readiness for ChatGPT, Perplexity & Claude: 12 AI crawlers in `robots.txt`, `/llms.txt` validator + auto-draft generator, JSON-LD Schema.org, and JS-only shell detection | [**Run on Apify**](https://apify.com/accessguard-eaa/geo-aeo-llms-audit) · [AI Docs Example](https://apify.com/accessguard-eaa/geo-aeo-llms-audit/examples/audit-ai-docs-llms-txt) · [SaaS Example](https://apify.com/accessguard-eaa/geo-aeo-llms-audit/examples/audit-saas-geo-readiness) | [`geo-aeo-llms-audit`](https://github.com/Lukecele/geo-aeo-llms-audit) |
| **AccessGuard (EAA)** | Deterministic European Accessibility Act (EAA) & WCAG 2.1 AA auditor for websites and PDFs in English & Italian, with 0–100 scores and code-level remediation | [**Run on Apify**](https://apify.com/accessguard-eaa/accessguard-eaa) · [EN Example](https://apify.com/accessguard-eaa/accessguard-eaa/examples/audit-website-en) · [IT Example](https://apify.com/accessguard-eaa/accessguard-eaa/examples/audit-website-it) | [`accessguard-eaa`](https://github.com/Lukecele/accessguard-eaa) |
| **CiteGuard API** | Bulk verification for DOIs, PMIDs, arXiv IDs, BibTeX/RIS/LaTeX text & public PDF URLs with concurrent lookup and BibTeX/RIS export | [**Run on Apify**](https://apify.com/accessguard-eaa/citeguard-apify) · [DOI/Retraction Example](https://apify.com/accessguard-eaa/citeguard-apify/examples/verify-dois-fake-citations-retractions) · [BibTeX Example](https://apify.com/accessguard-eaa/citeguard-apify/examples/audit-bibtex-markdown-references) | [`citeguard-apify`](https://github.com/Lukecele/citeguard-apify) |
| **Paper Pulse API** | Searches PubMed, PMC, bioRxiv, medRxiv & Research Square via Europe PMC and extracts sample sizes ($N$), HR, OR, $p$-values, 95% CIs, biomarkers & BibTeX | [**Run on Apify**](https://apify.com/accessguard-eaa/paper-pulse-apify) · [EGFR Example](https://apify.com/accessguard-eaa/paper-pulse-apify/examples/egfr-resistance-pubmed-metrics) · [ctDNA Preprints](https://apify.com/accessguard-eaa/paper-pulse-apify/examples/ctdna-mrd-preprints-biorxiv-medrxiv) | [`paper-pulse-apify`](https://github.com/Lukecele/paper-pulse-apify) |

---

## AI Systems, Computer Vision, MLOps, Agents & Causal ML (From Scratch)

Zero-bloat, verifiable scientific AI engines built from first principles in **C11** and **pure NumPy/stdlib** with analytical gradient checks (`< 1e-9`), real NCI GDC TCGA / clinical cohorts, and deterministic CI test suites:

| Project | Domain | Highlights | DOI / Repo |
| :--- | :--- | :--- | :--- |
| **[MedKernel Runtime](https://github.com/Lukecele/medkernel-runtime)** | **AI Systems & Edge C11** | From-scratch C11 SIMD FP32/INT8/INT4 (`Q4_0`) runtime & Decoder Transformer (`RMSNorm`, `RoPE`, `SwiGLU`, `GQA StaticKVCache`), min-peak DAG arena compiler, full FP32/INT8/INT4 AOT C11 codegen, `.safetensors` I/O & SHA-256 receipts (`v0.3.0`, `67` tests) | [`10.5281/zenodo.25903606`](https://doi.org/10.5281/zenodo.25903606) |
| **[HistoVision-UNet](https://github.com/Lukecele/histovision-unet)** | **Computer Vision / Pathology** | From-scratch Im2Col Conv2D, `GroupNorm2D`, `ResidualConvBlock`, 2-level Residual+GN U-Net (BCE+Dice), `MultiBlockViT2D` with true multi-layer Attention Rollout, exact D4 TTA (`< 1e-12`), Watershed splitting & real TCGA-LUAD H&E patches (`v1.2.0`) | [`10.5281/zenodo.25903610`](https://doi.org/10.5281/zenodo.25903610) |
| **[ClinWatch MLOps](https://github.com/Lukecele/clinwatch-mlops)** | **MLOps & EU AI Act** | Clinical ML serving & governance control plane: AdamW + Platt/Temperature calibration (`ECE -57%`), real `N=1,056` oncology cohort, SQLite WAL `BEGIN IMMEDIATE` registry, PII policy guard, canary/shadow router, PSI/KS/JSD drift auto-rollback & HMAC audit replay (`v1.2.0`) | [`10.5281/zenodo.25903612`](https://doi.org/10.5281/zenodo.25903612) |
| **[EvidenceLoop Agent](https://github.com/Lukecele/evidenceloop-agent)** | **AI Agents & NLP** | Autonomous claim verifier with BPE tokenizer, hybrid BM25+/SVD RAG, pure-NumPy 4-Head Cross-Attention + Attention Pooling, Learned Action Policy, fail-closed taint sandbox & 100-claim Trial-Grouped 5-Fold OOF CV (`86.0%` acc, `1.33%` hall, `0.066` ECE, `v1.1.0`) | [`10.5281/zenodo.25903614`](https://doi.org/10.5281/zenodo.25903614) |
| **[CausalClin Stats](https://github.com/Lukecele/causalclin-stats)** | **Causal ML & Data Science** | Pure-NumPy Dragonnet Neural CATE with Targeted Regularization, Cross-Fitted AIPW on real `N=1,056` oncology cohort (`|SMD| 0.43 -> 0.07`), exact DP Wilcoxon Rosenbaum & E-Value bounds, Aalen-Johansen Competing Risks & falsification battery (`v1.1.0`) | [`10.5281/zenodo.25903616`](https://doi.org/10.5281/zenodo.25903616) |

---

## Computational Oncology, Spatial Biophysics & Research Tools

All 6 biophysical & spatial oncology packages are published on **Bioconda** and integrated into official **`nf-core/modules`**:

```bash
conda install -c bioconda \
  inflammatory-onco-physics spatial-continuum spatial-continuum-translational \
  tau-glymphatic-continuum insitugame spatial-sanctuary

pip install citeguard-mcp spatial-continuum
```

### Flagship Preprint — [Inflammatory Onco-Physics](https://github.com/Lukecele/inflammatory-onco-physics)
[![Preprint v3](https://img.shields.io/badge/Preprint_v3-10.21203%2Frs.3.rs--11695210%2Fv3-0284c7?style=flat-square)](https://doi.org/10.21203/rs.3.rs-11695210/v3) [![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24393472-blue?style=flat-square)](https://doi.org/10.5281/zenodo.24393472)  
Exploratory *in silico* multiscale reaction-diffusion framework coupling histological architecture, interstitial transport (Bessel $K_0$, $r_{\text{crit}} \approx 165.9\,\mu\text{m}$), and inflammatory tension in solid tumors with retrospective multi-cohort survival analyses (Research Use Only).  
**Links:** [Preprint v3](https://doi.org/10.21203/rs.3.rs-11695210/v3) · [1-Click Colab](https://colab.research.google.com/github/Lukecele/inflammatory-onco-physics/blob/main/demo_inflammatory_onco_physics.ipynb) · [Bioconda](https://anaconda.org/bioconda/inflammatory-onco-physics) · [nf-core Module](https://github.com/nf-core/modules/pull/13789) · [Hugging Face](https://huggingface.co/spatial-continuum-lab)

### Scientific & Clinical Software Suite

| Project | Focus | Packages / Portals | DOI / Repo |
| :--- | :--- | :--- | :--- |
| **[Paper Pulse](https://github.com/Lukecele/paper-pulse)** | Zero-dependency PubMed, bioRxiv & medRxiv CLI with BM25+/RM3 retrieval, pure-stdlib `BradleyTerryLTR` reranker (80-abstract 5-fold CV `NDCG@5=0.945`) & PICO clinical entity extraction ($N$, HR, OR, $p$-values, biomarkers) | [Apify API](https://apify.com/accessguard-eaa/paper-pulse-apify) · CLI | [`10.5281/zenodo.25903620`](https://doi.org/10.5281/zenodo.25903620) |
| **[Spatial Continuum Oncology](https://github.com/Lukecele/spatial-continuum-oncology)** | Reaction-diffusion pharmacological sanctuaries & post-ADAURA recurrence kinetics | [Preprint v2](https://doi.org/10.21203/rs.3.rs-11530312/v2) · [PyPI](https://pypi.org/project/spatial-continuum/) · [Bioconda](https://anaconda.org/bioconda/spatial-continuum) · [nf-core](https://github.com/nf-core/modules/pull/13487) · [Awesome-PWA](https://github.com/hemanth/awesome-pwa/commit/7d9116f) | [`10.5281/zenodo.24393478`](https://doi.org/10.5281/zenodo.24393478) |
| **[Spatial Continuum Translational](https://github.com/Lukecele/spatial-continuum-translational)** | Translational GIST phenotype scoring & Composite Resistance Index (CRI) | [Preprint v2](https://doi.org/10.21203/rs.3.rs-11633521/v2) · [Bioconda](https://anaconda.org/bioconda/spatial-continuum-translational) · [nf-core](https://github.com/nf-core/modules/pull/13794) | [`10.5281/zenodo.24393479`](https://doi.org/10.5281/zenodo.24393479) |
| **[InSituGame](https://github.com/Lukecele/spatial-game-assay)** | Spatial evolutionary game-theoretic assay inferring subclonal payoff matrices | [Portal](https://lucacelebrano.me/spatial-game-assay/) · [Bioconda](https://anaconda.org/bioconda/insitugame) · [nf-core](https://github.com/nf-core/modules/pull/13471) | [`10.5281/zenodo.24393480`](https://doi.org/10.5281/zenodo.24393480) |
| **[Spatial Architecture](https://github.com/Lukecele/spatial-architecture-osimertinib)** | Subcellular transport boundaries in EGFR-mutant NSCLC via 10x Visium HD | [Bioconda](https://anaconda.org/bioconda/spatial-sanctuary) · [nf-core](https://github.com/nf-core/modules/pull/13797) | [`10.5281/zenodo.24393476`](https://doi.org/10.5281/zenodo.24393476) |
| **[Neuro-Glymphatic Tau Dynamics](https://github.com/Lukecele/tau-glymphatic-continuum)** | Multiscale Stokes-Brinkman perivascular transport & sleep-wake tau clearance ($N = 2{,}758$) | [Colab](https://colab.research.google.com/github/Lukecele/tau-glymphatic-continuum/blob/main/demo_interactive_ngtd.ipynb) · [Bioconda](https://anaconda.org/bioconda/tau-glymphatic-continuum) · [nf-core](https://github.com/nf-core/modules/pull/13861) | [`10.5281/zenodo.24393484`](https://doi.org/10.5281/zenodo.24393484) |
| **[InSituVision-AI](https://github.com/Lukecele/spatial-he-vision-study4)** & **[Spatial Master](https://github.com/Lukecele/spatial-oncology-master)** | Attention-MIL digital pathology AI on routine H&E WSI + Bessel $K_0$ MSKCC solver ($N = 604$) | [InSituVision](https://lucacelebrano.me/spatial-he-vision-study4/) · [Spatial Master](https://lucacelebrano.me/spatial-oncology-master/) · [HTBI Explorer](https://htbi-bedside-calculator-yu8jwzkifktp2bvvs4ped4.streamlit.app/) | [`10.5281/zenodo.24393481`](https://doi.org/10.5281/zenodo.24393481) |
| **[MedTerminal Cardio-Toracico](https://github.com/Lukecele/cardio-thoracic-medterminal)** | Interactive 3D cardiology & pulmonology study workstation (Three.js anatomy, 12-lead ECG synthesis, ESC/ERS flowcharts) | [Launch PWA](https://cardio-thoracic-medterminal.vercel.app) · [Awesome-PWA](https://github.com/hemanth/awesome-pwa/commit/7d9116f) | [`cardio-thoracic-medterminal`](https://github.com/Lukecele/cardio-thoracic-medterminal) |

---

## Selected Upstream Open-Source Contributions

- **Bioinformatics & Scientific Workflows:** [**Bioconda**](https://github.com/bioconda/bioconda-recipes/pulls?q=is%3Apr+is%3Amerged+author%3ALukecele) (16 merged PRs, 6 packages) · [**nf-core/modules**](https://github.com/nf-core/modules/pulls?q=is%3Apr+is%3Amerged+author%3ALukecele) (9 merged PRs + `nf-core/test-datasets`) · [**samtools/htslib**](https://github.com/samtools/htslib/pull/2138) (C overflow fix) · [**scverse/ecosystem-packages**](https://github.com/scverse/ecosystem-packages/pull/446) · [**snakemake-wrappers**](https://github.com/snakemake/snakemake-wrappers/pull/6233).
- **Web Frameworks & AI Tooling:** [**Angular**](https://github.com/angular/angular/pull/70986) (DevTools signal fix) · [**Hono**](https://github.com/honojs/hono/pull/5409) (middleware JSDoc/types) · [**Awesome-PWA**](https://github.com/hemanth/awesome-pwa/commit/7d9116f) (Spatial Continuum Oncology & MedTerminal) · **MCP Registries** ([TensorBlock #6956/#7658](https://github.com/TensorBlock/awesome-mcp-servers/pull/7658) · [ToolSDK #1619/#1745](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/1745) · [Awesome-MCP-ZH #1182](https://github.com/yzfly/Awesome-MCP-ZH/pull/1182) · [Sagargupta16 #543](https://github.com/Sagargupta16/awesome-mcp-servers/pull/543)).

<details>
<summary><strong>More Projects — Interactive WebGL Games, Web3/DeFi (@arbincept) & Full PR Archive</strong></summary>

### Interactive WebGL Games
- **[ROCHE LIMIT](https://github.com/Lukecele/roche-limit)** ([Play on Vercel](https://roche-limit-sage.vercel.app/) · [itch.io](https://luca-celebrano.itch.io/roche-limit)) — HTML5 galactic asteroid arena built with PixiJS 8, Rapier2D WASM physics, TypeScript & Vite (100 levels, Roche Limit slingshots, rogue-lite mutations & PWA).
- **[Apex Mech Survivor 3D](https://www.gamepix.com/play/apex-mech-survivor-3d)** ([Play on GamePix](https://www.gamepix.com/play/apex-mech-survivor-3d) · [Play on Playgama](https://playgama.ai/play/h56tssx6cwboj5)) — Instant-play 3D roguelite mech arena built with Three.js/WebGL (6.4 MB, desktop & mobile portrait/landscape, Full Manual / Auto-Move + Manual Aim / Smart Auto-Pilot AI, Mythic Weapon Fusions, 3D Hangar & AFK Patrol, 9 languages).

### Web3 / On-Chain Systems (`@arbincept`) & Upstream PRs
- **[Arbitrage Inception (`@arbincept`)](https://github.com/arbincept)** — Multi-chain DEX aggregator & on-chain scanners ([`Arb-Inc-All-in-Dex`](https://github.com/arbincept/Arb-Inc-All-in-Dex), [`arbitrage-inc-earn`](https://github.com/arbincept/arbitrage-inc-earn), [`rwa-stock-arbitrage`](https://github.com/arbincept/rwa-stock-arbitrage), [`inception-flap-scanner`](https://github.com/arbincept/inception-flap-scanner), [DefiLlama listing](https://defillama.com/protocol/arbitrage-inc)).
- **Upstream Web3 PRs & Directories:** [DefiLlama](https://github.com/pulls?q=org%3ADefiLlama+is%3Amerged+author%3ALukecele) (14 merged PRs across `dimension-adapters`, `peggedassets-server`, `yield-server`, `chainlist`) · [wevm/viem](https://github.com/wevm/viem/pulls?q=is%3Apr+is%3Amerged+author%3ALukecele) (2 PRs) · [ethereum-lists/chains](https://github.com/ethereum-lists/chains/pull/9089) (2 PRs) · [Awesome-Web3 #796](https://github.com/ahmet/awesome-web3/pull/796) · [Awesome-Ethereum #96](https://github.com/bekatom/awesome-ethereum/pull/96) · [Awesome-Telegram #207](https://github.com/kalanakt/awesome-telegram/pull/207).

### Full Bioinformatics & Research PR Links
- **nf-core/modules (9):** [#13861](https://github.com/nf-core/modules/pull/13861) · [#13860](https://github.com/nf-core/modules/pull/13860) · [#13797](https://github.com/nf-core/modules/pull/13797) · [#13794](https://github.com/nf-core/modules/pull/13794) · [#13789](https://github.com/nf-core/modules/pull/13789) · [#13487](https://github.com/nf-core/modules/pull/13487) · [#13471](https://github.com/nf-core/modules/pull/13471) · [#13080](https://github.com/nf-core/modules/pull/13080) · [#13039](https://github.com/nf-core/modules/pull/13039) · [test-datasets #2368](https://github.com/nf-core/test-datasets/pull/2368)
- **Bioconda (16):** [#72155](https://github.com/bioconda/bioconda-recipes/pull/72155) · [#72154](https://github.com/bioconda/bioconda-recipes/pull/72154) · [#72153](https://github.com/bioconda/bioconda-recipes/pull/72153) · [#72060](https://github.com/bioconda/bioconda-recipes/pull/72060) · [#72059](https://github.com/bioconda/bioconda-recipes/pull/72059) · [#72035](https://github.com/bioconda/bioconda-recipes/pull/72035) · [#71990](https://github.com/bioconda/bioconda-recipes/pull/71990) · [#71989](https://github.com/bioconda/bioconda-recipes/pull/71989) · [#71988](https://github.com/bioconda/bioconda-recipes/pull/71988) · [#71740](https://github.com/bioconda/bioconda-recipes/pull/71740) · [#71624](https://github.com/bioconda/bioconda-recipes/pull/71624) · [#71345](https://github.com/bioconda/bioconda-recipes/pull/71345) · [#70930](https://github.com/bioconda/bioconda-recipes/pull/70930) · [#70840](https://github.com/bioconda/bioconda-recipes/pull/70840) · [#70821](https://github.com/bioconda/bioconda-recipes/pull/70821) · [#70794](https://github.com/bioconda/bioconda-recipes/pull/70794)
- **4K Simulation Series (YouTube Shorts):** [Part 1](https://youtube.com/shorts/2IxHC94_Z18) · [Part 2](https://youtube.com/shorts/m5TXgQOB2WA) · [Part 3](https://youtube.com/shorts/o4tKdbQV9cU) · [Part 4](https://youtube.com/shorts/9EMsP73WSho) · [Part 5](https://youtube.com/shorts/0HPGny83MRU)

</details>

---

**Contact:** [luca.celebrano1@gmail.com](mailto:luca.celebrano1@gmail.com) · [lucacelebrano.me](https://lucacelebrano.me/) ([`/llms.txt`](https://lucacelebrano.me/llms.txt)) · [LinkedIn](https://www.linkedin.com/in/luca-celebrano/) · [Telegram (@lukeceleb)](https://t.me/lukeceleb) · Discord `@albus2143`
