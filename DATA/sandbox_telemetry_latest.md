# sandbox_telemetry_parse — 2026-12-19 03:37:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6435463 lines=13961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6278 |
| `process_role_sample` | 6278 |
| `store_fuse_start` | 1395 |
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
| `chromeBrowserPssKb` | {'int': 6278} |
| `chromeGpuPssKb` | {'int': 6278} |
| `chromeOtherPssKb` | {'int': 6278} |
| `chromeProcesses` | {'int': 6278} |
| `chromeProfiles` | {'int': 6278} |
| `chromeRendererMaxPssKb` | {'int': 6278} |
| `chromeRendererPssKb` | {'int': 6278} |
| `chromeRenderers` | {'int': 6278} |
| `chromeTabs` | {'int': 6278} |
| `chromeTabsProbedProfiles` | {'int': 6278} |
| `chromeUtilityPssKb` | {'int': 6278} |
| `desktopPssKb` | {'int': 6278} |
| `hostPssKb` | {'int': 6278} |
| `kind` | {'str': 6278} |
| `memAvailableKb` | {'int': 6278} |
| `memTotalKb` | {'int': 6278} |
| `otherPssKb` | {'int': 6278} |
| `processes` | {'int': 6278} |
| `pssFallbackProcesses` | {'int': 6278} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6278} |
| `boundedLogPssKb` | {'int': 6278} |
| `boxNodeOtherPssKb` | {'int': 6278} |
| `cookiePersistPssKb` | {'int': 6278} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6278} |
| `execDaemonWindowProcesses` | {'int': 6278} |
| `execDaemonWindowPssKb` | {'int': 6278} |
| `kind` | {'str': 6278} |
| `playwrightServerPssKb` | {'int': 6278} |
| `playwrightWorkerPssKb` | {'int': 6278} |
| `sandHostPssKb` | {'int': 6278} |
| `sessionSyncPssKb` | {'int': 6278} |
| `supervisorPssKb` | {'int': 6278} |
| `uaGovernorPssKb` | {'int': 6278} |
| `unrecognizedNodeProcesses` | {'int': 6278} |
| `unrecognizedNodePssKb` | {'int': 6278} |
| `webBotAuthPssKb` | {'int': 6278} |
| `windowRouterPssKb` | {'int': 6278} |
| `xfcePanelPssKb` | {'int': 6278} |
| `xvfbPssKb` | {'int': 6278} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1395} |
| `kind` | {'str': 1395} |
| `source` | {'str': 1395} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6278 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
