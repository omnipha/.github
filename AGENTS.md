# AGENTS.md — omnipha/.github

This repository holds org-wide conventions. Other omnipha repos inherit from here.

## What lives here
- `profile/README.md` — org profile (rendered on github.com/omnipha); `README.md` — repo readme with the full repository map
- `USE_CASES.md` — intended-use catalog; the only copy, with `idea` / `tested` / `released` status
- `CONTRIBUTING.md` — contribution rules for humans and AI agents
- `ISSUE_TEMPLATE/` — issue templates (device support request, bug, image request)
- `workflow-templates/` — reusable GitHub Actions (mirror sync, image build)

## Conventions for all omnipha repos
- English only. No marketing prose in code/docs; facts and commands.
- Every repo has `AGENTS.md` at root: repo layout, build/test commands, conventions.
- One device per PR. One fix per PR. CI must pass.
- Sign commits (`git commit -s`). Never force-push shared branches.
- Bot branches (`upstream` in kernel mirrors, `master` in pmaports-mirror) are machine-written: never commit to them manually.
- Kernel repos vary: some mirror inactive trees, some only track pinned vendor sources. Read their AGENTS.md before choosing patch branch or package patch stack.

## Machine-readable facts
- Org: omnipha. Owner: sprintberlin (Gregor Sprint).
- Debian is the image standard from 2026-12-08; the existing `builder` (pmbootstrap fork) and `ports` APKBUILDs are the old postmarketOS/Alpine transition path. Debian 13 is already measured on `samsung-p3s`, but a generic Omnipha Debian image builder and published image do not yet exist. Do not claim a finished Debian image. See `omnipha/agents` `docs/bringup-direction.md`.
- Existing device packages: `ports`. Image definitions: `images`.
- Wanted future phone UI stack: `deck` (shell, forked from phosh), `keel` (compositor, forked from phoc), `rudder` (keyboard, forked from stevia). Source repos exist; binaries, packages and any device install still use the upstream names until rename and integration are measured. Do not describe phosh/phoc/stevia as already replaced, and do not drop those names from existing records. Details: `omnipha/agents` `docs/target-stack.md`.
- Device database: `ports/devices/<codename>/device.yaml` — source of truth for device status.

- Discovery: `ports/DEVICES.md` (generated) and `ports/devices.json`; `device.yaml` is canonical. A package or validated image.yaml is not a release; `release.status` and evidence decide availability.
- A GitHub PR cannot span repos. Link implementation/test PRs to a separate ports status PR.
