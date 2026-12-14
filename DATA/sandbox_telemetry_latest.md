# sandbox_telemetry_parse — 2026-12-14 20:36:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1905352 lines=4202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1860 |
| `process_role_sample` | 1860 |
| `store_fuse_start` | 474 |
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
| `chromeBrowserPssKb` | {'int': 1860} |
| `chromeGpuPssKb` | {'int': 1860} |
| `chromeOtherPssKb` | {'int': 1860} |
| `chromeProcesses` | {'int': 1860} |
| `chromeProfiles` | {'int': 1860} |
| `chromeRendererMaxPssKb` | {'int': 1860} |
| `chromeRendererPssKb` | {'int': 1860} |
| `chromeRenderers` | {'int': 1860} |
| `chromeTabs` | {'int': 1860} |
| `chromeTabsProbedProfiles` | {'int': 1860} |
| `chromeUtilityPssKb` | {'int': 1860} |
| `desktopPssKb` | {'int': 1860} |
| `hostPssKb` | {'int': 1860} |
| `kind` | {'str': 1860} |
| `memAvailableKb` | {'int': 1860} |
| `memTotalKb` | {'int': 1860} |
| `otherPssKb` | {'int': 1860} |
| `processes` | {'int': 1860} |
| `pssFallbackProcesses` | {'int': 1860} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1860} |
| `boundedLogPssKb` | {'int': 1860} |
| `boxNodeOtherPssKb` | {'int': 1860} |
| `cookiePersistPssKb` | {'int': 1860} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1860} |
| `execDaemonWindowProcesses` | {'int': 1860} |
| `execDaemonWindowPssKb` | {'int': 1860} |
| `kind` | {'str': 1860} |
| `playwrightServerPssKb` | {'int': 1860} |
| `playwrightWorkerPssKb` | {'int': 1860} |
| `sandHostPssKb` | {'int': 1860} |
| `sessionSyncPssKb` | {'int': 1860} |
| `supervisorPssKb` | {'int': 1860} |
| `uaGovernorPssKb` | {'int': 1860} |
| `unrecognizedNodeProcesses` | {'int': 1860} |
| `unrecognizedNodePssKb` | {'int': 1860} |
| `webBotAuthPssKb` | {'int': 1860} |
| `windowRouterPssKb` | {'int': 1860} |
| `xfcePanelPssKb` | {'int': 1860} |
| `xvfbPssKb` | {'int': 1860} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 474} |
| `kind` | {'str': 474} |
| `source` | {'str': 474} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1860 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
