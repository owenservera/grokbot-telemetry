# sandbox_telemetry_parse — 2026-12-15 14:35:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2676867 lines=5875
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2611 |
| `process_role_sample` | 2611 |
| `store_fuse_start` | 645 |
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
| `chromeBrowserPssKb` | {'int': 2611} |
| `chromeGpuPssKb` | {'int': 2611} |
| `chromeOtherPssKb` | {'int': 2611} |
| `chromeProcesses` | {'int': 2611} |
| `chromeProfiles` | {'int': 2611} |
| `chromeRendererMaxPssKb` | {'int': 2611} |
| `chromeRendererPssKb` | {'int': 2611} |
| `chromeRenderers` | {'int': 2611} |
| `chromeTabs` | {'int': 2611} |
| `chromeTabsProbedProfiles` | {'int': 2611} |
| `chromeUtilityPssKb` | {'int': 2611} |
| `desktopPssKb` | {'int': 2611} |
| `hostPssKb` | {'int': 2611} |
| `kind` | {'str': 2611} |
| `memAvailableKb` | {'int': 2611} |
| `memTotalKb` | {'int': 2611} |
| `otherPssKb` | {'int': 2611} |
| `processes` | {'int': 2611} |
| `pssFallbackProcesses` | {'int': 2611} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2611} |
| `boundedLogPssKb` | {'int': 2611} |
| `boxNodeOtherPssKb` | {'int': 2611} |
| `cookiePersistPssKb` | {'int': 2611} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2611} |
| `execDaemonWindowProcesses` | {'int': 2611} |
| `execDaemonWindowPssKb` | {'int': 2611} |
| `kind` | {'str': 2611} |
| `playwrightServerPssKb` | {'int': 2611} |
| `playwrightWorkerPssKb` | {'int': 2611} |
| `sandHostPssKb` | {'int': 2611} |
| `sessionSyncPssKb` | {'int': 2611} |
| `supervisorPssKb` | {'int': 2611} |
| `uaGovernorPssKb` | {'int': 2611} |
| `unrecognizedNodeProcesses` | {'int': 2611} |
| `unrecognizedNodePssKb` | {'int': 2611} |
| `webBotAuthPssKb` | {'int': 2611} |
| `windowRouterPssKb` | {'int': 2611} |
| `xfcePanelPssKb` | {'int': 2611} |
| `xvfbPssKb` | {'int': 2611} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 645} |
| `kind` | {'str': 645} |
| `source` | {'str': 645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2611 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
