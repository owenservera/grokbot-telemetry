# sandbox_telemetry_parse — 2026-12-18 15:38:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5918213 lines=12839
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5772 |
| `process_role_sample` | 5772 |
| `store_fuse_start` | 1285 |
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
| `chromeBrowserPssKb` | {'int': 5772} |
| `chromeGpuPssKb` | {'int': 5772} |
| `chromeOtherPssKb` | {'int': 5772} |
| `chromeProcesses` | {'int': 5772} |
| `chromeProfiles` | {'int': 5772} |
| `chromeRendererMaxPssKb` | {'int': 5772} |
| `chromeRendererPssKb` | {'int': 5772} |
| `chromeRenderers` | {'int': 5772} |
| `chromeTabs` | {'int': 5772} |
| `chromeTabsProbedProfiles` | {'int': 5772} |
| `chromeUtilityPssKb` | {'int': 5772} |
| `desktopPssKb` | {'int': 5772} |
| `hostPssKb` | {'int': 5772} |
| `kind` | {'str': 5772} |
| `memAvailableKb` | {'int': 5772} |
| `memTotalKb` | {'int': 5772} |
| `otherPssKb` | {'int': 5772} |
| `processes` | {'int': 5772} |
| `pssFallbackProcesses` | {'int': 5772} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5772} |
| `boundedLogPssKb` | {'int': 5772} |
| `boxNodeOtherPssKb` | {'int': 5772} |
| `cookiePersistPssKb` | {'int': 5772} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5772} |
| `execDaemonWindowProcesses` | {'int': 5772} |
| `execDaemonWindowPssKb` | {'int': 5772} |
| `kind` | {'str': 5772} |
| `playwrightServerPssKb` | {'int': 5772} |
| `playwrightWorkerPssKb` | {'int': 5772} |
| `sandHostPssKb` | {'int': 5772} |
| `sessionSyncPssKb` | {'int': 5772} |
| `supervisorPssKb` | {'int': 5772} |
| `uaGovernorPssKb` | {'int': 5772} |
| `unrecognizedNodeProcesses` | {'int': 5772} |
| `unrecognizedNodePssKb` | {'int': 5772} |
| `webBotAuthPssKb` | {'int': 5772} |
| `windowRouterPssKb` | {'int': 5772} |
| `xfcePanelPssKb` | {'int': 5772} |
| `xvfbPssKb` | {'int': 5772} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1285} |
| `kind` | {'str': 1285} |
| `source` | {'str': 1285} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5772 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
