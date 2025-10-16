---
title: Sigma filename conventions
---

# Sigma filename conventions

This document summarizes commonly used filename conventions for Sigma detection rules. It turns the official Sigma guidance into a concise, easy-to-read reference you can follow when naming rule files.

## Core rules

- Filenames must be lowercase.
- Use only letters a–z, digits 0–9, and underscore `_`. No spaces or special characters.
- Use the `.yml` extension.
- Filename length: between 10 and 70 characters (soft guideline).
- Use underscore `_` in place of spaces.

## Organization / prefix pattern

To make rules easier to find and organize, many Sigma repos adopt a filename prefix pattern. These are soft conventions (not enforced by Sigma itself) but they're widely used:

Pattern:

```
<platform>_<service>_<short-description>.yml
```

Fields:

- `<platform>` — Platform or environment, e.g. `win` (Windows), `lnx` (Linux), `aws`, `azure`, `gcp`, `m365`, etc.
- `<service>` — The logging service or subdomain, e.g. `sysmon`, `security`, `process_creation`, `auditd`, `cloudtrail`, etc.
- `<short-description>` — A concise, underscore-separated description of what the rule detects (for example: `process_spawn_unusual`, `exe_from_temp_folder`). Keep it descriptive but short.

## Examples

- `win_sysmon_process_spawn_unusual.yml`
- `lnx_auditd_change_file_attributes.yml`
- `aws_cloudtrail_unusual_api_calls.yml`

In many Sigma repositories you will see rules grouped with prefixes such as `win_<service>_...` or `lnx_<service>_...` to make browsing and filtering easier.


## Quick checklist

When creating a new Sigma rule file, verify:

1. Filename is all lowercase.
2. Only characters used are a–z, 0–9, and `_`.
3. Extension is `.yml`.
4. Filename follows the `<platform>_<service>_<short-description>` pattern where appropriate.
5. Name length is reasonably within the guideline (10–70 chars).

## Notes

- The prefix pattern is a strong convention in the community but not a strict requirement of Sigma. Use it when it helps maintainers and analysts find rules quickly.
- If your organization has an internal convention (for example, additional tags like `tactic_` or `severity_`), document and follow that alongside these guidelines.
- If the rule is for a generic behavior not tied to a specific service, you can omit the <service> part or choose a general term (e.g. win_suspicious_dll_load.yml).
- Maintain consistency in abbreviation style (e.g. proc vs process, conn vs connection) across your ruleset.
---






