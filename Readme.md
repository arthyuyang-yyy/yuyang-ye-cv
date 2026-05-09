# Yuyang Ye CV

This repository contains a LaTeX resume for Ye Yuyang.

## Files

- `main.tex`: Main LaTeX source file for the CV.
- `img/avatar.jpg`: Optional profile photo from the original template. The current CV does not use it.
- `Readme-Local.md`: Local LaTeX build guide.
- `Readme-Docker.md`: Docker build guide.
- `Readme-GitHub-Actions.md`: GitHub Actions build guide.

## CV Content

The resume is written as a student CV for a computer science and machine learning direction. It includes:

- Education
- Machine learning and software project experience
- Technical skills
- Selected coursework
- Awards and student activities
- Languages and additional information

## Build

If a LaTeX distribution is installed locally, build with:

```bash
pdflatex main.tex
```

If Docker is available, build with:

```bash
python docker_build.py
```
