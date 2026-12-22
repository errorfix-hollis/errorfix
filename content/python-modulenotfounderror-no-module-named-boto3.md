---
error: "ModuleNotFoundError: No module named 'boto3'"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 1, in <module>
      import boto3
  ModuleNotFoundError: No module named 'boto3'
cat: python
description: "Python can't find the AWS SDK boto3 in the interpreter that is running your code. Install it into the right environment (venv, Jupyter kernel, Docker image or Lambda package) with the commands below."
tldr: "Install boto3 with the same interpreter that runs your script: `python -m pip install boto3` (or `python3 -m pip install boto3`). In a venv, activate it first. In Jupyter run `%pip install boto3` in a cell. Check which Python you are using with `python -c \"import sys; print(sys.executable)\"`."
keywords: python modulenotfounderror no module named boto3 aws sdk pip install boto3 botocore venv jupyter lambda docker
related: [python-modulenotfounderror-no-module-named, python-modulenotfounderror-no-module-named-requests, python-externally-managed-environment]
---
## What it means

`boto3` is the AWS SDK for Python. It is not part of the standard library, so it must be installed into the exact interpreter that runs your code. The error means that interpreter has no `boto3` package on its `sys.path`.

The import name and the pip package name are the same: `boto3` (it pulls in `botocore` and `s3transfer` automatically).

## Cause 1: boto3 is not installed

### Fix 1

```bash
python -m pip install boto3
# or, where "python" is Python 2 or missing:
python3 -m pip install boto3
```

Using `python -m pip` instead of plain `pip` guarantees the package goes into the same interpreter you run with `python`.

On Debian/Ubuntu system Python you may get `externally-managed-environment`; use a virtual environment instead (see below) or `sudo apt install python3-boto3`.

## Cause 2: installed in a different environment

You installed boto3 globally but run the script in a venv, or the other way round. Compare:

```bash
python -c "import sys; print(sys.executable)"
python -m pip show boto3
```

### Fix 2

Activate the venv and install there:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install boto3
```

In VS Code, pick the same interpreter with **Python: Select Interpreter** in the Command Palette. Add `boto3` to `requirements.txt` so it is installed everywhere the project runs.

## Cause 3: Jupyter uses another kernel

`!pip install boto3` may install into a different Python than the notebook kernel.

### Fix 3

```python
%pip install boto3
```

Then restart the kernel.

## Cause 4: Docker image or CI job

The package was installed on your machine, not in the image.

### Fix 4

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

with `boto3` listed in `requirements.txt`. Rebuild without stale cache if needed: `docker build --no-cache .`.

## Cause 5: AWS Lambda

The AWS-managed Python runtimes include a version of boto3, so the error usually appears with a container image or a custom runtime. To control the version, package boto3 with your function or put it in a layer:

```bash
pip install boto3 -t package/
cd package && zip -r ../function.zip . && cd ..
zip function.zip lambda_function.py
```

## Cause 6: a file named boto3.py

A local `boto3.py` (or a `boto3/` folder) next to your script shadows the real package and can produce confusing import errors. Rename it and delete any `__pycache__` folder.

## Check it works

```bash
python -c "import boto3; print(boto3.__version__)"
```
