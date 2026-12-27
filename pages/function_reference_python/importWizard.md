---
title: 'importWizard'
sidebar: function_reference_sidebar
permalink: importWizard_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
the import wizard: a window that browses the files of a folder, shows what a file holds,
lets the phases, the conventions and the reference frames be chosen and writes the Python of
the import; MATLAB's import_wizard

## Syntax

<div class="mx-form" markdown="1">

```python
ebsd = importWizard()
```

Browse the current folder.

</div>

<div class="mx-form" markdown="1">

```python
ebsd = importWizard('/data/ebsd')
```

A folder, or a file to open on start.

</div>

<div class="mx-form" markdown="1">

```python
w = importWizard(show=False, exec=False)
```

The window, without its event loop.

</div>

<div class="mx-form" markdown="1">

```python
ebsd = importWizard(scheme='dark')
```

Dark, whatever the desktop's scheme.

</div>

## Description

The window blocks until it is closed and returns the map imported, unless a Qt event loop
runs already, as under IPython's %gui qt, where it returns the window. From a terminal,
mtex-wizard [path] or python -m mtex.wizard [path] opens the same. It needs PySide6, the
wizard extra (pip install mtex[wizard]), and on Linux the system libraries of Qt, which it
names when they are missing. The window takes the desktop's light or dark colours, or those
scheme names.

## Input

| `path` | a folder to browse or a file to open, by default the current folder |

## Keywords

| keyword | default | description |
|---|---|---|
| `scheme` | `None` | 'light' or 'dark', the colours of the window, by default the desktop's |
| `show` | `True` | show the window; False keeps it hidden |
| `exec` | `None` | run the event loop until the window is closed; by default unless one runs already |

## Output

| `ebsd` | the map imported, None when nothing was; or the window |

## See also

[loadEBSD](loadEBSD_ang_py.html), [inspectEBSD](inspectEBSD_py.html), [buildImportWizardScript](buildImportWizardScript_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/wizard/__init__.py#L48">source</a></font>
{% endraw %}
