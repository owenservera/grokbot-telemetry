# sandbox_telemetry_parse — 2026-12-16 16:50:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3825627 lines=8342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3730 |
| `process_role_sample` | 3730 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 3730} |
| `chromeGpuPssKb` | {'int': 3730} |
| `chromeOtherPssKb` | {'int': 3730} |
| `chromeProcesses` | {'int': 3730} |
| `chromeProfiles` | {'int': 3730} |
| `chromeRendererMaxPssKb` | {'int': 3730} |
| `chromeRendererPssKb` | {'int': 3730} |
| `chromeRenderers` | {'int': 3730} |
| `chromeTabs` | {'int': 3730} |
| `chromeTabsProbedProfiles` | {'int': 3730} |
| `chromeUtilityPssKb` | {'int': 3730} |
| `desktopPssKb` | {'int': 3730} |
| `hostPssKb` | {'int': 3730} |
| `kind` | {'str': 3730} |
| `memAvailableKb` | {'int': 3730} |
| `memTotalKb` | {'int': 3730} |
| `otherPssKb` | {'int': 3730} |
| `processes` | {'int': 3730} |
| `pssFallbackProcesses` | {'int': 3730} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3730} |
| `boundedLogPssKb` | {'int': 3730} |
| `boxNodeOtherPssKb` | {'int': 3730} |
| `cookiePersistPssKb` | {'int': 3730} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3730} |
| `execDaemonWindowProcesses` | {'int': 3730} |
| `execDaemonWindowPssKb` | {'int': 3730} |
| `kind` | {'str': 3730} |
| `playwrightServerPssKb` | {'int': 3730} |
| `playwrightWorkerPssKb` | {'int': 3730} |
| `sandHostPssKb` | {'int': 3730} |
| `sessionSyncPssKb` | {'int': 3730} |
| `supervisorPssKb` | {'int': 3730} |
| `uaGovernorPssKb` | {'int': 3730} |
| `unrecognizedNodeProcesses` | {'int': 3730} |
| `unrecognizedNodePssKb` | {'int': 3730} |
| `webBotAuthPssKb` | {'int': 3730} |
| `windowRouterPssKb` | {'int': 3730} |
| `xfcePanelPssKb` | {'int': 3730} |
| `xvfbPssKb` | {'int': 3730} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3730 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
