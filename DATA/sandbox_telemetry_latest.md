# sandbox_telemetry_parse — 2026-12-17 11:16:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4679748 lines=10165
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4563 |
| `process_role_sample` | 4563 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4563} |
| `chromeGpuPssKb` | {'int': 4563} |
| `chromeOtherPssKb` | {'int': 4563} |
| `chromeProcesses` | {'int': 4563} |
| `chromeProfiles` | {'int': 4563} |
| `chromeRendererMaxPssKb` | {'int': 4563} |
| `chromeRendererPssKb` | {'int': 4563} |
| `chromeRenderers` | {'int': 4563} |
| `chromeTabs` | {'int': 4563} |
| `chromeTabsProbedProfiles` | {'int': 4563} |
| `chromeUtilityPssKb` | {'int': 4563} |
| `desktopPssKb` | {'int': 4563} |
| `hostPssKb` | {'int': 4563} |
| `kind` | {'str': 4563} |
| `memAvailableKb` | {'int': 4563} |
| `memTotalKb` | {'int': 4563} |
| `otherPssKb` | {'int': 4563} |
| `processes` | {'int': 4563} |
| `pssFallbackProcesses` | {'int': 4563} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4563} |
| `boundedLogPssKb` | {'int': 4563} |
| `boxNodeOtherPssKb` | {'int': 4563} |
| `cookiePersistPssKb` | {'int': 4563} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4563} |
| `execDaemonWindowProcesses` | {'int': 4563} |
| `execDaemonWindowPssKb` | {'int': 4563} |
| `kind` | {'str': 4563} |
| `playwrightServerPssKb` | {'int': 4563} |
| `playwrightWorkerPssKb` | {'int': 4563} |
| `sandHostPssKb` | {'int': 4563} |
| `sessionSyncPssKb` | {'int': 4563} |
| `supervisorPssKb` | {'int': 4563} |
| `uaGovernorPssKb` | {'int': 4563} |
| `unrecognizedNodeProcesses` | {'int': 4563} |
| `unrecognizedNodePssKb` | {'int': 4563} |
| `webBotAuthPssKb` | {'int': 4563} |
| `windowRouterPssKb` | {'int': 4563} |
| `xfcePanelPssKb` | {'int': 4563} |
| `xvfbPssKb` | {'int': 4563} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4563 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
