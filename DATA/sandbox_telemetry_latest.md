# sandbox_telemetry_parse — 2026-12-16 00:43:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3127796 lines=6847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3050 |
| `process_role_sample` | 3050 |
| `store_fuse_start` | 737 |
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
| `chromeBrowserPssKb` | {'int': 3050} |
| `chromeGpuPssKb` | {'int': 3050} |
| `chromeOtherPssKb` | {'int': 3050} |
| `chromeProcesses` | {'int': 3050} |
| `chromeProfiles` | {'int': 3050} |
| `chromeRendererMaxPssKb` | {'int': 3050} |
| `chromeRendererPssKb` | {'int': 3050} |
| `chromeRenderers` | {'int': 3050} |
| `chromeTabs` | {'int': 3050} |
| `chromeTabsProbedProfiles` | {'int': 3050} |
| `chromeUtilityPssKb` | {'int': 3050} |
| `desktopPssKb` | {'int': 3050} |
| `hostPssKb` | {'int': 3050} |
| `kind` | {'str': 3050} |
| `memAvailableKb` | {'int': 3050} |
| `memTotalKb` | {'int': 3050} |
| `otherPssKb` | {'int': 3050} |
| `processes` | {'int': 3050} |
| `pssFallbackProcesses` | {'int': 3050} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3050} |
| `boundedLogPssKb` | {'int': 3050} |
| `boxNodeOtherPssKb` | {'int': 3050} |
| `cookiePersistPssKb` | {'int': 3050} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3050} |
| `execDaemonWindowProcesses` | {'int': 3050} |
| `execDaemonWindowPssKb` | {'int': 3050} |
| `kind` | {'str': 3050} |
| `playwrightServerPssKb` | {'int': 3050} |
| `playwrightWorkerPssKb` | {'int': 3050} |
| `sandHostPssKb` | {'int': 3050} |
| `sessionSyncPssKb` | {'int': 3050} |
| `supervisorPssKb` | {'int': 3050} |
| `uaGovernorPssKb` | {'int': 3050} |
| `unrecognizedNodeProcesses` | {'int': 3050} |
| `unrecognizedNodePssKb` | {'int': 3050} |
| `webBotAuthPssKb` | {'int': 3050} |
| `windowRouterPssKb` | {'int': 3050} |
| `xfcePanelPssKb` | {'int': 3050} |
| `xvfbPssKb` | {'int': 3050} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 737} |
| `kind` | {'str': 737} |
| `source` | {'str': 737} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3050 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
