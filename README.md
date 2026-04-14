# Lindström AI Documentation Hub

Welcome to the documentation gateway for the Lindström AI documentation repository. This file helps new developers and team members quickly understand what each project is, where the important docs live, and how to get started fast.

## Important access information

This `docs/` repository is a separate documentation repository. The `infra` and `WebApp` projects are maintained in their own private GitHub repositories.

> The `infra` and `WebApp` repositories are private. You must obtain permission from the Lindström AI GitHub organization owner before you can access them.

## What is in this repository?

This repository is a documentation hub and references two separate project repositories:

- `infra/` — Azure infrastructure-as-code for the Lindström AI platform, managed with Terraform and GitHub Actions.
- `WebApp/` — The Lindström AI Pilot Hub web application, built with FastAPI, MongoDB, and Azure AI services.

> This `docs/README.md` is a navigation page. It does not repeat the project content; it points you to the right guides.

---

## Quick Start

If you are new here, start with these two documents:

- `README.md` at the repository root — general overview of this documentation repository.
- `docs/README.md` — this navigation guide for finding the right project docs.

Then choose the project area you need to work on and request access to the corresponding private repository:

1. For infrastructure work: request access to the `infra` repository and read its `README.md`
2. For application development: request access to the `WebApp` repository and read its `README.md`

---

## Infra documentation (`infra/`)

### What this area covers

The `infra/` folder contains the Azure Terraform code and automation for the development environment. It also includes bootstrap scripts and GitHub workflow definitions.

### Main infra docs

- `infra/README.md` — overview of the Terraform repo, structure, CI/CD patterns, workflow behavior, and local development notes.
- `infra/docs/ONBOARDING.md` — onboarding guide for new contributors, with details on GitHub Actions, firewall access, branch policy, and how to work with the repo safely.

### Use this when you want to know

- What infrastructure this repo manages
- How GitHub Actions runs Terraform plans and applies
- How firewall rules are handled for Azure Storage and Key Vault
- How to contribute safely with PRs
- Whether you need Terraform installed locally

---

## WebApp documentation (`WebApp/`)

### What this area covers

The `WebApp/` project is the main application for the Lindström AI Pilot Hub. It includes AI agent workflows, competitor monitoring, voice-of-customer analysis, and a developer portal.

### Main app docs

- `WebApp/README.md` — project overview, quick start, architecture summary, feature and deployment orientation, and where to find deeper docs.
- `WebApp/docs/QUICKSTART.md` — fastest setup path for getting the app running locally.
- `WebApp/docs/SETUP_AND_RUN.md` — detailed developer environment setup, configuration, and troubleshooting.
- `WebApp/docs/ARCHITECTURE.md` — system design, major components, and how the app is organized.
- `WebApp/docs/FEATURES.md` — feature-by-feature description of the application.
- `WebApp/docs/CONTRIBUTING.md` — developer workflow, coding standards, PR guidance, and testing expectations.
- `WebApp/docs/CI_CD.md` — how CI/CD works for the app.
- `WebApp/docs/FIRST_DEPLOY.md` — first deployment walkthrough.
- `WebApp/docs/DEPLOYMENT_CHECKLIST.md` — pre-merge and release checklist items.
- `WebApp/docs/DATABASE.md` — MongoDB schema, collections, and data model guidance.
- `WebApp/docs/INDEX.md` — list of app docs and direct links.

### Use this when you want to know

- How to run the app locally in minutes
- Which docs to read before contributing code
- How the app architecture is structured
- How deployment and pipeline flow works
- What database patterns the app uses

---

## Start here by role

### If you are a developer

- `WebApp/README.md`
- `WebApp/docs/SETUP_AND_RUN.md`
- `WebApp/docs/CONTRIBUTING.md`
- `WebApp/docs/ARCHITECTURE.md`
- `WebApp/docs/QUICKSTART.md`

### If you are a DevOps or infrastructure contributor

- `infra/README.md`
- `infra/docs/ONBOARDING.md`

### If you are preparing a release or merge

- `WebApp/docs/CI_CD.md`
- `WebApp/docs/FIRST_DEPLOY.md`
- `WebApp/docs/DEPLOYMENT_CHECKLIST.md`

---

## How to use this documentation page

- Use this file to find the right project area quickly.
- Do not edit documentation in this file unless you are adding new navigation or doc sections.
- If a document is missing, check the project README first, then the project docs folder.

## Where to go next

- `README.md` (repository root) — general workspace summary.
- `infra/README.md` — Azure infrastructure overview.
- `WebApp/README.md` — application overview and best starting point for developers.
- `WebApp/docs/INDEX.md` — direct links to all WebApp docs.

---

## Notes for newcomers

- This repository combines infrastructure and application code, so pay attention to the folder you are working in.
- The `infra/` docs explain how to contribute infrastructure changes safely.
- The `WebApp/` docs explain how to run, develop, test, and deploy the app.
- If you are unsure, start with the relevant `README.md` and then follow the linked docs in the project docs folder.

