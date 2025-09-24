# Case Study – A Dummy R&D Project

To bring together the ideas from previous chapters, this case study walks through a complete R&D project lifecycle.  
It is a fictional but realistic example designed to illustrate typical phases, challenges, and management techniques.

```{warning} Warning!!
This section is created to scaffold the case study example that can reflect the whole period, but it is not even in the draft stage!!/ Ignore this part, until it is improved!!
```

---

## Project Scenario

**Title**: Evaluating Machine Learning Methods for Text Classification on Small Datasets

**Constraints**:

- Deadline: 18 weeks.
- Limited computational resources (laptops, free cloud tier).
- Requirement to document results and deliver a reproducible workflow.

---

## Phase 1: Ideation and Scoping

- Initial idea: Compare multiple algorithms for small dataset text classification.
- **Scoping** with MoSCoW:

  - Must: Try Algorithm A (Naive Bayes), preprocess dataset.
  - Should: Try Algorithm B (Logistic Regression).
  - Could: Add Algorithm C (Support Vector Machine).
  - Won’t: Explore large deep learning models.

- Risks identified:
  - Data too noisy.
  - Algorithms require tuning that may exceed available time.

---

## Phase 2: Planning

- **Milestones**:

  - Week 6: Dataset cleaned.
  - Week 14: Algorithm A tested.
  - Week 16: Algorithm B tested.
  - Week 18: Report + reproducibility package.

- **Tools**:
  - GitHub Project board with _To Do_, _In Progress_, _Done_.
  - Issues created for each milestone and linked to commits.
  - Labels used for MoSCoW priorities.

---

## Phase 3: Execution

- Week 4–5: Data preprocessing attempted. First script failed due to inconsistent text encoding. Logged in project notes.
- Week 5-7: Adjusted preprocessing method → dataset ready.
- Week 7–10: Algorithm A implemented. Accuracy low, but provided baseline.
- Week 10–12: Algorithm B tested. Accuracy improved. Preprocessing script reused successfully.
- Week 13: Attempted Algorithm C but ran out of time. Marked as “Could have”.

---

## Phase 4: Reproducibility and Documentation

- Created `requirements.txt` with `scikit-learn`, `pandas`, `matplotlib`.
- Wrote **README.md** with clear instructions.
- Weekly log kept decisions transparent.
- Uploaded code and small dataset to GitHub.
- Larger datasets stored in Zenodo and linked via DOI.

---

## Phase 5: Results and Reflection

- **Results**:
  - Algorithm A: 65% accuracy.
  - Algorithm B: 78% accuracy.
- **Reflection**:
  - MVP (baseline results) delivered on time.
  - Setbacks documented (encoding issues, low accuracy).
  - Team learned transferable skills: GitHub Projects, reproducibility, environment management.

---

## Lessons Learned

- Planning with **MoSCoW** prevented frustration: focus stayed on core tasks.
- GitHub Projects made progress visible to the team.
- Weekly logs reduced knowledge loss.
- Setting up reproducibility early saved time at the end.

---

## Checklist

- [ ] Project scope was clearly defined.
- [ ] Planning tools (milestones, Kanban) were used effectively.
- [ ] Issues and setbacks were documented transparently.
- [ ] A reproducible workflow was delivered.
- [ ] Reflection informed future projects.

---

## References

- The Turing Way: [Project Design](https://the-turing-way.netlify.app/research_infrastructure/project-design.html)
- Wilson, G. et al. (2017). _Good Enough Practices in Scientific Computing_.
- GitHub Docs: [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
