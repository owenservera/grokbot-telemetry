# sandbox_telemetry_parse — 2026-12-16 11:30:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3580913 lines=7824
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3491 |
| `process_role_sample` | 3491 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3491} |
| `chromeGpuPssKb` | {'int': 3491} |
| `chromeOtherPssKb` | {'int': 3491} |
| `chromeProcesses` | {'int': 3491} |
| `chromeProfiles` | {'int': 3491} |
| `chromeRendererMaxPssKb` | {'int': 3491} |
| `chromeRendererPssKb` | {'int': 3491} |
| `chromeRenderers` | {'int': 3491} |
| `chromeTabs` | {'int': 3491} |
| `chromeTabsProbedProfiles` | {'int': 3491} |
| `chromeUtilityPssKb` | {'int': 3491} |
| `desktopPssKb` | {'int': 3491} |
| `hostPssKb` | {'int': 3491} |
| `kind` | {'str': 3491} |
| `memAvailableKb` | {'int': 3491} |
| `memTotalKb` | {'int': 3491} |
| `otherPssKb` | {'int': 3491} |
| `processes` | {'int': 3491} |
| `pssFallbackProcesses` | {'int': 3491} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3491} |
| `boundedLogPssKb` | {'int': 3491} |
| `boxNodeOtherPssKb` | {'int': 3491} |
| `cookiePersistPssKb` | {'int': 3491} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3491} |
| `execDaemonWindowProcesses` | {'int': 3491} |
| `execDaemonWindowPssKb` | {'int': 3491} |
| `kind` | {'str': 3491} |
| `playwrightServerPssKb` | {'int': 3491} |
| `playwrightWorkerPssKb` | {'int': 3491} |
| `sandHostPssKb` | {'int': 3491} |
| `sessionSyncPssKb` | {'int': 3491} |
| `supervisorPssKb` | {'int': 3491} |
| `uaGovernorPssKb` | {'int': 3491} |
| `unrecognizedNodeProcesses` | {'int': 3491} |
| `unrecognizedNodePssKb` | {'int': 3491} |
| `webBotAuthPssKb` | {'int': 3491} |
| `windowRouterPssKb` | {'int': 3491} |
| `xfcePanelPssKb` | {'int': 3491} |
| `xvfbPssKb` | {'int': 3491} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3491 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
