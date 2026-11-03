# M4 Circuit Macros with Python Automation

Create circuit diagrams as code, then turn them into standalone EPS, PDF, PNG,
JPG, or SVG figures with **m4cmpy**.

This tutorial adapts Peter Jan Randewijk's four-part
[Getting started with M4 Circuit Macros](https://m4cmpy.wordpress.com/2020/02/23/getting-started-with-m4-circuit-macros/)
series, published in February and March 2020. The instructions have been updated
for **m4cmpy 4.0.0**. Windows examples use PowerShell.

## Getting started

| Part | Topic |
|---|---|
| [I - What you need](Getting-Started-Part-I) | Python, a TeX distribution, Circuit Macros, and an editor |
| [II - Installation and configuration](Getting-Started-Part-II) | Install m4cmpy, locate the tools, and configure macro libraries |
| [III - Your first circuit](Getting-Started-Part-III) | Write a circuit description and build it step by step with pym4, pppic and LaTeX |
| [IV - Automating figure creation](Getting-Started-Part-IV) | Do it all in one step with `m4cm`: output formats, batch conversion, templates, and troubleshooting |

For a short overview of the processing pipeline and the differences from the
original script, see [M4 Circuit Macros using Python](M4-Circuit-Macros-using-Python).

## Quick start

After installing Python 3.10 or newer and MiKTeX or TeX Live:

```powershell
python -m pip install m4cmpy
m4cm --version
m4cm --get-cm
```

This installs m4cmpy together with its two companion packages, `pym4` and
`pppic`, and downloads Circuit Macros. Then create the example in
[Part III](Getting-Started-Part-III) and run:

```powershell
m4cm -p -n -s ex0.m4cm
```

## Project links

- [Source code and README](https://github.com/pjrandewijk/m4cmpy)
- [m4cmpy on PyPI](https://pypi.org/project/m4cmpy/)
- [pym4](https://github.com/pjrandewijk/pym4), the Python replacement for GNU m4
- [pppic](https://github.com/pjrandewijk/pppic), the Python replacement for `dpic -p`
- [Example circuits](https://github.com/pjrandewijk/m4cmpy/tree/master/My%20Examples)
- [Report a problem](https://github.com/pjrandewijk/m4cmpy/issues)
- [Circuit Macros on CTAN](https://ctan.org/pkg/circuit-macros)
