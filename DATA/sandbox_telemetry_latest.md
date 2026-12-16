# sandbox_telemetry_parse — 2026-12-16 04:23:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3278067 lines=7174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3196 |
| `process_role_sample` | 3196 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3196} |
| `chromeGpuPssKb` | {'int': 3196} |
| `chromeOtherPssKb` | {'int': 3196} |
| `chromeProcesses` | {'int': 3196} |
| `chromeProfiles` | {'int': 3196} |
| `chromeRendererMaxPssKb` | {'int': 3196} |
| `chromeRendererPssKb` | {'int': 3196} |
| `chromeRenderers` | {'int': 3196} |
| `chromeTabs` | {'int': 3196} |
| `chromeTabsProbedProfiles` | {'int': 3196} |
| `chromeUtilityPssKb` | {'int': 3196} |
| `desktopPssKb` | {'int': 3196} |
| `hostPssKb` | {'int': 3196} |
| `kind` | {'str': 3196} |
| `memAvailableKb` | {'int': 3196} |
| `memTotalKb` | {'int': 3196} |
| `otherPssKb` | {'int': 3196} |
| `processes` | {'int': 3196} |
| `pssFallbackProcesses` | {'int': 3196} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3196} |
| `boundedLogPssKb` | {'int': 3196} |
| `boxNodeOtherPssKb` | {'int': 3196} |
| `cookiePersistPssKb` | {'int': 3196} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3196} |
| `execDaemonWindowProcesses` | {'int': 3196} |
| `execDaemonWindowPssKb` | {'int': 3196} |
| `kind` | {'str': 3196} |
| `playwrightServerPssKb` | {'int': 3196} |
| `playwrightWorkerPssKb` | {'int': 3196} |
| `sandHostPssKb` | {'int': 3196} |
| `sessionSyncPssKb` | {'int': 3196} |
| `supervisorPssKb` | {'int': 3196} |
| `uaGovernorPssKb` | {'int': 3196} |
| `unrecognizedNodeProcesses` | {'int': 3196} |
| `unrecognizedNodePssKb` | {'int': 3196} |
| `webBotAuthPssKb` | {'int': 3196} |
| `windowRouterPssKb` | {'int': 3196} |
| `xfcePanelPssKb` | {'int': 3196} |
| `xvfbPssKb` | {'int': 3196} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3196 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
