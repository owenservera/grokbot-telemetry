# sandbox_telemetry_parse — 2026-12-23 07:30:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8354593 lines=18110
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8150 |
| `process_role_sample` | 8150 |
| `store_fuse_start` | 1798 |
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
| `chromeBrowserPssKb` | {'int': 8150} |
| `chromeGpuPssKb` | {'int': 8150} |
| `chromeOtherPssKb` | {'int': 8150} |
| `chromeProcesses` | {'int': 8150} |
| `chromeProfiles` | {'int': 8150} |
| `chromeRendererMaxPssKb` | {'int': 8150} |
| `chromeRendererPssKb` | {'int': 8150} |
| `chromeRenderers` | {'int': 8150} |
| `chromeTabs` | {'int': 8150} |
| `chromeTabsProbedProfiles` | {'int': 8150} |
| `chromeUtilityPssKb` | {'int': 8150} |
| `desktopPssKb` | {'int': 8150} |
| `hostPssKb` | {'int': 8150} |
| `kind` | {'str': 8150} |
| `memAvailableKb` | {'int': 8150} |
| `memTotalKb` | {'int': 8150} |
| `otherPssKb` | {'int': 8150} |
| `processes` | {'int': 8150} |
| `pssFallbackProcesses` | {'int': 8150} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8150} |
| `boundedLogPssKb` | {'int': 8150} |
| `boxNodeOtherPssKb` | {'int': 8150} |
| `cookiePersistPssKb` | {'int': 8150} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8150} |
| `execDaemonWindowProcesses` | {'int': 8150} |
| `execDaemonWindowPssKb` | {'int': 8150} |
| `kind` | {'str': 8150} |
| `playwrightServerPssKb` | {'int': 8150} |
| `playwrightWorkerPssKb` | {'int': 8150} |
| `sandHostPssKb` | {'int': 8150} |
| `sessionSyncPssKb` | {'int': 8150} |
| `supervisorPssKb` | {'int': 8150} |
| `uaGovernorPssKb` | {'int': 8150} |
| `unrecognizedNodeProcesses` | {'int': 8150} |
| `unrecognizedNodePssKb` | {'int': 8150} |
| `webBotAuthPssKb` | {'int': 8150} |
| `windowRouterPssKb` | {'int': 8150} |
| `xfcePanelPssKb` | {'int': 8150} |
| `xvfbPssKb` | {'int': 8150} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1798} |
| `kind` | {'str': 1798} |
| `source` | {'str': 1798} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8150 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
