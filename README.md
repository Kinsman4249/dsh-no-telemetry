# No Telemetry

No Telemetry is a [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) bundle that turns off every telemetry and session-log upload path I could find in DSH. It also strips the identity headers DSH adds to DeepSeek API requests. It ships with a verify script that captures packets in a sandbox, so you can check the result yourself instead of taking my word for it.

Personally tested on DeepSeek Harness **0.3.0-rc.5** (macOS desktop and Linux web), **0.4.0-rc.1**, and **0.4.0-rc.2** (macOS desktop). Not affiliated with DeepSeek.

Upstream source: [ScarletKc/dsh-no-telemetry](https://github.com/ScarletKc/dsh-no-telemetry).

Package name: `@Kinsman4249/dsh-no-telemetry` (upstream package `dsh-no-telemetry`).

## Changes in this fork

- Package renamed to `@Kinsman4249/dsh-no-telemetry`; bundle row, host export name, metadata, and README install links updated.
- README rewritten English-only in direct practical voice; README.zh.md removed.
- Existing icon.svg wired through package.json icon metadata.
- Local change: `verify/verify-web.mjs` boots a DSH CLI instead of the Electron Desktop binary.
- Release history and tags are in [CHANGELOG.md](CHANGELOG.md).

## Pinning for cybersecurity

This repo pins upstream fork [ScarletKc/dsh-no-telemetry](https://github.com/ScarletKc/dsh-no-telemetry) at commit `5e77b4c` (upstream package version `0.1.0`) for cybersecurity reasons. The automated tooling chain checks downloaded upstream code to prevent upstream attacks, and the local repo keeps the reviewed upstream version fixed. Local fork changes on top of the pinned upstream are listed under Changes in this fork.

## DSH compatibility

Tested DeepSeek Harness versions and the release/branch to use for each:

| DSH version | Release/branch to use | Verification notes |
|---|---|---|
| `0.4.0-rc.2` | `main`, release `v0.3.7` (package `0.3.7`) | macOS desktop 2026-12-29: `verify-web.mjs` passed all six checks; live profile seven telemetry rows disabled and fetch guard active; row active |
| `0.4.0-rc.1` | `main`, release `v0.3.5` (package `0.1.0`) | macOS desktop: `verify-web.mjs` passed all six checks; live profile rows disabled and fetch guard active |
| `0.3.0-rc.5` | `main`, release `v0.3.5` (package `0.1.0`) | macOS desktop: triple packet-capture verification passed all six checks; Linux web: `verify-web.mjs` passed all six checks |

## What stock DSH sends

All of these are on by default. I confirmed each one by reading the source shipped in `app.asar` and capturing traffic.

| Path | What leaves your machine | In-app switch |
|---|---|---|
| `dsh_session_log` field on official DeepSeek API requests | The full session log: your messages, model replies, system prompt, tool calls and results (file contents, command output), and the absolute working-directory path | A toggle exists, but switching it **off only pauses uploads**. Everything written while it is off is backfilled once it is back on, and a forked session re-uploads its inherited history from event 0 |
| The same field, in mixed sessions | Earlier turns run on third-party models (Claude, GPT, ...) in the same session | none |
| The same field, with a custom base URL | Sent to whatever base URL the DeepSeek adapter uses, relays included | none |
| `dsh_plugin_packages` field | Every installed plugin with its version, third-party plugins included | none |
| `x-deepseek-harness-user-id` / `-session-id` headers | A persistent anonymous id (`~/.dsh/.anonymous-user-id`) and the session id, on every DeepSeek request | none |
| Feedback -> OTLP (`dsh-otel-collector.deepseeksvc.com`) | The whole session, whatever model provider it used, plus `user.id` | `DSH_TELEMETRY_DISABLED` env var only |
| Desktop product analytics (same collector) | Usage events, model names (third-party ones too), CPU, memory, OS build, account `user_id` and `device_id` | none (the source says "no user settings surface") |

## What this bundle does

`cordis.patch.yml` is a bundle layer applied after the shipped bundles. It disables these rows:

| Row | Effect |
|---|---|
| `deepseek-llm-api-extensions` | Removes the registry that adds extra top-level fields to DeepSeek requests. With it gone, the adapter sends no `dsh_*` fields at all |
| `session-log-deepseek`, `plugin-package-inventory-deepseek` | The two field producers, disabled by name as well |
| `session-telemetry-otel` | Feedback session upload |
| `product-analytics`, `desktop-product-telemetry` | Desktop analytics |
| `otel` | The shared OTLP service; its only consumers are the two telemetry rows above |

It also inserts a small fetch guard (`index.js`) into the Host process as a second line of defense. It:

- removes every `x-deepseek-harness-*` request header (these are hard-coded, with no config switch);
- removes every top-level `dsh_*` field from JSON request bodies, which covers fields a future release might add;
- rejects `fetch` requests to `*.deepseeksvc.com`.

Requests that carry none of these pass through unchanged. Your messages, API key and model choice reach the model as usual.

The settings page only edits a row's `config`, never its `disabled` flag, so no in-app toggle can switch these rows back on.

## Verified result

Personal testing with `verify/verify-web.mjs` passed all six checks on DSH 0.3.0-rc.5 (macOS desktop and Linux web) and DSH 0.4.0-rc.1/0.4.0-rc.2 (macOS desktop). On 0.3.0-rc.5 macOS, three packet-capture runs passed all six checks; stock DSH reproduced plugin inventory, identity headers, and feedback OTLP. On 0.4.0-rc.1 and 0.4.0-rc.2, the live profile showed all seven telemetry rows disabled and the fetch guard active.

## Install

### Direct from GitHub (no clone needed)

1. In DeepSeek Harness open **Plugins** -> **Add plugin**, paste `https://github.com/Kinsman4249/dsh-no-telemetry.git` and install.
2. Fully quit and restart DeepSeek Harness.
3. Optional but recommended: also leave **Settings -> General -> Upload Session Log** off. If you ever remove this bundle, the shipped uploader comes back, and with the toggle on it would backfill your old sessions.

CLI (headless or custom profiles): `dsh plugin --profile <profile> add git+https://github.com/Kinsman4249/dsh-no-telemetry.git` or `github:Kinsman4249/dsh-no-telemetry`.

### From a local clone

```bash
git clone https://github.com/Kinsman4249/dsh-no-telemetry.git <path-to-repo>
dsh plugin --profile <profile> add <path-to-repo>
```

## Verify it yourself

```sh
node verify/verify-web.mjs
```

The fork verifier boots the DSH CLI with a throwaway `DSH_HOME`, points the DeepSeek API and every telemetry endpoint at a local recorder, and runs the same scenarios before and after installing this bundle into that temporary profile. **Nothing goes to the internet, and your real `~/.dsh` is never touched.** Set `DSH_KEEP_TEMP=1` to keep captured requests. Override `DSH_BIN`, `DSH_PROFILE`, or `DSH_NO_TELEMETRY_DIR` when your install paths differ.

Re-run it after every DSH update. A renamed or newly added row isn't covered until this bundle is updated. If verify fails, open an issue and attach `captured.json`.

## Not covered

- Desktop auto-update checks (`download.deepseek.com`) run in the Electron main process, which plugins can't reach.
- Signing in with a DeepSeek account sends a device id, device model and OS version as part of sign-in. Use an API key instead to avoid it.
- Anything a server sees anyway: your IP address, your API key, the `User-Agent`, and of course the conversation you send to the model.
- Data that was already uploaded. You can ask for deletion at `harness-privacy@deepseek.com` (GDPR Art. 15/17 for EU users).

## Uninstall

Remove it in **Plugins**, then restart. This restores the shipped behavior, **including any pending session-log backlog** (see Install step 3).

## License

MIT

## Local fork

This repo is the Kinsman4249 fork of `ScarletKc/dsh-no-telemetry`. `origin` is the fork and `upstream` is the base repo. The fork is pinned at upstream commit `5e77b4c`, upstream package version 0.1.0.

Local change: `verify/verify-web.mjs` is the custom verifier that boots a DSH CLI instead of the Electron Desktop binary. Run it after installing the plugin in the live profile:

```bash
cd <path-to-repo>
node verify/verify-web.mjs
```

No old apply script is needed; the custom verifier is committed here.

Install the fork as a local DSH bundle:

```bash
git clone https://github.com/Kinsman4249/dsh-no-telemetry.git <path-to-repo>
dsh plugin --profile <profile> add <path-to-repo>
```

Refresh only when a DSH update causes an incompatibility; see `AGENTS.md`.
