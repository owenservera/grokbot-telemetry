# sandbox_telemetry_parse — 2026-12-14 23:17:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2020068 lines=4447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1972 |
| `process_role_sample` | 1972 |
| `store_fuse_start` | 495 |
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
| `chromeBrowserPssKb` | {'int': 1972} |
| `chromeGpuPssKb` | {'int': 1972} |
| `chromeOtherPssKb` | {'int': 1972} |
| `chromeProcesses` | {'int': 1972} |
| `chromeProfiles` | {'int': 1972} |
| `chromeRendererMaxPssKb` | {'int': 1972} |
| `chromeRendererPssKb` | {'int': 1972} |
| `chromeRenderers` | {'int': 1972} |
| `chromeTabs` | {'int': 1972} |
| `chromeTabsProbedProfiles` | {'int': 1972} |
| `chromeUtilityPssKb` | {'int': 1972} |
| `desktopPssKb` | {'int': 1972} |
| `hostPssKb` | {'int': 1972} |
| `kind` | {'str': 1972} |
| `memAvailableKb` | {'int': 1972} |
| `memTotalKb` | {'int': 1972} |
| `otherPssKb` | {'int': 1972} |
| `processes` | {'int': 1972} |
| `pssFallbackProcesses` | {'int': 1972} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1972} |
| `boundedLogPssKb` | {'int': 1972} |
| `boxNodeOtherPssKb` | {'int': 1972} |
| `cookiePersistPssKb` | {'int': 1972} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1972} |
| `execDaemonWindowProcesses` | {'int': 1972} |
| `execDaemonWindowPssKb` | {'int': 1972} |
| `kind` | {'str': 1972} |
| `playwrightServerPssKb` | {'int': 1972} |
| `playwrightWorkerPssKb` | {'int': 1972} |
| `sandHostPssKb` | {'int': 1972} |
| `sessionSyncPssKb` | {'int': 1972} |
| `supervisorPssKb` | {'int': 1972} |
| `uaGovernorPssKb` | {'int': 1972} |
| `unrecognizedNodeProcesses` | {'int': 1972} |
| `unrecognizedNodePssKb` | {'int': 1972} |
| `webBotAuthPssKb` | {'int': 1972} |
| `windowRouterPssKb` | {'int': 1972} |
| `xfcePanelPssKb` | {'int': 1972} |
| `xvfbPssKb` | {'int': 1972} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1972 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
