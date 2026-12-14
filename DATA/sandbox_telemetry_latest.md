# sandbox_telemetry_parse — 2026-12-14 16:29:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1740379 lines=3838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1700 |
| `process_role_sample` | 1700 |
| `store_fuse_start` | 430 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1700} |
| `chromeGpuPssKb` | {'int': 1700} |
| `chromeOtherPssKb` | {'int': 1700} |
| `chromeProcesses` | {'int': 1700} |
| `chromeProfiles` | {'int': 1700} |
| `chromeRendererMaxPssKb` | {'int': 1700} |
| `chromeRendererPssKb` | {'int': 1700} |
| `chromeRenderers` | {'int': 1700} |
| `chromeTabs` | {'int': 1700} |
| `chromeTabsProbedProfiles` | {'int': 1700} |
| `chromeUtilityPssKb` | {'int': 1700} |
| `desktopPssKb` | {'int': 1700} |
| `hostPssKb` | {'int': 1700} |
| `kind` | {'str': 1700} |
| `memAvailableKb` | {'int': 1700} |
| `memTotalKb` | {'int': 1700} |
| `otherPssKb` | {'int': 1700} |
| `processes` | {'int': 1700} |
| `pssFallbackProcesses` | {'int': 1700} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1700} |
| `boundedLogPssKb` | {'int': 1700} |
| `boxNodeOtherPssKb` | {'int': 1700} |
| `cookiePersistPssKb` | {'int': 1700} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1700} |
| `execDaemonWindowProcesses` | {'int': 1700} |
| `execDaemonWindowPssKb` | {'int': 1700} |
| `kind` | {'str': 1700} |
| `playwrightServerPssKb` | {'int': 1700} |
| `playwrightWorkerPssKb` | {'int': 1700} |
| `sandHostPssKb` | {'int': 1700} |
| `sessionSyncPssKb` | {'int': 1700} |
| `supervisorPssKb` | {'int': 1700} |
| `uaGovernorPssKb` | {'int': 1700} |
| `unrecognizedNodeProcesses` | {'int': 1700} |
| `unrecognizedNodePssKb` | {'int': 1700} |
| `webBotAuthPssKb` | {'int': 1700} |
| `windowRouterPssKb` | {'int': 1700} |
| `xfcePanelPssKb` | {'int': 1700} |
| `xvfbPssKb` | {'int': 1700} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 430} |
| `kind` | {'str': 430} |
| `source` | {'str': 430} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1700 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
