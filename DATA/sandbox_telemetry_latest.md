# sandbox_telemetry_parse — 2026-12-21 16:57:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6735384 lines=14611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6571 |
| `process_role_sample` | 6571 |
| `store_fuse_start` | 1457 |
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
| `chromeBrowserPssKb` | {'int': 6571} |
| `chromeGpuPssKb` | {'int': 6571} |
| `chromeOtherPssKb` | {'int': 6571} |
| `chromeProcesses` | {'int': 6571} |
| `chromeProfiles` | {'int': 6571} |
| `chromeRendererMaxPssKb` | {'int': 6571} |
| `chromeRendererPssKb` | {'int': 6571} |
| `chromeRenderers` | {'int': 6571} |
| `chromeTabs` | {'int': 6571} |
| `chromeTabsProbedProfiles` | {'int': 6571} |
| `chromeUtilityPssKb` | {'int': 6571} |
| `desktopPssKb` | {'int': 6571} |
| `hostPssKb` | {'int': 6571} |
| `kind` | {'str': 6571} |
| `memAvailableKb` | {'int': 6571} |
| `memTotalKb` | {'int': 6571} |
| `otherPssKb` | {'int': 6571} |
| `processes` | {'int': 6571} |
| `pssFallbackProcesses` | {'int': 6571} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6571} |
| `boundedLogPssKb` | {'int': 6571} |
| `boxNodeOtherPssKb` | {'int': 6571} |
| `cookiePersistPssKb` | {'int': 6571} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6571} |
| `execDaemonWindowProcesses` | {'int': 6571} |
| `execDaemonWindowPssKb` | {'int': 6571} |
| `kind` | {'str': 6571} |
| `playwrightServerPssKb` | {'int': 6571} |
| `playwrightWorkerPssKb` | {'int': 6571} |
| `sandHostPssKb` | {'int': 6571} |
| `sessionSyncPssKb` | {'int': 6571} |
| `supervisorPssKb` | {'int': 6571} |
| `uaGovernorPssKb` | {'int': 6571} |
| `unrecognizedNodeProcesses` | {'int': 6571} |
| `unrecognizedNodePssKb` | {'int': 6571} |
| `webBotAuthPssKb` | {'int': 6571} |
| `windowRouterPssKb` | {'int': 6571} |
| `xfcePanelPssKb` | {'int': 6571} |
| `xvfbPssKb` | {'int': 6571} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1457} |
| `kind` | {'str': 1457} |
| `source` | {'str': 1457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6571 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
