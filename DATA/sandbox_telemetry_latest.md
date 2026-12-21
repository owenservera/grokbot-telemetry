# sandbox_telemetry_parse — 2026-12-21 18:36:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6807760 lines=14764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6642 |
| `process_role_sample` | 6642 |
| `store_fuse_start` | 1468 |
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
| `chromeBrowserPssKb` | {'int': 6642} |
| `chromeGpuPssKb` | {'int': 6642} |
| `chromeOtherPssKb` | {'int': 6642} |
| `chromeProcesses` | {'int': 6642} |
| `chromeProfiles` | {'int': 6642} |
| `chromeRendererMaxPssKb` | {'int': 6642} |
| `chromeRendererPssKb` | {'int': 6642} |
| `chromeRenderers` | {'int': 6642} |
| `chromeTabs` | {'int': 6642} |
| `chromeTabsProbedProfiles` | {'int': 6642} |
| `chromeUtilityPssKb` | {'int': 6642} |
| `desktopPssKb` | {'int': 6642} |
| `hostPssKb` | {'int': 6642} |
| `kind` | {'str': 6642} |
| `memAvailableKb` | {'int': 6642} |
| `memTotalKb` | {'int': 6642} |
| `otherPssKb` | {'int': 6642} |
| `processes` | {'int': 6642} |
| `pssFallbackProcesses` | {'int': 6642} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6642} |
| `boundedLogPssKb` | {'int': 6642} |
| `boxNodeOtherPssKb` | {'int': 6642} |
| `cookiePersistPssKb` | {'int': 6642} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6642} |
| `execDaemonWindowProcesses` | {'int': 6642} |
| `execDaemonWindowPssKb` | {'int': 6642} |
| `kind` | {'str': 6642} |
| `playwrightServerPssKb` | {'int': 6642} |
| `playwrightWorkerPssKb` | {'int': 6642} |
| `sandHostPssKb` | {'int': 6642} |
| `sessionSyncPssKb` | {'int': 6642} |
| `supervisorPssKb` | {'int': 6642} |
| `uaGovernorPssKb` | {'int': 6642} |
| `unrecognizedNodeProcesses` | {'int': 6642} |
| `unrecognizedNodePssKb` | {'int': 6642} |
| `webBotAuthPssKb` | {'int': 6642} |
| `windowRouterPssKb` | {'int': 6642} |
| `xfcePanelPssKb` | {'int': 6642} |
| `xvfbPssKb` | {'int': 6642} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1468} |
| `kind` | {'str': 1468} |
| `source` | {'str': 1468} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6642 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
