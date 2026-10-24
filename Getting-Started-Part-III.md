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

## Step by step: m4, pic, LaTeX, PostScript, PDF

This is the sequence from the original article. `pym4` and `pppic` take the
place of GNU m4 and dpic and accept the same input; `latex`, `dvips` and
`ps2pdf` come from your TeX distribution.

### 1. Expand the macros into pic code

pym4 must be able to find `pstricks.m4` and the rest of Circuit Macros. Point
`M4PATH` at the library downloaded by `m4cm --get-cm` (or at your own copy), then
run pym4:

```powershell
$env:M4PATH = "$env:LOCALAPPDATA\m4cmpy\circuit_macros"
pym4 ex0.m4cm -o ex0.pic
```

In 2020 this was `m4 ex0.m4cm > ex0.pic`. If `pstricks.m4` cannot be found, pym4
stops with:

```text
pym4: ex0.m4cm: cannot open `pstricks.m4': No such file or directory
```

Otherwise `ex0.pic` now holds the circuit with all macros, such as `source`,
`inductor`, `ebox` and `ground`, expanded into pic code. Like m4, pym4 only
expands macros; it does not check the pic syntax.

Use `-o` in Windows PowerShell 5.1: its `>` writes UTF-16 files, which pppic and
LaTeX cannot read. In cmd, bash or PowerShell 7, `pym4 ex0.m4cm > ex0.pic` works
as before. If the `pym4` or `pppic` command is not found, use `python -m pym4` or
`python -m pppic` instead.

### 2. Compile the pic code to PSTricks

```powershell
pppic ex0.pic -o ex0.tex
```

In 2020 this was `dpic -p ex0.pic > ex0.tex`. pppic always produces PSTricks,
so it needs no `-p` (it still accepts one). `ex0.tex` contains a `pspicture`
environment that can be included in any LaTeX document that loads PSTricks.
Syntax errors are reported here; leaving out the `to` in `line to O`, for
example, gives:

```text
pppic error: a number was expected, not a position [near: ...]
```

### 3. Include the picture in a LaTeX document

Save this as `Example_0.tex` beside `ex0.tex`:

```latex
\documentclass[dvips]{article}
\usepackage{pstricks}
\usepackage{times}
\pagestyle{empty}
\begin{document}
\begin{figure}[hbt]
  \begin{center}
    \input{ex0}
    \caption{Our first M4 Circuit Macro picture.}
  \end{center}
\end{figure}
\end{document}
```

The original article used `\include{ex0}`; `\input` is the better choice for a
picture, because `\include` always starts a new page.

### 4. LaTeX to DVI, PostScript and PDF

```powershell
latex Example_0.tex
dvips -q Example_0.dvi
ps2pdf Example_0.ps
```

PSTricks draws with PostScript, so a DVI viewer may show the labels in the wrong
place; they are correct in `Example_0.ps` and `Example_0.pdf`. A
"Transparency operations ignored" warning from `ps2pdf` does not affect this
figure. pdfLaTeX cannot compile this document, because PSTricks needs the
DVI-to-PostScript route.

The second page of the original article used `dpic -g` to produce PGF/TikZ code
for pdfLaTeX instead. pppic only produces PSTricks, so that variant still needs dpic.

## All in one step: m4cm

`m4cm` runs the same chain for you. Instead of a full page, it produces a
standalone figure cropped to the picture:

| Step | By hand | m4cm |
|---|---|---|
| m4 to pic | `pym4` (was `m4`) | pym4 |
| pic to TeX | `pppic` (was `dpic -p`) | pppic |
| LaTeX document | `Example_0.tex` | the template `default.ltx`, or the built-in one |
| TeX to DVI | `latex` | `latex` |
| DVI to PostScript | `dvips` | `dvips`, then Ghostscript crops it to an EPS |
| PostScript to PDF | `ps2pdf` | `epstopdf` |
| PNG and JPG | | Ghostscript |
| SVG | | `dvisvgm`, from the DVI |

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

The `-d` option deletes the EPS once the other formats have been made. It does
not remove an EPS left over from an earlier run.

## Include the PDF in a LaTeX document

Because the figure is now a finished, cropped PDF, any document can include it,
including one compiled with pdfLaTeX. Save this as `Example_0b.tex` beside
`ex0.pdf`:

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
pdflatex Example_0b.tex
```

If conversion fails, see [troubleshooting](Getting-Started-Part-IV#troubleshooting)
before continuing.

---

Previous: [Part II](Getting-Started-Part-II) |
Next: [Part IV - Automating figure creation](Getting-Started-Part-IV)

Adapted from [the original Part III](https://m4cmpy.wordpress.com/2020/02/29/getting-started-with-m4-circuit-macros-part-iii/)
by Peter Jan Randewijk, 29 February 2020.
