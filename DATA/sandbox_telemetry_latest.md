# sandbox_telemetry_parse — 2026-12-15 17:43:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2809649 lines=6165
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2740 |
| `process_role_sample` | 2740 |
| `store_fuse_start` | 675 |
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
| `chromeBrowserPssKb` | {'int': 2740} |
| `chromeGpuPssKb` | {'int': 2740} |
| `chromeOtherPssKb` | {'int': 2740} |
| `chromeProcesses` | {'int': 2740} |
| `chromeProfiles` | {'int': 2740} |
| `chromeRendererMaxPssKb` | {'int': 2740} |
| `chromeRendererPssKb` | {'int': 2740} |
| `chromeRenderers` | {'int': 2740} |
| `chromeTabs` | {'int': 2740} |
| `chromeTabsProbedProfiles` | {'int': 2740} |
| `chromeUtilityPssKb` | {'int': 2740} |
| `desktopPssKb` | {'int': 2740} |
| `hostPssKb` | {'int': 2740} |
| `kind` | {'str': 2740} |
| `memAvailableKb` | {'int': 2740} |
| `memTotalKb` | {'int': 2740} |
| `otherPssKb` | {'int': 2740} |
| `processes` | {'int': 2740} |
| `pssFallbackProcesses` | {'int': 2740} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2740} |
| `boundedLogPssKb` | {'int': 2740} |
| `boxNodeOtherPssKb` | {'int': 2740} |
| `cookiePersistPssKb` | {'int': 2740} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2740} |
| `execDaemonWindowProcesses` | {'int': 2740} |
| `execDaemonWindowPssKb` | {'int': 2740} |
| `kind` | {'str': 2740} |
| `playwrightServerPssKb` | {'int': 2740} |
| `playwrightWorkerPssKb` | {'int': 2740} |
| `sandHostPssKb` | {'int': 2740} |
| `sessionSyncPssKb` | {'int': 2740} |
| `supervisorPssKb` | {'int': 2740} |
| `uaGovernorPssKb` | {'int': 2740} |
| `unrecognizedNodeProcesses` | {'int': 2740} |
| `unrecognizedNodePssKb` | {'int': 2740} |
| `webBotAuthPssKb` | {'int': 2740} |
| `windowRouterPssKb` | {'int': 2740} |
| `xfcePanelPssKb` | {'int': 2740} |
| `xvfbPssKb` | {'int': 2740} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 675} |
| `kind` | {'str': 675} |
| `source` | {'str': 675} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2740 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
