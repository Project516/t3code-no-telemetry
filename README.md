# t3code-no-telemetry

[T3 Code](https://github.com/pingdotgg/t3code) sends product analytics by default, and its Settings page has no switch to turn them off in the current stable release. This repo turns them off with T3 Code's own configuration: a managed policy file, environment variables and a hosts file block. You keep the official builds and updates. Nothing is forked or patched.

The findings below were checked against the source at tag [`v0.1.17`](https://github.com/pingdotgg/t3code/tree/v0.1.17), released 2026-12-19. See [Changes since v0.1.12](#changes-since-v0112) for what is new, and [Coming after v0.1.17](#coming-after-v0117) for the telemetry setting in the nightly builds.

## Quick start (Linux)

```sh
git clone https://github.com/Project516/t3code-no-telemetry
cd t3code-no-telemetry
./t3-no-telemetry
```

The script asks for `sudo` to write to `/etc`. Restart T3 Code afterwards, because the server reads its configuration only at startup:

- Background service: `systemctl --user restart t3code`
- Desktop app: quit it and open it again.

Then check that the server loaded the policy:

```sh
t3 policy show
```

The last line should say that the running server loaded the policy.

The script is safe to run more than once, and a rerun updates the shell lines an older version added. To undo everything it added, run `./t3-no-telemetry --uninstall` and restart T3 Code.

## What the script changes

| Change | Where | What it stops |
| --- | --- | --- |
| Managed policy with `"limits": { "telemetry": false }` | `/etc/t3code/policy.json` | Product analytics and relay traces from the server and the desktop app. Environment variables cannot turn them back on. |
| `T3CODE_TELEMETRY_ENABLED=false`, `T3CODE_OTEL_SDK_DISABLED=true` and `DO_NOT_TRACK=1` | systemd drop-in for `t3code.service`, if the service exists | The same, as a second layer. |
| The same three variables | `~/.bashrc` and `~/.zshrc`, if they exist | The same, for the desktop app and for `t3` started from a terminal. The desktop app imports only `T3CODE_TELEMETRY_ENABLED` and `DO_NOT_TRACK` from your login shell ([DesktopShellEnvironment.ts#L128-L129](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/desktop/src/shell/DesktopShellEnvironment.ts#L128-L129)), and either one stops relay traces too. |
| `0.0.0.0` and `::` entries for `ingest.t3.codes` and `us-east-1.aws.edge.axiom.co` | `/etc/hosts`, and the cloud-init hosts template when cloud-init manages `/etc/hosts` | Relay traces from a browser on this machine when it uses the hosted web app, or any T3 Code older than v0.1.12. No setting reaches those. |

Raspberry Pi OS and many cloud images let cloud-init rewrite `/etc/hosts` from a template at every boot ([cc_update_etc_hosts.py#L17-L23](https://github.com/canonical/cloud-init/blob/25.2/cloudinit/config/cc_update_etc_hosts.py#L17-L23)). When the header of `/etc/hosts` names that template, the script adds the same lines to it, so the block survives a reboot.

If `/etc/t3code/policy.json` already exists and does not turn telemetry off, the script stops and asks you to add `"telemetry": false` under `"limits"` yourself. It does not overwrite a policy it did not write.

The policy sets the organization name to `t3code-no-telemetry`. Settings shows "t3code-no-telemetry turned off product usage data". The policy locks no other settings.

## What T3 Code sends

### Product analytics

Analytics are on by default, and Settings still has no switch for them. The server buffers events and sends a batch every 10 seconds to `https://ingest.t3.codes/batch/` ([AnalyticsService.ts#L46](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/AnalyticsService.ts#L46), [#L70-L76](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/AnalyticsService.ts#L70-L76)). Upstream says it no longer forwards events to PostHog and keeps them in its own system ([#43099](https://github.com/pingdotgg/t3code/pull/43099)). The privacy policy in the same release still lists PostHog as a recipient of usage data ([privacy-policy.astro#L292-L293](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/marketing/src/pages/privacy-policy.astro#L292-L293)).

Analytics stay off when any of these is true ([#L155-L178](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/AnalyticsService.ts#L155-L178)):

- A managed policy sets `telemetry: false`.
- `T3CODE_TELEMETRY_ENABLED=false` is set.
- `DO_NOT_TRACK=1` is set.
- The server runs on a CI runner (`CI`, `GITHUB_ACTIONS` and similar), unless `T3CODE_TELEMETRY_ENABLED=true`. A WSL backend started by the Windows desktop app on CI does not get the CI variables, so set an opt-out there yourself.

Events include server heartbeats, thread and turn starts, completed provider requests, MCP tool calls, delegated tasks and feature use (for example fork, archive, pin and rollback). Each event carries the T3 Code version and release channel. All events except anonymous ones (agent feedback) also carry the OS, CPU architecture, WSL distro family (such as `Ubuntu`, or `other`) and server mode ([#L237-L273](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/AnalyticsService.ts#L237-L273)). The [upstream telemetry doc](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/telemetry.md) lists the provider, model, reasoning effort, permission mode, results, durations and token counts. A model that is not in a provider's public catalog is reported as `custom:<provider>`, not by name ([ProviderDimensions.ts#L62-L74](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/ProviderDimensions.ts#L62-L74)).

### Identifiers

- Every event except anonymous ones carries a hash of a random install ID kept in `~/.t3/userdata/anonymous-id` ([Identify.ts#L140](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/Identify.ts#L140)).
- An `install.owner_observed` event reports a hash of your T3 Connect account ID when the server is linked to one ([#L151-L164](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/Identify.ts#L151-L164)). Connecting clients add a device ID.

The hashes are plain SHA-256 with no salt ([telemetryId.ts#L8-L9](https://github.com/pingdotgg/t3code/blob/v0.1.17/packages/shared/src/telemetryId.ts#L8-L9)). T3 can match the Connect account hash to the account, since it has the raw ID.

### Agent feedback

Agents can report problems with T3 Code to the T3 team. This is off by default under **Settings > Labs > Agent feedback**. **When I ask** shows you each report before it is sent. **Automatic** also sends reports without asking. Those carry the problem kind, tool or command name, error code, provider and model, but not the agent's text. Reports are sent as analytics events ([FeedbackStore.ts#L225-L246](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/feedback/FeedbackStore.ts#L225-L246)), so the policy and variables above stop them too. With telemetry off, reports stay on the machine.

### Relay traces

T3 Code sends OpenTelemetry traces for T3 Connect connections to Axiom. The release server and web builds include the Axiom endpoint, and the web build also includes an ingest token.

- **Server.** It stops when a policy sets `telemetry: false`, or when `T3CODE_TELEMETRY_ENABLED=false`, `DO_NOT_TRACK=1` or `T3CODE_OTEL_SDK_DISABLED=true` is set ([relayTracing.ts#L21-L27](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/cloud/relayTracing.ts#L21-L27)).
- **Desktop app window.** It asks the desktop app, which checks the same policy and variables.
- **Browser on a page your server serves.** It exports only when that server allows relay tracing ([publicConfig.ts#L83-L90](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/web/src/cloud/publicConfig.ts#L83-L90)), so the server's policy covers it.
- **Hosted web app** (`app.t3.codes`). It always exports when its build has the Axiom config. No setting reaches it. Block the host to stop it.
- **Mobile app.** Turn off **Send connection traces** in **Settings > About > Diagnostics** ([ConnectionTracesSwitch.tsx#L57](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/mobile/src/features/observability/ConnectionTracesSwitch.tsx#L57)). The server's policy and variables do not reach the phone.

### Mobile crash reports

The iOS and Android apps send crash reports and startup timings through the T3 Connect relay. Turn them off in the app under **Settings > About > Diagnostics > Send crash reports** ([SettingsDiagnosticsRouteScreen.tsx#L196](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/mobile/src/features/diagnostics/SettingsDiagnosticsRouteScreen.tsx#L196)).

## What this repo cannot turn off

- **The phone app.** Use its two switches, described above.
- **The hosted web app on other devices.** The hosts block only covers the machine you run the script on. Run the script on each computer where you use `app.t3.codes`, or block the two hosts on your network's DNS.
- **The T3 Connect relay itself.** If you connect through `relay.t3.codes`, the relay sees your IP address and connection metadata. That is how the feature works. To avoid it, connect directly over your LAN or a VPN.
- **New hosts in later versions.** The hosts block names the two hosts used today. The policy does not depend on host names, so the server and desktop app stay covered. Recheck the browser config after major updates:

  ```sh
  grep -rhoE 'https://[a-z0-9.-]*axiom[a-z0-9./-]*' <t3-install-dir>/client/assets | sort -u
  ```

**Publish agent activity** (**Settings > Sharing & access**) sends project and thread titles to the relay for phone notifications. It is a feature, not telemetry, and has its own switch.

## Coming after v0.1.17

Upstream merged a telemetry setting on 2026-12-22 ([#56412](https://github.com/pingdotgg/t3code/pull/56412)). It is in the nightly builds from [`v0.1.18-nightly.20261222.6627`](https://github.com/pingdotgg/t3code/tree/v0.1.18-nightly.20261222.6627), and in no stable release yet. **Settings > General > Privacy & telemetry** gets three levels: Off, Minimal and Full. Minimal is the default, so usage events stay on until you change it.

The policy, `T3CODE_TELEMETRY_ENABLED=false` and `DO_NOT_TRACK=1` each take precedence over that setting and lock it to Off ([otelEnvironment.ts#L377-L382](https://github.com/pingdotgg/t3code/blob/v0.1.18-nightly.20261222.6627/packages/shared/src/otelEnvironment.ts#L377-L382), [nightly telemetry doc](https://github.com/pingdotgg/t3code/blob/v0.1.18-nightly.20261222.6627/docs/user/telemetry.md#environment-variables-and-managed-policies)). `T3CODE_OTEL_SDK_DISABLED=true` stops only relay traces and does not lock the setting.

## Changes since v0.1.12

These are in v0.1.17. The opt-outs did not change.

- Events carry the WSL distro's family. v0.1.12 sent its full name, which users can choose themselves ([AnalyticsService.ts#L85-L108](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/AnalyticsService.ts#L85-L108), [#43543](https://github.com/pingdotgg/t3code/pull/43543)).
- Upstream removed the PostHog names from the code. `T3CODE_POSTHOG_KEY` and `T3CODE_POSTHOG_HOST` are now `T3CODE_TELEMETRY_KEY` and `T3CODE_TELEMETRY_HOST` ([AnalyticsService.ts#L70-L76](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/telemetry/AnalyticsService.ts#L70-L76), [#43099](https://github.com/pingdotgg/t3code/pull/43099)).
- Automatic agent feedback adds the error code of the failed call, and one machine sends the same problem at most once in 24 hours ([FeedbackReport.ts#L93-L95](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/feedback/FeedbackReport.ts#L93-L95), [FeedbackStore.ts#L239](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/feedback/FeedbackStore.ts#L239), [#46222](https://github.com/pingdotgg/t3code/pull/46222)).
- A policy written for an older version no longer stops T3 Code from starting when a new version adds a field to a setting the policy manages ([managedSettings.ts#L124-L140](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/policy/managedSettings.ts#L124-L140), [#57234](https://github.com/pingdotgg/t3code/pull/57234)). The policy from this repo manages no settings, so it was not affected.

## Changes in v0.1.12

Upstream merged these on 2026-11-24 and 2026-11-25, after posts criticizing the telemetry. The released behavior is described in the [v0.1.12 telemetry doc](https://github.com/pingdotgg/t3code/blob/v0.1.12/docs/user/telemetry.md):

- The server no longer reads `~/.codex/auth.json` or `~/.claude.json`, and no longer sends hashed OpenAI or Claude account IDs. In v0.1.11 it read both files at every startup, even with telemetry off, and used them for the event ID ([v0.1.11 Identify.ts#L252-L295](https://github.com/pingdotgg/t3code/blob/v0.1.11/apps/server/src/telemetry/Identify.ts#L252-L295)). In v0.1.12 the only file it reads is its own install ID ([v0.1.12 Identify.ts#L102-L141](https://github.com/pingdotgg/t3code/blob/v0.1.12/apps/server/src/telemetry/Identify.ts#L102-L141)). Upstream change: [#42299](https://github.com/pingdotgg/t3code/pull/42299).
- `DO_NOT_TRACK=1` turns analytics and relay traces off ([#42629](https://github.com/pingdotgg/t3code/pull/42629)). CI runners send nothing by default, except a WSL backend started by the Windows desktop app ([#42630](https://github.com/pingdotgg/t3code/pull/42630)).
- A browser on a page your server serves follows the server's opt-out. In v0.1.11 it always exported relay traces ([v0.1.11 publicConfig.ts#L66-L70](https://github.com/pingdotgg/t3code/blob/v0.1.11/apps/web/src/cloud/publicConfig.ts#L66-L70), [v0.1.12 publicConfig.ts#L73-L79](https://github.com/pingdotgg/t3code/blob/v0.1.12/apps/web/src/cloud/publicConfig.ts#L73-L79)). Upstream change: [#42356](https://github.com/pingdotgg/t3code/pull/42356).
- The mobile app has a **Send connection traces** switch ([#42415](https://github.com/pingdotgg/t3code/pull/42415)).
- Custom model names are no longer sent ([v0.1.12 ProviderDimensions.ts#L64-L71](https://github.com/pingdotgg/t3code/blob/v0.1.12/apps/server/src/telemetry/ProviderDimensions.ts#L64-L71)). Upstream change: [#42465](https://github.com/pingdotgg/t3code/pull/42465).

## macOS and Windows

The script is Linux only. On other systems, do the same steps by hand. The policy file paths come from the upstream [managed policy doc](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/managed-policy.md).

Policy file contents:

```json
{
  "schemaVersion": 1,
  "organization": "t3code-no-telemetry",
  "limits": { "telemetry": false }
}
```

**macOS**

1. Save the policy as `/Library/Application Support/T3Code/policy.json`, owned by root.
2. Add `export T3CODE_TELEMETRY_ENABLED=false` and `export DO_NOT_TRACK=1` to `~/.zshrc`.
3. Add these lines to `/etc/hosts`:

   ```
   0.0.0.0 ingest.t3.codes
   :: ingest.t3.codes
   0.0.0.0 us-east-1.aws.edge.axiom.co
   :: us-east-1.aws.edge.axiom.co
   ```

4. Quit and reopen T3 Code.

**Windows**

1. Save the policy as `C:\Program Files\T3Code\policy.json`.
2. Set `T3CODE_TELEMETRY_ENABLED=false` and `DO_NOT_TRACK=1` as user environment variables.
3. Add the same four lines to `C:\Windows\System32\drivers\etc\hosts`.
4. Quit and reopen T3 Code.

T3 Code refuses to start if it finds both a native policy (a macOS profile or Windows registry values) and a policy file. Use one or the other.

## Verify

- `t3 policy show` says the running server loaded the policy.
- On Linux, the server process has the variables:

  ```sh
  tr '\0' '\n' < "/proc/$(pgrep -f 't3 serve' | head -1)/environ" | grep -E 'T3CODE_TELEMETRY|OTEL_SDK|DO_NOT_TRACK'
  ```

- `getent hosts ingest.t3.codes` prints `::`.

## Background

- [PR #174](https://github.com/pingdotgg/t3code/pull/174), merged 2026-03-06, added PostHog analytics on by default.
- [Issue #1397](https://github.com/pingdotgg/t3code/issues/1397) asked for an opt-out. It was closed as not planned on 2026-06-23. A maintainer wrote: "We will not make this easier to opt out of, it is crucial for us to know how many users we have".
- [PR #15028](https://github.com/pingdotgg/t3code/pull/15028) moved sending to `ingest.t3.codes`. [PR #21506](https://github.com/pingdotgg/t3code/pull/21506) added the install ID and owner IDs.
- Five PRs that added a Settings toggle were closed without merging: [#13458](https://github.com/pingdotgg/t3code/pull/13458), [#16763](https://github.com/pingdotgg/t3code/pull/16763), [#21248](https://github.com/pingdotgg/t3code/pull/21248), [#27077](https://github.com/pingdotgg/t3code/pull/27077) and [#42625](https://github.com/pingdotgg/t3code/pull/42625). [#56412](https://github.com/pingdotgg/t3code/pull/56412) merged on 2026-12-22.

## License

[AGPL-3.0](LICENSE)
