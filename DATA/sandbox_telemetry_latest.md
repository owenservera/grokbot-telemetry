# sandbox_telemetry_parse — 2026-12-22 06:46:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7330860 lines=15897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7154 |
| `process_role_sample` | 7154 |
| `store_fuse_start` | 1577 |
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
| `chromeBrowserPssKb` | {'int': 7154} |
| `chromeGpuPssKb` | {'int': 7154} |
| `chromeOtherPssKb` | {'int': 7154} |
| `chromeProcesses` | {'int': 7154} |
| `chromeProfiles` | {'int': 7154} |
| `chromeRendererMaxPssKb` | {'int': 7154} |
| `chromeRendererPssKb` | {'int': 7154} |
| `chromeRenderers` | {'int': 7154} |
| `chromeTabs` | {'int': 7154} |
| `chromeTabsProbedProfiles` | {'int': 7154} |
| `chromeUtilityPssKb` | {'int': 7154} |
| `desktopPssKb` | {'int': 7154} |
| `hostPssKb` | {'int': 7154} |
| `kind` | {'str': 7154} |
| `memAvailableKb` | {'int': 7154} |
| `memTotalKb` | {'int': 7154} |
| `otherPssKb` | {'int': 7154} |
| `processes` | {'int': 7154} |
| `pssFallbackProcesses` | {'int': 7154} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7154} |
| `boundedLogPssKb` | {'int': 7154} |
| `boxNodeOtherPssKb` | {'int': 7154} |
| `cookiePersistPssKb` | {'int': 7154} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7154} |
| `execDaemonWindowProcesses` | {'int': 7154} |
| `execDaemonWindowPssKb` | {'int': 7154} |
| `kind` | {'str': 7154} |
| `playwrightServerPssKb` | {'int': 7154} |
| `playwrightWorkerPssKb` | {'int': 7154} |
| `sandHostPssKb` | {'int': 7154} |
| `sessionSyncPssKb` | {'int': 7154} |
| `supervisorPssKb` | {'int': 7154} |
| `uaGovernorPssKb` | {'int': 7154} |
| `unrecognizedNodeProcesses` | {'int': 7154} |
| `unrecognizedNodePssKb` | {'int': 7154} |
| `webBotAuthPssKb` | {'int': 7154} |
| `windowRouterPssKb` | {'int': 7154} |
| `xfcePanelPssKb` | {'int': 7154} |
| `xvfbPssKb` | {'int': 7154} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1577} |
| `kind` | {'str': 1577} |
| `source` | {'str': 1577} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7154 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
