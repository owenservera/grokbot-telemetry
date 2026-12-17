# sandbox_telemetry_parse — 2026-12-17 08:43:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4565296 lines=9925
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4451 |
| `process_role_sample` | 4451 |
| `store_fuse_start` | 1013 |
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
| `chromeBrowserPssKb` | {'int': 4451} |
| `chromeGpuPssKb` | {'int': 4451} |
| `chromeOtherPssKb` | {'int': 4451} |
| `chromeProcesses` | {'int': 4451} |
| `chromeProfiles` | {'int': 4451} |
| `chromeRendererMaxPssKb` | {'int': 4451} |
| `chromeRendererPssKb` | {'int': 4451} |
| `chromeRenderers` | {'int': 4451} |
| `chromeTabs` | {'int': 4451} |
| `chromeTabsProbedProfiles` | {'int': 4451} |
| `chromeUtilityPssKb` | {'int': 4451} |
| `desktopPssKb` | {'int': 4451} |
| `hostPssKb` | {'int': 4451} |
| `kind` | {'str': 4451} |
| `memAvailableKb` | {'int': 4451} |
| `memTotalKb` | {'int': 4451} |
| `otherPssKb` | {'int': 4451} |
| `processes` | {'int': 4451} |
| `pssFallbackProcesses` | {'int': 4451} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4451} |
| `boundedLogPssKb` | {'int': 4451} |
| `boxNodeOtherPssKb` | {'int': 4451} |
| `cookiePersistPssKb` | {'int': 4451} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4451} |
| `execDaemonWindowProcesses` | {'int': 4451} |
| `execDaemonWindowPssKb` | {'int': 4451} |
| `kind` | {'str': 4451} |
| `playwrightServerPssKb` | {'int': 4451} |
| `playwrightWorkerPssKb` | {'int': 4451} |
| `sandHostPssKb` | {'int': 4451} |
| `sessionSyncPssKb` | {'int': 4451} |
| `supervisorPssKb` | {'int': 4451} |
| `uaGovernorPssKb` | {'int': 4451} |
| `unrecognizedNodeProcesses` | {'int': 4451} |
| `unrecognizedNodePssKb` | {'int': 4451} |
| `webBotAuthPssKb` | {'int': 4451} |
| `windowRouterPssKb` | {'int': 4451} |
| `xfcePanelPssKb` | {'int': 4451} |
| `xvfbPssKb` | {'int': 4451} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1013} |
| `kind` | {'str': 1013} |
| `source` | {'str': 1013} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4451 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
