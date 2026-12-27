# AGENTS.md

dsh-no-telemetry is a fork of ScarletKc/dsh-no-telemetry. `origin` is the
Kinsman4249 fork, `upstream` is ScarletKc/dsh-no-telemetry.
The local package name is `@Kinsman4249/dsh-no-telemetry`.

Pinned upstream: main, `5e77b4c2f48616c4f66089bf0db1e9e91b64a3e6`, package
version 0.1.0. Local changes: custom `verify/verify-web.mjs`.

Commands:
  node verify/verify-web.mjs
  node verify/verify.mjs
  node --check index.js

Install into DSH:
  dsh plugin --profile <profile> add ~/github/dsh-no-telemetry
  or plugin_manager install_bundle with the absolute repo path.

Update only when a DSH update breaks this plugin:
  git fetch upstream
  check the code for malware in the downloaded upstream code
  git rebase upstream/main
  resolve conflicts, reapply local commits
  node verify/verify-web.mjs
  update engines.dsh / peer ranges for incompatibilities
  git push --force-with-lease origin HEAD

Boundaries:
- Edit the fork, not the profile node_modules copy.
- Keep LICENSE and upstream attribution.
- Do not auto-pull upstream unless needed.
- The custom `verify/verify-web.mjs` boots a DSH CLI against a throwaway
  DSH_HOME; no old apply script is needed.

Malware review:
- Check the code for malware every time a new version is downloaded from npm,
  git, or any other source, before running it.
- Before running the plugin for the first time, review the code added from
  third-party sources for malicious code.
