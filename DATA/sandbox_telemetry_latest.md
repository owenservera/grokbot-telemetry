# sandbox_telemetry_parse — 2026-12-22 04:48:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7245098 lines=15712
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7070 |
| `process_role_sample` | 7070 |
| `store_fuse_start` | 1560 |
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
| `chromeBrowserPssKb` | {'int': 7070} |
| `chromeGpuPssKb` | {'int': 7070} |
| `chromeOtherPssKb` | {'int': 7070} |
| `chromeProcesses` | {'int': 7070} |
| `chromeProfiles` | {'int': 7070} |
| `chromeRendererMaxPssKb` | {'int': 7070} |
| `chromeRendererPssKb` | {'int': 7070} |
| `chromeRenderers` | {'int': 7070} |
| `chromeTabs` | {'int': 7070} |
| `chromeTabsProbedProfiles` | {'int': 7070} |
| `chromeUtilityPssKb` | {'int': 7070} |
| `desktopPssKb` | {'int': 7070} |
| `hostPssKb` | {'int': 7070} |
| `kind` | {'str': 7070} |
| `memAvailableKb` | {'int': 7070} |
| `memTotalKb` | {'int': 7070} |
| `otherPssKb` | {'int': 7070} |
| `processes` | {'int': 7070} |
| `pssFallbackProcesses` | {'int': 7070} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7070} |
| `boundedLogPssKb` | {'int': 7070} |
| `boxNodeOtherPssKb` | {'int': 7070} |
| `cookiePersistPssKb` | {'int': 7070} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7070} |
| `execDaemonWindowProcesses` | {'int': 7070} |
| `execDaemonWindowPssKb` | {'int': 7070} |
| `kind` | {'str': 7070} |
| `playwrightServerPssKb` | {'int': 7070} |
| `playwrightWorkerPssKb` | {'int': 7070} |
| `sandHostPssKb` | {'int': 7070} |
| `sessionSyncPssKb` | {'int': 7070} |
| `supervisorPssKb` | {'int': 7070} |
| `uaGovernorPssKb` | {'int': 7070} |
| `unrecognizedNodeProcesses` | {'int': 7070} |
| `unrecognizedNodePssKb` | {'int': 7070} |
| `webBotAuthPssKb` | {'int': 7070} |
| `windowRouterPssKb` | {'int': 7070} |
| `xfcePanelPssKb` | {'int': 7070} |
| `xvfbPssKb` | {'int': 7070} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1560} |
| `kind` | {'str': 1560} |
| `source` | {'str': 1560} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7070 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
