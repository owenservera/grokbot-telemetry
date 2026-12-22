# sandbox_telemetry_parse — 2026-12-22 23:30:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7994280 lines=17348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7798 |
| `process_role_sample` | 7798 |
| `store_fuse_start` | 1740 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7798} |
| `chromeGpuPssKb` | {'int': 7798} |
| `chromeOtherPssKb` | {'int': 7798} |
| `chromeProcesses` | {'int': 7798} |
| `chromeProfiles` | {'int': 7798} |
| `chromeRendererMaxPssKb` | {'int': 7798} |
| `chromeRendererPssKb` | {'int': 7798} |
| `chromeRenderers` | {'int': 7798} |
| `chromeTabs` | {'int': 7798} |
| `chromeTabsProbedProfiles` | {'int': 7798} |
| `chromeUtilityPssKb` | {'int': 7798} |
| `desktopPssKb` | {'int': 7798} |
| `hostPssKb` | {'int': 7798} |
| `kind` | {'str': 7798} |
| `memAvailableKb` | {'int': 7798} |
| `memTotalKb` | {'int': 7798} |
| `otherPssKb` | {'int': 7798} |
| `processes` | {'int': 7798} |
| `pssFallbackProcesses` | {'int': 7798} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7798} |
| `boundedLogPssKb` | {'int': 7798} |
| `boxNodeOtherPssKb` | {'int': 7798} |
| `cookiePersistPssKb` | {'int': 7798} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7798} |
| `execDaemonWindowProcesses` | {'int': 7798} |
| `execDaemonWindowPssKb` | {'int': 7798} |
| `kind` | {'str': 7798} |
| `playwrightServerPssKb` | {'int': 7798} |
| `playwrightWorkerPssKb` | {'int': 7798} |
| `sandHostPssKb` | {'int': 7798} |
| `sessionSyncPssKb` | {'int': 7798} |
| `supervisorPssKb` | {'int': 7798} |
| `uaGovernorPssKb` | {'int': 7798} |
| `unrecognizedNodeProcesses` | {'int': 7798} |
| `unrecognizedNodePssKb` | {'int': 7798} |
| `webBotAuthPssKb` | {'int': 7798} |
| `windowRouterPssKb` | {'int': 7798} |
| `xfcePanelPssKb` | {'int': 7798} |
| `xvfbPssKb` | {'int': 7798} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1740} |
| `kind` | {'str': 1740} |
| `source` | {'str': 1740} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7798 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
