---
error: "denied: requested access to the resource is denied"
error_full: |
  The push refers to repository [docker.io/library/myapp]
  5f70bf18a086: Preparing
  denied: requested access to the resource is denied
cat: docker
description: "The registry refused your `docker push`. Usually you're not logged in, or the image name doesn't include a namespace you're allowed to write to (e.g. `myapp` instead of `yourname/myapp`)."
tldr: "Log in (`docker login`), tag the image with your own namespace (`docker tag myapp yourname/myapp:1.0`) and push that name (`docker push yourname/myapp:1.0`). For GHCR/ECR/GitLab, log in to that registry host and include it in the tag; the token needs write/push permission."
keywords: docker push denied requested access to the resource is denied docker login tag namespace docker hub ghcr ecr write packages permission
related: [docker-unauthorized-authentication-required, docker-pull-access-denied-repository-does-not-exist, docker-error-getting-credentials]
---
## What it means

`docker push` sends the image to the registry encoded in its name. The registry checked your credentials against that repository and said no. Look at the first line of the output: `The push refers to repository [docker.io/library/myapp]` tells you exactly where Docker tried to push.

`docker.io/library/...` is the namespace of **official images**; nobody except Docker can push there. That's what you get when the image name has no `user/` prefix.

## Cause 1: image not tagged with your namespace

```bash
docker build -t myapp .
docker push myapp                  # -> docker.io/library/myapp: denied
```

Tag it with your Docker Hub username (or organization) and push that:

```bash
docker tag myapp yourname/myapp:1.0
docker push yourname/myapp:1.0
```

Or build with the right name from the start: `docker build -t yourname/myapp:1.0 .`

The namespace must match your username **exactly** (it's case-sensitive and image names must be lowercase), or an organization where you have write access.

## Cause 2: not logged in, or logged in as someone else

```bash
docker login                       # Docker Hub
docker login -u yourname
```

Docker Hub prefers a personal access token instead of your password. If a credential helper stores a different account, `docker logout` and log in again. In CI, make sure the login step runs before the push and in the same job.

## Cause 3: pushing to GitHub Container Registry (ghcr.io)

The tag must include the registry host and owner, and the token needs the `write:packages` scope:

```bash
echo "$CR_PAT" | docker login ghcr.io -u USERNAME --password-stdin
docker tag myapp ghcr.io/username/myapp:1.0
docker push ghcr.io/username/myapp:1.0
```

In GitHub Actions with `GITHUB_TOKEN`, the workflow needs `permissions: packages: write`.

## Cause 4: pushing to AWS ECR

Log in with a fresh token (valid 12 hours) and make sure the repository exists, because ECR does not create it on push:

```bash
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
aws ecr create-repository --repository-name myapp --region us-east-1
docker tag myapp 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
```

The IAM identity also needs push permissions (e.g. `ecr:PutImage`, `ecr:InitiateLayerUpload`) on that repository.

## Cause 5: private registry or GitLab

Use the full host in both the login and the tag (`registry.gitlab.com/group/project/myapp:1.0`). A deploy token or access token with only read scope can pull but not push.

## Check what you're logged in to

```bash
cat ~/.docker/config.json     # lists registries under "auths" (secrets may be in a credential store)
docker image ls | grep myapp  # confirm the exact repository name you're pushing
```
