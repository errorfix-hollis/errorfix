---
error: "no basic auth credentials"
error_full: |
  The push refers to repository [123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp]
  5f70bf18a086: Preparing
  no basic auth credentials
cat: docker
description: "Docker sent a push or pull to a private registry without any stored credentials for that exact registry host. Most often seen with AWS ECR when you haven't logged in, the 12-hour ECR token expired, you logged in to a different region/account, or Docker runs as another user (sudo, CI runner) that has its own config."
tldr: "Log in to the exact registry host in the image name. For ECR: `aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com`. Run it as the same user that runs docker (with or without sudo), and repeat it when the token expires (12 hours), or install amazon-ecr-credential-helper."
keywords: docker push pull no basic auth credentials aws ecr get-login-password docker login token expired region account sudo config.json credential helper ecr-login gitlab registry ci jenkins kubernetes
related: [docker-unauthorized-authentication-required, docker-error-getting-credentials, docker-pull-access-denied-repository-does-not-exist]
---
## What it means

Docker looks up credentials in `~/.docker/config.json` (or a credential helper) **by registry hostname**. If it finds none for the registry in the image name, it sends the request unauthenticated and the registry replies that basic auth credentials are missing.

So the question is always: *which host does the image name point to, and is this user logged in to exactly that host?*

```bash
cat ~/.docker/config.json
```

Look at the keys under `"auths"` and `"credHelpers"`.

## Cause 1: not logged in to ECR, or the token expired

ECR passwords from `get-login-password` are valid for 12 hours. A login done yesterday no longer works.

### Fix 1

```bash
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
```

You should see `Login Succeeded`. The old `aws ecr get-login` command was removed in AWS CLI v2; use `get-login-password`.

## Cause 2: region or account mismatch

The registry host contains the account ID and region. Logging in to `...dkr.ecr.eu-west-1...` doesn't help when pushing to `...dkr.ecr.us-east-1...`. Check:

```bash
aws sts get-caller-identity          # which account your CLI credentials belong to
aws configure get region
```

Make `--region` and the hostname in `docker login` match the image tag exactly. The repository must also exist: create it with `aws ecr create-repository --repository-name myapp --region us-east-1`.

## Cause 3: different user, different config

Credentials are stored per user. If you ran `docker login` as yourself but push with `sudo docker push`, root's `/root/.docker/config.json` has no credentials (and vice versa).

### Fix 3

Use the same user for both:

```bash
aws ecr get-login-password --region us-east-1 | sudo docker login --username AWS --password-stdin <registry>
sudo docker push <registry>/myapp:latest
```

Or add your user to the `docker` group so you don't need sudo. In CI (Jenkins, GitLab runners, GitHub Actions), make sure the login step runs in the same job and as the same user as the push, and that `DOCKER_CONFIG` isn't pointing somewhere else.

## Fix: use the ECR credential helper (no manual logins)

Install `amazon-ecr-credential-helper` (package `amazon-ecr-credential-helper` on Debian/Ubuntu, or `docker-credential-ecr-login` via Homebrew), then in `~/.docker/config.json`:

```json
{
  "credHelpers": {
    "123456789012.dkr.ecr.us-east-1.amazonaws.com": "ecr-login"
  }
}
```

Docker then fetches fresh tokens automatically using your normal AWS credentials (env vars, profile or instance role).

## Cause 4: other private registries

The same message appears with GitLab's registry, Harbor, Nexus and self-hosted registries when you haven't logged in to that host:

```bash
docker login registry.gitlab.com
docker login registry.example.com:5000
```

Include the port if the image name includes one; `registry.example.com` and `registry.example.com:5000` are different keys in config.json.

## Kubernetes

If pods show `no basic auth credentials` in `ErrImagePull` events, the node can't authenticate. Create a pull secret and reference it with `imagePullSecrets`, or on EKS give the node role permission to pull from ECR.
