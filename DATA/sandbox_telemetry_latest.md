# sandbox_telemetry_parse — 2026-12-17 17:19:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4959051 lines=10766
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4835 |
| `process_role_sample` | 4835 |
| `store_fuse_start` | 1086 |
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
| `chromeBrowserPssKb` | {'int': 4835} |
| `chromeGpuPssKb` | {'int': 4835} |
| `chromeOtherPssKb` | {'int': 4835} |
| `chromeProcesses` | {'int': 4835} |
| `chromeProfiles` | {'int': 4835} |
| `chromeRendererMaxPssKb` | {'int': 4835} |
| `chromeRendererPssKb` | {'int': 4835} |
| `chromeRenderers` | {'int': 4835} |
| `chromeTabs` | {'int': 4835} |
| `chromeTabsProbedProfiles` | {'int': 4835} |
| `chromeUtilityPssKb` | {'int': 4835} |
| `desktopPssKb` | {'int': 4835} |
| `hostPssKb` | {'int': 4835} |
| `kind` | {'str': 4835} |
| `memAvailableKb` | {'int': 4835} |
| `memTotalKb` | {'int': 4835} |
| `otherPssKb` | {'int': 4835} |
| `processes` | {'int': 4835} |
| `pssFallbackProcesses` | {'int': 4835} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4835} |
| `boundedLogPssKb` | {'int': 4835} |
| `boxNodeOtherPssKb` | {'int': 4835} |
| `cookiePersistPssKb` | {'int': 4835} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4835} |
| `execDaemonWindowProcesses` | {'int': 4835} |
| `execDaemonWindowPssKb` | {'int': 4835} |
| `kind` | {'str': 4835} |
| `playwrightServerPssKb` | {'int': 4835} |
| `playwrightWorkerPssKb` | {'int': 4835} |
| `sandHostPssKb` | {'int': 4835} |
| `sessionSyncPssKb` | {'int': 4835} |
| `supervisorPssKb` | {'int': 4835} |
| `uaGovernorPssKb` | {'int': 4835} |
| `unrecognizedNodeProcesses` | {'int': 4835} |
| `unrecognizedNodePssKb` | {'int': 4835} |
| `webBotAuthPssKb` | {'int': 4835} |
| `windowRouterPssKb` | {'int': 4835} |
| `xfcePanelPssKb` | {'int': 4835} |
| `xvfbPssKb` | {'int': 4835} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1086} |
| `kind` | {'str': 1086} |
| `source` | {'str': 1086} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4835 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
