# sandbox_telemetry_parse — 2026-12-21 15:48:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6684418 lines=14502
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6521 |
| `process_role_sample` | 6521 |
| `store_fuse_start` | 1448 |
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
| `chromeBrowserPssKb` | {'int': 6521} |
| `chromeGpuPssKb` | {'int': 6521} |
| `chromeOtherPssKb` | {'int': 6521} |
| `chromeProcesses` | {'int': 6521} |
| `chromeProfiles` | {'int': 6521} |
| `chromeRendererMaxPssKb` | {'int': 6521} |
| `chromeRendererPssKb` | {'int': 6521} |
| `chromeRenderers` | {'int': 6521} |
| `chromeTabs` | {'int': 6521} |
| `chromeTabsProbedProfiles` | {'int': 6521} |
| `chromeUtilityPssKb` | {'int': 6521} |
| `desktopPssKb` | {'int': 6521} |
| `hostPssKb` | {'int': 6521} |
| `kind` | {'str': 6521} |
| `memAvailableKb` | {'int': 6521} |
| `memTotalKb` | {'int': 6521} |
| `otherPssKb` | {'int': 6521} |
| `processes` | {'int': 6521} |
| `pssFallbackProcesses` | {'int': 6521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6521} |
| `boundedLogPssKb` | {'int': 6521} |
| `boxNodeOtherPssKb` | {'int': 6521} |
| `cookiePersistPssKb` | {'int': 6521} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6521} |
| `execDaemonWindowProcesses` | {'int': 6521} |
| `execDaemonWindowPssKb` | {'int': 6521} |
| `kind` | {'str': 6521} |
| `playwrightServerPssKb` | {'int': 6521} |
| `playwrightWorkerPssKb` | {'int': 6521} |
| `sandHostPssKb` | {'int': 6521} |
| `sessionSyncPssKb` | {'int': 6521} |
| `supervisorPssKb` | {'int': 6521} |
| `uaGovernorPssKb` | {'int': 6521} |
| `unrecognizedNodeProcesses` | {'int': 6521} |
| `unrecognizedNodePssKb` | {'int': 6521} |
| `webBotAuthPssKb` | {'int': 6521} |
| `windowRouterPssKb` | {'int': 6521} |
| `xfcePanelPssKb` | {'int': 6521} |
| `xvfbPssKb` | {'int': 6521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1448} |
| `kind` | {'str': 1448} |
| `source` | {'str': 1448} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
