# sandbox_telemetry_parse — 2026-12-14 19:07:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1844549 lines=4068
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1801 |
| `process_role_sample` | 1801 |
| `store_fuse_start` | 458 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1801} |
| `chromeGpuPssKb` | {'int': 1801} |
| `chromeOtherPssKb` | {'int': 1801} |
| `chromeProcesses` | {'int': 1801} |
| `chromeProfiles` | {'int': 1801} |
| `chromeRendererMaxPssKb` | {'int': 1801} |
| `chromeRendererPssKb` | {'int': 1801} |
| `chromeRenderers` | {'int': 1801} |
| `chromeTabs` | {'int': 1801} |
| `chromeTabsProbedProfiles` | {'int': 1801} |
| `chromeUtilityPssKb` | {'int': 1801} |
| `desktopPssKb` | {'int': 1801} |
| `hostPssKb` | {'int': 1801} |
| `kind` | {'str': 1801} |
| `memAvailableKb` | {'int': 1801} |
| `memTotalKb` | {'int': 1801} |
| `otherPssKb` | {'int': 1801} |
| `processes` | {'int': 1801} |
| `pssFallbackProcesses` | {'int': 1801} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1801} |
| `boundedLogPssKb` | {'int': 1801} |
| `boxNodeOtherPssKb` | {'int': 1801} |
| `cookiePersistPssKb` | {'int': 1801} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1801} |
| `execDaemonWindowProcesses` | {'int': 1801} |
| `execDaemonWindowPssKb` | {'int': 1801} |
| `kind` | {'str': 1801} |
| `playwrightServerPssKb` | {'int': 1801} |
| `playwrightWorkerPssKb` | {'int': 1801} |
| `sandHostPssKb` | {'int': 1801} |
| `sessionSyncPssKb` | {'int': 1801} |
| `supervisorPssKb` | {'int': 1801} |
| `uaGovernorPssKb` | {'int': 1801} |
| `unrecognizedNodeProcesses` | {'int': 1801} |
| `unrecognizedNodePssKb` | {'int': 1801} |
| `webBotAuthPssKb` | {'int': 1801} |
| `windowRouterPssKb` | {'int': 1801} |
| `xfcePanelPssKb` | {'int': 1801} |
| `xvfbPssKb` | {'int': 1801} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 458} |
| `kind` | {'str': 458} |
| `source` | {'str': 458} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1801 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
