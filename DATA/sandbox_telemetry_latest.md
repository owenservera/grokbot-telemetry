# sandbox_telemetry_parse — 2026-12-16 08:41:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3466089 lines=7579
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3379 |
| `process_role_sample` | 3379 |
| `store_fuse_start` | 811 |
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
| `chromeBrowserPssKb` | {'int': 3379} |
| `chromeGpuPssKb` | {'int': 3379} |
| `chromeOtherPssKb` | {'int': 3379} |
| `chromeProcesses` | {'int': 3379} |
| `chromeProfiles` | {'int': 3379} |
| `chromeRendererMaxPssKb` | {'int': 3379} |
| `chromeRendererPssKb` | {'int': 3379} |
| `chromeRenderers` | {'int': 3379} |
| `chromeTabs` | {'int': 3379} |
| `chromeTabsProbedProfiles` | {'int': 3379} |
| `chromeUtilityPssKb` | {'int': 3379} |
| `desktopPssKb` | {'int': 3379} |
| `hostPssKb` | {'int': 3379} |
| `kind` | {'str': 3379} |
| `memAvailableKb` | {'int': 3379} |
| `memTotalKb` | {'int': 3379} |
| `otherPssKb` | {'int': 3379} |
| `processes` | {'int': 3379} |
| `pssFallbackProcesses` | {'int': 3379} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3379} |
| `boundedLogPssKb` | {'int': 3379} |
| `boxNodeOtherPssKb` | {'int': 3379} |
| `cookiePersistPssKb` | {'int': 3379} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3379} |
| `execDaemonWindowProcesses` | {'int': 3379} |
| `execDaemonWindowPssKb` | {'int': 3379} |
| `kind` | {'str': 3379} |
| `playwrightServerPssKb` | {'int': 3379} |
| `playwrightWorkerPssKb` | {'int': 3379} |
| `sandHostPssKb` | {'int': 3379} |
| `sessionSyncPssKb` | {'int': 3379} |
| `supervisorPssKb` | {'int': 3379} |
| `uaGovernorPssKb` | {'int': 3379} |
| `unrecognizedNodeProcesses` | {'int': 3379} |
| `unrecognizedNodePssKb` | {'int': 3379} |
| `webBotAuthPssKb` | {'int': 3379} |
| `windowRouterPssKb` | {'int': 3379} |
| `xfcePanelPssKb` | {'int': 3379} |
| `xvfbPssKb` | {'int': 3379} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 811} |
| `kind` | {'str': 811} |
| `source` | {'str': 811} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3379 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
