# sandbox_telemetry_parse — 2026-12-22 18:26:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7796204 lines=16912
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7606 |
| `process_role_sample` | 7606 |
| `store_fuse_start` | 1688 |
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
| `chromeBrowserPssKb` | {'int': 7606} |
| `chromeGpuPssKb` | {'int': 7606} |
| `chromeOtherPssKb` | {'int': 7606} |
| `chromeProcesses` | {'int': 7606} |
| `chromeProfiles` | {'int': 7606} |
| `chromeRendererMaxPssKb` | {'int': 7606} |
| `chromeRendererPssKb` | {'int': 7606} |
| `chromeRenderers` | {'int': 7606} |
| `chromeTabs` | {'int': 7606} |
| `chromeTabsProbedProfiles` | {'int': 7606} |
| `chromeUtilityPssKb` | {'int': 7606} |
| `desktopPssKb` | {'int': 7606} |
| `hostPssKb` | {'int': 7606} |
| `kind` | {'str': 7606} |
| `memAvailableKb` | {'int': 7606} |
| `memTotalKb` | {'int': 7606} |
| `otherPssKb` | {'int': 7606} |
| `processes` | {'int': 7606} |
| `pssFallbackProcesses` | {'int': 7606} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7606} |
| `boundedLogPssKb` | {'int': 7606} |
| `boxNodeOtherPssKb` | {'int': 7606} |
| `cookiePersistPssKb` | {'int': 7606} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7606} |
| `execDaemonWindowProcesses` | {'int': 7606} |
| `execDaemonWindowPssKb` | {'int': 7606} |
| `kind` | {'str': 7606} |
| `playwrightServerPssKb` | {'int': 7606} |
| `playwrightWorkerPssKb` | {'int': 7606} |
| `sandHostPssKb` | {'int': 7606} |
| `sessionSyncPssKb` | {'int': 7606} |
| `supervisorPssKb` | {'int': 7606} |
| `uaGovernorPssKb` | {'int': 7606} |
| `unrecognizedNodeProcesses` | {'int': 7606} |
| `unrecognizedNodePssKb` | {'int': 7606} |
| `webBotAuthPssKb` | {'int': 7606} |
| `windowRouterPssKb` | {'int': 7606} |
| `xfcePanelPssKb` | {'int': 7606} |
| `xvfbPssKb` | {'int': 7606} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1688} |
| `kind` | {'str': 1688} |
| `source` | {'str': 1688} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7606 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
