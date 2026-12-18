# sandbox_telemetry_parse — 2026-12-18 19:16:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6072181 lines=13179
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5922 |
| `process_role_sample` | 5922 |
| `store_fuse_start` | 1325 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5922} |
| `chromeGpuPssKb` | {'int': 5922} |
| `chromeOtherPssKb` | {'int': 5922} |
| `chromeProcesses` | {'int': 5922} |
| `chromeProfiles` | {'int': 5922} |
| `chromeRendererMaxPssKb` | {'int': 5922} |
| `chromeRendererPssKb` | {'int': 5922} |
| `chromeRenderers` | {'int': 5922} |
| `chromeTabs` | {'int': 5922} |
| `chromeTabsProbedProfiles` | {'int': 5922} |
| `chromeUtilityPssKb` | {'int': 5922} |
| `desktopPssKb` | {'int': 5922} |
| `hostPssKb` | {'int': 5922} |
| `kind` | {'str': 5922} |
| `memAvailableKb` | {'int': 5922} |
| `memTotalKb` | {'int': 5922} |
| `otherPssKb` | {'int': 5922} |
| `processes` | {'int': 5922} |
| `pssFallbackProcesses` | {'int': 5922} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5922} |
| `boundedLogPssKb` | {'int': 5922} |
| `boxNodeOtherPssKb` | {'int': 5922} |
| `cookiePersistPssKb` | {'int': 5922} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5922} |
| `execDaemonWindowProcesses` | {'int': 5922} |
| `execDaemonWindowPssKb` | {'int': 5922} |
| `kind` | {'str': 5922} |
| `playwrightServerPssKb` | {'int': 5922} |
| `playwrightWorkerPssKb` | {'int': 5922} |
| `sandHostPssKb` | {'int': 5922} |
| `sessionSyncPssKb` | {'int': 5922} |
| `supervisorPssKb` | {'int': 5922} |
| `uaGovernorPssKb` | {'int': 5922} |
| `unrecognizedNodeProcesses` | {'int': 5922} |
| `unrecognizedNodePssKb` | {'int': 5922} |
| `webBotAuthPssKb` | {'int': 5922} |
| `windowRouterPssKb` | {'int': 5922} |
| `xfcePanelPssKb` | {'int': 5922} |
| `xvfbPssKb` | {'int': 5922} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1325} |
| `kind` | {'str': 1325} |
| `source` | {'str': 1325} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5922 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
