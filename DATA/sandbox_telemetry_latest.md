# sandbox_telemetry_parse — 2026-12-22 16:23:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7711788 lines=16728
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7524 |
| `process_role_sample` | 7524 |
| `store_fuse_start` | 1668 |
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
| `chromeBrowserPssKb` | {'int': 7524} |
| `chromeGpuPssKb` | {'int': 7524} |
| `chromeOtherPssKb` | {'int': 7524} |
| `chromeProcesses` | {'int': 7524} |
| `chromeProfiles` | {'int': 7524} |
| `chromeRendererMaxPssKb` | {'int': 7524} |
| `chromeRendererPssKb` | {'int': 7524} |
| `chromeRenderers` | {'int': 7524} |
| `chromeTabs` | {'int': 7524} |
| `chromeTabsProbedProfiles` | {'int': 7524} |
| `chromeUtilityPssKb` | {'int': 7524} |
| `desktopPssKb` | {'int': 7524} |
| `hostPssKb` | {'int': 7524} |
| `kind` | {'str': 7524} |
| `memAvailableKb` | {'int': 7524} |
| `memTotalKb` | {'int': 7524} |
| `otherPssKb` | {'int': 7524} |
| `processes` | {'int': 7524} |
| `pssFallbackProcesses` | {'int': 7524} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7524} |
| `boundedLogPssKb` | {'int': 7524} |
| `boxNodeOtherPssKb` | {'int': 7524} |
| `cookiePersistPssKb` | {'int': 7524} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7524} |
| `execDaemonWindowProcesses` | {'int': 7524} |
| `execDaemonWindowPssKb` | {'int': 7524} |
| `kind` | {'str': 7524} |
| `playwrightServerPssKb` | {'int': 7524} |
| `playwrightWorkerPssKb` | {'int': 7524} |
| `sandHostPssKb` | {'int': 7524} |
| `sessionSyncPssKb` | {'int': 7524} |
| `supervisorPssKb` | {'int': 7524} |
| `uaGovernorPssKb` | {'int': 7524} |
| `unrecognizedNodeProcesses` | {'int': 7524} |
| `unrecognizedNodePssKb` | {'int': 7524} |
| `webBotAuthPssKb` | {'int': 7524} |
| `windowRouterPssKb` | {'int': 7524} |
| `xfcePanelPssKb` | {'int': 7524} |
| `xvfbPssKb` | {'int': 7524} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1668} |
| `kind` | {'str': 1668} |
| `source` | {'str': 1668} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7524 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
