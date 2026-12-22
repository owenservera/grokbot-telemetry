# sandbox_telemetry_parse — 2026-12-22 03:43:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7199018 lines=15611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7025 |
| `process_role_sample` | 7025 |
| `store_fuse_start` | 1549 |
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
| `chromeBrowserPssKb` | {'int': 7025} |
| `chromeGpuPssKb` | {'int': 7025} |
| `chromeOtherPssKb` | {'int': 7025} |
| `chromeProcesses` | {'int': 7025} |
| `chromeProfiles` | {'int': 7025} |
| `chromeRendererMaxPssKb` | {'int': 7025} |
| `chromeRendererPssKb` | {'int': 7025} |
| `chromeRenderers` | {'int': 7025} |
| `chromeTabs` | {'int': 7025} |
| `chromeTabsProbedProfiles` | {'int': 7025} |
| `chromeUtilityPssKb` | {'int': 7025} |
| `desktopPssKb` | {'int': 7025} |
| `hostPssKb` | {'int': 7025} |
| `kind` | {'str': 7025} |
| `memAvailableKb` | {'int': 7025} |
| `memTotalKb` | {'int': 7025} |
| `otherPssKb` | {'int': 7025} |
| `processes` | {'int': 7025} |
| `pssFallbackProcesses` | {'int': 7025} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7025} |
| `boundedLogPssKb` | {'int': 7025} |
| `boxNodeOtherPssKb` | {'int': 7025} |
| `cookiePersistPssKb` | {'int': 7025} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7025} |
| `execDaemonWindowProcesses` | {'int': 7025} |
| `execDaemonWindowPssKb` | {'int': 7025} |
| `kind` | {'str': 7025} |
| `playwrightServerPssKb` | {'int': 7025} |
| `playwrightWorkerPssKb` | {'int': 7025} |
| `sandHostPssKb` | {'int': 7025} |
| `sessionSyncPssKb` | {'int': 7025} |
| `supervisorPssKb` | {'int': 7025} |
| `uaGovernorPssKb` | {'int': 7025} |
| `unrecognizedNodeProcesses` | {'int': 7025} |
| `unrecognizedNodePssKb` | {'int': 7025} |
| `webBotAuthPssKb` | {'int': 7025} |
| `windowRouterPssKb` | {'int': 7025} |
| `xfcePanelPssKb` | {'int': 7025} |
| `xvfbPssKb` | {'int': 7025} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1549} |
| `kind` | {'str': 1549} |
| `source` | {'str': 1549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7025 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
