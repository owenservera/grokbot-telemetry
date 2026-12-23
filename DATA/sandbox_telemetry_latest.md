# sandbox_telemetry_parse — 2026-12-23 07:28:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8353581 lines=18108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8149 |
| `process_role_sample` | 8149 |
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
| `chromeBrowserPssKb` | {'int': 8149} |
| `chromeGpuPssKb` | {'int': 8149} |
| `chromeOtherPssKb` | {'int': 8149} |
| `chromeProcesses` | {'int': 8149} |
| `chromeProfiles` | {'int': 8149} |
| `chromeRendererMaxPssKb` | {'int': 8149} |
| `chromeRendererPssKb` | {'int': 8149} |
| `chromeRenderers` | {'int': 8149} |
| `chromeTabs` | {'int': 8149} |
| `chromeTabsProbedProfiles` | {'int': 8149} |
| `chromeUtilityPssKb` | {'int': 8149} |
| `desktopPssKb` | {'int': 8149} |
| `hostPssKb` | {'int': 8149} |
| `kind` | {'str': 8149} |
| `memAvailableKb` | {'int': 8149} |
| `memTotalKb` | {'int': 8149} |
| `otherPssKb` | {'int': 8149} |
| `processes` | {'int': 8149} |
| `pssFallbackProcesses` | {'int': 8149} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8149} |
| `boundedLogPssKb` | {'int': 8149} |
| `boxNodeOtherPssKb` | {'int': 8149} |
| `cookiePersistPssKb` | {'int': 8149} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8149} |
| `execDaemonWindowProcesses` | {'int': 8149} |
| `execDaemonWindowPssKb` | {'int': 8149} |
| `kind` | {'str': 8149} |
| `playwrightServerPssKb` | {'int': 8149} |
| `playwrightWorkerPssKb` | {'int': 8149} |
| `sandHostPssKb` | {'int': 8149} |
| `sessionSyncPssKb` | {'int': 8149} |
| `supervisorPssKb` | {'int': 8149} |
| `uaGovernorPssKb` | {'int': 8149} |
| `unrecognizedNodeProcesses` | {'int': 8149} |
| `unrecognizedNodePssKb` | {'int': 8149} |
| `webBotAuthPssKb` | {'int': 8149} |
| `windowRouterPssKb` | {'int': 8149} |
| `xfcePanelPssKb` | {'int': 8149} |
| `xvfbPssKb` | {'int': 8149} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1798} |
| `kind` | {'str': 1798} |
| `source` | {'str': 1798} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8149 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
