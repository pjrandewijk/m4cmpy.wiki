# Part II - Installation and configuration

Install the prerequisites in [Part I](Getting-Started-Part-I) before continuing.
These instructions target m4cmpy 4.

## Install m4cmpy

```powershell
python -m pip install m4cmpy
m4cm --version
m4cm --help
```

Check that the reported version is 4.0.0 or a compatible newer release.
If the package index supplies an older version, install the current source
checkout instead.

### Install from a local checkout

From the root of the **m4cmpy source repository**, not the separate wiki
repository, run:

```powershell
python -m pip install -e .
python -m m4cmpy --version
```

This installs the dependencies declared by the project and makes the checkout
available as an editable package.

If PowerShell cannot find `m4cm`, use `python -m m4cmpy` in its place throughout
the tutorial. This also helps ensure you are using the package belonging to the
selected Python interpreter.

## Download Circuit Macros

```powershell
m4cm --get-cm
```

This downloads the latest Circuit Macros archive from CTAN and installs the
library in the per-user cache. On Windows the location is normally
`%LOCALAPPDATA%\m4cmpy\circuit_macros`. The command prints the installed location.
An internet connection is required for the download, not for subsequent local
conversions.

Running `--get-cm` again replaces the cached library with a fresh download.

## Use an existing macro library

If you already maintain a Circuit Macros installation, you can specify its folder:

```powershell
m4cm -I "C:\Users\YourName\texmf\tex\latex\circuit_macros" -p ex0.m4cm
```

The folder should contain `libcct.m4` and `pstricks.m4`. Repeat `-I` to add other
folders, for example your own macro libraries.

Alternatively, set `M4PATH`. For the current PowerShell session:

```powershell
$env:M4PATH = "C:\Users\YourName\texmf\tex\latex\circuit_macros"
$env:M4PATH
```

For a persistent setting, add a user environment variable named `M4PATH` in
Windows' **Edit environment variables for your account** dialog, then restart
your terminal or editor.

Explicit `-I` folders are searched before the fallback library. If `M4PATH` is
set, m4cmpy does not add the cached or TeX-tree fallback. Without `M4PATH`, it
uses the cached library if present, otherwise tries `kpsewhich libcct.m4`.
A stale `M4PATH` can therefore prevent a downloaded library from being used.

### Optional: a local TEXMF tree

The 2020 article installed macro files under a local TEXMF tree. This remains an
option, but it is not required when using `--get-cm`.

If your own LaTeX documents use `boxdims.sty` or other additional style files,
install them in a registered TEXMF tree, for example
`C:\Users\YourName\texmf\tex\latex\circuit_macros`.
Register the tree in MiKTeX Console's directory settings and refresh its file-name
database. The first circuit in this guide does not require `boxdims.sty`.

## Locate the TeX tools

m4cmpy searches an explicit `--tex-bin` directory, your `PATH`, and common
MiKTeX installation directories. You do not need to copy executables into the
MiKTeX installation.

For a nonstandard location, use the directory containing the executables:

```powershell
m4cm --tex-bin "C:\Tools\TeX\bin" -p ex0.m4cm
```

Use your actual tool directory in place of this example path. If another required
tool, such as Ghostscript, lives elsewhere, make it available on `PATH`.

---

Previous: [Part I](Getting-Started-Part-I) |
Next: [Part III - Your first circuit](Getting-Started-Part-III)

Adapted from [the original Part II](https://m4cmpy.wordpress.com/2020/02/29/getting-started-with-m4-circuit-macros-part-ii/)
by Peter Jan Randewijk, 29 February 2020.
