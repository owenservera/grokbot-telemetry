# sandbox_telemetry_parse — 2026-12-22 07:07:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7343289 lines=15925
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7166 |
| `process_role_sample` | 7166 |
| `store_fuse_start` | 1581 |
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
| `chromeBrowserPssKb` | {'int': 7166} |
| `chromeGpuPssKb` | {'int': 7166} |
| `chromeOtherPssKb` | {'int': 7166} |
| `chromeProcesses` | {'int': 7166} |
| `chromeProfiles` | {'int': 7166} |
| `chromeRendererMaxPssKb` | {'int': 7166} |
| `chromeRendererPssKb` | {'int': 7166} |
| `chromeRenderers` | {'int': 7166} |
| `chromeTabs` | {'int': 7166} |
| `chromeTabsProbedProfiles` | {'int': 7166} |
| `chromeUtilityPssKb` | {'int': 7166} |
| `desktopPssKb` | {'int': 7166} |
| `hostPssKb` | {'int': 7166} |
| `kind` | {'str': 7166} |
| `memAvailableKb` | {'int': 7166} |
| `memTotalKb` | {'int': 7166} |
| `otherPssKb` | {'int': 7166} |
| `processes` | {'int': 7166} |
| `pssFallbackProcesses` | {'int': 7166} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7166} |
| `boundedLogPssKb` | {'int': 7166} |
| `boxNodeOtherPssKb` | {'int': 7166} |
| `cookiePersistPssKb` | {'int': 7166} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7166} |
| `execDaemonWindowProcesses` | {'int': 7166} |
| `execDaemonWindowPssKb` | {'int': 7166} |
| `kind` | {'str': 7166} |
| `playwrightServerPssKb` | {'int': 7166} |
| `playwrightWorkerPssKb` | {'int': 7166} |
| `sandHostPssKb` | {'int': 7166} |
| `sessionSyncPssKb` | {'int': 7166} |
| `supervisorPssKb` | {'int': 7166} |
| `uaGovernorPssKb` | {'int': 7166} |
| `unrecognizedNodeProcesses` | {'int': 7166} |
| `unrecognizedNodePssKb` | {'int': 7166} |
| `webBotAuthPssKb` | {'int': 7166} |
| `windowRouterPssKb` | {'int': 7166} |
| `xfcePanelPssKb` | {'int': 7166} |
| `xvfbPssKb` | {'int': 7166} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1581} |
| `kind` | {'str': 1581} |
| `source` | {'str': 1581} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7166 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
