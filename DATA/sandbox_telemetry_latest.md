# sandbox_telemetry_parse — 2026-12-21 14:20:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6619839 lines=14362
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6458 |
| `process_role_sample` | 6458 |
| `store_fuse_start` | 1434 |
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
| `chromeBrowserPssKb` | {'int': 6458} |
| `chromeGpuPssKb` | {'int': 6458} |
| `chromeOtherPssKb` | {'int': 6458} |
| `chromeProcesses` | {'int': 6458} |
| `chromeProfiles` | {'int': 6458} |
| `chromeRendererMaxPssKb` | {'int': 6458} |
| `chromeRendererPssKb` | {'int': 6458} |
| `chromeRenderers` | {'int': 6458} |
| `chromeTabs` | {'int': 6458} |
| `chromeTabsProbedProfiles` | {'int': 6458} |
| `chromeUtilityPssKb` | {'int': 6458} |
| `desktopPssKb` | {'int': 6458} |
| `hostPssKb` | {'int': 6458} |
| `kind` | {'str': 6458} |
| `memAvailableKb` | {'int': 6458} |
| `memTotalKb` | {'int': 6458} |
| `otherPssKb` | {'int': 6458} |
| `processes` | {'int': 6458} |
| `pssFallbackProcesses` | {'int': 6458} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6458} |
| `boundedLogPssKb` | {'int': 6458} |
| `boxNodeOtherPssKb` | {'int': 6458} |
| `cookiePersistPssKb` | {'int': 6458} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6458} |
| `execDaemonWindowProcesses` | {'int': 6458} |
| `execDaemonWindowPssKb` | {'int': 6458} |
| `kind` | {'str': 6458} |
| `playwrightServerPssKb` | {'int': 6458} |
| `playwrightWorkerPssKb` | {'int': 6458} |
| `sandHostPssKb` | {'int': 6458} |
| `sessionSyncPssKb` | {'int': 6458} |
| `supervisorPssKb` | {'int': 6458} |
| `uaGovernorPssKb` | {'int': 6458} |
| `unrecognizedNodeProcesses` | {'int': 6458} |
| `unrecognizedNodePssKb` | {'int': 6458} |
| `webBotAuthPssKb` | {'int': 6458} |
| `windowRouterPssKb` | {'int': 6458} |
| `xfcePanelPssKb` | {'int': 6458} |
| `xvfbPssKb` | {'int': 6458} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1434} |
| `kind` | {'str': 1434} |
| `source` | {'str': 1434} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6458 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
