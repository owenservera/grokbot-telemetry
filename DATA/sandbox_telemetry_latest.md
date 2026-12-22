# sandbox_telemetry_parse — 2026-12-22 01:36:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7111033 lines=15419
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6939 |
| `process_role_sample` | 6939 |
| `store_fuse_start` | 1529 |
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
| `chromeBrowserPssKb` | {'int': 6939} |
| `chromeGpuPssKb` | {'int': 6939} |
| `chromeOtherPssKb` | {'int': 6939} |
| `chromeProcesses` | {'int': 6939} |
| `chromeProfiles` | {'int': 6939} |
| `chromeRendererMaxPssKb` | {'int': 6939} |
| `chromeRendererPssKb` | {'int': 6939} |
| `chromeRenderers` | {'int': 6939} |
| `chromeTabs` | {'int': 6939} |
| `chromeTabsProbedProfiles` | {'int': 6939} |
| `chromeUtilityPssKb` | {'int': 6939} |
| `desktopPssKb` | {'int': 6939} |
| `hostPssKb` | {'int': 6939} |
| `kind` | {'str': 6939} |
| `memAvailableKb` | {'int': 6939} |
| `memTotalKb` | {'int': 6939} |
| `otherPssKb` | {'int': 6939} |
| `processes` | {'int': 6939} |
| `pssFallbackProcesses` | {'int': 6939} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6939} |
| `boundedLogPssKb` | {'int': 6939} |
| `boxNodeOtherPssKb` | {'int': 6939} |
| `cookiePersistPssKb` | {'int': 6939} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6939} |
| `execDaemonWindowProcesses` | {'int': 6939} |
| `execDaemonWindowPssKb` | {'int': 6939} |
| `kind` | {'str': 6939} |
| `playwrightServerPssKb` | {'int': 6939} |
| `playwrightWorkerPssKb` | {'int': 6939} |
| `sandHostPssKb` | {'int': 6939} |
| `sessionSyncPssKb` | {'int': 6939} |
| `supervisorPssKb` | {'int': 6939} |
| `uaGovernorPssKb` | {'int': 6939} |
| `unrecognizedNodeProcesses` | {'int': 6939} |
| `unrecognizedNodePssKb` | {'int': 6939} |
| `webBotAuthPssKb` | {'int': 6939} |
| `windowRouterPssKb` | {'int': 6939} |
| `xfcePanelPssKb` | {'int': 6939} |
| `xvfbPssKb` | {'int': 6939} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1529} |
| `kind` | {'str': 1529} |
| `source` | {'str': 1529} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6939 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
