# sandbox_telemetry_parse — 2026-12-17 12:14:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4728019 lines=10269
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4610 |
| `process_role_sample` | 4610 |
| `store_fuse_start` | 1039 |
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
| `chromeBrowserPssKb` | {'int': 4610} |
| `chromeGpuPssKb` | {'int': 4610} |
| `chromeOtherPssKb` | {'int': 4610} |
| `chromeProcesses` | {'int': 4610} |
| `chromeProfiles` | {'int': 4610} |
| `chromeRendererMaxPssKb` | {'int': 4610} |
| `chromeRendererPssKb` | {'int': 4610} |
| `chromeRenderers` | {'int': 4610} |
| `chromeTabs` | {'int': 4610} |
| `chromeTabsProbedProfiles` | {'int': 4610} |
| `chromeUtilityPssKb` | {'int': 4610} |
| `desktopPssKb` | {'int': 4610} |
| `hostPssKb` | {'int': 4610} |
| `kind` | {'str': 4610} |
| `memAvailableKb` | {'int': 4610} |
| `memTotalKb` | {'int': 4610} |
| `otherPssKb` | {'int': 4610} |
| `processes` | {'int': 4610} |
| `pssFallbackProcesses` | {'int': 4610} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4610} |
| `boundedLogPssKb` | {'int': 4610} |
| `boxNodeOtherPssKb` | {'int': 4610} |
| `cookiePersistPssKb` | {'int': 4610} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4610} |
| `execDaemonWindowProcesses` | {'int': 4610} |
| `execDaemonWindowPssKb` | {'int': 4610} |
| `kind` | {'str': 4610} |
| `playwrightServerPssKb` | {'int': 4610} |
| `playwrightWorkerPssKb` | {'int': 4610} |
| `sandHostPssKb` | {'int': 4610} |
| `sessionSyncPssKb` | {'int': 4610} |
| `supervisorPssKb` | {'int': 4610} |
| `uaGovernorPssKb` | {'int': 4610} |
| `unrecognizedNodeProcesses` | {'int': 4610} |
| `unrecognizedNodePssKb` | {'int': 4610} |
| `webBotAuthPssKb` | {'int': 4610} |
| `windowRouterPssKb` | {'int': 4610} |
| `xfcePanelPssKb` | {'int': 4610} |
| `xvfbPssKb` | {'int': 4610} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1039} |
| `kind` | {'str': 1039} |
| `source` | {'str': 1039} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4610 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
