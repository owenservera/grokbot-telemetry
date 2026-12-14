# sandbox_telemetry_parse — 2026-12-14 15:59:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1712855 lines=3781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1673 |
| `process_role_sample` | 1673 |
| `store_fuse_start` | 427 |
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
| `chromeBrowserPssKb` | {'int': 1673} |
| `chromeGpuPssKb` | {'int': 1673} |
| `chromeOtherPssKb` | {'int': 1673} |
| `chromeProcesses` | {'int': 1673} |
| `chromeProfiles` | {'int': 1673} |
| `chromeRendererMaxPssKb` | {'int': 1673} |
| `chromeRendererPssKb` | {'int': 1673} |
| `chromeRenderers` | {'int': 1673} |
| `chromeTabs` | {'int': 1673} |
| `chromeTabsProbedProfiles` | {'int': 1673} |
| `chromeUtilityPssKb` | {'int': 1673} |
| `desktopPssKb` | {'int': 1673} |
| `hostPssKb` | {'int': 1673} |
| `kind` | {'str': 1673} |
| `memAvailableKb` | {'int': 1673} |
| `memTotalKb` | {'int': 1673} |
| `otherPssKb` | {'int': 1673} |
| `processes` | {'int': 1673} |
| `pssFallbackProcesses` | {'int': 1673} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1673} |
| `boundedLogPssKb` | {'int': 1673} |
| `boxNodeOtherPssKb` | {'int': 1673} |
| `cookiePersistPssKb` | {'int': 1673} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1673} |
| `execDaemonWindowProcesses` | {'int': 1673} |
| `execDaemonWindowPssKb` | {'int': 1673} |
| `kind` | {'str': 1673} |
| `playwrightServerPssKb` | {'int': 1673} |
| `playwrightWorkerPssKb` | {'int': 1673} |
| `sandHostPssKb` | {'int': 1673} |
| `sessionSyncPssKb` | {'int': 1673} |
| `supervisorPssKb` | {'int': 1673} |
| `uaGovernorPssKb` | {'int': 1673} |
| `unrecognizedNodeProcesses` | {'int': 1673} |
| `unrecognizedNodePssKb` | {'int': 1673} |
| `webBotAuthPssKb` | {'int': 1673} |
| `windowRouterPssKb` | {'int': 1673} |
| `xfcePanelPssKb` | {'int': 1673} |
| `xvfbPssKb` | {'int': 1673} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 427} |
| `kind` | {'str': 427} |
| `source` | {'str': 427} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1673 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
