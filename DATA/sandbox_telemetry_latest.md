# sandbox_telemetry_parse — 2026-12-17 15:33:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4878090 lines=10594
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4756 |
| `process_role_sample` | 4756 |
| `store_fuse_start` | 1072 |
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
| `chromeBrowserPssKb` | {'int': 4756} |
| `chromeGpuPssKb` | {'int': 4756} |
| `chromeOtherPssKb` | {'int': 4756} |
| `chromeProcesses` | {'int': 4756} |
| `chromeProfiles` | {'int': 4756} |
| `chromeRendererMaxPssKb` | {'int': 4756} |
| `chromeRendererPssKb` | {'int': 4756} |
| `chromeRenderers` | {'int': 4756} |
| `chromeTabs` | {'int': 4756} |
| `chromeTabsProbedProfiles` | {'int': 4756} |
| `chromeUtilityPssKb` | {'int': 4756} |
| `desktopPssKb` | {'int': 4756} |
| `hostPssKb` | {'int': 4756} |
| `kind` | {'str': 4756} |
| `memAvailableKb` | {'int': 4756} |
| `memTotalKb` | {'int': 4756} |
| `otherPssKb` | {'int': 4756} |
| `processes` | {'int': 4756} |
| `pssFallbackProcesses` | {'int': 4756} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4756} |
| `boundedLogPssKb` | {'int': 4756} |
| `boxNodeOtherPssKb` | {'int': 4756} |
| `cookiePersistPssKb` | {'int': 4756} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4756} |
| `execDaemonWindowProcesses` | {'int': 4756} |
| `execDaemonWindowPssKb` | {'int': 4756} |
| `kind` | {'str': 4756} |
| `playwrightServerPssKb` | {'int': 4756} |
| `playwrightWorkerPssKb` | {'int': 4756} |
| `sandHostPssKb` | {'int': 4756} |
| `sessionSyncPssKb` | {'int': 4756} |
| `supervisorPssKb` | {'int': 4756} |
| `uaGovernorPssKb` | {'int': 4756} |
| `unrecognizedNodeProcesses` | {'int': 4756} |
| `unrecognizedNodePssKb` | {'int': 4756} |
| `webBotAuthPssKb` | {'int': 4756} |
| `windowRouterPssKb` | {'int': 4756} |
| `xfcePanelPssKb` | {'int': 4756} |
| `xvfbPssKb` | {'int': 4756} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1072} |
| `kind` | {'str': 1072} |
| `source` | {'str': 1072} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4756 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
