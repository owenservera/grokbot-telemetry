# sandbox_telemetry_parse — 2026-12-22 20:50:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7896047 lines=17129
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7703 |
| `process_role_sample` | 7703 |
| `store_fuse_start` | 1711 |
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
| `chromeBrowserPssKb` | {'int': 7703} |
| `chromeGpuPssKb` | {'int': 7703} |
| `chromeOtherPssKb` | {'int': 7703} |
| `chromeProcesses` | {'int': 7703} |
| `chromeProfiles` | {'int': 7703} |
| `chromeRendererMaxPssKb` | {'int': 7703} |
| `chromeRendererPssKb` | {'int': 7703} |
| `chromeRenderers` | {'int': 7703} |
| `chromeTabs` | {'int': 7703} |
| `chromeTabsProbedProfiles` | {'int': 7703} |
| `chromeUtilityPssKb` | {'int': 7703} |
| `desktopPssKb` | {'int': 7703} |
| `hostPssKb` | {'int': 7703} |
| `kind` | {'str': 7703} |
| `memAvailableKb` | {'int': 7703} |
| `memTotalKb` | {'int': 7703} |
| `otherPssKb` | {'int': 7703} |
| `processes` | {'int': 7703} |
| `pssFallbackProcesses` | {'int': 7703} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7703} |
| `boundedLogPssKb` | {'int': 7703} |
| `boxNodeOtherPssKb` | {'int': 7703} |
| `cookiePersistPssKb` | {'int': 7703} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7703} |
| `execDaemonWindowProcesses` | {'int': 7703} |
| `execDaemonWindowPssKb` | {'int': 7703} |
| `kind` | {'str': 7703} |
| `playwrightServerPssKb` | {'int': 7703} |
| `playwrightWorkerPssKb` | {'int': 7703} |
| `sandHostPssKb` | {'int': 7703} |
| `sessionSyncPssKb` | {'int': 7703} |
| `supervisorPssKb` | {'int': 7703} |
| `uaGovernorPssKb` | {'int': 7703} |
| `unrecognizedNodeProcesses` | {'int': 7703} |
| `unrecognizedNodePssKb` | {'int': 7703} |
| `webBotAuthPssKb` | {'int': 7703} |
| `windowRouterPssKb` | {'int': 7703} |
| `xfcePanelPssKb` | {'int': 7703} |
| `xvfbPssKb` | {'int': 7703} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1711} |
| `kind` | {'str': 1711} |
| `source` | {'str': 1711} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7703 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
