# CLAUDE.md

Ce fichier fournit des instructions à Claude Code (claude.ai/code) pour travailler dans ce dépôt.

## Objectif

Projet CV LaTeX de Célian Bellengé, basé sur la classe de document `curve`. L'objectif est de maintenir et d'adapter un CV **en français** pour les candidatures de stage en cybersécurité/IA.

**IMPORTANT : Ne pas modifier le contenu du CV sans instruction explicite de l'utilisateur.**

## Commande de compilation

```
pdflatex -output-directory=build -jobname=CV cv-llt.tex
```

Le PDF compilé est généré dans `build/CV.pdf`.

## Structure des fichiers

- `cv-llt.tex` — point d'entrée principal ; définit l'en-tête (nom, coordonnées, photo) et l'ordre des rubriques via `\makerubric{...}`
- `settings.sty` — tout le style : couleurs (`SwishLineColour`, `MarkerColour`), polices, mise en page et configuration biblatex
- Chaque section est un fichier `.tex` indépendant inclus via `\makerubric{}` :
  - `employment.tex` — expériences professionnelles
  - `education.tex` — parcours académique
  - `skills.tex` — compétences techniques et transversales
  - `languages.tex` — niveaux de langue
  - `misc.tex` — divers
  - `hobbies.tex` — loisirs/centres d'intérêt
  - `publications.tex` + `own-bib.bib` — liste de publications (optionnel)
  - `referee.tex` / `referee-full.tex` — section références (commentée par défaut)

## Conventions LaTeX

- Les sections utilisent `\begin{rubric}{Titre}` / `\end{rubric}` avec les entrées via `\entry*[plage de dates]`
- L'environnement de commentaire `fullonly` contrôle l'inclusion de la photo — `\includecomment{fullonly}` l'affiche, `\excludecomment{fullonly}` la masque
- Les couleurs sont définies dans `settings.sty` : accent vert (`#88AC0B`) et marqueur rouge (`#B6073F`)
- Le nom de l'auteur est en gras dans les publications via `\mynames{Bellengé/Célian}` dans `cv-llt.tex`
- Tout le contenu est en **français** — ceci est la version française du CV
