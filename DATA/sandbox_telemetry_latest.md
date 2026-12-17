# sandbox_telemetry_parse — 2026-12-17 23:23:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5223286 lines=11340
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5092 |
| `process_role_sample` | 5092 |
| `store_fuse_start` | 1146 |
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
| `chromeBrowserPssKb` | {'int': 5092} |
| `chromeGpuPssKb` | {'int': 5092} |
| `chromeOtherPssKb` | {'int': 5092} |
| `chromeProcesses` | {'int': 5092} |
| `chromeProfiles` | {'int': 5092} |
| `chromeRendererMaxPssKb` | {'int': 5092} |
| `chromeRendererPssKb` | {'int': 5092} |
| `chromeRenderers` | {'int': 5092} |
| `chromeTabs` | {'int': 5092} |
| `chromeTabsProbedProfiles` | {'int': 5092} |
| `chromeUtilityPssKb` | {'int': 5092} |
| `desktopPssKb` | {'int': 5092} |
| `hostPssKb` | {'int': 5092} |
| `kind` | {'str': 5092} |
| `memAvailableKb` | {'int': 5092} |
| `memTotalKb` | {'int': 5092} |
| `otherPssKb` | {'int': 5092} |
| `processes` | {'int': 5092} |
| `pssFallbackProcesses` | {'int': 5092} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5092} |
| `boundedLogPssKb` | {'int': 5092} |
| `boxNodeOtherPssKb` | {'int': 5092} |
| `cookiePersistPssKb` | {'int': 5092} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5092} |
| `execDaemonWindowProcesses` | {'int': 5092} |
| `execDaemonWindowPssKb` | {'int': 5092} |
| `kind` | {'str': 5092} |
| `playwrightServerPssKb` | {'int': 5092} |
| `playwrightWorkerPssKb` | {'int': 5092} |
| `sandHostPssKb` | {'int': 5092} |
| `sessionSyncPssKb` | {'int': 5092} |
| `supervisorPssKb` | {'int': 5092} |
| `uaGovernorPssKb` | {'int': 5092} |
| `unrecognizedNodeProcesses` | {'int': 5092} |
| `unrecognizedNodePssKb` | {'int': 5092} |
| `webBotAuthPssKb` | {'int': 5092} |
| `windowRouterPssKb` | {'int': 5092} |
| `xfcePanelPssKb` | {'int': 5092} |
| `xvfbPssKb` | {'int': 5092} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1146} |
| `kind` | {'str': 1146} |
| `source` | {'str': 1146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5092 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
