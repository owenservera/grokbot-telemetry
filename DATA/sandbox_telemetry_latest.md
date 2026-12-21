# sandbox_telemetry_parse — 2026-12-21 19:50:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6858941 lines=14876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6692 |
| `process_role_sample` | 6692 |
| `store_fuse_start` | 1480 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6692} |
| `chromeGpuPssKb` | {'int': 6692} |
| `chromeOtherPssKb` | {'int': 6692} |
| `chromeProcesses` | {'int': 6692} |
| `chromeProfiles` | {'int': 6692} |
| `chromeRendererMaxPssKb` | {'int': 6692} |
| `chromeRendererPssKb` | {'int': 6692} |
| `chromeRenderers` | {'int': 6692} |
| `chromeTabs` | {'int': 6692} |
| `chromeTabsProbedProfiles` | {'int': 6692} |
| `chromeUtilityPssKb` | {'int': 6692} |
| `desktopPssKb` | {'int': 6692} |
| `hostPssKb` | {'int': 6692} |
| `kind` | {'str': 6692} |
| `memAvailableKb` | {'int': 6692} |
| `memTotalKb` | {'int': 6692} |
| `otherPssKb` | {'int': 6692} |
| `processes` | {'int': 6692} |
| `pssFallbackProcesses` | {'int': 6692} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6692} |
| `boundedLogPssKb` | {'int': 6692} |
| `boxNodeOtherPssKb` | {'int': 6692} |
| `cookiePersistPssKb` | {'int': 6692} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6692} |
| `execDaemonWindowProcesses` | {'int': 6692} |
| `execDaemonWindowPssKb` | {'int': 6692} |
| `kind` | {'str': 6692} |
| `playwrightServerPssKb` | {'int': 6692} |
| `playwrightWorkerPssKb` | {'int': 6692} |
| `sandHostPssKb` | {'int': 6692} |
| `sessionSyncPssKb` | {'int': 6692} |
| `supervisorPssKb` | {'int': 6692} |
| `uaGovernorPssKb` | {'int': 6692} |
| `unrecognizedNodeProcesses` | {'int': 6692} |
| `unrecognizedNodePssKb` | {'int': 6692} |
| `webBotAuthPssKb` | {'int': 6692} |
| `windowRouterPssKb` | {'int': 6692} |
| `xfcePanelPssKb` | {'int': 6692} |
| `xvfbPssKb` | {'int': 6692} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1480} |
| `kind` | {'str': 1480} |
| `source` | {'str': 1480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6692 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
