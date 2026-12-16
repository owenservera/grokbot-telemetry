# sandbox_telemetry_parse — 2026-12-16 18:40:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3908672 lines=8519
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3811 |
| `process_role_sample` | 3811 |
| `store_fuse_start` | 887 |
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
| `chromeBrowserPssKb` | {'int': 3811} |
| `chromeGpuPssKb` | {'int': 3811} |
| `chromeOtherPssKb` | {'int': 3811} |
| `chromeProcesses` | {'int': 3811} |
| `chromeProfiles` | {'int': 3811} |
| `chromeRendererMaxPssKb` | {'int': 3811} |
| `chromeRendererPssKb` | {'int': 3811} |
| `chromeRenderers` | {'int': 3811} |
| `chromeTabs` | {'int': 3811} |
| `chromeTabsProbedProfiles` | {'int': 3811} |
| `chromeUtilityPssKb` | {'int': 3811} |
| `desktopPssKb` | {'int': 3811} |
| `hostPssKb` | {'int': 3811} |
| `kind` | {'str': 3811} |
| `memAvailableKb` | {'int': 3811} |
| `memTotalKb` | {'int': 3811} |
| `otherPssKb` | {'int': 3811} |
| `processes` | {'int': 3811} |
| `pssFallbackProcesses` | {'int': 3811} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3811} |
| `boundedLogPssKb` | {'int': 3811} |
| `boxNodeOtherPssKb` | {'int': 3811} |
| `cookiePersistPssKb` | {'int': 3811} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3811} |
| `execDaemonWindowProcesses` | {'int': 3811} |
| `execDaemonWindowPssKb` | {'int': 3811} |
| `kind` | {'str': 3811} |
| `playwrightServerPssKb` | {'int': 3811} |
| `playwrightWorkerPssKb` | {'int': 3811} |
| `sandHostPssKb` | {'int': 3811} |
| `sessionSyncPssKb` | {'int': 3811} |
| `supervisorPssKb` | {'int': 3811} |
| `uaGovernorPssKb` | {'int': 3811} |
| `unrecognizedNodeProcesses` | {'int': 3811} |
| `unrecognizedNodePssKb` | {'int': 3811} |
| `webBotAuthPssKb` | {'int': 3811} |
| `windowRouterPssKb` | {'int': 3811} |
| `xfcePanelPssKb` | {'int': 3811} |
| `xvfbPssKb` | {'int': 3811} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 887} |
| `kind` | {'str': 887} |
| `source` | {'str': 887} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3811 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
