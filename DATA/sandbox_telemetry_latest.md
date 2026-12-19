# sandbox_telemetry_parse — 2026-12-19 03:49:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6441648 lines=13975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6284 |
| `process_role_sample` | 6284 |
| `store_fuse_start` | 1397 |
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
| `chromeBrowserPssKb` | {'int': 6284} |
| `chromeGpuPssKb` | {'int': 6284} |
| `chromeOtherPssKb` | {'int': 6284} |
| `chromeProcesses` | {'int': 6284} |
| `chromeProfiles` | {'int': 6284} |
| `chromeRendererMaxPssKb` | {'int': 6284} |
| `chromeRendererPssKb` | {'int': 6284} |
| `chromeRenderers` | {'int': 6284} |
| `chromeTabs` | {'int': 6284} |
| `chromeTabsProbedProfiles` | {'int': 6284} |
| `chromeUtilityPssKb` | {'int': 6284} |
| `desktopPssKb` | {'int': 6284} |
| `hostPssKb` | {'int': 6284} |
| `kind` | {'str': 6284} |
| `memAvailableKb` | {'int': 6284} |
| `memTotalKb` | {'int': 6284} |
| `otherPssKb` | {'int': 6284} |
| `processes` | {'int': 6284} |
| `pssFallbackProcesses` | {'int': 6284} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6284} |
| `boundedLogPssKb` | {'int': 6284} |
| `boxNodeOtherPssKb` | {'int': 6284} |
| `cookiePersistPssKb` | {'int': 6284} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6284} |
| `execDaemonWindowProcesses` | {'int': 6284} |
| `execDaemonWindowPssKb` | {'int': 6284} |
| `kind` | {'str': 6284} |
| `playwrightServerPssKb` | {'int': 6284} |
| `playwrightWorkerPssKb` | {'int': 6284} |
| `sandHostPssKb` | {'int': 6284} |
| `sessionSyncPssKb` | {'int': 6284} |
| `supervisorPssKb` | {'int': 6284} |
| `uaGovernorPssKb` | {'int': 6284} |
| `unrecognizedNodeProcesses` | {'int': 6284} |
| `unrecognizedNodePssKb` | {'int': 6284} |
| `webBotAuthPssKb` | {'int': 6284} |
| `windowRouterPssKb` | {'int': 6284} |
| `xfcePanelPssKb` | {'int': 6284} |
| `xvfbPssKb` | {'int': 6284} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1397} |
| `kind` | {'str': 1397} |
| `source` | {'str': 1397} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6284 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
