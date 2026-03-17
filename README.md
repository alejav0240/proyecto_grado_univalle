# Proyecto de Grado — Univalle LaTeX

Plantilla de tesis/proyecto de grado en LaTeX con formato institucional y citas
APA 7 usando `biblatex`.

## Estructura real del proyecto

```text
.
|- main.tex
|- preambulo.tex
|- frontmatter/
|  |- caratula.tex
|  |- dedicatoria.tex
|  |- agradecimientos.tex
|  |- resumen.tex
|  |- abstract.tex
|  `- indice.tex
|- capitulos/
|  |- 1_caratula.tex
|  |- 1_marco_introductorio.tex
|  |- 2_caratula.tex
|  |- 2_marco_teorico.tex
|  |- 3_caratula.tex
|  |- 3_ingenieria_del_proyecto.tex
|  |- 4_caratula.tex
|  |- 4_marco_practico.tex
|  |- 5_caratula.tex
|  `- 5_conclusiones.tex
|- referencias/
|  `- referencias.bib
`- figuras/
   `- logo_univalle.png
```

## Compilacion (importante)

El proyecto esta configurado con:
- `biblatex`
- `backend=biber` (en `preambulo.tex`)

Por tanto, **no** se debe compilar con BibTeX (`-bibtex`), porque deja la
bibliografia vacia y las citas indefinidas.

### Opcion A: compilacion manual

```bash
pdflatex main
biber main
pdflatex main
pdflatex main
```

### Opcion B: latexmk (recomendado)

```bash
latexmk -pdf -use-biber main
```

Para limpiar archivos auxiliares:

```bash
latexmk -c
```

## Flujo de trabajo

1. Editar contenido en `frontmatter/*.tex` o `capitulos/*.tex`.
2. Agregar referencias en `referencias/referencias.bib`.
3. Citar desde el texto con `\textcite{clave}` o `\parencite{clave}`.
4. Compilar con `biber` (manual o con `latexmk -use-biber`).

## Agregar una figura

Guardar la imagen en `figuras/` y usar:

```latex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{nombre_imagen}
  \caption{Descripcion de la figura}
  \label{fig:etiqueta}
  \fuente{Elaboracion propia, \the\year}
\end{figure}
```

Referencia en el texto: `Figura~\ref{fig:etiqueta}`.

## Agregar una tabla

```latex
\begin{table}[htbp]
  \caption{Descripcion de la tabla}
  \label{tab:etiqueta}
  \centering
  \singlespacing
  \begin{tabularx}{0.9\linewidth}{lX}
    	oprule
    	extbf{Columna 1} & \textbf{Columna 2} \\
    \midrule
    Dato A & Dato B \\
    \bottomrule
  \end{tabularx}
  \fuente{Elaboracion propia, \the\year}
\end{table}
```

## Problemas frecuentes

- Citas como `?` o bibliografia vacia:
  - Ejecutar `biber main`.
  - Volver a ejecutar `pdflatex` dos veces.
- Cambio en titulos/indice que no se refleja:
  - Recompilar completo.
  - Si persiste, limpiar auxiliares (`latexmk -c`) y recompilar.
