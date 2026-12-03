# ISR401-CMR · GA-EXP-02

Informes de evaluación de pares de la exposición **GA-EXP-02 (SUM)**, asignatura
Ingeniería de Requerimientos (ISR-401), Paralelo B, Facultad de Ciencias de la
Computación, Universidad Técnica Estatal de Quevedo.

- **Evaluador:** Robinson Espinoza Jeanpierre
- **Equipo del evaluador:** CMR
- **Fecha de la sesión:** 2 de diciembre de 2026

## Informes incluidos

| Equipo evaluado | Tema | Nota sugerida |
|---|---|---|
| CNRV | Herramientas automatizadas de apoyo a la IR (ChatGPT y Jira) | 8,0 |
| Arteaga, Paca y Sánchez | Técnicas de elicitación y herramientas (Visual Paradigm y Figma Make) | 8,0 |
| Gilges y Rivera | Comparación y demostración práctica de ReqView y Gemini | 8,0 |

## Contenido

```
GA-EXP-02/
  main.tex                 Documento completo (portada + tres informes)
  main.pdf                 PDF compilado del documento completo
  CNRV.tex / CNRV.pdf      Informe individual del equipo CNRV
  APS.tex  / APS.pdf       Informe individual de Arteaga, Paca y Sánchez
  GR.tex   / GR.pdf        Informe individual de Gilges y Rivera
  preamble.tex             Configuración común de los documentos
  contenido/               Cuerpo de cada informe
```

Cada informe ocupa dos páginas e incluye identificación, los seis criterios con
nivel y evidencia, la nota calculada y la retroalimentación.

## Compilación

El documento se genera con `pdflatex` (MiKTeX o TeX Live) y no necesita BibTeX:

```bash
pdflatex main.tex
pdflatex main.tex
```

Para los informes individuales:

```bash
pdflatex CNRV.tex
pdflatex APS.tex
pdflatex GR.tex
```

## Repositorio

<https://github.com/jean200525/ISR401-CMR>
