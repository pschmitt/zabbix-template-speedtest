# Agent guidance

This repository provides a Zabbix speed-test template and agent-side scripts.

## Development

- Keep the XML template, scripts, packaging files, and installation guidance in `README.md` aligned.
- Validate XML with `xmllint --noout zabbix-template` and check changed shell scripts with `bash -n` and `shellcheck` when available.
- Use synthetic command output; do not run a speed test or contact a live Zabbix server during validation.
- Load the `shell` skill before changing shell code.

## CI

- Before changing GitHub Actions, inspect the current guidance in `pschmitt/ci-workflows`. Use `@main` in every `uses:` reference to a shared workflow or action.
