# sandbox_telemetry_parse — 2026-12-17 11:06:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4669638 lines=10145
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4553 |
| `process_role_sample` | 4553 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4553} |
| `chromeGpuPssKb` | {'int': 4553} |
| `chromeOtherPssKb` | {'int': 4553} |
| `chromeProcesses` | {'int': 4553} |
| `chromeProfiles` | {'int': 4553} |
| `chromeRendererMaxPssKb` | {'int': 4553} |
| `chromeRendererPssKb` | {'int': 4553} |
| `chromeRenderers` | {'int': 4553} |
| `chromeTabs` | {'int': 4553} |
| `chromeTabsProbedProfiles` | {'int': 4553} |
| `chromeUtilityPssKb` | {'int': 4553} |
| `desktopPssKb` | {'int': 4553} |
| `hostPssKb` | {'int': 4553} |
| `kind` | {'str': 4553} |
| `memAvailableKb` | {'int': 4553} |
| `memTotalKb` | {'int': 4553} |
| `otherPssKb` | {'int': 4553} |
| `processes` | {'int': 4553} |
| `pssFallbackProcesses` | {'int': 4553} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4553} |
| `boundedLogPssKb` | {'int': 4553} |
| `boxNodeOtherPssKb` | {'int': 4553} |
| `cookiePersistPssKb` | {'int': 4553} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4553} |
| `execDaemonWindowProcesses` | {'int': 4553} |
| `execDaemonWindowPssKb` | {'int': 4553} |
| `kind` | {'str': 4553} |
| `playwrightServerPssKb` | {'int': 4553} |
| `playwrightWorkerPssKb` | {'int': 4553} |
| `sandHostPssKb` | {'int': 4553} |
| `sessionSyncPssKb` | {'int': 4553} |
| `supervisorPssKb` | {'int': 4553} |
| `uaGovernorPssKb` | {'int': 4553} |
| `unrecognizedNodeProcesses` | {'int': 4553} |
| `unrecognizedNodePssKb` | {'int': 4553} |
| `webBotAuthPssKb` | {'int': 4553} |
| `windowRouterPssKb` | {'int': 4553} |
| `xfcePanelPssKb` | {'int': 4553} |
| `xvfbPssKb` | {'int': 4553} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4553 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
