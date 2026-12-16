# sandbox_telemetry_parse — 2026-12-16 06:38:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3368721 lines=7372
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3284 |
| `process_role_sample` | 3284 |
| `store_fuse_start` | 794 |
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
| `chromeBrowserPssKb` | {'int': 3284} |
| `chromeGpuPssKb` | {'int': 3284} |
| `chromeOtherPssKb` | {'int': 3284} |
| `chromeProcesses` | {'int': 3284} |
| `chromeProfiles` | {'int': 3284} |
| `chromeRendererMaxPssKb` | {'int': 3284} |
| `chromeRendererPssKb` | {'int': 3284} |
| `chromeRenderers` | {'int': 3284} |
| `chromeTabs` | {'int': 3284} |
| `chromeTabsProbedProfiles` | {'int': 3284} |
| `chromeUtilityPssKb` | {'int': 3284} |
| `desktopPssKb` | {'int': 3284} |
| `hostPssKb` | {'int': 3284} |
| `kind` | {'str': 3284} |
| `memAvailableKb` | {'int': 3284} |
| `memTotalKb` | {'int': 3284} |
| `otherPssKb` | {'int': 3284} |
| `processes` | {'int': 3284} |
| `pssFallbackProcesses` | {'int': 3284} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3284} |
| `boundedLogPssKb` | {'int': 3284} |
| `boxNodeOtherPssKb` | {'int': 3284} |
| `cookiePersistPssKb` | {'int': 3284} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3284} |
| `execDaemonWindowProcesses` | {'int': 3284} |
| `execDaemonWindowPssKb` | {'int': 3284} |
| `kind` | {'str': 3284} |
| `playwrightServerPssKb` | {'int': 3284} |
| `playwrightWorkerPssKb` | {'int': 3284} |
| `sandHostPssKb` | {'int': 3284} |
| `sessionSyncPssKb` | {'int': 3284} |
| `supervisorPssKb` | {'int': 3284} |
| `uaGovernorPssKb` | {'int': 3284} |
| `unrecognizedNodeProcesses` | {'int': 3284} |
| `unrecognizedNodePssKb` | {'int': 3284} |
| `webBotAuthPssKb` | {'int': 3284} |
| `windowRouterPssKb` | {'int': 3284} |
| `xfcePanelPssKb` | {'int': 3284} |
| `xvfbPssKb` | {'int': 3284} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 794} |
| `kind` | {'str': 794} |
| `source` | {'str': 794} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3284 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
