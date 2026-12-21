# sandbox_telemetry_parse — 2026-12-21 21:48:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6946418 lines=15061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6778 |
| `process_role_sample` | 6778 |
| `store_fuse_start` | 1493 |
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
| `chromeBrowserPssKb` | {'int': 6778} |
| `chromeGpuPssKb` | {'int': 6778} |
| `chromeOtherPssKb` | {'int': 6778} |
| `chromeProcesses` | {'int': 6778} |
| `chromeProfiles` | {'int': 6778} |
| `chromeRendererMaxPssKb` | {'int': 6778} |
| `chromeRendererPssKb` | {'int': 6778} |
| `chromeRenderers` | {'int': 6778} |
| `chromeTabs` | {'int': 6778} |
| `chromeTabsProbedProfiles` | {'int': 6778} |
| `chromeUtilityPssKb` | {'int': 6778} |
| `desktopPssKb` | {'int': 6778} |
| `hostPssKb` | {'int': 6778} |
| `kind` | {'str': 6778} |
| `memAvailableKb` | {'int': 6778} |
| `memTotalKb` | {'int': 6778} |
| `otherPssKb` | {'int': 6778} |
| `processes` | {'int': 6778} |
| `pssFallbackProcesses` | {'int': 6778} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6778} |
| `boundedLogPssKb` | {'int': 6778} |
| `boxNodeOtherPssKb` | {'int': 6778} |
| `cookiePersistPssKb` | {'int': 6778} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6778} |
| `execDaemonWindowProcesses` | {'int': 6778} |
| `execDaemonWindowPssKb` | {'int': 6778} |
| `kind` | {'str': 6778} |
| `playwrightServerPssKb` | {'int': 6778} |
| `playwrightWorkerPssKb` | {'int': 6778} |
| `sandHostPssKb` | {'int': 6778} |
| `sessionSyncPssKb` | {'int': 6778} |
| `supervisorPssKb` | {'int': 6778} |
| `uaGovernorPssKb` | {'int': 6778} |
| `unrecognizedNodeProcesses` | {'int': 6778} |
| `unrecognizedNodePssKb` | {'int': 6778} |
| `webBotAuthPssKb` | {'int': 6778} |
| `windowRouterPssKb` | {'int': 6778} |
| `xfcePanelPssKb` | {'int': 6778} |
| `xvfbPssKb` | {'int': 6778} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1493} |
| `kind` | {'str': 1493} |
| `source` | {'str': 1493} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6778 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
