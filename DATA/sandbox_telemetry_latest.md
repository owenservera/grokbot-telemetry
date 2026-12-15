# sandbox_telemetry_parse — 2026-12-15 23:45:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3084496 lines=6752
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3008 |
| `process_role_sample` | 3008 |
| `store_fuse_start` | 726 |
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
| `chromeBrowserPssKb` | {'int': 3008} |
| `chromeGpuPssKb` | {'int': 3008} |
| `chromeOtherPssKb` | {'int': 3008} |
| `chromeProcesses` | {'int': 3008} |
| `chromeProfiles` | {'int': 3008} |
| `chromeRendererMaxPssKb` | {'int': 3008} |
| `chromeRendererPssKb` | {'int': 3008} |
| `chromeRenderers` | {'int': 3008} |
| `chromeTabs` | {'int': 3008} |
| `chromeTabsProbedProfiles` | {'int': 3008} |
| `chromeUtilityPssKb` | {'int': 3008} |
| `desktopPssKb` | {'int': 3008} |
| `hostPssKb` | {'int': 3008} |
| `kind` | {'str': 3008} |
| `memAvailableKb` | {'int': 3008} |
| `memTotalKb` | {'int': 3008} |
| `otherPssKb` | {'int': 3008} |
| `processes` | {'int': 3008} |
| `pssFallbackProcesses` | {'int': 3008} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3008} |
| `boundedLogPssKb` | {'int': 3008} |
| `boxNodeOtherPssKb` | {'int': 3008} |
| `cookiePersistPssKb` | {'int': 3008} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3008} |
| `execDaemonWindowProcesses` | {'int': 3008} |
| `execDaemonWindowPssKb` | {'int': 3008} |
| `kind` | {'str': 3008} |
| `playwrightServerPssKb` | {'int': 3008} |
| `playwrightWorkerPssKb` | {'int': 3008} |
| `sandHostPssKb` | {'int': 3008} |
| `sessionSyncPssKb` | {'int': 3008} |
| `supervisorPssKb` | {'int': 3008} |
| `uaGovernorPssKb` | {'int': 3008} |
| `unrecognizedNodeProcesses` | {'int': 3008} |
| `unrecognizedNodePssKb` | {'int': 3008} |
| `webBotAuthPssKb` | {'int': 3008} |
| `windowRouterPssKb` | {'int': 3008} |
| `xfcePanelPssKb` | {'int': 3008} |
| `xvfbPssKb` | {'int': 3008} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 726} |
| `kind` | {'str': 726} |
| `source` | {'str': 726} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3008 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
