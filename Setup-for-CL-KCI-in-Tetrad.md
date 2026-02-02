# Setting up a Python Virtual Environment for CL KCI in Tetrad

This page describes how to set up a **Python virtual environment (venv)** for running the
**causal-learn KCI (Kernel Conditional Independence) test** through the experimental
**CL KCI Python wrapper** in Tetrad.

These instructions are written for **macOS with Homebrew Python**, but the same general
approach applies on Linux. The goal is to keep the Python setup **isolated, reproducible,
and optional**, so it does not interfere with system Python or other projects.

---

## 1. Choose a location for the virtual environment

Pick a stable location that will not move or be deleted accidentally. Two common choices:

- Inside your home directory (recommended):
  ```
  ~/venvs/tetrad-clkci/
  ```

- Inside a specific Tetrad checkout:
  ```
  <tetrad-repo>/.venv-clkci/
  ```

In the examples below, we assume:

```bash
VENV_DIR="$HOME/venvs/tetrad-clkci"
```

Create the parent directory if needed:

```bash
mkdir -p "$HOME/venvs"
```

---

## 2. Create the virtual environment

First, confirm which Python Homebrew provides:

```bash
which python3
python3 --version
```

Now create the virtual environment:

```bash
python3 -m venv "$VENV_DIR"
```

Activate it:

```bash
source "$VENV_DIR/bin/activate"
```

Your shell prompt should now indicate that the venv is active.

Verify that `python` points inside the venv:

```bash
which python
python --version
```

---

## 3. Upgrade pip and build tools inside the venv

This step is important, especially if you previously saw errors about
*externally managed environments* or PEP 668:

```bash
python -m pip install --upgrade pip setuptools wheel
```

---

## 4. Install causal-learn and dependencies

Inside the activated venv, install the required packages:

```bash
python -m pip install numpy scipy scikit-learn
python -m pip install causal-learn
```

Sanity-check the installation:

```bash
python -c "import numpy, scipy, sklearn; import causallearn; print('ok')"
```

If this prints `ok`, the Python environment is ready.

---

## 5. Locate the Python server script

The CL KCI wrapper launches a Python **server script** that runs causal-learn KCI
and communicates with Tetrad.

Decide on the full path to this script. For example:

```bash
SERVER_SCRIPT="/Users/josephramsey/IdeaProjects/py-tetrad/pytetrad/tools/WrappedClKci.py"
```

Verify that the file exists:

```bash
ls -l "$SERVER_SCRIPT"
```

---

## 6. Identify the `pythonExe` path for Tetrad

Tetrad must be told exactly which Python executable to use.

For a venv, this is simply:

```bash
PYTHON_EXE="$VENV_DIR/bin/python"
```

You can verify it works:

```bash
"$PYTHON_EXE" --version
```

This full path is what should be passed as `pythonExe` to the Java-side
`ProcessPythonCiService`.

---

## 7. Smoke-test the Python server manually

Before involving Java or Tetrad, run the server script directly:

```bash
"$PYTHON_EXE" "$SERVER_SCRIPT"
```

Expected behavior depends on the script:

- If it starts a server and blocks: good (Ctrl+C to stop).
- If it prints usage/help text: also fine.
- If it fails immediately with a traceback: fix the Python-side issue first.

This step is critical for diagnosing problems later.

---

## 8. Wiring it into Tetrad (Java side)

When constructing the Python-backed KCI test, Tetrad needs two strings:

1. **pythonExe**  
   The venv Python executable, e.g.:
   ```
   /Users/josephramsey/venvs/tetrad-clkci/bin/python
   ```

2. **serverScriptPath**  
   The full path to the Python server script:
   ```
   /Users/josephramsey/IdeaProjects/py-tetrad/pytetrad/tools/WrappedClKci.py
   ```

Example Java usage:

```java
String pythonExe = "/Users/josephramsey/venvs/tetrad-clkci/bin/python";
String serverScriptPath = "/Users/josephramsey/IdeaProjects/py-tetrad/pytetrad/tools/WrappedClKci.py";

ProcessPythonCiService service =
        new ProcessPythonCiService(pythonExe, serverScriptPath);

IndependenceTest test =
        new PythonKciIndependenceTest((DataSet) dataSet, service);
```

---

## 9. Debugging common startup errors

### “Python server not ready: Traceback …”

This almost always means the Python process crashed during startup.

To debug:

1. **Run the exact command manually**:
   ```bash
   "$PYTHON_EXE" "$SERVER_SCRIPT"
   ```

2. **Check imports**:
   ```bash
   "$PYTHON_EXE" -c "import causallearn; print(causallearn.__file__)"
   ```

3. **Check module paths**:
   If the script imports local project modules, ensure it is standalone or
   explicitly adjusts `sys.path`.

For robustness, the server script should ideally depend only on:
- Python standard library
- numpy / scipy / scikit-learn
- causal-learn

---

## 10. Intended usage and scope

This CL KCI integration is intended primarily as:
- a **diagnostic and benchmarking tool**,
- a way to profile causal-learn KCI behavior using Tetrad’s
  Vertex Checker and Markov Checker.

It is **not** intended to be a default or zero-configuration option.
Users who do not wish to configure Python can simply ignore it.

---

## 11. Quick checklist

Once set up, the workflow is:

```bash
source ~/venvs/tetrad-clkci/bin/activate
python -c "import causallearn; print('causal-learn ok')"
```

Then launch Tetrad, pointing it at:
- the venv Python executable, and
- the CL KCI server script path.

---

*Last updated: experimental CL KCI integration phase.*
