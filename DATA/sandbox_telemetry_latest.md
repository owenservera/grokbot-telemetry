# sandbox_telemetry_parse — 2026-12-15 22:02:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3010273 lines=6589
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2936 |
| `process_role_sample` | 2936 |
| `store_fuse_start` | 707 |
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
| `chromeBrowserPssKb` | {'int': 2936} |
| `chromeGpuPssKb` | {'int': 2936} |
| `chromeOtherPssKb` | {'int': 2936} |
| `chromeProcesses` | {'int': 2936} |
| `chromeProfiles` | {'int': 2936} |
| `chromeRendererMaxPssKb` | {'int': 2936} |
| `chromeRendererPssKb` | {'int': 2936} |
| `chromeRenderers` | {'int': 2936} |
| `chromeTabs` | {'int': 2936} |
| `chromeTabsProbedProfiles` | {'int': 2936} |
| `chromeUtilityPssKb` | {'int': 2936} |
| `desktopPssKb` | {'int': 2936} |
| `hostPssKb` | {'int': 2936} |
| `kind` | {'str': 2936} |
| `memAvailableKb` | {'int': 2936} |
| `memTotalKb` | {'int': 2936} |
| `otherPssKb` | {'int': 2936} |
| `processes` | {'int': 2936} |
| `pssFallbackProcesses` | {'int': 2936} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2936} |
| `boundedLogPssKb` | {'int': 2936} |
| `boxNodeOtherPssKb` | {'int': 2936} |
| `cookiePersistPssKb` | {'int': 2936} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2936} |
| `execDaemonWindowProcesses` | {'int': 2936} |
| `execDaemonWindowPssKb` | {'int': 2936} |
| `kind` | {'str': 2936} |
| `playwrightServerPssKb` | {'int': 2936} |
| `playwrightWorkerPssKb` | {'int': 2936} |
| `sandHostPssKb` | {'int': 2936} |
| `sessionSyncPssKb` | {'int': 2936} |
| `supervisorPssKb` | {'int': 2936} |
| `uaGovernorPssKb` | {'int': 2936} |
| `unrecognizedNodeProcesses` | {'int': 2936} |
| `unrecognizedNodePssKb` | {'int': 2936} |
| `webBotAuthPssKb` | {'int': 2936} |
| `windowRouterPssKb` | {'int': 2936} |
| `xfcePanelPssKb` | {'int': 2936} |
| `xvfbPssKb` | {'int': 2936} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 707} |
| `kind` | {'str': 707} |
| `source` | {'str': 707} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2936 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
