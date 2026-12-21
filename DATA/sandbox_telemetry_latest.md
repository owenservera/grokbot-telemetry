# sandbox_telemetry_parse — 2026-12-21 16:20:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6704757 lines=14545
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6541 |
| `process_role_sample` | 6541 |
| `store_fuse_start` | 1451 |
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
| `chromeBrowserPssKb` | {'int': 6541} |
| `chromeGpuPssKb` | {'int': 6541} |
| `chromeOtherPssKb` | {'int': 6541} |
| `chromeProcesses` | {'int': 6541} |
| `chromeProfiles` | {'int': 6541} |
| `chromeRendererMaxPssKb` | {'int': 6541} |
| `chromeRendererPssKb` | {'int': 6541} |
| `chromeRenderers` | {'int': 6541} |
| `chromeTabs` | {'int': 6541} |
| `chromeTabsProbedProfiles` | {'int': 6541} |
| `chromeUtilityPssKb` | {'int': 6541} |
| `desktopPssKb` | {'int': 6541} |
| `hostPssKb` | {'int': 6541} |
| `kind` | {'str': 6541} |
| `memAvailableKb` | {'int': 6541} |
| `memTotalKb` | {'int': 6541} |
| `otherPssKb` | {'int': 6541} |
| `processes` | {'int': 6541} |
| `pssFallbackProcesses` | {'int': 6541} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6541} |
| `boundedLogPssKb` | {'int': 6541} |
| `boxNodeOtherPssKb` | {'int': 6541} |
| `cookiePersistPssKb` | {'int': 6541} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6541} |
| `execDaemonWindowProcesses` | {'int': 6541} |
| `execDaemonWindowPssKb` | {'int': 6541} |
| `kind` | {'str': 6541} |
| `playwrightServerPssKb` | {'int': 6541} |
| `playwrightWorkerPssKb` | {'int': 6541} |
| `sandHostPssKb` | {'int': 6541} |
| `sessionSyncPssKb` | {'int': 6541} |
| `supervisorPssKb` | {'int': 6541} |
| `uaGovernorPssKb` | {'int': 6541} |
| `unrecognizedNodeProcesses` | {'int': 6541} |
| `unrecognizedNodePssKb` | {'int': 6541} |
| `webBotAuthPssKb` | {'int': 6541} |
| `windowRouterPssKb` | {'int': 6541} |
| `xfcePanelPssKb` | {'int': 6541} |
| `xvfbPssKb` | {'int': 6541} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1451} |
| `kind` | {'str': 1451} |
| `source` | {'str': 1451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6541 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
