# sandbox_telemetry_parse — 2026-12-21 23:47:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7038360 lines=15260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6868 |
| `process_role_sample` | 6868 |
| `store_fuse_start` | 1512 |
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
| `chromeBrowserPssKb` | {'int': 6868} |
| `chromeGpuPssKb` | {'int': 6868} |
| `chromeOtherPssKb` | {'int': 6868} |
| `chromeProcesses` | {'int': 6868} |
| `chromeProfiles` | {'int': 6868} |
| `chromeRendererMaxPssKb` | {'int': 6868} |
| `chromeRendererPssKb` | {'int': 6868} |
| `chromeRenderers` | {'int': 6868} |
| `chromeTabs` | {'int': 6868} |
| `chromeTabsProbedProfiles` | {'int': 6868} |
| `chromeUtilityPssKb` | {'int': 6868} |
| `desktopPssKb` | {'int': 6868} |
| `hostPssKb` | {'int': 6868} |
| `kind` | {'str': 6868} |
| `memAvailableKb` | {'int': 6868} |
| `memTotalKb` | {'int': 6868} |
| `otherPssKb` | {'int': 6868} |
| `processes` | {'int': 6868} |
| `pssFallbackProcesses` | {'int': 6868} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6868} |
| `boundedLogPssKb` | {'int': 6868} |
| `boxNodeOtherPssKb` | {'int': 6868} |
| `cookiePersistPssKb` | {'int': 6868} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6868} |
| `execDaemonWindowProcesses` | {'int': 6868} |
| `execDaemonWindowPssKb` | {'int': 6868} |
| `kind` | {'str': 6868} |
| `playwrightServerPssKb` | {'int': 6868} |
| `playwrightWorkerPssKb` | {'int': 6868} |
| `sandHostPssKb` | {'int': 6868} |
| `sessionSyncPssKb` | {'int': 6868} |
| `supervisorPssKb` | {'int': 6868} |
| `uaGovernorPssKb` | {'int': 6868} |
| `unrecognizedNodeProcesses` | {'int': 6868} |
| `unrecognizedNodePssKb` | {'int': 6868} |
| `webBotAuthPssKb` | {'int': 6868} |
| `windowRouterPssKb` | {'int': 6868} |
| `xfcePanelPssKb` | {'int': 6868} |
| `xvfbPssKb` | {'int': 6868} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1512} |
| `kind` | {'str': 1512} |
| `source` | {'str': 1512} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6868 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
