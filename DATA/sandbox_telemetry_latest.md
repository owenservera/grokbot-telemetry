# sandbox_telemetry_parse — 2026-12-16 04:17:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3271995 lines=7162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3190 |
| `process_role_sample` | 3190 |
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
| `chromeBrowserPssKb` | {'int': 3190} |
| `chromeGpuPssKb` | {'int': 3190} |
| `chromeOtherPssKb` | {'int': 3190} |
| `chromeProcesses` | {'int': 3190} |
| `chromeProfiles` | {'int': 3190} |
| `chromeRendererMaxPssKb` | {'int': 3190} |
| `chromeRendererPssKb` | {'int': 3190} |
| `chromeRenderers` | {'int': 3190} |
| `chromeTabs` | {'int': 3190} |
| `chromeTabsProbedProfiles` | {'int': 3190} |
| `chromeUtilityPssKb` | {'int': 3190} |
| `desktopPssKb` | {'int': 3190} |
| `hostPssKb` | {'int': 3190} |
| `kind` | {'str': 3190} |
| `memAvailableKb` | {'int': 3190} |
| `memTotalKb` | {'int': 3190} |
| `otherPssKb` | {'int': 3190} |
| `processes` | {'int': 3190} |
| `pssFallbackProcesses` | {'int': 3190} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3190} |
| `boundedLogPssKb` | {'int': 3190} |
| `boxNodeOtherPssKb` | {'int': 3190} |
| `cookiePersistPssKb` | {'int': 3190} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3190} |
| `execDaemonWindowProcesses` | {'int': 3190} |
| `execDaemonWindowPssKb` | {'int': 3190} |
| `kind` | {'str': 3190} |
| `playwrightServerPssKb` | {'int': 3190} |
| `playwrightWorkerPssKb` | {'int': 3190} |
| `sandHostPssKb` | {'int': 3190} |
| `sessionSyncPssKb` | {'int': 3190} |
| `supervisorPssKb` | {'int': 3190} |
| `uaGovernorPssKb` | {'int': 3190} |
| `unrecognizedNodeProcesses` | {'int': 3190} |
| `unrecognizedNodePssKb` | {'int': 3190} |
| `webBotAuthPssKb` | {'int': 3190} |
| `windowRouterPssKb` | {'int': 3190} |
| `xfcePanelPssKb` | {'int': 3190} |
| `xvfbPssKb` | {'int': 3190} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3190 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
