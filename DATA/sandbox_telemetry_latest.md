# sandbox_telemetry_parse — 2026-12-22 06:34:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7324662 lines=15883
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7148 |
| `process_role_sample` | 7148 |
| `store_fuse_start` | 1575 |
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
| `chromeBrowserPssKb` | {'int': 7148} |
| `chromeGpuPssKb` | {'int': 7148} |
| `chromeOtherPssKb` | {'int': 7148} |
| `chromeProcesses` | {'int': 7148} |
| `chromeProfiles` | {'int': 7148} |
| `chromeRendererMaxPssKb` | {'int': 7148} |
| `chromeRendererPssKb` | {'int': 7148} |
| `chromeRenderers` | {'int': 7148} |
| `chromeTabs` | {'int': 7148} |
| `chromeTabsProbedProfiles` | {'int': 7148} |
| `chromeUtilityPssKb` | {'int': 7148} |
| `desktopPssKb` | {'int': 7148} |
| `hostPssKb` | {'int': 7148} |
| `kind` | {'str': 7148} |
| `memAvailableKb` | {'int': 7148} |
| `memTotalKb` | {'int': 7148} |
| `otherPssKb` | {'int': 7148} |
| `processes` | {'int': 7148} |
| `pssFallbackProcesses` | {'int': 7148} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7148} |
| `boundedLogPssKb` | {'int': 7148} |
| `boxNodeOtherPssKb` | {'int': 7148} |
| `cookiePersistPssKb` | {'int': 7148} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7148} |
| `execDaemonWindowProcesses` | {'int': 7148} |
| `execDaemonWindowPssKb` | {'int': 7148} |
| `kind` | {'str': 7148} |
| `playwrightServerPssKb` | {'int': 7148} |
| `playwrightWorkerPssKb` | {'int': 7148} |
| `sandHostPssKb` | {'int': 7148} |
| `sessionSyncPssKb` | {'int': 7148} |
| `supervisorPssKb` | {'int': 7148} |
| `uaGovernorPssKb` | {'int': 7148} |
| `unrecognizedNodeProcesses` | {'int': 7148} |
| `unrecognizedNodePssKb` | {'int': 7148} |
| `webBotAuthPssKb` | {'int': 7148} |
| `windowRouterPssKb` | {'int': 7148} |
| `xfcePanelPssKb` | {'int': 7148} |
| `xvfbPssKb` | {'int': 7148} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1575} |
| `kind` | {'str': 1575} |
| `source` | {'str': 1575} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7148 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
