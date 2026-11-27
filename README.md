# Hi, I'm Anjali

I'm a **computational physicist** (PhD) building **physics-aware machine-learning surrogates for atomistic simulation**. I handle the whole loop: DFT data, model training, validation against physics and experiment, and deployment on multi-node GPUs. I also **write and review the scientific tasks used to train and evaluate frontier AI models**.

🌐 **[anjali-shankar.github.io](https://anjali-shankar.github.io/)** · 📄 [CV (PDF)](https://anjali-shankar.github.io/Anjali_S_Rameja_CV.pdf)

## Research: two MACE potentials for Mg-Ca metallic glasses

Independent researcher, Co-Investigator on a PARAM Rudra (National Supercomputing Mission) A100 allocation, 2026.

- **2,251 DFT calculations** (Quantum ESPRESSO) across crystal, liquid, supercooled and glassy Mg-Ca in seven compositions, run by my own Python scheduler inside Slurm allocations
- **Two potentials** on the same data, MACE-MPA-0 fine-tuned and MACE from scratch. Fine-tuning cuts the force error against DFT from 26.6 to **11.4 meV/Å**
- LAMMPS + MACE on **64 nodes (128 A100s, 3.1 M atoms) at 94.9% weak-scaling efficiency**, 8.3 M atom-steps/s. The NVIDIA container path was 27x faster than the native build
- Even zero-shot, MACE moves the glass's Mg-to-Ca icosahedral-centre ratio toward experiment (3.3 against 5.6), where classical 2NN-MEAM gives 1.0
- Compute finished Nov 2026. The models and dataset will be released with the journal paper, which is in preparation

## AI training and evaluation

I write and review expert physics, chemistry and simulation tasks for frontier AI labs. Each task comes with a reference solution and an automated grader.

- **Mercor**: Writer, Science Simulation (Nov 2026 to present). I record and narrate my simulation workflows as expert material for training AI models
- **Turing**: task author and reviewer (Jun 2026 to present). I write paper-derived scientific coding tasks with hidden test suites and agentic LAMMPS tool-use tasks, and I review Terminal-Bench tasks
- **Aligned** and **Handshake AI** (Sep to Nov 2026): containerised terminal tasks with verifiers, and adversarial multimodal physics tasks

## Background

- **Six years of molecular dynamics and DFT** on bulk metallic glasses (Mg₂Ca, Al₂Ca, Al₄Ca, Ca₆₁Al₃₉) and liquid W and Mo, from 300 K to 5800 K
- Transport (Green-Kubo, Stokes-Einstein breakdown), glass transition, elastic properties and structure (RDF, S(q), CNA)
- Python analysis pipelines: [metallic-glass-md](https://github.com/anjali-shankar/metallic-glass-md)

## Selected publications (as A. Shankar)

- *J. Phys.: Condens. Matter* **37**, 355401 (2025). Atomic mass transport in binary metallic glasses.
- *J. Appl. Phys.* **136**, 035107 (2024), **Featured Article**. Mg-Ca/Al-Ca BMGs vs crystalline alloys for bone grafting.
- *Physica Scripta* **98**, 115963 (2023). Mass transport and thermal properties of liquid tungsten.

[All six papers on Google Scholar](https://scholar.google.com/citations?user=86g1wk4AAAAJ)

## Open to

Scientific ML, HPC/GPU computing, computational materials and AI training and evaluation roles, in Bengaluru or remote.

**Find me:** [Website](https://anjali-shankar.github.io/) · [LinkedIn](https://www.linkedin.com/in/anjali-rameja/) · [Google Scholar](https://scholar.google.com/citations?user=86g1wk4AAAAJ) · anjalirameja1993@gmail.com
