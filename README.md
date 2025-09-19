# The R&D Playbook – A Guide for the R&D Course

_From Idea to Delivery in the R&D Course_

The **R&D Playbook** is a practical guide for navigating the lifecycle of research and development (R&D) projects.  
It was developed as an **unofficial help text** for students in the TU/e R&D course to support them in planning, executing, and documenting their projects.

For the full playbook with chapters and resources, see the [documentation site](https://isbe-tue.github.io/rd-playbook-tue/).

---

## Contents

- Project management fundamentals for research
- Software development practices (Git, GitHub, version control)
- GitHub Projects for organizing tasks and milestones
- Reproducibility and documentation techniques
- A dummy case study showing the full project lifecycle
- Resources and assignments

---

## Getting Started

If you want to preview this playbook on your own computer:

### 1. Clone the repository

First, download the project from GitHub to your computer.  
Open a terminal and run:

```bash
git clone git@github.com:ISBE-TUe/rd-playbook-tue.git
cd rd-playbook-tue
```

If you don’t have Git installed, follow [this guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

---

### 2. Install Node.js

The playbook is built with **MyST Markdown** (mystmd), which requires **Node.js**.  
Node.js is a JavaScript runtime that lets you run command-line tools like mystmd.

Download and install Node.js from [nodejs.org](https://nodejs.org/en/download/).  
Make sure to install the **LTS (Long-Term Support)** version.

---

### 3. Install mystmd

Node.js comes with **npm** (Node Package Manager), which is used to install tools.  
To install mystmd globally, run:

```bash
npm install -g mystmd
```

---

### 4. Preview the book

Inside the cloned folder, run:

```bash
myst start
```

This will start a local preview.  
Open the link shown in your terminal (usually [http://localhost:3000](http://localhost:3000)) to view the playbook in your browser.

---

## License

This project is released under the [CC-BY 4.0 License](LICENSE.md).  
Please cite it if you use it (see [Acknowledgments & How to Cite](./acknowledgments-and-citation.md)).

---

## Contributing

This playbook is open for feedback and improvements.  
If you would like to suggest changes:

1. **Open an Issue**

   - Go to the [Issues tab](https://github.com/ISBE-TUe/rd-playbook-tue/issues)
   - Describe your suggestion, correction, or question.

2. **Submit a Pull Request (PR)**
   - Fork this repository into your own GitHub account
   - Make your edits in your fork
   - Open a Pull Request to suggest the changes here
