---
error: "error converting YAML to JSON: yaml: line N: did not find expected key"
error_full: |
  error: error parsing deployment.yaml: error converting YAML to JSON: yaml: line 18: did not find expected key
cat: kubernetes
description: "The YAML parser hit a line that breaks the structure of the mapping it was reading. Almost always an indentation mistake, a list item at the wrong level, or an unclosed quote or bracket, near (often just above) the reported line."
tldr: "Open the file at the reported line and the lines above it. Align sibling keys at exactly the same indentation using spaces only, keep `- ` list items consistent, and close any open `\"`, `'`, `[` or `{`. Validate with `kubectl apply --dry-run=client -f file.yaml` or a YAML linter."
keywords: kubernetes kubectl error converting yaml to json did not find expected key line indentation helm template list items quotes yamllint
related: [k8s-error-converting-yaml-to-json-mapping-values-are-not-allowed, k8s-error-validating-data-unknown-field, k8s-no-matches-for-kind]
---
## What it means

kubectl (and Helm, and anything using the Go `yaml` library) parses YAML before converting it to JSON. While inside a block mapping, the parser expects the next line at the same indentation to start with `key:`. When it finds something else (a line indented differently, a stray `-`, or text still inside an unclosed quote), it stops with "did not find expected key".

The line number is where the parser gave up. The actual mistake is often on that line or a few lines **above** it. You can paste the file into the [YAML validator](/tools/yaml-validator/) to see the error position.

## Cause 1: inconsistent indentation

```yaml
spec:
  containers:
    - name: web
      image: nginx
     ports:              # 5 spaces instead of 6
        - containerPort: 80
```

Sibling keys must start in the same column:

```yaml
spec:
  containers:
    - name: web
      image: nginx
      ports:
        - containerPort: 80
```

Turn on "render whitespace" in your editor. YAML forbids tab characters for indentation, so replace tabs with spaces (`grep -nP '\t' file.yaml` finds them).

## Cause 2: list item mixed into a mapping

```yaml
env:
  - name: MODE
    value: prod
  name: DEBUG          # missing "- "
    value: "false"
```

Every item in the list needs its own dash at the same column:

```yaml
env:
  - name: MODE
    value: prod
  - name: DEBUG
    value: "false"
```

## Cause 3: unclosed quote or bracket

```yaml
args: ["--port", "8080]
command: "sh -c 'echo hi"
```

An unclosed quote or bracket swallows the following lines, so the error is reported far below the real problem. Close them, or switch to block style for long strings:

```yaml
command:
  - sh
  - -c
  - |
    echo "starting"
    exec nginx -g 'daemon off;'
```

## Cause 4: values starting with special characters

A value that starts with `*`, `&`, `!`, `%`, `@`, `` ` ``, `{` or `[` has special meaning in YAML. Quote such values:

```yaml
schedule: "*/5 * * * *"
password: "@dm1n"
```

## Cause 5: Helm templates rendering bad indentation

With Helm, the YAML is generated, so the line number refers to the *rendered* output. Render it and look there:

```bash
helm template myrelease ./chart > rendered.yaml
helm template myrelease ./chart --debug
```

The usual culprit is `toYaml` without the right indent:

```yaml
resources:
{{ toYaml .Values.resources | indent 2 }}      # fragile
# better:
resources:
  {{- toYaml .Values.resources | nindent 2 }}
```

`nindent` starts a new line before indenting, so the first line lines up as well.

## Validate before applying

```bash
kubectl apply --dry-run=client -f deployment.yaml
yamllint deployment.yaml          # pip install yamllint
```

`yamllint` reports indentation and syntax problems with exact positions, which is quicker than guessing from the kubectl message.
