# sandbox_telemetry_parse — 2026-12-18 16:23:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5948975 lines=12907
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5802 |
| `process_role_sample` | 5802 |
| `store_fuse_start` | 1293 |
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
| `chromeBrowserPssKb` | {'int': 5802} |
| `chromeGpuPssKb` | {'int': 5802} |
| `chromeOtherPssKb` | {'int': 5802} |
| `chromeProcesses` | {'int': 5802} |
| `chromeProfiles` | {'int': 5802} |
| `chromeRendererMaxPssKb` | {'int': 5802} |
| `chromeRendererPssKb` | {'int': 5802} |
| `chromeRenderers` | {'int': 5802} |
| `chromeTabs` | {'int': 5802} |
| `chromeTabsProbedProfiles` | {'int': 5802} |
| `chromeUtilityPssKb` | {'int': 5802} |
| `desktopPssKb` | {'int': 5802} |
| `hostPssKb` | {'int': 5802} |
| `kind` | {'str': 5802} |
| `memAvailableKb` | {'int': 5802} |
| `memTotalKb` | {'int': 5802} |
| `otherPssKb` | {'int': 5802} |
| `processes` | {'int': 5802} |
| `pssFallbackProcesses` | {'int': 5802} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5802} |
| `boundedLogPssKb` | {'int': 5802} |
| `boxNodeOtherPssKb` | {'int': 5802} |
| `cookiePersistPssKb` | {'int': 5802} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5802} |
| `execDaemonWindowProcesses` | {'int': 5802} |
| `execDaemonWindowPssKb` | {'int': 5802} |
| `kind` | {'str': 5802} |
| `playwrightServerPssKb` | {'int': 5802} |
| `playwrightWorkerPssKb` | {'int': 5802} |
| `sandHostPssKb` | {'int': 5802} |
| `sessionSyncPssKb` | {'int': 5802} |
| `supervisorPssKb` | {'int': 5802} |
| `uaGovernorPssKb` | {'int': 5802} |
| `unrecognizedNodeProcesses` | {'int': 5802} |
| `unrecognizedNodePssKb` | {'int': 5802} |
| `webBotAuthPssKb` | {'int': 5802} |
| `windowRouterPssKb` | {'int': 5802} |
| `xfcePanelPssKb` | {'int': 5802} |
| `xvfbPssKb` | {'int': 5802} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1293} |
| `kind` | {'str': 1293} |
| `source` | {'str': 1293} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5802 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
