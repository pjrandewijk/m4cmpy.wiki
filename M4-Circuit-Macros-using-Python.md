# M4 Circuit Macros using Python

M4 Circuit Macros, by J. D. Aplevich, is a library for describing circuit diagrams
in text. The diagram source specifies components, connections, placement, and
LaTeX labels. **m4cmpy** automates the steps needed to turn that source into
standalone figures.

## The version 4 pipeline

```text
Circuit description (.m4cm)
    -> pym4: expand the Circuit Macros into pic code
    -> pppic: compile pic code into PSTricks
    -> LaTeX: typeset a temporary document and produce DVI
    -> dvisvgm: optional SVG
    -> dvips and Ghostscript: produce a cropped EPS figure
    -> optional PDF, PNG, or JPG conversion
```

[pym4](https://github.com/pjrandewijk/pym4) and
[pppic](https://github.com/pjrandewijk/pppic) are separate Python packages that
are installed automatically with m4cmpy; both can also be used on their own. Circuit
Macros itself is a separate library, downloadable with `m4cm --get-cm`.

## What changed since the 2020 articles?

| Original workflow | m4cmpy 4 |
|---|---|
| Standalone `m4cm.py` script | Installable package with the `m4cm` command |
| GNU m4 executable | Python package `pym4` |
| dpic executable with `-p` | Python package `pppic` |
| ImageMagick for raster conversion | Ghostscript for PNG and JPG |
| Manually configured Circuit Macros | `--get-cm`, or an existing library via `-I`, `M4PATH`, or the TeX tree |
| EPS, PDF, PNG, and JPG | These formats plus SVG |

A TeX distribution and Ghostscript are still needed. MiKTeX supplies Ghostscript
as `mgs`; other installations may need a separate Ghostscript installation.
Version 4 uses the PSTricks workflow internally, not a PGF/TikZ backend: diagrams
must use `include(pstricks.m4)`. A diagram that includes `pgf.m4`, such as
[ex1.m4cm](https://github.com/pjrandewijk/m4cmpy/blob/master/My%20Examples/ex1.m4cm),
needs the legacy script below.

The old script remains in
[legacy/m4cm.py](https://github.com/pjrandewijk/m4cmpy/blob/master/legacy/m4cm.py).
Its external dependencies differ from version 4; do not mix the two sets of
installation instructions.

## Tutorial

Start with [Part I - What you need](Getting-Started-Part-I), then continue through
[installation](Getting-Started-Part-II), [your first circuit](Getting-Started-Part-III),
and [automation](Getting-Started-Part-IV).

## Original articles

1. [Part I: prerequisites](https://m4cmpy.wordpress.com/2020/02/23/getting-started-with-m4-circuit-macros/)
2. [Part II: installation](https://m4cmpy.wordpress.com/2020/02/29/getting-started-with-m4-circuit-macros-part-ii/)
3. [Part III: the first circuit](https://m4cmpy.wordpress.com/2020/02/29/getting-started-with-m4-circuit-macros-part-iii/)
4. [Part IV: automation](https://m4cmpy.wordpress.com/2020/03/07/getting-started-with-m4-circuit-macros-part-iv/)

The original screenshots document older tools and settings. This updated guide
uses text instructions rather than presenting those screenshots as current UI.
