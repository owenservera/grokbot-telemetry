# sandbox_telemetry_parse — 2026-12-16 04:22:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3277055 lines=7172
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3195 |
| `process_role_sample` | 3195 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3195} |
| `chromeGpuPssKb` | {'int': 3195} |
| `chromeOtherPssKb` | {'int': 3195} |
| `chromeProcesses` | {'int': 3195} |
| `chromeProfiles` | {'int': 3195} |
| `chromeRendererMaxPssKb` | {'int': 3195} |
| `chromeRendererPssKb` | {'int': 3195} |
| `chromeRenderers` | {'int': 3195} |
| `chromeTabs` | {'int': 3195} |
| `chromeTabsProbedProfiles` | {'int': 3195} |
| `chromeUtilityPssKb` | {'int': 3195} |
| `desktopPssKb` | {'int': 3195} |
| `hostPssKb` | {'int': 3195} |
| `kind` | {'str': 3195} |
| `memAvailableKb` | {'int': 3195} |
| `memTotalKb` | {'int': 3195} |
| `otherPssKb` | {'int': 3195} |
| `processes` | {'int': 3195} |
| `pssFallbackProcesses` | {'int': 3195} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3195} |
| `boundedLogPssKb` | {'int': 3195} |
| `boxNodeOtherPssKb` | {'int': 3195} |
| `cookiePersistPssKb` | {'int': 3195} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3195} |
| `execDaemonWindowProcesses` | {'int': 3195} |
| `execDaemonWindowPssKb` | {'int': 3195} |
| `kind` | {'str': 3195} |
| `playwrightServerPssKb` | {'int': 3195} |
| `playwrightWorkerPssKb` | {'int': 3195} |
| `sandHostPssKb` | {'int': 3195} |
| `sessionSyncPssKb` | {'int': 3195} |
| `supervisorPssKb` | {'int': 3195} |
| `uaGovernorPssKb` | {'int': 3195} |
| `unrecognizedNodeProcesses` | {'int': 3195} |
| `unrecognizedNodePssKb` | {'int': 3195} |
| `webBotAuthPssKb` | {'int': 3195} |
| `windowRouterPssKb` | {'int': 3195} |
| `xfcePanelPssKb` | {'int': 3195} |
| `xvfbPssKb` | {'int': 3195} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3195 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
