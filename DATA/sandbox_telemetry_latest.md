# sandbox_telemetry_parse — 2026-12-21 11:01:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6615720 lines=14353
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6454 |
| `process_role_sample` | 6454 |
| `store_fuse_start` | 1433 |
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
| `chromeBrowserPssKb` | {'int': 6454} |
| `chromeGpuPssKb` | {'int': 6454} |
| `chromeOtherPssKb` | {'int': 6454} |
| `chromeProcesses` | {'int': 6454} |
| `chromeProfiles` | {'int': 6454} |
| `chromeRendererMaxPssKb` | {'int': 6454} |
| `chromeRendererPssKb` | {'int': 6454} |
| `chromeRenderers` | {'int': 6454} |
| `chromeTabs` | {'int': 6454} |
| `chromeTabsProbedProfiles` | {'int': 6454} |
| `chromeUtilityPssKb` | {'int': 6454} |
| `desktopPssKb` | {'int': 6454} |
| `hostPssKb` | {'int': 6454} |
| `kind` | {'str': 6454} |
| `memAvailableKb` | {'int': 6454} |
| `memTotalKb` | {'int': 6454} |
| `otherPssKb` | {'int': 6454} |
| `processes` | {'int': 6454} |
| `pssFallbackProcesses` | {'int': 6454} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6454} |
| `boundedLogPssKb` | {'int': 6454} |
| `boxNodeOtherPssKb` | {'int': 6454} |
| `cookiePersistPssKb` | {'int': 6454} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6454} |
| `execDaemonWindowProcesses` | {'int': 6454} |
| `execDaemonWindowPssKb` | {'int': 6454} |
| `kind` | {'str': 6454} |
| `playwrightServerPssKb` | {'int': 6454} |
| `playwrightWorkerPssKb` | {'int': 6454} |
| `sandHostPssKb` | {'int': 6454} |
| `sessionSyncPssKb` | {'int': 6454} |
| `supervisorPssKb` | {'int': 6454} |
| `uaGovernorPssKb` | {'int': 6454} |
| `unrecognizedNodeProcesses` | {'int': 6454} |
| `unrecognizedNodePssKb` | {'int': 6454} |
| `webBotAuthPssKb` | {'int': 6454} |
| `windowRouterPssKb` | {'int': 6454} |
| `xfcePanelPssKb` | {'int': 6454} |
| `xvfbPssKb` | {'int': 6454} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1433} |
| `kind` | {'str': 1433} |
| `source` | {'str': 1433} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6454 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
