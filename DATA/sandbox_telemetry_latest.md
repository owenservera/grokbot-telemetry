# sandbox_telemetry_parse — 2026-12-23 07:43:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8362914 lines=18129
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8158 |
| `process_role_sample` | 8158 |
| `store_fuse_start` | 1801 |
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
| `chromeBrowserPssKb` | {'int': 8158} |
| `chromeGpuPssKb` | {'int': 8158} |
| `chromeOtherPssKb` | {'int': 8158} |
| `chromeProcesses` | {'int': 8158} |
| `chromeProfiles` | {'int': 8158} |
| `chromeRendererMaxPssKb` | {'int': 8158} |
| `chromeRendererPssKb` | {'int': 8158} |
| `chromeRenderers` | {'int': 8158} |
| `chromeTabs` | {'int': 8158} |
| `chromeTabsProbedProfiles` | {'int': 8158} |
| `chromeUtilityPssKb` | {'int': 8158} |
| `desktopPssKb` | {'int': 8158} |
| `hostPssKb` | {'int': 8158} |
| `kind` | {'str': 8158} |
| `memAvailableKb` | {'int': 8158} |
| `memTotalKb` | {'int': 8158} |
| `otherPssKb` | {'int': 8158} |
| `processes` | {'int': 8158} |
| `pssFallbackProcesses` | {'int': 8158} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8158} |
| `boundedLogPssKb` | {'int': 8158} |
| `boxNodeOtherPssKb` | {'int': 8158} |
| `cookiePersistPssKb` | {'int': 8158} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8158} |
| `execDaemonWindowProcesses` | {'int': 8158} |
| `execDaemonWindowPssKb` | {'int': 8158} |
| `kind` | {'str': 8158} |
| `playwrightServerPssKb` | {'int': 8158} |
| `playwrightWorkerPssKb` | {'int': 8158} |
| `sandHostPssKb` | {'int': 8158} |
| `sessionSyncPssKb` | {'int': 8158} |
| `supervisorPssKb` | {'int': 8158} |
| `uaGovernorPssKb` | {'int': 8158} |
| `unrecognizedNodeProcesses` | {'int': 8158} |
| `unrecognizedNodePssKb` | {'int': 8158} |
| `webBotAuthPssKb` | {'int': 8158} |
| `windowRouterPssKb` | {'int': 8158} |
| `xfcePanelPssKb` | {'int': 8158} |
| `xvfbPssKb` | {'int': 8158} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1801} |
| `kind` | {'str': 1801} |
| `source` | {'str': 1801} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8158 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
