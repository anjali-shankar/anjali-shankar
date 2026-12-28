# Hi, I'm Anjali

I'm a **computational physicist** (PhD) building **physics-aware machine-learning surrogates for atomistic simulation**. I handle the whole loop: DFT data, model training, validation against physics and experiment, and deployment on multi-node GPUs. I am also a **pod lead, reviewer and author of scientific tasks used to train and evaluate frontier AI models**.

🌐 **[anjali-shankar.github.io](https://anjali-shankar.github.io/)** · 📄 [CV (PDF)](https://anjali-shankar.github.io/Anjali_S_Rameja_CV.pdf)

## Research: two MACE potentials for Mg-Ca metallic glasses

Co-Investigator (PI: Prof. N. K. Bhatt) on a PARAM Rudra (National Supercomputing Mission) A100 allocation, Aug to Nov 2026.

- **2,251 DFT calculations** (Quantum ESPRESSO) across crystal, liquid, supercooled and glassy Mg-Ca in seven compositions, run by my own Python scheduler inside Slurm allocations
- **Two potentials** on the same data: force errors against DFT of **11.4 meV/Å** (fine-tuned MACE-MPA-0) and 13.8 meV/Å (from scratch), against 26.6 for the zero-shot foundation model
- LAMMPS + MACE on **64 nodes (128 A100s, 3.1 M atoms) at 94.9% weak-scaling efficiency**, 8.3 M atom-steps/s; strong scaling held 95% to 16 nodes
- **Root causes, not workarounds:** traced a 27x native-vs-container gap to a LAMMPS bug that forced the native build onto a slower interface, traced a multi-GPU crash to the LAMMPS Kokkos ML-IAP communication code (defect report with a 30-second reproducer), and isolated a failing A100 with 27 uncorrected ECC errors
- Even zero-shot, MACE moves the glass's Mg-to-Ca icosahedral-centre ratio toward experiment (3.3 against 5.6, Saksl 2019), where classical 2NN-MEAM gives 1.0
- Compute finished Nov 2026. The models and dataset will be released with the journal paper, which is in preparation

## AI training and evaluation

Over 100 tasks authored and over 100 reviewed in Materials Science and Physical Sciences, each with a reference solution and an automated grader: paper-derived SciCode problems with hidden test suites, Terminal-Bench and agentic LAMMPS tasks, and adversarial multimodal tasks. I also grade model responses, document failure modes and narrate expert workflows.

**SME, Materials Science and Physical Sciences (contract), Jun 2026 to present**

- **Turing:** pod lead, review, SciCode and Terminal-Bench
- **AfterQuery:** SciCode and Terminal-Bench
- **micro1:** Terminal-Bench
- **Mercor:** narrated simulation workflows
- **Handshake AI:** multimodal and Terminal-Bench
- **Aligned:** Terminal-Bench

## Background

- **Six years of molecular dynamics and DFT** on bulk metallic glasses (Mg₂Ca, Al₂Ca, Al₄Ca, Ca₆₁Al₃₉) and liquid W and Mo, from 300 K to 5800 K
- Transport (Green-Kubo, Stokes-Einstein breakdown), glass transition, elastic properties and structure (RDF, S(q), CNA)
- Python analysis pipelines: [metallic-glass-md](https://github.com/anjali-shankar/metallic-glass-md)
- **Nine years teaching** computational and condensed matter physics, supervising MD dissertations and running simulation workshops

## Selected publications (as A. Shankar)

- *J. Phys.: Condens. Matter* **37**, 355401 (2025). Atomic mass transport in binary metallic glasses.
- *J. Appl. Phys.* **136**, 035107 (2024), **Featured Article**. Mg-Ca/Al-Ca BMGs vs crystalline alloys for bone grafting.
- *Physica Scripta* **98**, 115963 (2023). Mass transport and thermal properties of liquid tungsten.

[All six papers on Google Scholar](https://scholar.google.com/citations?user=86g1wk4AAAAJ)

## Open to

Scientific ML and HPC/GPU roles, plus computational materials and AI training and evaluation, in Bengaluru or remote.

**Find me:** [Website](https://anjali-shankar.github.io/) · [LinkedIn](https://www.linkedin.com/in/anjali-rameja/) · [Google Scholar](https://scholar.google.com/citations?user=86g1wk4AAAAJ) · anjalirameja1993@gmail.com
