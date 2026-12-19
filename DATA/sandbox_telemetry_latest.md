# sandbox_telemetry_parse — 2026-12-19 04:38:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6471483 lines=14042
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6313 |
| `process_role_sample` | 6313 |
| `store_fuse_start` | 1406 |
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
| `chromeBrowserPssKb` | {'int': 6313} |
| `chromeGpuPssKb` | {'int': 6313} |
| `chromeOtherPssKb` | {'int': 6313} |
| `chromeProcesses` | {'int': 6313} |
| `chromeProfiles` | {'int': 6313} |
| `chromeRendererMaxPssKb` | {'int': 6313} |
| `chromeRendererPssKb` | {'int': 6313} |
| `chromeRenderers` | {'int': 6313} |
| `chromeTabs` | {'int': 6313} |
| `chromeTabsProbedProfiles` | {'int': 6313} |
| `chromeUtilityPssKb` | {'int': 6313} |
| `desktopPssKb` | {'int': 6313} |
| `hostPssKb` | {'int': 6313} |
| `kind` | {'str': 6313} |
| `memAvailableKb` | {'int': 6313} |
| `memTotalKb` | {'int': 6313} |
| `otherPssKb` | {'int': 6313} |
| `processes` | {'int': 6313} |
| `pssFallbackProcesses` | {'int': 6313} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6313} |
| `boundedLogPssKb` | {'int': 6313} |
| `boxNodeOtherPssKb` | {'int': 6313} |
| `cookiePersistPssKb` | {'int': 6313} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6313} |
| `execDaemonWindowProcesses` | {'int': 6313} |
| `execDaemonWindowPssKb` | {'int': 6313} |
| `kind` | {'str': 6313} |
| `playwrightServerPssKb` | {'int': 6313} |
| `playwrightWorkerPssKb` | {'int': 6313} |
| `sandHostPssKb` | {'int': 6313} |
| `sessionSyncPssKb` | {'int': 6313} |
| `supervisorPssKb` | {'int': 6313} |
| `uaGovernorPssKb` | {'int': 6313} |
| `unrecognizedNodeProcesses` | {'int': 6313} |
| `unrecognizedNodePssKb` | {'int': 6313} |
| `webBotAuthPssKb` | {'int': 6313} |
| `windowRouterPssKb` | {'int': 6313} |
| `xfcePanelPssKb` | {'int': 6313} |
| `xvfbPssKb` | {'int': 6313} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1406} |
| `kind` | {'str': 1406} |
| `source` | {'str': 1406} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6313 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
