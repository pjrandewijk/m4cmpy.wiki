# Part I - What you need

Circuit diagrams written with M4 Circuit Macros are text files. An editor is used
to describe the circuit, and a toolchain turns that description into a figure.
With m4cmpy 4, most of this toolchain is managed by Python and a TeX distribution.

## 1. Python 3.10 or newer

Install [Python](https://www.python.org/downloads/) with pip. Check the interpreter:

```powershell
python --version
python -m pip --version
```

On Windows, if your installation exposes `py` instead of `python`, use `py` in
the Python commands in this guide.

## 2. A TeX distribution

Install either:

- [MiKTeX](https://miktex.org/download), a convenient choice on Windows; or
- [TeX Live](https://www.tug.org/texlive/), available on multiple platforms.

The conversion uses `latex` and `dvips`. The built-in document template needs
`amsmath`, `amssymb`, `geometry`, `pstricks`, `pst-fill`, and `xcolor`.
Use your distribution's package manager to install missing packages. MiKTeX can
also install missing packages on demand if enabled.

Additional tools depend on the requested output:

| Tool | Purpose |
|---|---|
| Ghostscript | Measure the PostScript bounding box and produce PNG/JPG |
| `epstopdf` | Convert the cropped EPS to PDF |
| `dvisvgm` | Convert DVI to SVG |

Ghostscript is required even for EPS-only conversion. MiKTeX includes it as
`mgs`; otherwise install [Ghostscript](https://www.ghostscript.com/releases/gsdnld.html)
if your TeX setup does not supply it.

## 3. Circuit Macros

The [Circuit Macros library](https://ctan.org/pkg/circuit-macros) supplies files
such as `pstricks.m4` and `libcct.m4`. After installing m4cmpy, the easiest way
to obtain it is:

```powershell
m4cm --get-cm
```

You do not need separate GNU m4, dpic, or ImageMagick installations for version 4.

## 4. An editor and viewer

Any plain-text editor works, including VS Code,
[Notepad++](https://notepad-plus-plus.org/), or
[Kile](https://kile.sourceforge.io/).
The repository contains
[syntax-highlighting definitions](https://github.com/pjrandewijk/m4cmpy/tree/master/Syntax%20Highlighting)
for VS Code, Notepad++, Kate/Kile and Programmer's Notepad 2, covering the m4
builtins, the pic keywords and all Circuit Macros 11.1 macros.

For VS Code, download
[m4cm-1.0.0.vsix](https://github.com/pjrandewijk/m4cmpy/raw/master/Syntax%20Highlighting/VS%20Code/m4cm-1.0.0.vsix),
then in the Extensions view choose **...** > **Install from VSIX...** and select
the file. `.m4cm` files are then highlighted; to highlight your `.m4` macro
libraries as well, add this to your settings:

```json
"files.associations": { "*.m4": "m4cm" }
```

Save diagram sources with the `.m4cm` extension. Reserve `.m4` for reusable macro
libraries if following the convention used in these tutorials.

For PDF previewing, a viewer that permits the file to be replaced while open is
useful, such as [SumatraPDF](https://www.sumatrapdfreader.org/) on Windows or
[Okular](https://okular.kde.org/) on Linux.

---

Next: [Part II - Installation and configuration](Getting-Started-Part-II)

Adapted from [the original Part I](https://m4cmpy.wordpress.com/2020/02/23/getting-started-with-m4-circuit-macros/)
by Peter Jan Randewijk, 23 February 2020.
