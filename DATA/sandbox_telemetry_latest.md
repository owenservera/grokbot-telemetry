# sandbox_telemetry_parse — 2026-12-15 13:32:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2633530 lines=5779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2569 |
| `process_role_sample` | 2569 |
| `store_fuse_start` | 633 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2569} |
| `chromeGpuPssKb` | {'int': 2569} |
| `chromeOtherPssKb` | {'int': 2569} |
| `chromeProcesses` | {'int': 2569} |
| `chromeProfiles` | {'int': 2569} |
| `chromeRendererMaxPssKb` | {'int': 2569} |
| `chromeRendererPssKb` | {'int': 2569} |
| `chromeRenderers` | {'int': 2569} |
| `chromeTabs` | {'int': 2569} |
| `chromeTabsProbedProfiles` | {'int': 2569} |
| `chromeUtilityPssKb` | {'int': 2569} |
| `desktopPssKb` | {'int': 2569} |
| `hostPssKb` | {'int': 2569} |
| `kind` | {'str': 2569} |
| `memAvailableKb` | {'int': 2569} |
| `memTotalKb` | {'int': 2569} |
| `otherPssKb` | {'int': 2569} |
| `processes` | {'int': 2569} |
| `pssFallbackProcesses` | {'int': 2569} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2569} |
| `boundedLogPssKb` | {'int': 2569} |
| `boxNodeOtherPssKb` | {'int': 2569} |
| `cookiePersistPssKb` | {'int': 2569} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2569} |
| `execDaemonWindowProcesses` | {'int': 2569} |
| `execDaemonWindowPssKb` | {'int': 2569} |
| `kind` | {'str': 2569} |
| `playwrightServerPssKb` | {'int': 2569} |
| `playwrightWorkerPssKb` | {'int': 2569} |
| `sandHostPssKb` | {'int': 2569} |
| `sessionSyncPssKb` | {'int': 2569} |
| `supervisorPssKb` | {'int': 2569} |
| `uaGovernorPssKb` | {'int': 2569} |
| `unrecognizedNodeProcesses` | {'int': 2569} |
| `unrecognizedNodePssKb` | {'int': 2569} |
| `webBotAuthPssKb` | {'int': 2569} |
| `windowRouterPssKb` | {'int': 2569} |
| `xfcePanelPssKb` | {'int': 2569} |
| `xvfbPssKb` | {'int': 2569} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2569 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
