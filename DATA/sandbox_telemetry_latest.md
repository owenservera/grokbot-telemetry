# sandbox_telemetry_parse — 2026-12-15 20:45:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2943144 lines=6452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2870 |
| `process_role_sample` | 2870 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2870} |
| `chromeGpuPssKb` | {'int': 2870} |
| `chromeOtherPssKb` | {'int': 2870} |
| `chromeProcesses` | {'int': 2870} |
| `chromeProfiles` | {'int': 2870} |
| `chromeRendererMaxPssKb` | {'int': 2870} |
| `chromeRendererPssKb` | {'int': 2870} |
| `chromeRenderers` | {'int': 2870} |
| `chromeTabs` | {'int': 2870} |
| `chromeTabsProbedProfiles` | {'int': 2870} |
| `chromeUtilityPssKb` | {'int': 2870} |
| `desktopPssKb` | {'int': 2870} |
| `hostPssKb` | {'int': 2870} |
| `kind` | {'str': 2870} |
| `memAvailableKb` | {'int': 2870} |
| `memTotalKb` | {'int': 2870} |
| `otherPssKb` | {'int': 2870} |
| `processes` | {'int': 2870} |
| `pssFallbackProcesses` | {'int': 2870} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2870} |
| `boundedLogPssKb` | {'int': 2870} |
| `boxNodeOtherPssKb` | {'int': 2870} |
| `cookiePersistPssKb` | {'int': 2870} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2870} |
| `execDaemonWindowProcesses` | {'int': 2870} |
| `execDaemonWindowPssKb` | {'int': 2870} |
| `kind` | {'str': 2870} |
| `playwrightServerPssKb` | {'int': 2870} |
| `playwrightWorkerPssKb` | {'int': 2870} |
| `sandHostPssKb` | {'int': 2870} |
| `sessionSyncPssKb` | {'int': 2870} |
| `supervisorPssKb` | {'int': 2870} |
| `uaGovernorPssKb` | {'int': 2870} |
| `unrecognizedNodeProcesses` | {'int': 2870} |
| `unrecognizedNodePssKb` | {'int': 2870} |
| `webBotAuthPssKb` | {'int': 2870} |
| `windowRouterPssKb` | {'int': 2870} |
| `xfcePanelPssKb` | {'int': 2870} |
| `xvfbPssKb` | {'int': 2870} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2870 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
