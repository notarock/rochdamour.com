---
title: 'The homelab behind this site'
weight: 10
date: 2026-10-21
params:
  preview_image: 'homelab.jpeg'
summary: 'A rack at home, NixOS hosts, and a k3s cluster running this website. How the code becomes a container and reaches the cluster through GitOps.'
tags:
  - NixOS
  - k3s
  - GitOps
  - Self-hosting
---

This website runs on a rack in my home. The lab hosts my personal projects and
gives me a place to work with the infrastructure behind them, from the operating
system to deployment.

{{< center-image src="homelab.jpeg" alt="Roch's home server rack, with networking equipment, servers, storage, and a UPS" caption="The rack that hosts this site and my other projects." class="image-large" >}}

## From source to the rack

The hosts run **NixOS**, managed with **Colmena**. **k3s** provides the Kubernetes
layer, and **Argo CD** applies the workloads described in a separate GitOps
repository.

This website follows that same path:

{{< emphasis >}}
<figure class="homelab-flow">
  <figcaption>Build and deployment flow</figcaption>
  <ol role="list">
    <li><strong>Build</strong><span>Hugo and Nix</span></li>
    <li><strong>Release</strong><span>GitHub Actions and Docker</span></li>
    <li><strong>Deploy</strong><span>GitOps and Argo CD</span></li>
    <li><strong>Serve</strong><span>k3s on NixOS</span></li>
  </ol>
</figure>
{{< /emphasis >}}

For an incoming request, **Traefik** routes traffic to the site's Kubernetes
Service. The Service sends it to **NGINX**, which serves the generated HTML,
stylesheets, and images.

## Build once, serve static files

Hugo turns the Markdown content and templates into a static site. The Nix flake
defines the build, including a formatting step for the generated files. Its lock
file records the Nix inputs.

The Dockerfile uses two stages: Nix builds the website in the first stage, then
the final NGINX image receives only the resulting site files. The web container
doesn't need Hugo, Nix, or an application database to serve a page.

For local changes, `nix develop` starts Hugo's development server. `nix build`
produces the website output used by the container build.

## Releases through Git

The website's GitHub Actions workflow is configured to run on tags. It calls
reusable workflows from [Tuyauterie](/projects/tuyauterie/) to publish the image
and update the image version in the deployment configuration.

That keeps the website build and the cluster's desired state separate. Argo CD
reconciles the Kubernetes manifests, while the host configuration stays in the
NixOS repository.

## What the setup makes explicit

- **A small runtime:** the website is static files behind NGINX; build tools
  stay in the builder stage.
- **Separate layers of change:** content, container releases, Kubernetes
  workloads, and NixOS host configuration have distinct jobs.
- **Deployment is more than a successful build:** an image, a Git update, and
  a reachable website are different things to check.
- **Home has shared dependencies:** replicas still depend on the power and
  internet connection serving the rack.

## Source

The [website repository](https://github.com/notarock/rochdamour.com) contains the
[Nix build](https://github.com/notarock/rochdamour.com/blob/main/flake.nix),
[Dockerfile](https://github.com/notarock/rochdamour.com/blob/main/Dockerfile), and
[release workflow](https://github.com/notarock/rochdamour.com/blob/main/.github/workflows/docker-image.yml).
