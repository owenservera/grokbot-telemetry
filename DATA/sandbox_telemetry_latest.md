# sandbox_telemetry_parse — 2026-12-21 17:40:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6771024 lines=14685
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6606 |
| `process_role_sample` | 6606 |
| `store_fuse_start` | 1461 |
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
| `chromeBrowserPssKb` | {'int': 6606} |
| `chromeGpuPssKb` | {'int': 6606} |
| `chromeOtherPssKb` | {'int': 6606} |
| `chromeProcesses` | {'int': 6606} |
| `chromeProfiles` | {'int': 6606} |
| `chromeRendererMaxPssKb` | {'int': 6606} |
| `chromeRendererPssKb` | {'int': 6606} |
| `chromeRenderers` | {'int': 6606} |
| `chromeTabs` | {'int': 6606} |
| `chromeTabsProbedProfiles` | {'int': 6606} |
| `chromeUtilityPssKb` | {'int': 6606} |
| `desktopPssKb` | {'int': 6606} |
| `hostPssKb` | {'int': 6606} |
| `kind` | {'str': 6606} |
| `memAvailableKb` | {'int': 6606} |
| `memTotalKb` | {'int': 6606} |
| `otherPssKb` | {'int': 6606} |
| `processes` | {'int': 6606} |
| `pssFallbackProcesses` | {'int': 6606} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6606} |
| `boundedLogPssKb` | {'int': 6606} |
| `boxNodeOtherPssKb` | {'int': 6606} |
| `cookiePersistPssKb` | {'int': 6606} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6606} |
| `execDaemonWindowProcesses` | {'int': 6606} |
| `execDaemonWindowPssKb` | {'int': 6606} |
| `kind` | {'str': 6606} |
| `playwrightServerPssKb` | {'int': 6606} |
| `playwrightWorkerPssKb` | {'int': 6606} |
| `sandHostPssKb` | {'int': 6606} |
| `sessionSyncPssKb` | {'int': 6606} |
| `supervisorPssKb` | {'int': 6606} |
| `uaGovernorPssKb` | {'int': 6606} |
| `unrecognizedNodeProcesses` | {'int': 6606} |
| `unrecognizedNodePssKb` | {'int': 6606} |
| `webBotAuthPssKb` | {'int': 6606} |
| `windowRouterPssKb` | {'int': 6606} |
| `xfcePanelPssKb` | {'int': 6606} |
| `xvfbPssKb` | {'int': 6606} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1461} |
| `kind` | {'str': 1461} |
| `source` | {'str': 1461} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6606 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
