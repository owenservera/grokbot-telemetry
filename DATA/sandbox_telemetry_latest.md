# sandbox_telemetry_parse — 2026-12-18 11:14:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5747956 lines=12463
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5606 |
| `process_role_sample` | 5606 |
| `store_fuse_start` | 1241 |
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
| `chromeBrowserPssKb` | {'int': 5606} |
| `chromeGpuPssKb` | {'int': 5606} |
| `chromeOtherPssKb` | {'int': 5606} |
| `chromeProcesses` | {'int': 5606} |
| `chromeProfiles` | {'int': 5606} |
| `chromeRendererMaxPssKb` | {'int': 5606} |
| `chromeRendererPssKb` | {'int': 5606} |
| `chromeRenderers` | {'int': 5606} |
| `chromeTabs` | {'int': 5606} |
| `chromeTabsProbedProfiles` | {'int': 5606} |
| `chromeUtilityPssKb` | {'int': 5606} |
| `desktopPssKb` | {'int': 5606} |
| `hostPssKb` | {'int': 5606} |
| `kind` | {'str': 5606} |
| `memAvailableKb` | {'int': 5606} |
| `memTotalKb` | {'int': 5606} |
| `otherPssKb` | {'int': 5606} |
| `processes` | {'int': 5606} |
| `pssFallbackProcesses` | {'int': 5606} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5606} |
| `boundedLogPssKb` | {'int': 5606} |
| `boxNodeOtherPssKb` | {'int': 5606} |
| `cookiePersistPssKb` | {'int': 5606} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5606} |
| `execDaemonWindowProcesses` | {'int': 5606} |
| `execDaemonWindowPssKb` | {'int': 5606} |
| `kind` | {'str': 5606} |
| `playwrightServerPssKb` | {'int': 5606} |
| `playwrightWorkerPssKb` | {'int': 5606} |
| `sandHostPssKb` | {'int': 5606} |
| `sessionSyncPssKb` | {'int': 5606} |
| `supervisorPssKb` | {'int': 5606} |
| `uaGovernorPssKb` | {'int': 5606} |
| `unrecognizedNodeProcesses` | {'int': 5606} |
| `unrecognizedNodePssKb` | {'int': 5606} |
| `webBotAuthPssKb` | {'int': 5606} |
| `windowRouterPssKb` | {'int': 5606} |
| `xfcePanelPssKb` | {'int': 5606} |
| `xvfbPssKb` | {'int': 5606} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1241} |
| `kind` | {'str': 1241} |
| `source` | {'str': 1241} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5606 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
