# sandbox_telemetry_parse — 2026-12-17 23:32:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5228491 lines=11352
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5097 |
| `process_role_sample` | 5097 |
| `store_fuse_start` | 1148 |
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
| `chromeBrowserPssKb` | {'int': 5097} |
| `chromeGpuPssKb` | {'int': 5097} |
| `chromeOtherPssKb` | {'int': 5097} |
| `chromeProcesses` | {'int': 5097} |
| `chromeProfiles` | {'int': 5097} |
| `chromeRendererMaxPssKb` | {'int': 5097} |
| `chromeRendererPssKb` | {'int': 5097} |
| `chromeRenderers` | {'int': 5097} |
| `chromeTabs` | {'int': 5097} |
| `chromeTabsProbedProfiles` | {'int': 5097} |
| `chromeUtilityPssKb` | {'int': 5097} |
| `desktopPssKb` | {'int': 5097} |
| `hostPssKb` | {'int': 5097} |
| `kind` | {'str': 5097} |
| `memAvailableKb` | {'int': 5097} |
| `memTotalKb` | {'int': 5097} |
| `otherPssKb` | {'int': 5097} |
| `processes` | {'int': 5097} |
| `pssFallbackProcesses` | {'int': 5097} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5097} |
| `boundedLogPssKb` | {'int': 5097} |
| `boxNodeOtherPssKb` | {'int': 5097} |
| `cookiePersistPssKb` | {'int': 5097} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5097} |
| `execDaemonWindowProcesses` | {'int': 5097} |
| `execDaemonWindowPssKb` | {'int': 5097} |
| `kind` | {'str': 5097} |
| `playwrightServerPssKb` | {'int': 5097} |
| `playwrightWorkerPssKb` | {'int': 5097} |
| `sandHostPssKb` | {'int': 5097} |
| `sessionSyncPssKb` | {'int': 5097} |
| `supervisorPssKb` | {'int': 5097} |
| `uaGovernorPssKb` | {'int': 5097} |
| `unrecognizedNodeProcesses` | {'int': 5097} |
| `unrecognizedNodePssKb` | {'int': 5097} |
| `webBotAuthPssKb` | {'int': 5097} |
| `windowRouterPssKb` | {'int': 5097} |
| `xfcePanelPssKb` | {'int': 5097} |
| `xvfbPssKb` | {'int': 5097} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1148} |
| `kind` | {'str': 1148} |
| `source` | {'str': 1148} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5097 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
