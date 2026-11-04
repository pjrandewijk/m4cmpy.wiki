# Part III - Your first circuit

This example draws a voltage source, a series inductor, and a load impedance.
It follows the circuit in the original tutorial and the repository's
[ex0.m4cm](https://github.com/pjrandewijk/m4cmpy/blob/master/My%20Examples/ex0.m4cm).

## Write the diagram

Create a working folder and save the following as `ex0.m4cm` using a plain-text
editor. Ensure that the editor does not append `.txt`.

```pic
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

<img width="1632" height="2112" alt="Example_0" src="https://github.com/user-attachments/assets/ec793846-2a62-4778-b59e-341d328d122d" />

## Next: automate it

Running each tool by hand shows what happens at every stage, but it is tedious
for more than one figure. [Part IV](Getting-Started-Part-IV) shows how `m4cm`
runs the whole chain in one command and produces standalone, cropped figures.

If a step fails, see [troubleshooting](Getting-Started-Part-IV#troubleshooting).

---

Previous: [Part II](Getting-Started-Part-II) |
Next: [Part IV - Automating figure creation](Getting-Started-Part-IV)

Adapted from [the original Part III](https://m4cmpy.wordpress.com/2020/02/29/getting-started-with-m4-circuit-macros-part-iii/)
by Peter Jan Randewijk, 29 February 2020.
