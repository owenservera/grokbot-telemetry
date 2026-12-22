# sandbox_telemetry_parse — 2026-12-22 13:51:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7612001 lines=16511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7427 |
| `process_role_sample` | 7427 |
| `store_fuse_start` | 1645 |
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
| `chromeBrowserPssKb` | {'int': 7427} |
| `chromeGpuPssKb` | {'int': 7427} |
| `chromeOtherPssKb` | {'int': 7427} |
| `chromeProcesses` | {'int': 7427} |
| `chromeProfiles` | {'int': 7427} |
| `chromeRendererMaxPssKb` | {'int': 7427} |
| `chromeRendererPssKb` | {'int': 7427} |
| `chromeRenderers` | {'int': 7427} |
| `chromeTabs` | {'int': 7427} |
| `chromeTabsProbedProfiles` | {'int': 7427} |
| `chromeUtilityPssKb` | {'int': 7427} |
| `desktopPssKb` | {'int': 7427} |
| `hostPssKb` | {'int': 7427} |
| `kind` | {'str': 7427} |
| `memAvailableKb` | {'int': 7427} |
| `memTotalKb` | {'int': 7427} |
| `otherPssKb` | {'int': 7427} |
| `processes` | {'int': 7427} |
| `pssFallbackProcesses` | {'int': 7427} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7427} |
| `boundedLogPssKb` | {'int': 7427} |
| `boxNodeOtherPssKb` | {'int': 7427} |
| `cookiePersistPssKb` | {'int': 7427} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7427} |
| `execDaemonWindowProcesses` | {'int': 7427} |
| `execDaemonWindowPssKb` | {'int': 7427} |
| `kind` | {'str': 7427} |
| `playwrightServerPssKb` | {'int': 7427} |
| `playwrightWorkerPssKb` | {'int': 7427} |
| `sandHostPssKb` | {'int': 7427} |
| `sessionSyncPssKb` | {'int': 7427} |
| `supervisorPssKb` | {'int': 7427} |
| `uaGovernorPssKb` | {'int': 7427} |
| `unrecognizedNodeProcesses` | {'int': 7427} |
| `unrecognizedNodePssKb` | {'int': 7427} |
| `webBotAuthPssKb` | {'int': 7427} |
| `windowRouterPssKb` | {'int': 7427} |
| `xfcePanelPssKb` | {'int': 7427} |
| `xvfbPssKb` | {'int': 7427} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1645} |
| `kind` | {'str': 1645} |
| `source` | {'str': 1645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7427 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
