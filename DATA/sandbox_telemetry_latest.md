# sandbox_telemetry_parse — 2026-12-18 23:06:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6234494 lines=13529
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6081 |
| `process_role_sample` | 6081 |
| `store_fuse_start` | 1357 |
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
| `chromeBrowserPssKb` | {'int': 6081} |
| `chromeGpuPssKb` | {'int': 6081} |
| `chromeOtherPssKb` | {'int': 6081} |
| `chromeProcesses` | {'int': 6081} |
| `chromeProfiles` | {'int': 6081} |
| `chromeRendererMaxPssKb` | {'int': 6081} |
| `chromeRendererPssKb` | {'int': 6081} |
| `chromeRenderers` | {'int': 6081} |
| `chromeTabs` | {'int': 6081} |
| `chromeTabsProbedProfiles` | {'int': 6081} |
| `chromeUtilityPssKb` | {'int': 6081} |
| `desktopPssKb` | {'int': 6081} |
| `hostPssKb` | {'int': 6081} |
| `kind` | {'str': 6081} |
| `memAvailableKb` | {'int': 6081} |
| `memTotalKb` | {'int': 6081} |
| `otherPssKb` | {'int': 6081} |
| `processes` | {'int': 6081} |
| `pssFallbackProcesses` | {'int': 6081} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6081} |
| `boundedLogPssKb` | {'int': 6081} |
| `boxNodeOtherPssKb` | {'int': 6081} |
| `cookiePersistPssKb` | {'int': 6081} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6081} |
| `execDaemonWindowProcesses` | {'int': 6081} |
| `execDaemonWindowPssKb` | {'int': 6081} |
| `kind` | {'str': 6081} |
| `playwrightServerPssKb` | {'int': 6081} |
| `playwrightWorkerPssKb` | {'int': 6081} |
| `sandHostPssKb` | {'int': 6081} |
| `sessionSyncPssKb` | {'int': 6081} |
| `supervisorPssKb` | {'int': 6081} |
| `uaGovernorPssKb` | {'int': 6081} |
| `unrecognizedNodeProcesses` | {'int': 6081} |
| `unrecognizedNodePssKb` | {'int': 6081} |
| `webBotAuthPssKb` | {'int': 6081} |
| `windowRouterPssKb` | {'int': 6081} |
| `xfcePanelPssKb` | {'int': 6081} |
| `xvfbPssKb` | {'int': 6081} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1357} |
| `kind` | {'str': 1357} |
| `source` | {'str': 1357} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6081 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
