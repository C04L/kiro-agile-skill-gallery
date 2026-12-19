---
name: qa-tai-hien-loi
description: "Write a reproducible bug report from a description, screenshot or log: steps, expected and actual result, evidence, frequency, severity with justification, missing information. Use when the user wants a bug report, defect ticket or reproduction steps. Vietnamese: viết báo cáo lỗi, bug report, các bước tái hiện, mô tả lỗi."
metadata:
  model: haiku
  version: "0.2"
---

# Write a bug report

## Input
A description, screenshot or log with real data removed. If it contains real customer data, stop and ask for a cleaned version.

## Output
- **Title**: what is wrong, where, under which condition (one line).
- **Environment**: system, environment (dev/test/UAT), version or build, browser or client.
- **Preconditions**: data and state needed (fake data only).
- **Steps to reproduce**: numbered, one action per step, exact inputs.
- **Expected result**, with the requirement or rule it comes from if known.
- **Actual result**: exact message, error code, wrong value.
- **Evidence**: logs (masked), screenshots, request id or correlation id.
- **Frequency**: always / intermittent (how often) / once.
- **Severity**, with justification: Critical (wrong money, data loss, security, system down), High (main flow blocked, no workaround), Medium (workaround exists), Low (cosmetic).
- **Workaround**, if any.
- **Missing information** to ask for.

If a repo is open, suggest which module may cause the bug and label it as a suggestion. Do not change code.
