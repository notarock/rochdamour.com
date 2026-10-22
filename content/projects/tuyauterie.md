---
title: 'Tuyauterie'
date: 2025-10-29
draft: false
weight: 20
featured: true
summary: 'Shared build and release automation for my projects, so the same fixes don’t need repeating in every repository.'
params:
  repository: 'https://github.com/notarock/tuyauterie'
  image: '/projects/tuyauterie/water-pipe.jpg'
  preview_image: '/projects/tuyauterie/graph.png'
tags:
  - DevOps
  - CI/CD
  - GitHub Actions
---

I kept copying the same instructions for building and deploying my projects
into each repository. When I improved one copy, the others fell behind, and I
had to make the same changes in several places. *Ugh*

*Tuyauterie* (French for "plumbing") keeps those shared instructions in one
place. Each project supplies its own settings; GitHub Actions runs the
appropriate build, release, and deployment steps.

{{< center-image src="/projects/tuyauterie/graph.png" alt="Workflow execution graph showing job dependencies" caption="A recorded run in GitHub Actions. Build jobs branch out before the workflow continues to update deployment configuration." wide=true >}}

[Open the full-size workflow graph](/projects/tuyauterie/graph.png).

## Project overview

Problem
: Copies of the same CI/CD workflows drifted between my repositories and needed the same fixes in several places.

My role
: I built and maintain the reusable GitHub Actions workflows for my personal projects.

Status
: In use across my repositories, with the reusable workflows published on GitHub.

Key decision
: Read each repository's configuration through one reusable entrypoint, keeping shared build and deployment logic in one place.

Result
: Projects can select language builds, Docker publishing, and GitOps updates without copying the full pipeline. Improvements to a shared workflow can be reused by its callers.

## How It Works

A single reusable GitHub Actions workflow reads a `.tuyauterie.yaml` file from
each repository that uses it. This configuration file defines the build type,
release strategy, and deployment settings. Here's an example:

```yaml
version: 1

build:
  type: golang  # python, nix, or docker
  dockerfile: Dockerfile
  upload_artifacts: true

release:
  rolling: false  # publish on every commit to main
  on-tag: true    # publish when a tag is created

deploy:
  gitops:
    enable: true
    repository: "notarock/kubernetes-manifests"
    manifest: "k8s/deployment.yaml"
```

To use Tuyauterie in a project, you reference the main workflow and it reads
your configuration file to orchestrate the appropriate build, release, and
deployment steps:

```yaml
jobs:
  tuyauterie:
    uses: notarock/tuyauterie/.github/workflows/tuyauterie.yml@main
    with:
      tuyauterie-path: '.tuyauterie.yaml'
    secrets:
      GITOPS_REPOSITORY_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

The workflow provides clear feedback through GitHub Actions job summaries,
showing exactly what was built, tested, and deployed:

{{< center-image src="/projects/tuyauterie/job-summary.png" alt="Job summary showing build and deployment details" caption="GitHub Actions job summaries show the build and deployment results." >}}

This approach keeps my CI/CD logic DRY (Don't Repeat Yourself) and makes it much
easier to maintain and improve my workflows over time. When I optimize a
workflow in Tuyauterie, all my projects benefit from the improvement
automatically.
