# Thesis LaTeX Template

A highly optimized, modular LaTeX template for writing a Thesis. This project is pre-configured for **VS Code** and the **LaTeX Workshop** extension. It utilizes the `subfiles` package for rapid, isolated chapter drafting while routing all compilation outputs to a dedicated `build/` folder to keep your workspace clean.

## Key Features

* **Modular Compilation (`subfiles`):** Compile the entire thesis or just the specific chapter you are working on to save time.
* **Ultra-Clean Workspace:** All generated PDFs are routed to a structured `build/` directory, while messy auxiliary files (`.aux`, `.bbl`, `.log`, etc.) are clean upon build.
* **Smart Bibliography Pathing:** Biber automatically finds your `.bib` file whether you compile from the root directory or inside a subfolder.
* **Number Formatting:** Pre-configured frontispiece, abstract, and automated Roman-to-Arabic page numbering transitions.
* **Manual Build Control:** Set up to allow VS Code's Auto-Save to run constantly in the background, while strictly mapping the LaTeX compiler trigger to `Ctrl+Alt+B` (default).

---

# Master Thesis LaTeX Template (VS Code Optimized)

A highly optimized, modular LaTeX template for writing a Master's Thesis. This project is pre-configured for **VS Code** and the **LaTeX Workshop** extension. It utilizes the `subfiles` package for rapid, isolated chapter drafting while routing all compilation outputs to a dedicated `build/` folder to keep your workspace clean.

## ✨ Key Features

* **Modular Compilation (`subfiles`):** Compile the entire thesis or just the specific chapter you are working on to save massive amounts of time.
* **Clean but Stable Workspace:** All generated files (PDFs, `.aux`, `.bbl`, `.synctex.gz`) are routed to a structured `build/` directory. Auxiliary files are kept safely next to their PDFs to ensure perfect SyncTeX (click-to-jump) functionality and robust cross-referencing.
* **Smart Bibliography Pathing:** Biber automatically finds your `.bib` file whether you compile from the root directory or inside a subfolder, preventing "missing bibliography" errors.
* **University Compliant Formatting:** Pre-configured frontispiece, abstract, and automated Roman-to-Arabic page numbering transitions.
* **Manual Build Control:** Set up to allow VS Code's Auto-Save to run constantly in the background, while strictly mapping the LaTeX compiler trigger to `Ctrl+Alt+B` (default).

---

## 📂 Directory Structure

```text
└── thesis_template/
    ├── Tesi_Nome_Cognome_Matricola.tex  # The main orchestrator file
    ├── README.md
    ├── bibliography/
    │   └── biblio.bib                   # Centralized bibliography
    ├── chapters/
    │   └── Introduzione.tex             # Standalone chapter files
    ├── appendix/
    │   └── appendixA.tex                # Standalone appendix files
    ├── figures/
    │   └── ...                          # Images and plots
    ├── style/
    │   ├── frontispiece.sty             # Page geometry, title page, and numbering layout
    │   └── mystyle.sty                  # Packages, math tools, and hyperlinks
    ├── .vscode/
    │   └── settings.json                # The magic that makes it all work
    └── build/                           # (Auto-generated) All output goes here
        ├── Tesi_Nome_Cognome_Matricola.pdf
        ├── Tesi_Nome_Cognome_Matricola.synctex.gz
        ├── Tesi_Nome_Cognome_Matricola.bbl
        ├── chapters/                    # (Auto-generated) Subfile outputs
        │   ├── Introduzione.pdf
        │   ├── Introduzione.synctex.gz
        │   └── ...
        └── appendix/                    # (Auto-generated) Appendix outputs