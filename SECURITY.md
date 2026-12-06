# Security policy

## Supported versions

This project is pre-1.0. **Only the `main` branch is supported.** Older commits and unreleased branches do not receive security fixes.

## Reporting a vulnerability

Please report suspected vulnerabilities to **Hello@Braddcorp.com**. Do not open a public issue for an unpatched vulnerability. Include steps to reproduce and the affected version, and never include real secrets in a report. We aim to acknowledge reports within 7 days (best effort).

## Threat model (summary)

USB Drive Test **erases and rewrites** the volume you point it at so it can verify claimed capacity. A wrong path can destroy data on the wrong disk.

## What this project does

- Lists external USB volumes and asks for confirmation (unless you pass `--yes` with an explicit `--mount`).
- Writes verifiable patterns, reads them back, and reports pass/fail. It has no network client and stores no secrets.

## What it does NOT do

- It is not a forensic imager and does not preserve existing data on the target volume.
- `--quick` is only a smoke test; it will not catch every counterfeit capacity.

## Operator hygiene and hardening

- Double-check the mount path before running. Prefer `--mount /Volumes/Name` after you have visually confirmed the volume.
- Do not run this as root against raw disks unless you understand `diskutil` device names.
- Never commit a log or screenshot that includes serial numbers or other people’s files from a drive you tested.
- Run a secret scanner (gitleaks or trufflehog) over your fork before publishing it.
