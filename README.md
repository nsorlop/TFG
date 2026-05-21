# TFG Tutor-unis — Projecte LaTeX (ETSINF / UPV)

Plantilla adaptada per al TFG de Néstor Soriano López, tutoritzat per
Moisés Pastor Gadea, curs 2025-2026.

## Compilació a Overleaf

1. Pujar aquest ZIP a un projecte nou (New Project → Upload Project).
2. A `Menu → Settings`:
   - Compiler: **pdfLaTeX**
   - TeX Live version: la més recent
   - Main document: `main.tex`
3. La primera vegada: `Menu → Recompile from scratch`.
4. La bibliografia s'executa automàticament amb Biber.

## Compilació local

```bash
pdflatex main
biber    main
pdflatex main
pdflatex main
```

## Estructura

```
tfg-tutor-unis/
├── main.tex
├── preambulo.tex          (babel: catalan; biblatex IEEE; tcolorbox; tikz)
├── portada.tex            (logo.png a figuras/)
├── capitulos/
│   ├── 00-resumen.tex     (pendent de redactar al final)
│   ├── 01-introduccion.tex (1.1 i 1.2 REDACTATS; 1.3-1.4 pendents)
│   ├── 02-estado-del-arte.tex (scaffolding)
│   ├── 03-experimentacion.tex (3.1-3.3 REDACTATS; 3.4-3.7 pendents)
│   └── 04-conclusiones.tex (scaffolding)
├── anexos/
│   └── ods.tex            (Annex obligatori ODS - scaffolding)
├── figuras/               (col·locar ací el logo.png i altres imatges)
├── codigo/                (fragments de codi extrets si cal)
└── bib/
    └── referencias.bib    (entrades reals verificades)
```

## Convencions de redacció

- Idioma principal: **valencià** (Babel: `catalan`).
- Resum principal en valencià + Abstract en anglés.
- Tercera persona o impersonal.
- Bibliografia: BibLaTeX + Biber, estil IEEE.
- Codi font: entorns `lstlisting` amb estils `python`, `js`, `docker`, `bash`.

## Comandes útils del preàmbul

- `\nombreapp{}` → *Tutor-unis*
- `\nombredespliegue{}` → `unibot-medicarama`
- `\codeinline{...}` → codi inline
- Entorns `decision` i `requisito` per a destacar elements clau.

## Notes importants

- **Portada**: Ebrón genera la portada automàticament al moment de
  l'entrega. La portada inclosa al PDF només serveix per a tindre
  previsualització; al lliurament final per Ebrón **NO s'inclou
  portada pròpia**.
- **Logo**: col·loca el fitxer `logo.png` a `figuras/` perquè la
  portada el renderitze.
- **Anexo ODS**: obligatori segons la normativa de la UPV (2025).
- **Babel valencià**: el paquet `babel` no té variant separada per
  al valencià; s'utilitza `catalan` i la diferenciació és
  ortogràfica (decisió del redactor).

## Seccions ja redactades

- ✅ 1.1 Motivació
- ✅ 1.2 Objectius (OE1-OE6)
- ✅ 3.1 Introducció + decisions de disseny DD-01, DD-02, DD-03
- ✅ 3.2 Entorn experimental i de treball (HW/SW + llibreries)
- ✅ 3.3 Eines i models (FastAPI, Cloud Run, Gemini 2.5 Flash, Imagen 3, benchmarks)

## Pendent de redactar

- ⏳ 1.3 Planificació
- ⏳ 1.4 Estructura de la memòria
- ⏳ Capítol 2 (Estat de l'art)
- ⏳ 3.4 Corpus, 3.5 Mètriques, 3.6 Entrenament/avaluació, 3.7 Resultats
- ⏳ Capítol 4 (Conclusions, problemes, treballs futurs, relació amb el Grau)
- ⏳ Annex ODS (taula marcada, justificacions pendents)
- ⏳ Resum + Abstract (al final del tot)

## Placeholders a omplir

- A `03-experimentacion.tex` (Quadre 3.1): SO, processador, RAM, SSD, editor.
- A `figuras/`: col·locar `logo.png` i el diagrama d'arquitectura TikZ.
