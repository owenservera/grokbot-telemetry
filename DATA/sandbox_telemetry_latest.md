# sandbox_telemetry_parse — 2026-12-15 15:08:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2699383 lines=5923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2633 |
| `process_role_sample` | 2633 |
| `store_fuse_start` | 649 |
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
| `chromeBrowserPssKb` | {'int': 2633} |
| `chromeGpuPssKb` | {'int': 2633} |
| `chromeOtherPssKb` | {'int': 2633} |
| `chromeProcesses` | {'int': 2633} |
| `chromeProfiles` | {'int': 2633} |
| `chromeRendererMaxPssKb` | {'int': 2633} |
| `chromeRendererPssKb` | {'int': 2633} |
| `chromeRenderers` | {'int': 2633} |
| `chromeTabs` | {'int': 2633} |
| `chromeTabsProbedProfiles` | {'int': 2633} |
| `chromeUtilityPssKb` | {'int': 2633} |
| `desktopPssKb` | {'int': 2633} |
| `hostPssKb` | {'int': 2633} |
| `kind` | {'str': 2633} |
| `memAvailableKb` | {'int': 2633} |
| `memTotalKb` | {'int': 2633} |
| `otherPssKb` | {'int': 2633} |
| `processes` | {'int': 2633} |
| `pssFallbackProcesses` | {'int': 2633} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2633} |
| `boundedLogPssKb` | {'int': 2633} |
| `boxNodeOtherPssKb` | {'int': 2633} |
| `cookiePersistPssKb` | {'int': 2633} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2633} |
| `execDaemonWindowProcesses` | {'int': 2633} |
| `execDaemonWindowPssKb` | {'int': 2633} |
| `kind` | {'str': 2633} |
| `playwrightServerPssKb` | {'int': 2633} |
| `playwrightWorkerPssKb` | {'int': 2633} |
| `sandHostPssKb` | {'int': 2633} |
| `sessionSyncPssKb` | {'int': 2633} |
| `supervisorPssKb` | {'int': 2633} |
| `uaGovernorPssKb` | {'int': 2633} |
| `unrecognizedNodeProcesses` | {'int': 2633} |
| `unrecognizedNodePssKb` | {'int': 2633} |
| `webBotAuthPssKb` | {'int': 2633} |
| `windowRouterPssKb` | {'int': 2633} |
| `xfcePanelPssKb` | {'int': 2633} |
| `xvfbPssKb` | {'int': 2633} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 649} |
| `kind` | {'str': 649} |
| `source` | {'str': 649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2633 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
