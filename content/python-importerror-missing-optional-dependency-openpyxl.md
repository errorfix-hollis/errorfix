---
error: "ImportError: Missing optional dependency 'openpyxl'.  Use pip or conda to install openpyxl."
error_full: |
  Traceback (most recent call last):
    File "load.py", line 3, in <module>
      df = pd.read_excel("data.xlsx")
  ImportError: Missing optional dependency 'openpyxl'.  Use pip or conda to install openpyxl.
cat: python
description: "pandas needs the separate openpyxl package to read or write .xlsx files, and it isn't installed in your environment. Install openpyxl (or xlrd for old .xls files) into the Python that runs pandas."
tldr: "Run `python -m pip install openpyxl` (or `conda install openpyxl`) in the same environment as pandas, then restart your kernel or app. Old `.xls` files need `xlrd` instead: `python -m pip install xlrd`. To install pandas (2.0 or newer) with Excel support in one go: `python -m pip install \"pandas[excel]\"`."
keywords: importerror missing optional dependency openpyxl pandas read_excel to_excel xlsx pip install openpyxl xlrd xls jupyter conda modulenotfounderror no module named openpyxl
related: [python-modulenotfounderror-no-module-named-pandas, python-modulenotfounderror-no-module-named, python-unicodedecodeerror-utf-8]
---
## What it means

pandas doesn't parse Excel files itself. `pd.read_excel()` and `DataFrame.to_excel()` hand the work to an engine library, chosen by file type. For `.xlsx` / `.xlsm` the engine is **openpyxl**, which is an *optional* dependency: `pip install pandas` doesn't install it. When pandas tries to load it and fails, you get this error.

Engines by file type:

| File | Engine package |
|------|----------------|
| `.xlsx`, `.xlsm` | `openpyxl` |
| `.xls` (old binary) | `xlrd` |
| `.xlsb` | `pyxlsb` |
| `.ods` | `odfpy` |

## Fix 1: install openpyxl in the right environment

```bash
python -m pip install openpyxl
```

or with conda:

```bash
conda install openpyxl
```

Then restart whatever is running pandas (Jupyter kernel, Streamlit, Flask dev server). An already-running process won't pick up the new package.

## Fix 2: Jupyter / IDE uses a different Python

If you installed it and still get the error, the notebook kernel or IDE interpreter is a different Python. Check:

```python
import sys, pandas
print(sys.executable, pandas.__version__)
```

Install from inside the notebook so it targets that kernel:

```python
%pip install openpyxl
```

In VS Code or PyCharm, select the interpreter/venv where you installed pandas and openpyxl.

## Fix 3: reading an old .xls file

`.xls` files are read with `xlrd`, not openpyxl:

```bash
python -m pip install xlrd
```

```python
df = pd.read_excel("old.xls")      # engine picked from the extension
```

Current `xlrd` releases only read `.xls`; don't use it for `.xlsx`. If a file has an `.xls` extension but is really `.xlsx` (or the other way round), pass the engine explicitly:

```python
df = pd.read_excel("data.xls", engine="openpyxl")
```

## Fix 4: writing with to_excel

`to_excel()` to `.xlsx` also uses openpyxl by default. If you prefer XlsxWriter:

```bash
python -m pip install xlsxwriter
```

```python
df.to_excel("out.xlsx", index=False, engine="xlsxwriter")
```

## Fix 5: requirements and Docker images

Add the engine to your dependencies so deployments and containers have it:

```
pandas
openpyxl
```

Recent pandas versions also provide an `excel` extra that pulls in the Excel engines:

```bash
python -m pip install "pandas[excel]"
```
