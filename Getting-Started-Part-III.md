# Part III - Your first circuit

This example draws a voltage source, a series inductor, and a load impedance.
It follows the circuit in the original tutorial and the repository's
[ex0.m4cm](https://github.com/pjrandewijk/m4cmpy/blob/master/My%20Examples/ex0.m4cm).

## Write the diagram

Create a working folder and save the following as `ex0.m4cm` using a plain-text
editor. Ensure that the editor does not append `.txt`.

```text
.PS

include(pstricks.m4)

scale=25.4
cct_init

dx = 12.5
dy = 12.5

O: (0,0)

Vs: source(up_ dy from O,S);            llabel(,\mathbf{V}_s,)
L:  inductor(right_ 2*dx,,3,,dimen_/5); llabel(,jX_s,)
Zl: ebox(down_ to (Here.x,O.y));        llabel(,\mathbf{Z}_l,)
    line to O
    dot
    ground

.PE
```

The source is case-sensitive. Preserve the commas in the macro calls: they
separate arguments, including deliberately empty ones.

### How it works

- `.PS` and `.PE` delimit the picture.
- `include(pstricks.m4)` loads the macros for the PSTricks backend.
- `scale=25.4` sets 25.4 coordinate units per inch, making the dimensions
  convenient to express in millimetres.
- `cct_init` initializes circuit-drawing defaults.
- `O` names the origin. `Vs`, `L`, and `Zl` name the circuit elements.
- `source`, `inductor`, and `ebox` draw the components.
- `llabel` places LaTeX labels alongside the components.
- `line to O` closes the circuit; `dot` and `ground` finish the return node.

## Generate the figure

Open a terminal in the folder containing `ex0.m4cm`. For a PDF:

```powershell
m4cm -p ex0.m4cm
```

On success, the folder contains `ex0.eps` and `ex0.pdf`. EPS is retained by
default, even when another format is requested.

For PDF, transparent PNG, and SVG together:

```powershell
m4cm -p -n -s ex0.m4cm
```

This produces `ex0.eps`, `ex0.pdf`, `ex0.png`, and `ex0.svg`.
Open the PDF in your viewer or the SVG in a browser. You should see the closed
circuit with labels for the source voltage, inductor reactance, and load impedance.

To keep only the PDF:

```powershell
m4cm -p -d ex0.m4cm
```

The `-d` option omits the generated EPS from the returned output when another
format is requested. It does not remove an EPS left over from an earlier run.

## Include the PDF in a LaTeX document

Save this as `Example_0.tex` beside `ex0.pdf`:

```latex
\documentclass{article}
\usepackage{graphicx}
\begin{document}
\begin{figure}[htbp]
  \centering
  \includegraphics{ex0.pdf}
  \caption{Our first M4 Circuit Macros picture.}
\end{figure}
\end{document}
```

Compile it with:

```powershell
pdflatex Example_0.tex
```

The main document can use pdfLaTeX because it includes the finished PDF.
m4cmpy's internal PSTricks document still follows the LaTeX/DVI/PostScript
pipeline; it is not compiled directly with pdfLaTeX.

## Understanding the original manual workflow

The 2020 article ran GNU m4, then `dpic -p`, then LaTeX, `dvips`, and PDF
conversion as separate commands. This made the individual stages visible but
required manual intermediate-file management.

Version 4 performs macro expansion with `pym4`, pic compilation with `pppic`,
and the TeX/conversion steps automatically. GNU m4 and dpic commands from the
old article are not required to build this example.

If conversion fails, see [troubleshooting](Getting-Started-Part-IV#troubleshooting)
before continuing.

---

Previous: [Part II](Getting-Started-Part-II) |
Next: [Part IV - Automating figure creation](Getting-Started-Part-IV)

Adapted from [the original Part III](https://m4cmpy.wordpress.com/2020/02/29/getting-started-with-m4-circuit-macros-part-iii/)
by Peter Jan Randewijk, 29 February 2020.
