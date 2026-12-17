# sandbox_telemetry_parse — 2026-12-17 22:56:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5202840 lines=11297
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5072 |
| `process_role_sample` | 5072 |
| `store_fuse_start` | 1143 |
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
| `chromeBrowserPssKb` | {'int': 5072} |
| `chromeGpuPssKb` | {'int': 5072} |
| `chromeOtherPssKb` | {'int': 5072} |
| `chromeProcesses` | {'int': 5072} |
| `chromeProfiles` | {'int': 5072} |
| `chromeRendererMaxPssKb` | {'int': 5072} |
| `chromeRendererPssKb` | {'int': 5072} |
| `chromeRenderers` | {'int': 5072} |
| `chromeTabs` | {'int': 5072} |
| `chromeTabsProbedProfiles` | {'int': 5072} |
| `chromeUtilityPssKb` | {'int': 5072} |
| `desktopPssKb` | {'int': 5072} |
| `hostPssKb` | {'int': 5072} |
| `kind` | {'str': 5072} |
| `memAvailableKb` | {'int': 5072} |
| `memTotalKb` | {'int': 5072} |
| `otherPssKb` | {'int': 5072} |
| `processes` | {'int': 5072} |
| `pssFallbackProcesses` | {'int': 5072} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5072} |
| `boundedLogPssKb` | {'int': 5072} |
| `boxNodeOtherPssKb` | {'int': 5072} |
| `cookiePersistPssKb` | {'int': 5072} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5072} |
| `execDaemonWindowProcesses` | {'int': 5072} |
| `execDaemonWindowPssKb` | {'int': 5072} |
| `kind` | {'str': 5072} |
| `playwrightServerPssKb` | {'int': 5072} |
| `playwrightWorkerPssKb` | {'int': 5072} |
| `sandHostPssKb` | {'int': 5072} |
| `sessionSyncPssKb` | {'int': 5072} |
| `supervisorPssKb` | {'int': 5072} |
| `uaGovernorPssKb` | {'int': 5072} |
| `unrecognizedNodeProcesses` | {'int': 5072} |
| `unrecognizedNodePssKb` | {'int': 5072} |
| `webBotAuthPssKb` | {'int': 5072} |
| `windowRouterPssKb` | {'int': 5072} |
| `xfcePanelPssKb` | {'int': 5072} |
| `xvfbPssKb` | {'int': 5072} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1143} |
| `kind` | {'str': 1143} |
| `source` | {'str': 1143} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5072 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
