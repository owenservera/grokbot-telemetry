# sandbox_telemetry_parse — 2026-12-21 14:30:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6629089 lines=14382
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6467 |
| `process_role_sample` | 6467 |
| `store_fuse_start` | 1436 |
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
| `chromeBrowserPssKb` | {'int': 6467} |
| `chromeGpuPssKb` | {'int': 6467} |
| `chromeOtherPssKb` | {'int': 6467} |
| `chromeProcesses` | {'int': 6467} |
| `chromeProfiles` | {'int': 6467} |
| `chromeRendererMaxPssKb` | {'int': 6467} |
| `chromeRendererPssKb` | {'int': 6467} |
| `chromeRenderers` | {'int': 6467} |
| `chromeTabs` | {'int': 6467} |
| `chromeTabsProbedProfiles` | {'int': 6467} |
| `chromeUtilityPssKb` | {'int': 6467} |
| `desktopPssKb` | {'int': 6467} |
| `hostPssKb` | {'int': 6467} |
| `kind` | {'str': 6467} |
| `memAvailableKb` | {'int': 6467} |
| `memTotalKb` | {'int': 6467} |
| `otherPssKb` | {'int': 6467} |
| `processes` | {'int': 6467} |
| `pssFallbackProcesses` | {'int': 6467} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6467} |
| `boundedLogPssKb` | {'int': 6467} |
| `boxNodeOtherPssKb` | {'int': 6467} |
| `cookiePersistPssKb` | {'int': 6467} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6467} |
| `execDaemonWindowProcesses` | {'int': 6467} |
| `execDaemonWindowPssKb` | {'int': 6467} |
| `kind` | {'str': 6467} |
| `playwrightServerPssKb` | {'int': 6467} |
| `playwrightWorkerPssKb` | {'int': 6467} |
| `sandHostPssKb` | {'int': 6467} |
| `sessionSyncPssKb` | {'int': 6467} |
| `supervisorPssKb` | {'int': 6467} |
| `uaGovernorPssKb` | {'int': 6467} |
| `unrecognizedNodeProcesses` | {'int': 6467} |
| `unrecognizedNodePssKb` | {'int': 6467} |
| `webBotAuthPssKb` | {'int': 6467} |
| `windowRouterPssKb` | {'int': 6467} |
| `xfcePanelPssKb` | {'int': 6467} |
| `xvfbPssKb` | {'int': 6467} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1436} |
| `kind` | {'str': 1436} |
| `source` | {'str': 1436} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6467 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
