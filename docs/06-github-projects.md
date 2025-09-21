# Managing Projects with GitHub Projects

GitHub is not only for version control.  
It also provides tools to manage tasks, track progress, and organise work.  
For solo or small R&D projects, **GitHub Projects** can replace heavy project management tools.

---

## Why use GitHub Projects?

- Keep code and project planning in one place.
- Link tasks directly to commits, branches, and pull requests.
- Visualise progress using **Kanban-style boards**.
- Define **milestones** for key deliverables (reports, prototypes).
- Document challenges and decisions in **issues**.

---

## Key Components

- **Issues**:  
  Use issues to track tasks, bugs, or questions.  
  Each issue can have a title, description, labels, and assignees.

- **Labels**:  
  Categorise issues, e.g. `method`, `data`, `documentation`, `bug`.

- **Milestones**:  
  Group issues around deadlines or phases of the project.  
  Example: _Week 4 Report Draft_, _Final Submission_.

- **Project Boards**:  
  Organise issues into columns like **To Do**, **In Progress**, **Done**.  
  You can drag and drop issues as they move through your workflow.

---

## Creating a GitHub Project

1. Go to your repository on GitHub.
2. Click **Projects → New Project**.
3. Choose a template (Kanban board is recommended).
4. Create three default columns: **To Do**, **In Progress**, **Done**.
5. Add issues as cards to the board.

---

## Workflow Example

**Project**: "Evaluating Algorithms for Text Classification"

- **Issues**

  - `#1` Install required libraries
  - `#2` Preprocess dataset
  - `#3` Train Algorithm A
  - `#4` Evaluate results
  - `#5` Write draft report

- **Labels**

  - `setup`, `method`, `analysis`, `reporting`

- **Milestones**

  - _Week 2_: Dataset ready
  - _Week 4_: Algorithm A tested
  - _Week 6_: Final results

- **Project Board**
  - _To Do_: Issues #2, #3, #5
  - _In Progress_: Issue #4
  - _Done_: Issue #1

---

## Using MoSCoW Prioritisation

MoSCoW helps you decide what is most important:

- **Must have**: Essential tasks that must be completed for success.
- **Should have**: Important but not critical tasks.
- **Could have**: Nice-to-have tasks if time allows.
- **Won’t have (this time)**: Tasks explicitly not included in this project.

### Ways to implement in GitHub:

- **Labels**: Create labels like `priority: must`, `priority: should`, `priority: could`, `priority: won't`.
- **Custom Fields (Projects Beta)**: Add a `Priority` field with MoSCoW values.
- **Columns**: Create MoSCoW columns instead of To Do/In Progress/Done.

---

## Tips

- Keep issues **small and actionable**.
- Update your board **weekly**.
- Use commit messages like:
  ```
  git commit -m "Fixes #2: added preprocessing script"
  ```
  → This automatically closes issue #2 when merged.
- Use **milestones** to avoid last-minute surprises.
- Apply **MoSCoW priorities** so you focus on what matters most.

---

## Checklist

- [ ] I have created a GitHub Project board for my repo.
- [ ] I use issues to capture tasks and challenges.
- [ ] I apply labels to organise issues.
- [ ] I track progress using the board.
- [ ] I use milestones to align with deadlines.
- [ ] I use MoSCoW priorities to focus on essentials.

---

## References

- GitHub Docs: [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
- GitHub Docs: [Managing Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)
- GitHub Learning Lab: [Managing Projects](https://lab.github.com/)
- The Turing Way: [Project Design](https://the-turing-way.netlify.app/research_infrastructure/project-design.html)
