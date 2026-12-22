# sandbox_telemetry_parse — 2026-12-22 17:20:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7750957 lines=16814
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7562 |
| `process_role_sample` | 7562 |
| `store_fuse_start` | 1678 |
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
| `chromeBrowserPssKb` | {'int': 7562} |
| `chromeGpuPssKb` | {'int': 7562} |
| `chromeOtherPssKb` | {'int': 7562} |
| `chromeProcesses` | {'int': 7562} |
| `chromeProfiles` | {'int': 7562} |
| `chromeRendererMaxPssKb` | {'int': 7562} |
| `chromeRendererPssKb` | {'int': 7562} |
| `chromeRenderers` | {'int': 7562} |
| `chromeTabs` | {'int': 7562} |
| `chromeTabsProbedProfiles` | {'int': 7562} |
| `chromeUtilityPssKb` | {'int': 7562} |
| `desktopPssKb` | {'int': 7562} |
| `hostPssKb` | {'int': 7562} |
| `kind` | {'str': 7562} |
| `memAvailableKb` | {'int': 7562} |
| `memTotalKb` | {'int': 7562} |
| `otherPssKb` | {'int': 7562} |
| `processes` | {'int': 7562} |
| `pssFallbackProcesses` | {'int': 7562} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7562} |
| `boundedLogPssKb` | {'int': 7562} |
| `boxNodeOtherPssKb` | {'int': 7562} |
| `cookiePersistPssKb` | {'int': 7562} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7562} |
| `execDaemonWindowProcesses` | {'int': 7562} |
| `execDaemonWindowPssKb` | {'int': 7562} |
| `kind` | {'str': 7562} |
| `playwrightServerPssKb` | {'int': 7562} |
| `playwrightWorkerPssKb` | {'int': 7562} |
| `sandHostPssKb` | {'int': 7562} |
| `sessionSyncPssKb` | {'int': 7562} |
| `supervisorPssKb` | {'int': 7562} |
| `uaGovernorPssKb` | {'int': 7562} |
| `unrecognizedNodeProcesses` | {'int': 7562} |
| `unrecognizedNodePssKb` | {'int': 7562} |
| `webBotAuthPssKb` | {'int': 7562} |
| `windowRouterPssKb` | {'int': 7562} |
| `xfcePanelPssKb` | {'int': 7562} |
| `xvfbPssKb` | {'int': 7562} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1678} |
| `kind` | {'str': 1678} |
| `source` | {'str': 1678} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7562 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
