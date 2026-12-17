# sandbox_telemetry_parse — 2026-12-17 08:15:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4541657 lines=9874
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4428 |
| `process_role_sample` | 4428 |
| `store_fuse_start` | 1008 |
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
| `chromeBrowserPssKb` | {'int': 4428} |
| `chromeGpuPssKb` | {'int': 4428} |
| `chromeOtherPssKb` | {'int': 4428} |
| `chromeProcesses` | {'int': 4428} |
| `chromeProfiles` | {'int': 4428} |
| `chromeRendererMaxPssKb` | {'int': 4428} |
| `chromeRendererPssKb` | {'int': 4428} |
| `chromeRenderers` | {'int': 4428} |
| `chromeTabs` | {'int': 4428} |
| `chromeTabsProbedProfiles` | {'int': 4428} |
| `chromeUtilityPssKb` | {'int': 4428} |
| `desktopPssKb` | {'int': 4428} |
| `hostPssKb` | {'int': 4428} |
| `kind` | {'str': 4428} |
| `memAvailableKb` | {'int': 4428} |
| `memTotalKb` | {'int': 4428} |
| `otherPssKb` | {'int': 4428} |
| `processes` | {'int': 4428} |
| `pssFallbackProcesses` | {'int': 4428} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4428} |
| `boundedLogPssKb` | {'int': 4428} |
| `boxNodeOtherPssKb` | {'int': 4428} |
| `cookiePersistPssKb` | {'int': 4428} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4428} |
| `execDaemonWindowProcesses` | {'int': 4428} |
| `execDaemonWindowPssKb` | {'int': 4428} |
| `kind` | {'str': 4428} |
| `playwrightServerPssKb` | {'int': 4428} |
| `playwrightWorkerPssKb` | {'int': 4428} |
| `sandHostPssKb` | {'int': 4428} |
| `sessionSyncPssKb` | {'int': 4428} |
| `supervisorPssKb` | {'int': 4428} |
| `uaGovernorPssKb` | {'int': 4428} |
| `unrecognizedNodeProcesses` | {'int': 4428} |
| `unrecognizedNodePssKb` | {'int': 4428} |
| `webBotAuthPssKb` | {'int': 4428} |
| `windowRouterPssKb` | {'int': 4428} |
| `xfcePanelPssKb` | {'int': 4428} |
| `xvfbPssKb` | {'int': 4428} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1008} |
| `kind` | {'str': 1008} |
| `source` | {'str': 1008} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4428 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
