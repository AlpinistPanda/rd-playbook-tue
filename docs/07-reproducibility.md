# Deliverables and Documentation for Communication and Reproducibility

```{note} 🎉 **Congratulations!**
You’ve finished developing your R&D project — now it’s time to share your results,
showcase your achievement, and be proud of your work!
```

You finally have results that you want to **share, showcase, and be proud of**.  
You deserve that pride — but your achievement is only meaningful if you can **successfully communicate it to others**.

And because this is a scientific project, it’s not only about communication.  
Your results must also be **reproducible** so they can be validated, trusted, and built upon for future scientific progress.

---

## Why Reproducibility Matters

- **Trust**: Others can validate your results.
- **Efficiency**: Saves you from repeating mistakes or forgetting steps.
- **Collaboration**: Supervisors, collaborators, and future students can build on your work.
- **Visibility**: Clear papers and presentations communicate your contribution.
- **Career value**: Deliverables showcase your technical and scientific maturity.
- **Open Science**: Supports FAIR principles (Findable, Accessible, Interoperable, Reusable).

---

## Deliverables in R&D Projects

R&D project course expect two key deliverables:

1. **A scientific paper** – communicates your methods, results, and conclusions.
2. **Presentations** – communicates your work to an audience in a concise, visual form.

Both deliverables serve two purposes:

- **Communication**: making your contribution visible and accessible. Also, midterm presentation allows to get feedback.
- **Reproducibility**: documenting your workflow and results.

---

## Documentation Practices

- **README**: Every repository should have one. State the project goal, how to install dependencies, and how to reproduce results.
- **CHANGELOG**: Track important changes across versions.
- **Comments in code**: Explain the why, not just the what.
- **Notebooks or reports**: Keep a record of analysis steps.
- **Weekly log**: Short notes on progress, problems, and decisions.

---

## Deliverable 1: Scientific Paper

- Written usually in **Word**, **LaTeX**, or **Markdown/Quarto**.
- Should include:
  - Problem statement and objectives.
  - Methods and data sources.
  - Results and discussion.
  - References and acknowledgements.

**Best practice:** write in plain-text formats (Markdown or LaTeX) for easier version control, then export to PDF or Word for submission.

Tools:

- **Overleaf** (LaTeX online editor).
- **Quarto** (Markdown + reproducible workflows).
- **Pandoc** (convert between formats).

The scientific paper is both a record of reproducibility **and a showcase of achievement**.  
Think of it as a **story of your work**, told to your peers.

---

## Deliverable 2: Presentation

- Typically slides (PowerPoint, Keynote).
- Prefer reproducible formats:
  - **Reveal.js**, **Sli.dev**, or **Marp** (presentations from Markdown).
  - **Quarto** (Markdown → HTML or PDF slides).

**Contents of a research presentation**:

- Introduction and research question.
- Methods and data.
- Key results (with visuals).
- Conclusions and next steps.

A presentation is not only for evaluation — it is your chance to **communicate clearly, inspire your audience, and be proud of your technical achievement**.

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
