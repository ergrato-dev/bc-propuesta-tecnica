<p align="center">
  <img src="assets/bootcamp-header.svg" alt="Technical Proposal Bootcamp Zero to Hero" width="800">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License MIT"></a>
  <a href="#"><img src="https://img.shields.io/badge/weeks-9-yellow.svg" alt="9 Weeks"></a>
  <a href="#"><img src="https://img.shields.io/badge/hours-54-orange.svg" alt="54 Hours"></a>
  <a href="#"><img src="https://img.shields.io/badge/SENA-ADSO-1565C0?logo=graduation-cap&logoColor=white" alt="SENA ADSO"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"></a>
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/🇨🇴_Español-1565C0?style=for-the-badge&logoColor=white" alt="Versión en Español"></a>
</p>

---

## 📋 Description

A **9-week (~1 trimester)** bootcamp focused on **Technical Proposal Drafting and Estimation** for software development projects. Designed to take SENA apprentices from zero to drafting and defending a complete professional technical proposal.

Available in **two versions** based on the learner's profile:

- **Open Enrollment (Oferta Abierta)**: 4th trimester of the ADSO Technologist program — prior program knowledge already accumulated
- **Training Chain (Cadena de Formación)**: 3rd-4th trimester — Programming Technician graduates continuing toward the Technologist degree

### 🎯 Objectives

By the end of the bootcamp, apprentices will be able to:

- ✅ Gather functional and non-functional requirements from a client
- ✅ Define the scope of a software project with proper justification
- ✅ Apply at least 3 effort and cost estimation techniques
- ✅ Build a basic project schedule with milestones and critical path
- ✅ Draft a complete professional technical proposal
- ✅ Prepare a commercial proposal with a justified cost table
- ✅ Manage project risks using a probability/impact matrix
- ✅ Present and defend the proposal before an evaluating committee

### 💡 Why this bootcamp?

> **The technical proposal is built section by section from week 1** — by week 9, the final document is nearly complete.

Many software development training programs teach how to code but not how to **communicate and justify** what will be built. This bootcamp fills exactly that gap: a fictional case study is used to learn the tools, while each apprentice's real project serves as the thread connecting all deliverables.

---

<!-- uso-ia:inicio -->
## 🤖 AI Use and Academic Integrity

> [!IMPORTANT]
> **You may use AI, but you must disclose and cite it.** Every submission includes a `USO-IA.md` file,
> even if you did not use AI. Submissions without it are not graded. Concealing AI use is treated as
> plagiarism.

- 📜 [AI use policy](docs/uso-de-ia.md) (in Spanish): what to disclose, how to cite it and how it affects grading.
- 📝 [`USO-IA.md` template](docs/plantillas/USO-IA.md) (in Spanish): copy it into every submission.

This material was developed with the assistance of generative AI. The commit history records the participation of Claude (Anthropic). The bootcamp author is responsible for its content.
<!-- uso-ia:fin -->

---

## 🗓️ Bootcamp Structure

### Version A — Open Enrollment (4th Trimester · ADSO)

| Phase | Weeks | Hours | Focus |
| :---: | :---: | :---: | --- |
| **Foundations** | 1-2 | 12h | Advanced requirements analysis + scope and technical feasibility |
| **Estimation** | 3-5 | 18h | Comparative techniques, quantitative estimation, budget |
| **Planning** | 6 | 6h | Schedule, Gantt, CPM, resource management |
| **Proposal** | 7-8 | 12h | Technical drafting + commercial proposal, risks and legal basics |
| **Closing** | 9 | 6h | Presentation and defense — Final Project |

### Version B — Training Chain (3rd-4th Trimester · Programming Technician)

| Phase | Weeks | Hours | Focus |
| :---: | :---: | :---: | --- |
| **Foundations** | 1-3 | 18h | Project context + requirements + basic scope |
| **Estimation** | 4-6 | 18h | Simplified techniques + effort/time + costs |
| **Proposal** | 7-8 | 12h | Technical drafting + commercial proposal and risks |
| **Closing** | 9 | 6h | Presentation and defense — Final Project |

**Total: 9 weeks** | **54 hours** of training

---

## 📚 Weekly Content

Each week includes:

```
bootcamp/
├── oferta-abierta/
│   └── week-XX-main_topic/
│       ├── README.md                # Description and objectives
│       ├── rubrica-evaluacion.md    # Evaluation criteria
│       ├── 0-assets/               # Images and diagrams
│       ├── 1-teoria/               # Theory (fictional case study)
│       ├── 2-practicas/            # Guided workshops (fictional case)
│       ├── 3-proyecto/             # Deliverable for real project
│       ├── 4-recursos/             # Additional resources
│       │   ├── ebooks-free/
│       │   ├── videografia/
│       │   └── webgrafia/
│       └── 5-glosario/             # Key terms
└── cadena-formacion/
    └── week-XX-main_topic/         # (same structure)
```

### 🔑 Key Components

- 📖 **Theory**: Concepts applied to the shared fictional case study
- 💻 **Practices**: Guided workshops on the fictional case
- 🚀 **Project**: Weekly deliverable applied to the apprentice's real project
- 🎓 **Resources**: Glossaries, standards (PMI, IEEE, NTC) and supplementary material

---

## 🛠️ Bootcamp Tools

| Tool | Use | Cost |
| --- | --- | :---: |
| Markdown + GitHub | Documentation with version control | Free |
| Draw.io / diagrams.net | UML diagrams, WBS, architecture, matrices | Free |
| Google Sheets / LibreOffice Calc | Estimation and budget tables | Free |
| ProjectLibre | Gantt charts and resource management | Free |
| ClickUp (free tier) | Agile task and project management | Free |
| GitHub Projects | Kanban boards linked to the repository | Free |
| Google Slides / LibreOffice Impress | Executive presentations | Free |
| Miro (free tier) | Virtual collaborative workshops | Free |
| Brave / Firefox | Recommended browser | Free |

---

## 🚀 Quick Start

### Prerequisites

- **Git** for version control
- **VS Code** (recommended) with included extensions
- Active **GitHub** account
- **Brave** or **Firefox** as browser (recommended)
- Free tools listed above

### 1. Clone the Repository

```bash
git clone https://github.com/ergrato-dev/bc-propuesta-tecnica.git
cd bc-propuesta-tecnica
```

### 2. Install VS Code Extensions

```bash
# Open in VS Code
code .

# Recommended extensions will appear automatically
# Or run: Ctrl+Shift+P → "Extensions: Show Recommended Extensions"
```

### 3. Choose Your Version

```bash
# Open Enrollment (4th Trimester · ADSO)
cd bootcamp/oferta-abierta/week-01-analisis_requisitos_avanzado

# Training Chain (Programming Technician → Technologist)
cd bootcamp/cadena-formacion/week-01-contexto_y_propuesta_tecnica
```

### 4. Follow the Instructions

Each week contains a `README.md` with detailed instructions.

---

## 📊 Learning Methodology

### Teaching Strategies

- 🎯 **Project-Based Learning (PBL)**: the apprentice's real project is the guiding thread
- 🎭 **Client-Consultant Roleplay**: simulated client interviews from week 2
- 🧩 **Incremental construction**: the proposal is built section by section each week
- 👥 **Peer Review**: proposal reviews between apprentices in the final week
- 📚 **Shared case study**: same fictional context for the entire class

### Time Distribution (6h/week)

- **Theory**: 1.5-2 hours
- **Practices**: 2.5-3 hours
- **Project**: 1.5-2 hours

### Evaluation

Each week includes three types of evidence:

1. **Knowledge 🧠** (30%): Quizzes, concept maps, reflection questions
2. **Performance 💪** (40%): Workshops on the fictional case study
3. **Product 📦** (30%): Deliverable applied to the apprentice's real project

**Passing criterion**: Minimum 70% in each type of evidence

---

## 🤝 Contributing

Contributions are welcome! This is an open-source educational project.

### How to Contribute

1. Read the [Contributing Guide](CONTRIBUTING.md)
2. Review the [Code of Conduct](CODE_OF_CONDUCT.md)
3. Fork the repository
4. Create your branch (`git checkout -b feature/new-feature`)
5. Commit with [Conventional Commits](https://www.conventionalcommits.org/) (`git commit -m 'feat: add new exercise'`)
6. Push to the branch (`git push origin feature/new-feature`)
7. Open a Pull Request

### 📋 Contribution Areas

- ✨ Additional exercises and workshops
- 📚 Documentation and theory improvements
- 🐛 Bug fixes
- 🎨 Visual resources (SVG diagrams)
- 🌐 Translations
- 📋 Templates and rubrics

---

## 📞 Support

- 💬 **Discussions**: [GitHub Discussions](https://github.com/ergrato-dev/bc-propuesta-tecnica/discussions)
- 🐛 **Issues**: [GitHub Issues](https://github.com/ergrato-dev/bc-propuesta-tecnica/issues)

---

## ⚠️ Disclaimer

This repository is an **educational** resource created for learning purposes. By using it, you agree to the following terms:

- **Educational purposes only**: The content, examples, and projects are designed exclusively for teaching and learning. They do not constitute professional, legal, or commercial advice.
- **No warranties**: The material is provided **"as-is"**, without any warranties, express or implied.
- **Prices and rates**: References to Colombian IT market costs are indicative. Always validate with updated sources before using in real proposals.
- **Standards versions**: The standards and norms mentioned (PMI, IEEE, ISO, NTC) may be updated. Always consult the latest official version.
- **Limitation of liability**: Authors and contributors are not responsible for commercial or contractual decisions made based on this material.
- **Apprentice responsibility**: Each apprentice is responsible for their own proposals, deliverables, and project decisions.

---

## 📄 License

This project is under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🏆 Acknowledgments

- [PMI](https://www.pmi.org/) - For the PMBOK standard that underlies much of the content
- [IEEE / SWEBOK](https://www.computer.org/education/bodies-of-knowledge/software-engineering) - For the software engineering body of knowledge
- [ISO 25010](https://iso25000.com/) - For the software quality model
- [ICONTEC](https://www.icontec.org/) - For Colombian NTC standards
- [MinTIC Colombia](https://www.mintic.gov.co/) - For digital government guides
- SENA ADSO Community - For the real cases that inspired the content
- All contributors

---

## 📚 Additional Documentation

- [🤖 Copilot Instructions](.github/copilot-instructions.md)
- [🤝 Contributing Guide](CONTRIBUTING.md)
- [📜 Code of Conduct](CODE_OF_CONDUCT.md)
- [🔒 Security Policy](SECURITY.md)
- [📁 Case Study](docs/caso-estudio/)
- [📖 General Documentation](docs/)

---

<p align="center">
  <strong>🎓 Technical Proposal Bootcamp - Zero to Hero</strong><br>
  <em>From zero to drafting and defending a professional technical proposal</em>
</p>

<p align="center">
  <a href="bootcamp/oferta-abierta/week-01-analisis_requisitos_avanzado">Start Open Enrollment</a> •
  <a href="bootcamp/cadena-formacion/week-01-contexto_y_propuesta_tecnica">Start Training Chain</a> •
  <a href="docs">View Documentation</a> •
  <a href="https://github.com/ergrato-dev/bc-propuesta-tecnica/issues">Report Issue</a>
</p>

<p align="center">
  Made with ❤️ for the SENA apprentice community
</p>
