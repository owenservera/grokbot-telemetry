# sandbox_telemetry_parse — 2026-12-22 10:14:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7464992 lines=16193
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7284 |
| `process_role_sample` | 7284 |
| `store_fuse_start` | 1613 |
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
| `chromeBrowserPssKb` | {'int': 7284} |
| `chromeGpuPssKb` | {'int': 7284} |
| `chromeOtherPssKb` | {'int': 7284} |
| `chromeProcesses` | {'int': 7284} |
| `chromeProfiles` | {'int': 7284} |
| `chromeRendererMaxPssKb` | {'int': 7284} |
| `chromeRendererPssKb` | {'int': 7284} |
| `chromeRenderers` | {'int': 7284} |
| `chromeTabs` | {'int': 7284} |
| `chromeTabsProbedProfiles` | {'int': 7284} |
| `chromeUtilityPssKb` | {'int': 7284} |
| `desktopPssKb` | {'int': 7284} |
| `hostPssKb` | {'int': 7284} |
| `kind` | {'str': 7284} |
| `memAvailableKb` | {'int': 7284} |
| `memTotalKb` | {'int': 7284} |
| `otherPssKb` | {'int': 7284} |
| `processes` | {'int': 7284} |
| `pssFallbackProcesses` | {'int': 7284} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7284} |
| `boundedLogPssKb` | {'int': 7284} |
| `boxNodeOtherPssKb` | {'int': 7284} |
| `cookiePersistPssKb` | {'int': 7284} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7284} |
| `execDaemonWindowProcesses` | {'int': 7284} |
| `execDaemonWindowPssKb` | {'int': 7284} |
| `kind` | {'str': 7284} |
| `playwrightServerPssKb` | {'int': 7284} |
| `playwrightWorkerPssKb` | {'int': 7284} |
| `sandHostPssKb` | {'int': 7284} |
| `sessionSyncPssKb` | {'int': 7284} |
| `supervisorPssKb` | {'int': 7284} |
| `uaGovernorPssKb` | {'int': 7284} |
| `unrecognizedNodeProcesses` | {'int': 7284} |
| `unrecognizedNodePssKb` | {'int': 7284} |
| `webBotAuthPssKb` | {'int': 7284} |
| `windowRouterPssKb` | {'int': 7284} |
| `xfcePanelPssKb` | {'int': 7284} |
| `xvfbPssKb` | {'int': 7284} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1613} |
| `kind` | {'str': 1613} |
| `source` | {'str': 1613} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7284 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
