# sandbox_telemetry_parse — 2026-12-18 22:25:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6202718 lines=13459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6050 |
| `process_role_sample` | 6050 |
| `store_fuse_start` | 1349 |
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
| `chromeBrowserPssKb` | {'int': 6050} |
| `chromeGpuPssKb` | {'int': 6050} |
| `chromeOtherPssKb` | {'int': 6050} |
| `chromeProcesses` | {'int': 6050} |
| `chromeProfiles` | {'int': 6050} |
| `chromeRendererMaxPssKb` | {'int': 6050} |
| `chromeRendererPssKb` | {'int': 6050} |
| `chromeRenderers` | {'int': 6050} |
| `chromeTabs` | {'int': 6050} |
| `chromeTabsProbedProfiles` | {'int': 6050} |
| `chromeUtilityPssKb` | {'int': 6050} |
| `desktopPssKb` | {'int': 6050} |
| `hostPssKb` | {'int': 6050} |
| `kind` | {'str': 6050} |
| `memAvailableKb` | {'int': 6050} |
| `memTotalKb` | {'int': 6050} |
| `otherPssKb` | {'int': 6050} |
| `processes` | {'int': 6050} |
| `pssFallbackProcesses` | {'int': 6050} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6050} |
| `boundedLogPssKb` | {'int': 6050} |
| `boxNodeOtherPssKb` | {'int': 6050} |
| `cookiePersistPssKb` | {'int': 6050} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6050} |
| `execDaemonWindowProcesses` | {'int': 6050} |
| `execDaemonWindowPssKb` | {'int': 6050} |
| `kind` | {'str': 6050} |
| `playwrightServerPssKb` | {'int': 6050} |
| `playwrightWorkerPssKb` | {'int': 6050} |
| `sandHostPssKb` | {'int': 6050} |
| `sessionSyncPssKb` | {'int': 6050} |
| `supervisorPssKb` | {'int': 6050} |
| `uaGovernorPssKb` | {'int': 6050} |
| `unrecognizedNodeProcesses` | {'int': 6050} |
| `unrecognizedNodePssKb` | {'int': 6050} |
| `webBotAuthPssKb` | {'int': 6050} |
| `windowRouterPssKb` | {'int': 6050} |
| `xfcePanelPssKb` | {'int': 6050} |
| `xvfbPssKb` | {'int': 6050} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1349} |
| `kind` | {'str': 1349} |
| `source` | {'str': 1349} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6050 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
