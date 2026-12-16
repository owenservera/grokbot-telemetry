# sandbox_telemetry_parse — 2026-12-16 23:41:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4144415 lines=9021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4041 |
| `process_role_sample` | 4041 |
| `store_fuse_start` | 929 |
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
| `chromeBrowserPssKb` | {'int': 4041} |
| `chromeGpuPssKb` | {'int': 4041} |
| `chromeOtherPssKb` | {'int': 4041} |
| `chromeProcesses` | {'int': 4041} |
| `chromeProfiles` | {'int': 4041} |
| `chromeRendererMaxPssKb` | {'int': 4041} |
| `chromeRendererPssKb` | {'int': 4041} |
| `chromeRenderers` | {'int': 4041} |
| `chromeTabs` | {'int': 4041} |
| `chromeTabsProbedProfiles` | {'int': 4041} |
| `chromeUtilityPssKb` | {'int': 4041} |
| `desktopPssKb` | {'int': 4041} |
| `hostPssKb` | {'int': 4041} |
| `kind` | {'str': 4041} |
| `memAvailableKb` | {'int': 4041} |
| `memTotalKb` | {'int': 4041} |
| `otherPssKb` | {'int': 4041} |
| `processes` | {'int': 4041} |
| `pssFallbackProcesses` | {'int': 4041} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4041} |
| `boundedLogPssKb` | {'int': 4041} |
| `boxNodeOtherPssKb` | {'int': 4041} |
| `cookiePersistPssKb` | {'int': 4041} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4041} |
| `execDaemonWindowProcesses` | {'int': 4041} |
| `execDaemonWindowPssKb` | {'int': 4041} |
| `kind` | {'str': 4041} |
| `playwrightServerPssKb` | {'int': 4041} |
| `playwrightWorkerPssKb` | {'int': 4041} |
| `sandHostPssKb` | {'int': 4041} |
| `sessionSyncPssKb` | {'int': 4041} |
| `supervisorPssKb` | {'int': 4041} |
| `uaGovernorPssKb` | {'int': 4041} |
| `unrecognizedNodeProcesses` | {'int': 4041} |
| `unrecognizedNodePssKb` | {'int': 4041} |
| `webBotAuthPssKb` | {'int': 4041} |
| `windowRouterPssKb` | {'int': 4041} |
| `xfcePanelPssKb` | {'int': 4041} |
| `xvfbPssKb` | {'int': 4041} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 929} |
| `kind` | {'str': 929} |
| `source` | {'str': 929} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4041 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
