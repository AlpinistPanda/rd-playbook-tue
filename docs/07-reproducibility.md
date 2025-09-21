# Reproducibility and Documentation

In research and development, your work is only as valuable as it is reproducible.  
Reproducibility means that someone else — or even you in six months — can repeat your steps and reach the same results.

Good documentation is the foundation of reproducibility.

---

## Why Reproducibility Matters

- **Trust**: Others can validate your results.
- **Efficiency**: Saves you from repeating mistakes or forgetting steps.
- **Collaboration**: Supervisors, collaborators, and future students can build on your work.
- **Open Science**: Supports FAIR principles (Findable, Accessible, Interoperable, Reusable).

---

## Levels of Reproducibility

1. **Repeatability** – you can run your own work again with the same code/data.
2. **Reproducibility** – others can run your work with your shared code/data.
3. **Replicability** – others can reach similar conclusions with different data or methods.

---

## Documentation Practices

- **README**: Every repository should have one. State the project goal, how to install dependencies, and how to reproduce results.
- **CHANGELOG**: Track important changes across versions.
- **Comments in code**: Explain the why, not just the what.
- **Notebooks or reports**: Keep a record of analysis steps.
- **Weekly log**: Short notes on progress, problems, and decisions.

---

## Tools for Reproducibility

- **Version control**: Git + GitHub (already covered).
- **Environment management**:
  - `requirements.txt` (Python)
  - `environment.yml` (Conda)
  - `Dockerfile` (for containers)
- **Data management**:
  - Small data in the repo (if < 50 MB).
  - Larger data in repositories like Zenodo, Figshare, or institutional storage.
- **Notebooks**: Jupyter, RMarkdown, Quarto.

---

## Example: Dummy Project Documentation

- **README.md** includes:

  - Problem statement.
  - Setup instructions.
  - How to run Algorithm A and B.
  - Example results.

- **requirements.txt** lists:

  - `scikit-learn`
  - `pandas`
  - `matplotlib`

- **Weekly log**:
  - Week 1: Tried Algorithm A, preprocessing failed.
  - Week 2: Adjusted preprocessing, results working.

---

## Practical Tips

- Automate environment setup as much as possible.
- Document _decisions_, not only results.
- Keep notes in the repo alongside code.
- Use open licenses for code and data when possible.
- Aim for **“push-button reproducibility”**: one command runs the whole workflow.

---

## Checklist

- [ ] I have a README that explains how to use the project.
- [ ] I keep my environment specified (`requirements.txt`, `environment.yml`, or Docker).
- [ ] I track changes with version control.
- [ ] I document problems and decisions in a log.
- [ ] My work can be reproduced by someone else.

---

## References

- The Turing Way: [Reproducibility](https://the-turing-way.netlify.app/reproducible-research/reproducible-research.html)
- Stodden, V., Leisch, F., & Peng, R. D. (2014). _Implementing Reproducible Research_.
- Wilson, G. et al. (2017). _Good Enough Practices in Scientific Computing_.
- FAIR Principles: https://www.go-fair.org/fair-principles/
