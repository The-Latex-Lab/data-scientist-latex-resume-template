# Data scientist resume template in LaTeX

A clean, one-page resume for data scientists, data analysts and machine learning engineers. It is one `.tex` file with a single column, sans-serif type and one accent colour that you can change. It has sections for experience, projects, education and skills.

[![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/data-scientist-latex-resume-template/main/resume.tex)

[Example PDF](resume.pdf) · [resume.tex](resume.tex) · [Fill it in online, no LaTeX needed](https://thelatexlab.com/latex-resume/data-scientist-latex-resume-template/)

<a href="resume.pdf"><img src="preview.webp" alt="Example data scientist resume" width="560"></a>

## Use it

- **On Overleaf:** the button above opens a copy in your own Overleaf account.
- **On your computer:** with TeX Live, MiKTeX or MacTeX:

  ```bash
  git clone https://github.com/The-Latex-Lab/data-scientist-latex-resume-template.git
  cd data-scientist-latex-resume-template
  pdflatex resume.tex
  ```

- **Without LaTeX:** [fill in a form](https://thelatexlab.com/latex-resume/data-scientist-latex-resume-template/) on our site and download the PDF. What you type stays in your browser.

## Change it

**Your name and contact details.** They are in the three lines just before `\section{Experience}`. Each contact detail sits in its own `\mbox{...}`.

**The accent colour.** Change the hex code in the `\definecolor{tllaccent}` line below `\begin{document}`. For example, dark green:

```latex
\definecolor{tllaccent}{HTML}{1B6B4A}
```

**Add a job.** Copy this into the Experience section, between `\begin{tllblock}` and `\end{tllblock}`:

```latex
\vspace{\tllentrygap}
\tllentry{Data Scientist}{Jan 2024 -- Present}{Company}{City}
\begin{tllbullets}
  \item The model or analysis, what it was used for, and the result
\end{tllbullets}
```

**Add a project.** Copy this into the Projects section in the same way. The second part is for the tools you used.

```latex
\vspace{\tllentrygap}
\tllproject{Project name}{Python, scikit-learn}{2025}
\begin{tllbullets}
  \item The question, the data, and how well it worked
\end{tllbullets}
```

**Add publications.** Copy this in before `\section{Skills}`:

```latex
\section{Publications}
\begin{tllblock}\small
\textbf{Doe, J.} and Osei, M. (2024). Title of the paper. \textit{Journal Name}, 9(1), 33-51.
\end{tllblock}
```

**Fit more, or less, on the page.** Change the margin in `\newgeometry{margin=0.5in}`, and the space between entries in `\setlength{\tllentrygap}{6pt}`.

**A4 paper.** Replace both `letterpaper` options near the top with `a4paper`.

## Good to know

- Applicant tracking systems (ATS) read the text of your PDF. This one is a single column of real text, with no icons, skill bars or text drawn as pictures.
- One file and common packages only (`geometry`, `xcolor`, `titlesec`, `enumitem`, `hyperref`, `lmodern`), so there is no style file to install.
- Compile it with pdfLaTeX.
- If your resume is longer than a page, it continues on the next one.
- John Doe and the details in the example are placeholders.

## More templates

- [Software engineer resume template](https://github.com/The-Latex-Lab/software-engineer-latex-resume-template), with a new graduate version
- [Academic CV template](https://github.com/The-Latex-Lab/academic-latex-cv-template), for PhD students, postdocs and faculty
- [LaTeX resume builder](https://github.com/The-Latex-Lab/latex-resume-builder): all our templates, with the code of the online editor
- [LaTeX resume and CV templates](https://thelatexlab.com/latex-resume/) on our site

## Licence

MIT ([LICENSE](LICENSE)). Made by [TheLaTeXLab](https://thelatexlab.com/). The licence doesn't cover our name or logo ([TRADEMARKS.md](TRADEMARKS.md)).

Found a problem? [Open an issue](https://github.com/The-Latex-Lab/data-scientist-latex-resume-template/issues) with the smallest `.tex` file that shows it, and made-up details.
