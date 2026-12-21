# sandbox_telemetry_parse — 2026-12-21 15:59:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6688516 lines=14511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6525 |
| `process_role_sample` | 6525 |
| `store_fuse_start` | 1449 |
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
| `chromeBrowserPssKb` | {'int': 6525} |
| `chromeGpuPssKb` | {'int': 6525} |
| `chromeOtherPssKb` | {'int': 6525} |
| `chromeProcesses` | {'int': 6525} |
| `chromeProfiles` | {'int': 6525} |
| `chromeRendererMaxPssKb` | {'int': 6525} |
| `chromeRendererPssKb` | {'int': 6525} |
| `chromeRenderers` | {'int': 6525} |
| `chromeTabs` | {'int': 6525} |
| `chromeTabsProbedProfiles` | {'int': 6525} |
| `chromeUtilityPssKb` | {'int': 6525} |
| `desktopPssKb` | {'int': 6525} |
| `hostPssKb` | {'int': 6525} |
| `kind` | {'str': 6525} |
| `memAvailableKb` | {'int': 6525} |
| `memTotalKb` | {'int': 6525} |
| `otherPssKb` | {'int': 6525} |
| `processes` | {'int': 6525} |
| `pssFallbackProcesses` | {'int': 6525} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6525} |
| `boundedLogPssKb` | {'int': 6525} |
| `boxNodeOtherPssKb` | {'int': 6525} |
| `cookiePersistPssKb` | {'int': 6525} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6525} |
| `execDaemonWindowProcesses` | {'int': 6525} |
| `execDaemonWindowPssKb` | {'int': 6525} |
| `kind` | {'str': 6525} |
| `playwrightServerPssKb` | {'int': 6525} |
| `playwrightWorkerPssKb` | {'int': 6525} |
| `sandHostPssKb` | {'int': 6525} |
| `sessionSyncPssKb` | {'int': 6525} |
| `supervisorPssKb` | {'int': 6525} |
| `uaGovernorPssKb` | {'int': 6525} |
| `unrecognizedNodeProcesses` | {'int': 6525} |
| `unrecognizedNodePssKb` | {'int': 6525} |
| `webBotAuthPssKb` | {'int': 6525} |
| `windowRouterPssKb` | {'int': 6525} |
| `xfcePanelPssKb` | {'int': 6525} |
| `xvfbPssKb` | {'int': 6525} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1449} |
| `kind` | {'str': 1449} |
| `source` | {'str': 1449} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6525 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
