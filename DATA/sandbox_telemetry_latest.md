# sandbox_telemetry_parse — 2026-12-22 05:00:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7255304 lines=15734
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7080 |
| `process_role_sample` | 7080 |
| `store_fuse_start` | 1562 |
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
| `chromeBrowserPssKb` | {'int': 7080} |
| `chromeGpuPssKb` | {'int': 7080} |
| `chromeOtherPssKb` | {'int': 7080} |
| `chromeProcesses` | {'int': 7080} |
| `chromeProfiles` | {'int': 7080} |
| `chromeRendererMaxPssKb` | {'int': 7080} |
| `chromeRendererPssKb` | {'int': 7080} |
| `chromeRenderers` | {'int': 7080} |
| `chromeTabs` | {'int': 7080} |
| `chromeTabsProbedProfiles` | {'int': 7080} |
| `chromeUtilityPssKb` | {'int': 7080} |
| `desktopPssKb` | {'int': 7080} |
| `hostPssKb` | {'int': 7080} |
| `kind` | {'str': 7080} |
| `memAvailableKb` | {'int': 7080} |
| `memTotalKb` | {'int': 7080} |
| `otherPssKb` | {'int': 7080} |
| `processes` | {'int': 7080} |
| `pssFallbackProcesses` | {'int': 7080} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7080} |
| `boundedLogPssKb` | {'int': 7080} |
| `boxNodeOtherPssKb` | {'int': 7080} |
| `cookiePersistPssKb` | {'int': 7080} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7080} |
| `execDaemonWindowProcesses` | {'int': 7080} |
| `execDaemonWindowPssKb` | {'int': 7080} |
| `kind` | {'str': 7080} |
| `playwrightServerPssKb` | {'int': 7080} |
| `playwrightWorkerPssKb` | {'int': 7080} |
| `sandHostPssKb` | {'int': 7080} |
| `sessionSyncPssKb` | {'int': 7080} |
| `supervisorPssKb` | {'int': 7080} |
| `uaGovernorPssKb` | {'int': 7080} |
| `unrecognizedNodeProcesses` | {'int': 7080} |
| `unrecognizedNodePssKb` | {'int': 7080} |
| `webBotAuthPssKb` | {'int': 7080} |
| `windowRouterPssKb` | {'int': 7080} |
| `xfcePanelPssKb` | {'int': 7080} |
| `xvfbPssKb` | {'int': 7080} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1562} |
| `kind` | {'str': 1562} |
| `source` | {'str': 1562} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7080 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
