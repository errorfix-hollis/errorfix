---
error: "Invalid value: a lowercase RFC 1123 subdomain must consist of lower case alphanumeric characters, '-' or '.'"
error_full: |
  The Deployment "My_App" is invalid: metadata.name: Invalid value: "My_App": a lowercase RFC 1123 subdomain must consist of lower case alphanumeric characters, '-' or '.', and must start and end with an alphanumeric character (e.g. 'example.com', regex used for validation is '[a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*')
cat: kubernetes
description: "A Kubernetes object name (or another field validated the same way) contains characters Kubernetes doesn't allow, such as uppercase letters, underscores or spaces, or it starts or ends with '-' or '.'."
tldr: "Rename it to lowercase letters, digits and '-' only, starting and ending with a letter or digit: `My_App` -> `my-app`. Keep names at most 63 characters to be safe (required for Services, Namespaces, labels and container names). If the name comes from Helm, a branch name or CI variable, sanitize it, e.g. `| lower | replace \"_\" \"-\" | trunc 63 | trimSuffix \"-\"` in a Helm template."
keywords: kubernetes invalid value a lowercase rfc 1123 subdomain must consist of lower case alphanumeric characters rfc 1123 label dns-1035 label metadata.name uppercase underscore kubectl apply helm name 63 characters
related: [k8s-error-validating-data-unknown-field, k8s-field-is-immutable, k8s-error-converting-yaml-to-json-did-not-find-expected-key]
---
## What it means

Kubernetes names often become DNS names, so the API server validates them against DNS rules. The error tells you which field and which value failed: here `metadata.name` = `"My_App"`.

There are three rule sets, and the message says which one applies:

| Rule in the message | Allowed | Max length | Used for (examples) |
| --- | --- | --- | --- |
| **RFC 1123 subdomain** | `a-z`, `0-9`, `-`, `.` | 253 | Deployments, Pods, ConfigMaps, Secrets |
| **RFC 1123 label** | `a-z`, `0-9`, `-` (no dots) | 63 | Namespaces, container names |
| **RFC 1035 label** (`a DNS-1035 label`) | `a-z`, `0-9`, `-`, must **start with a letter** | 63 | Services (before Kubernetes 1.36) |

Since Kubernetes 1.36, Service names may also start with a digit by default. Port names have their own rule: at most 15 characters, `a-z`, `0-9` and `-`, with at least one letter.

All of them: lowercase only, and must start and end with an alphanumeric character. No underscores, spaces or uppercase.

Bad vs good:

```
My_App        -> my-app
api_server    -> api-server
-frontend     -> frontend
web.          -> web
1api (Service) -> api1 or svc-1api
```

## Cause 1: the name in your manifest

Fix `metadata.name` (and anything that references it, such as `serviceName`, `configMapRef.name`, `secretName`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app          # was My_App
```

Container names under `spec.containers[].name` follow the label rule too: `name: my_container` fails.

Labels are different: label **values** may contain uppercase, `_` and `.`, so don't confuse a label error (`a valid label must be an empty string or consist of alphanumeric characters, '-', '_' or '.'`) with this one.

## Cause 2: generated names (CI, branches, Helm)

Names built from a Git branch (`feature/ABC_123`), a username or a project title break validation. Sanitize them in the pipeline:

```bash
NAME=$(echo "$BRANCH" | tr '[:upper:]' '[:lower:]' | sed -E 's/[^a-z0-9-]+/-/g; s/^-+//; s/-+$//' | cut -c1-63 | sed -E 's/-+$//')
kubectl create namespace "preview-$NAME"
```

(Note the prefix also counts toward the 63-character limit.)

In a Helm chart, normalize values before using them as names:

```yaml
metadata:
  name: {{ .Values.appName | lower | replace "_" "-" | trunc 63 | trimSuffix "-" }}
```

Helm's default `fullname` helper already does `trunc 63 | trimSuffix "-"`, but it does not lowercase. A release name with capitals fails earlier, at `helm install` itself.

## Cause 3: the name is too long

The same validation fails with `must be no more than 63 characters` for label-type names. Long names often come from concatenating release, chart and component names. Shorten the release name, or use `fullnameOverride` in Helm values.

## Validate before applying

```bash
kubectl apply --dry-run=server -f deploy.yaml
```

A server-side dry run runs the same validation without creating anything. Use the [YAML validator](/tools/yaml-validator/) first if you suspect indentation problems.
