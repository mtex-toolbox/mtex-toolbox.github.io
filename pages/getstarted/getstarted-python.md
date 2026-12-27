---
title: MTEX for Python, step by step
eyebrow: Get started
lead: From an empty computer to your own EBSD map in a script you can run again. No programming experience is needed; each step says where to click and what to type.
keywords: installation, Python, Spyder, VS Code, Jupyter, notebook, first script, cells, import wizard, workflow, project folder
layout: prose
permalink: get-started-python
---

MATLAB comes as one program. In Python the pieces come separately: **Python**,
the language; an **editor**, the program in which you write and run your
scripts; and **MTEX** itself. Setting them up takes about fifteen minutes. No
MATLAB licence is needed.

Two editors are described here. **Spyder** is made for scientists and laid out
like the MATLAB desktop: script, console, variables and figures in one window.
Take it if you are new to Python. **VS Code** is a general editor for many
languages, which also opens Jupyter notebooks. Both run the same scripts.

<div class="mx-editor-switch" role="group" aria-label="Editor" hidden>
  <span>Show the steps for</span>
  <button type="button" data-set-editor="spyder">Spyder</button>
  <button type="button" data-set-editor="vscode">VS Code</button>
</div>

If you already work with Python: `pip install "mtex[all]"` into an environment
with Python 3.12 or later, and continue with [step 4](#4-your-first-script).

## 1. Install Python

Install **Python 3.14** from [python.org/downloads](https://www.python.org/downloads/).

* **Windows:** on the first screen of the installer, tick **Add python.exe to
  PATH** before clicking *Install Now*.
* **macOS:** when the installer has finished, double-click **Install
  Certificates.command** in the Finder window that opens. Without it Python
  cannot download the MTEX sample data.
* **Linux:** Python is usually there already; check with `python3 --version`
  in a terminal. On Debian and Ubuntu also run `sudo apt install python3-venv`.

## 2. Install the editor

<div data-editor-only="spyder" markdown="1">

### Spyder

Download the installer of [Spyder](https://www.spyder-ide.org/download) for your
system and run it with its default settings. On Linux the installer is a script,
started in a terminal with `bash Spyder-Linux-x86_64.sh`.

Spyder brings a Python of its own, which runs Spyder itself. MTEX goes into the
Python you installed in step 1, and the next step connects the two.

</div>

<div data-editor-only="vscode" markdown="1">

### VS Code

Install [Visual Studio Code](https://code.visualstudio.com/) with its default
settings. Start it, click the *Extensions* icon in the bar on the left (four
small squares), and install the two extensions **Python** and **Jupyter**, both
published by Microsoft. Together they let VS Code run a script piece by piece
and show its figures, as the MATLAB editor does with its sections.

</div>

## 3. Install MTEX and make a project

<div data-editor-only="spyder" markdown="1">

### Spyder

1. Open a terminal. On Windows press the Windows key, type `cmd` and press Enter;
   on macOS open the program *Terminal*. Type these three lines, each followed by
   Enter. On **Windows**:

   ```
   python -m venv mtex-env
   mtex-env\Scripts\pip install "mtex[all]" spyder-kernels
   mtex-env\Scripts\python -c "import sys; print(sys.executable)"
   ```

   On **macOS** and **Linux**:

   ```
   python3 -m venv mtex-env
   mtex-env/bin/pip install "mtex[all]" spyder-kernels
   mtex-env/bin/python -c "import sys; print(sys.executable)"
   ```

   The first line makes a folder `mtex-env` in your home folder, which will hold
   MTEX. The second installs MTEX into it, about 300 MB; wait until it reports
   *Successfully installed*. The third prints the full path of the Python in this
   folder, for instance `C:\Users\Ada\mtex-env\Scripts\python.exe`. Copy this
   path.
2. Start Spyder and click the wrench in its toolbar to open the *Preferences*.
   Choose **Python interpreter** on the left, then **Selected interpreter**, paste
   the path into the field below it and click **OK**.
3. Choose *Projects > New Project...*. Enter `mtex-first-steps` as *Project
   directory* and your documents folder as *Location*, and click **Create**.
   Spyder makes the folder and shows its files on the left.

The first two points are done once: every project in Spyder uses the same MTEX.
The full description, with what to do when something goes wrong, is
[Installing MTEX for Python](Installation_py.html).

</div>

<div data-editor-only="vscode" markdown="1">

### VS Code

1. Make a folder for your analysis, for instance `Documents/mtex-first-steps`,
   and open it in VS Code with *File > Open Folder...*. When VS Code asks
   whether you trust the authors of the folder, answer **Yes, I trust the
   authors**. If the bottom left of the window shows **Restricted Mode**, click
   it and choose *Trust*: in that mode VS Code does not run Python.
2. Press Ctrl+Shift+P (Cmd+Shift+P on macOS), type **Python: Create
   Environment**, choose **Venv** and then the Python 3.14 you installed. A
   folder `.venv` appears in the file list. It holds this project's own copy
   of MTEX.
3. Open a terminal with *Terminal > New Terminal* and type

   ```
   pip install "mtex[all]" ipykernel
   ```

   Wait until it reports *Successfully installed*. This downloads about 300 MB.
   If the prompt of the terminal does not start with `(.venv)`, type
   `.venv/bin/pip` in place of `pip` (on Windows `.venv\Scripts\pip`).

The environment is made once per project folder. The full description, with
what to do when something goes wrong, is
[Installing MTEX for Python](Installation_py.html).

</div>

## 4. Your first script

Choose *File > New File...*. VS Code asks for the kind of file; pick *Python File*.
Spyder puts a few comment lines at the top; type below them. Save the file as
`first.py` in the project folder. Its content is

```python
# %% load a sample map
from mtex import *
ebsd = mtexdata('forsterite')
ebsd

# %% the phase map
plot(ebsd)

# %% grains and their boundaries
grains = calcGrains(ebsd['indexed'])
plot(ebsd)
hold(True)
plot(grains.boundary, lineWidth=2)
hold(False)
```

A line starting with `# %%` begins a **cell**, as `%%` begins a section in MATLAB.

<div data-editor-only="spyder" markdown="1">

### Running it in Spyder

Click into the first cell and press **Shift+Enter**: the cell runs in
the *IPython Console* at the bottom right, and the cursor moves on to the next
cell. Press Shift+Enter again for each further cell. The figures appear in the
*Plots* pane at the top right.

<figure class="mx-shot"><img src="images/spyder.png" width="1760" height="900" alt="Spyder with the script first.py in the editor, the grain boundaries on the phase map in the Plots pane at the top right and the summary of the map in the console below" loading="lazy"><figcaption>The first script in Spyder: the project on the left, the script in the middle, the figures and the console on the right.</figcaption></figure>

The *Variable Explorer* beside *Plots* lists your variables, like MATLAB's
workspace. The console works like MATLAB's command window: type a command and
press Enter. For figures in windows of their own, which zoom and turn, type
`%matplotlib qt` there once.

Spyder may mark the lines with orange triangles, because it does not look up
which names `from mtex import *` brings along. The script runs all the same. To
switch the marks off, open the *Preferences*, choose *Completion and linting*, the
tab *Linting*, and there **Disable linting**.

</div>

<div data-editor-only="vscode" markdown="1">

### Running it in VS Code

Click into the first cell and press **Shift+Enter**: the cell runs in
the *Interactive* window that opens on the right, and the cursor moves on to the
next cell. The first time, VS Code asks for a kernel; choose the one named
`.venv`. Press Shift+Enter again for each further cell.

The *Variables* button in the toolbar of the interactive window lists your
variables, like MATLAB's workspace. The input box at the bottom of the
interactive window works like MATLAB's command window: type a command and press
Shift+Enter.

</div>

Text after `#` is a comment that Python ignores. Use comments to say why a line
is there; it is what you will want to know when you open the script again in
half a year.

## 5. Open a documentation page as a script or notebook

Every page of the documentation is a script: the text you read, and the code
that produced every figure on the page. In the console of Spyder, or the
interactive window of VS Code, type

```python
openDoc('EBSDTutorial')
```

to write the page *EBSD Tutorial* into your project folder as `EBSDTutorial.py`
and open it. If it does not open by itself, double-click it in the list of files
on the left. With

```python
openDoc('EBSDTutorial', notebook=True)
```

you get it as a **Jupyter notebook** for VS Code or JupyterLab,
`EBSDTutorial.ipynb`, with the text, code and figures in one document. The name of a page is the last part of its web
address without `_py.html`. Run it cell by cell with Shift+Enter, compare with
the page, and change a number to see what it does.

<figure class="mx-shot"><img src="images/vscodeNotebook.png" alt="VS Code with a Jupyter notebook of the EBSD tutorial: text cells, code cells and an orientation map below the code" loading="lazy"><figcaption>A documentation page opened as a notebook in VS Code.</figcaption></figure>

Scripts and notebooks run the same code. A script is a plain text file, easy to
compare and to keep under version control; a notebook keeps the figures next to
the code, which suits exploring and sharing results.

## 6. Import your own data

The **import wizard** reads EBSD files from all common vendors.
Start it from the console of Spyder, or the interactive window of VS Code, with

```python
ebsd = importWizard()
```

It also starts without an editor, from a terminal:

<div data-editor-only="spyder" markdown="1">

On Windows type `mtex-env\Scripts\mtex-wizard`, on macOS and Linux
`mtex-env/bin/mtex-wizard`.

</div>

<div data-editor-only="vscode" markdown="1">

In the terminal of VS Code (*Terminal > New Terminal*) type `mtex-wizard`. The
command is part of the project's `.venv`. If the prompt of the terminal does
not start with `(.venv)`, or in a terminal outside VS Code, change to the project
folder and type `.venv/bin/mtex-wizard` (on Windows `.venv\Scripts\mtex-wizard`).

</div>

<figure class="mx-shot"><img src="figures/python/importWizard.png" alt="The MTEX import wizard for Python: a file browser on the left, the phase table across the top, the two coordinate systems at the top left and an orientation map below" loading="lazy"><figcaption>The import wizard with an EBSD map loaded.</figcaption></figure>

1. Browse to your data folder on the left and click a file. The wizard reads
   it and draws the map.
2. Check the phase table across the top: mineral names, symmetries and lattice
   parameters. Edit any cell that is wrong.
3. Check the two coordinate systems at the top left against your specimen:
   *map* is how the map is laid out, *Euler* the frame the orientations were
   written in. Clicking one offers the alternatives and redraws the map at once,
   so you can compare it with a feature you know, such as the rolling direction.
4. Click **write script**.

The wizard writes `import_<file>.py` into your project folder. It contains every
choice you made and loads the file without the wizard; it becomes the first step
of your analysis. *to variable* hands the data straight back to the console
instead, which is handy for a first look but leaves no record of how the
data was read.

More on file formats and reference frames: [Importing EBSD data](EBSDImport_py.html),
[Importing pole figures](PoleFigureImport_py.html).

## 7. Organise an analysis

A layout that keeps an analysis easy to rerun and to hand on:

```text
my-steel-project/
  data/                     the measured files, never edited
    sample1.ctf
  import_sample1.py         written by the import wizard
  grains_sample1.py         one script per question
  texture_sample1.ipynb     or a notebook
  results/                  figures and tables the scripts write
```

VS Code adds a folder `.venv` with this project's copy of MTEX, Spyder a folder
`.spyproject` with its settings. Leave both as they are.

* **Keep the raw data untouched.** Every correction, from cleaning to rotating
  the reference frame, happens in a script, so it can be checked and undone.
* **One import script per data set.** Every analysis script starts by running
  it in its first cell:

  ```python
  # %%
  from mtex import *
  %run import_sample1.py
  ```

* **One script per question.** Grain sizes in one script, texture in another.
  Short scripts are easier to read and to run again.
* **Cells for the steps.** Load, clean, compute, plot, each in its own `# %%`
  cell, so you can rerun a single step while you tune it. To
  start afresh, as with MATLAB's `clear all`, choose *Consoles > Restart kernel* in
  Spyder or *Restart* in the toolbar of the interactive window in VS Code.
* **Let the script write the results.** With a folder `results` made once,
  `saveFigure('results/grains.png')` saves the current figure. A result you
  saved by hand cannot be reproduced.
* **For the next sample,** copy the import script, change the file name, and
  run the analysis scripts again.

## Next

* [EBSD tutorial](EBSDTutorial_py.html): from a map to grains, boundaries and texture.
* [Pole figure tutorial](PoleFigureTutorial_py.html): from X-ray or neutron intensities to the ODF.
* [Coming from MATLAB](MATLABtoPython_py.html): what changes between MATLAB and Python MTEX.
* Stuck? Search or ask in the [forum](https://github.com/mtex-toolbox/mtex/discussions).

<script>
// the steps for one editor at a time; without this script the page shows both
(function () {
  var KEY = 'mx-editor', box = document.querySelector('.mx-editor-switch');
  function show(editor) {
    document.documentElement.setAttribute('data-editor', editor);
    box.querySelectorAll('button').forEach(function (b) {
      b.setAttribute('aria-pressed', String(b.getAttribute('data-set-editor') === editor));
    });
  }
  var choice = null;
  try { choice = localStorage.getItem(KEY); } catch (e) {}
  box.hidden = false;
  show(choice === 'vscode' ? 'vscode' : 'spyder');
  box.addEventListener('click', function (e) {
    var b = e.target.closest('button');
    if (!b) { return; }
    show(b.getAttribute('data-set-editor'));
    try { localStorage.setItem(KEY, b.getAttribute('data-set-editor')); } catch (err) {}
  });
})();
</script>
