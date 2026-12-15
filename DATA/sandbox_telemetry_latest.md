# sandbox_telemetry_parse — 2026-12-15 10:20:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2488761 lines=5466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2428 |
| `process_role_sample` | 2428 |
| `store_fuse_start` | 602 |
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
| `chromeBrowserPssKb` | {'int': 2428} |
| `chromeGpuPssKb` | {'int': 2428} |
| `chromeOtherPssKb` | {'int': 2428} |
| `chromeProcesses` | {'int': 2428} |
| `chromeProfiles` | {'int': 2428} |
| `chromeRendererMaxPssKb` | {'int': 2428} |
| `chromeRendererPssKb` | {'int': 2428} |
| `chromeRenderers` | {'int': 2428} |
| `chromeTabs` | {'int': 2428} |
| `chromeTabsProbedProfiles` | {'int': 2428} |
| `chromeUtilityPssKb` | {'int': 2428} |
| `desktopPssKb` | {'int': 2428} |
| `hostPssKb` | {'int': 2428} |
| `kind` | {'str': 2428} |
| `memAvailableKb` | {'int': 2428} |
| `memTotalKb` | {'int': 2428} |
| `otherPssKb` | {'int': 2428} |
| `processes` | {'int': 2428} |
| `pssFallbackProcesses` | {'int': 2428} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2428} |
| `boundedLogPssKb` | {'int': 2428} |
| `boxNodeOtherPssKb` | {'int': 2428} |
| `cookiePersistPssKb` | {'int': 2428} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2428} |
| `execDaemonWindowProcesses` | {'int': 2428} |
| `execDaemonWindowPssKb` | {'int': 2428} |
| `kind` | {'str': 2428} |
| `playwrightServerPssKb` | {'int': 2428} |
| `playwrightWorkerPssKb` | {'int': 2428} |
| `sandHostPssKb` | {'int': 2428} |
| `sessionSyncPssKb` | {'int': 2428} |
| `supervisorPssKb` | {'int': 2428} |
| `uaGovernorPssKb` | {'int': 2428} |
| `unrecognizedNodeProcesses` | {'int': 2428} |
| `unrecognizedNodePssKb` | {'int': 2428} |
| `webBotAuthPssKb` | {'int': 2428} |
| `windowRouterPssKb` | {'int': 2428} |
| `xfcePanelPssKb` | {'int': 2428} |
| `xvfbPssKb` | {'int': 2428} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 602} |
| `kind` | {'str': 602} |
| `source` | {'str': 602} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2428 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
