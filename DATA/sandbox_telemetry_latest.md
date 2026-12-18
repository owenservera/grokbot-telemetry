# sandbox_telemetry_parse — 2026-12-18 08:24:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5623638 lines=12199
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5484 |
| `process_role_sample` | 5484 |
| `store_fuse_start` | 1221 |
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
| `chromeBrowserPssKb` | {'int': 5484} |
| `chromeGpuPssKb` | {'int': 5484} |
| `chromeOtherPssKb` | {'int': 5484} |
| `chromeProcesses` | {'int': 5484} |
| `chromeProfiles` | {'int': 5484} |
| `chromeRendererMaxPssKb` | {'int': 5484} |
| `chromeRendererPssKb` | {'int': 5484} |
| `chromeRenderers` | {'int': 5484} |
| `chromeTabs` | {'int': 5484} |
| `chromeTabsProbedProfiles` | {'int': 5484} |
| `chromeUtilityPssKb` | {'int': 5484} |
| `desktopPssKb` | {'int': 5484} |
| `hostPssKb` | {'int': 5484} |
| `kind` | {'str': 5484} |
| `memAvailableKb` | {'int': 5484} |
| `memTotalKb` | {'int': 5484} |
| `otherPssKb` | {'int': 5484} |
| `processes` | {'int': 5484} |
| `pssFallbackProcesses` | {'int': 5484} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5484} |
| `boundedLogPssKb` | {'int': 5484} |
| `boxNodeOtherPssKb` | {'int': 5484} |
| `cookiePersistPssKb` | {'int': 5484} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5484} |
| `execDaemonWindowProcesses` | {'int': 5484} |
| `execDaemonWindowPssKb` | {'int': 5484} |
| `kind` | {'str': 5484} |
| `playwrightServerPssKb` | {'int': 5484} |
| `playwrightWorkerPssKb` | {'int': 5484} |
| `sandHostPssKb` | {'int': 5484} |
| `sessionSyncPssKb` | {'int': 5484} |
| `supervisorPssKb` | {'int': 5484} |
| `uaGovernorPssKb` | {'int': 5484} |
| `unrecognizedNodeProcesses` | {'int': 5484} |
| `unrecognizedNodePssKb` | {'int': 5484} |
| `webBotAuthPssKb` | {'int': 5484} |
| `windowRouterPssKb` | {'int': 5484} |
| `xfcePanelPssKb` | {'int': 5484} |
| `xvfbPssKb` | {'int': 5484} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1221} |
| `kind` | {'str': 1221} |
| `source` | {'str': 1221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5484 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
