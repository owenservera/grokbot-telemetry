# sandbox_telemetry_parse — 2026-12-14 18:13:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1810533 lines=3993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1768 |
| `process_role_sample` | 1768 |
| `store_fuse_start` | 449 |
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
| `chromeBrowserPssKb` | {'int': 1768} |
| `chromeGpuPssKb` | {'int': 1768} |
| `chromeOtherPssKb` | {'int': 1768} |
| `chromeProcesses` | {'int': 1768} |
| `chromeProfiles` | {'int': 1768} |
| `chromeRendererMaxPssKb` | {'int': 1768} |
| `chromeRendererPssKb` | {'int': 1768} |
| `chromeRenderers` | {'int': 1768} |
| `chromeTabs` | {'int': 1768} |
| `chromeTabsProbedProfiles` | {'int': 1768} |
| `chromeUtilityPssKb` | {'int': 1768} |
| `desktopPssKb` | {'int': 1768} |
| `hostPssKb` | {'int': 1768} |
| `kind` | {'str': 1768} |
| `memAvailableKb` | {'int': 1768} |
| `memTotalKb` | {'int': 1768} |
| `otherPssKb` | {'int': 1768} |
| `processes` | {'int': 1768} |
| `pssFallbackProcesses` | {'int': 1768} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1768} |
| `boundedLogPssKb` | {'int': 1768} |
| `boxNodeOtherPssKb` | {'int': 1768} |
| `cookiePersistPssKb` | {'int': 1768} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1768} |
| `execDaemonWindowProcesses` | {'int': 1768} |
| `execDaemonWindowPssKb` | {'int': 1768} |
| `kind` | {'str': 1768} |
| `playwrightServerPssKb` | {'int': 1768} |
| `playwrightWorkerPssKb` | {'int': 1768} |
| `sandHostPssKb` | {'int': 1768} |
| `sessionSyncPssKb` | {'int': 1768} |
| `supervisorPssKb` | {'int': 1768} |
| `uaGovernorPssKb` | {'int': 1768} |
| `unrecognizedNodeProcesses` | {'int': 1768} |
| `unrecognizedNodePssKb` | {'int': 1768} |
| `webBotAuthPssKb` | {'int': 1768} |
| `windowRouterPssKb` | {'int': 1768} |
| `xfcePanelPssKb` | {'int': 1768} |
| `xvfbPssKb` | {'int': 1768} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 449} |
| `kind` | {'str': 449} |
| `source` | {'str': 449} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1768 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
