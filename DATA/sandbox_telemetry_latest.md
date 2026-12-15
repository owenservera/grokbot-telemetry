# sandbox_telemetry_parse — 2026-12-15 20:48:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2946177 lines=6458
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2873 |
| `process_role_sample` | 2873 |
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
| `chromeBrowserPssKb` | {'int': 2873} |
| `chromeGpuPssKb` | {'int': 2873} |
| `chromeOtherPssKb` | {'int': 2873} |
| `chromeProcesses` | {'int': 2873} |
| `chromeProfiles` | {'int': 2873} |
| `chromeRendererMaxPssKb` | {'int': 2873} |
| `chromeRendererPssKb` | {'int': 2873} |
| `chromeRenderers` | {'int': 2873} |
| `chromeTabs` | {'int': 2873} |
| `chromeTabsProbedProfiles` | {'int': 2873} |
| `chromeUtilityPssKb` | {'int': 2873} |
| `desktopPssKb` | {'int': 2873} |
| `hostPssKb` | {'int': 2873} |
| `kind` | {'str': 2873} |
| `memAvailableKb` | {'int': 2873} |
| `memTotalKb` | {'int': 2873} |
| `otherPssKb` | {'int': 2873} |
| `processes` | {'int': 2873} |
| `pssFallbackProcesses` | {'int': 2873} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2873} |
| `boundedLogPssKb` | {'int': 2873} |
| `boxNodeOtherPssKb` | {'int': 2873} |
| `cookiePersistPssKb` | {'int': 2873} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2873} |
| `execDaemonWindowProcesses` | {'int': 2873} |
| `execDaemonWindowPssKb` | {'int': 2873} |
| `kind` | {'str': 2873} |
| `playwrightServerPssKb` | {'int': 2873} |
| `playwrightWorkerPssKb` | {'int': 2873} |
| `sandHostPssKb` | {'int': 2873} |
| `sessionSyncPssKb` | {'int': 2873} |
| `supervisorPssKb` | {'int': 2873} |
| `uaGovernorPssKb` | {'int': 2873} |
| `unrecognizedNodeProcesses` | {'int': 2873} |
| `unrecognizedNodePssKb` | {'int': 2873} |
| `webBotAuthPssKb` | {'int': 2873} |
| `windowRouterPssKb` | {'int': 2873} |
| `xfcePanelPssKb` | {'int': 2873} |
| `xvfbPssKb` | {'int': 2873} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2873 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
