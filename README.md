# CI/CD Tools and Practices Final Project Template

This repository contains the template to be used for the Final Project for the Coursera course **CI/CD Tools and Practices**.

## Usage

This repository is to be used as a template to create your own repository in your own GitHub account. No need to Fork it as it has been set up as a Template. This will avoid confusion when making Pull Requests in the future.

From the GitHub **Code** page, press the green **Use this template** button to create your own repository from this template.

Name your repo: `ci-cd-final-project`.

## Setup

After entering the lab environment you will need to run the `setup.sh` script in the `./bin` folder to install the prerequisite software.

```bash
bash bin/setup.sh
```

Then you must exit the shell and start a new one for the Python virtual environment to be activated.

```bash
exit
```

## Tasks

# CI/CD Tools and Practices Final Project Template

- **Project Name:** `ci-cd-final-project`
- **Repository:** `https://github.com/hammad-ibrahim/ci-cd-final-project.git`
- **Author:** Hammad Ibrahim

## Overview

`ci-cd-final-project` demonstrates an end-to-end Continuous Integration and Continuous Delivery (CI/CD) workflow for a Python application using **GitHub Actions**, **Tekton**, and **OpenShift Pipelines**. Code pushed to the `main` branch is automatically linted with `flake8` and unit-tested with `nose` in GitHub Actions, while OpenShift Pipelines executes workspace cleanup, source checkout, linting, unit testing, container image building via `buildah`, and cluster deployment via `oc`.

## Repository Structure

```text
ci-cd-final-project/
├── .github/
│   └── workflows/
│       └── workflow.yml
├── .tekton/
│   ├── tasks.yml
│   └── pipeline.yml
├── app/
│   ├── __init__.py
│   └── app.py
├── tests/
│   └── test_app.py
├── Dockerfile
├── requirements.txt
└── Readme.md
```

## Continuous Integration (GitHub Actions)

The GitHub Actions workflow is defined in `.github/workflows/workflow.yml` and triggers on `push` and `pull_request` events targeting `main` or `master`.

### Key Pipeline Steps

- **Checkout & Python Setup:** Checks out the repository and configures Python `3.11` (`actions/checkout@v4` and `actions/setup-python@v5`).
- **Dependency & Python 3.11 Compatibility Setup:** Installs project dependencies along with `flake8`, `nose`, and `coverage`, and writes a `sitecustomize.py` shim in `purelib` so legacy `nose` imports resolve `collections.abc` attributes (`collections.Callable`) cleanly on Python 3.11+.
- **Lint with flake8:** Runs syntax/logical error checks and complexity/line-length checks on `service`:
  ```bash
  flake8 service --count --select=E9,F63,F7,F82 --show-source --statistics
  flake8 service --count --max-complexity=10 --max-line-length=127 --statistics
  ```
- **Run unit tests with nose:** Executes test coverage and spec output:
  ```bash
  nosetests -v --with-spec --spec-color --with-coverage --cover-package=app
  ```

## Continuous Delivery (Tekton & OpenShift Pipelines)

### Tekton Tasks (`.tekton/tasks.yml`)

- **`cleanup`:** Uses `alpine:3` with `WORKSPACE_SOURCE_PATH` bound to `$(workspaces.source.path)` and a `remove` step (`runAsNonRoot: false`, `runAsUser: 0`) to safely clear existing files, hidden entries (`.[!.]*`), and double-dot entries (`..?*`) from the workspace before a fresh run.
- **`nose`:** Uses `python:3.9-slim` with `workingDir: $(workspaces.source.path)`, an `args` parameter (default `"-v"`), and a `nosetests` step that upgrades `pip` and `wheel`, installs `requirements.txt`, and runs `nosetests $(params.args)`.

### OpenShift Pipeline & PVC Setup

1. Apply Tekton tasks:
   ```bash
   kubectl apply -f .tekton/tasks.yml
   ```
2. Create the `1Gi` PersistentVolumeClaim (`oc-lab-pvc`) using storage class `skills-network-learner`:
   ```bash
   cat <<'EOF' | kubectl apply -f -
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: oc-lab-pvc
   spec:
     storageClassName: skills-network-learner
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi
   EOF
   ```
3. Configure and run the OpenShift Pipeline with workspace `output` mapped to `oc-lab-pvc` in the following task order:
   1. `cleanup`
   2. `git-clone`
   3. `flake8-lint`
   4. `nose-tests`
   5. `buildah`
   6. `deploy` using:
      ```bash
      oc create deployment $(params.app-name) --image=$(params.build-image) --dry-run=client -o yaml | oc apply -f -
      ```

## Submission Deliverables & Verification Artifacts

- **GitHub URLs:**
  - `Readme.md`: `https://github.com/hammad-ibrahim/ci-cd-final-project/blob/main/Readme.md`
  - `.github/workflows/workflow.yml`: `https://github.com/hammad-ibrahim/ci-cd-final-project/blob/main/.github/workflows/workflow.yml`
  - `.tekton/tasks.yml`: `https://github.com/hammad-ibrahim/ci-cd-final-project/blob/main/.tekton/tasks.yml`
  - Repository URL: `https://github.com/hammad-ibrahim/ci-cd-final-project.git`
- **Screenshots & Logs:**
  - `oc-pipelines-console-pvc-details.png` — OpenShift PVC details for `oc-lab-pvc` (`skills-network-learner`, `1Gi`).
  - `cicd-github-validate.png` (and terminal run output) — Successful GitHub Actions workflow run with all steps passing.
  - `oc-pipelines-oc-final.png` — OpenShift Pipeline definition showing all steps in order.
  - `oc-pipelines-oc-green.png` — Successful OpenShift Pipeline run with all tasks green.
  - `oc-pipelines-app-logs` / `oc-pipelines-app-logs.png` — Running application logs from OpenShift (`SERVICERUNNING`).


## License

Licensed under the Apache License. See [LICENSE](/LICENSE)

## Author

Skills Network

## <h3 align="center"> © IBM Corporation 2023. All rights reserved. <h3/>
