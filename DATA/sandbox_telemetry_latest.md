# sandbox_telemetry_parse — 2026-12-18 03:52:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5419563 lines=11760
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5284 |
| `process_role_sample` | 5284 |
| `store_fuse_start` | 1182 |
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
| `chromeBrowserPssKb` | {'int': 5284} |
| `chromeGpuPssKb` | {'int': 5284} |
| `chromeOtherPssKb` | {'int': 5284} |
| `chromeProcesses` | {'int': 5284} |
| `chromeProfiles` | {'int': 5284} |
| `chromeRendererMaxPssKb` | {'int': 5284} |
| `chromeRendererPssKb` | {'int': 5284} |
| `chromeRenderers` | {'int': 5284} |
| `chromeTabs` | {'int': 5284} |
| `chromeTabsProbedProfiles` | {'int': 5284} |
| `chromeUtilityPssKb` | {'int': 5284} |
| `desktopPssKb` | {'int': 5284} |
| `hostPssKb` | {'int': 5284} |
| `kind` | {'str': 5284} |
| `memAvailableKb` | {'int': 5284} |
| `memTotalKb` | {'int': 5284} |
| `otherPssKb` | {'int': 5284} |
| `processes` | {'int': 5284} |
| `pssFallbackProcesses` | {'int': 5284} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5284} |
| `boundedLogPssKb` | {'int': 5284} |
| `boxNodeOtherPssKb` | {'int': 5284} |
| `cookiePersistPssKb` | {'int': 5284} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5284} |
| `execDaemonWindowProcesses` | {'int': 5284} |
| `execDaemonWindowPssKb` | {'int': 5284} |
| `kind` | {'str': 5284} |
| `playwrightServerPssKb` | {'int': 5284} |
| `playwrightWorkerPssKb` | {'int': 5284} |
| `sandHostPssKb` | {'int': 5284} |
| `sessionSyncPssKb` | {'int': 5284} |
| `supervisorPssKb` | {'int': 5284} |
| `uaGovernorPssKb` | {'int': 5284} |
| `unrecognizedNodeProcesses` | {'int': 5284} |
| `unrecognizedNodePssKb` | {'int': 5284} |
| `webBotAuthPssKb` | {'int': 5284} |
| `windowRouterPssKb` | {'int': 5284} |
| `xfcePanelPssKb` | {'int': 5284} |
| `xvfbPssKb` | {'int': 5284} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1182} |
| `kind` | {'str': 1182} |
| `source` | {'str': 1182} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5284 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
