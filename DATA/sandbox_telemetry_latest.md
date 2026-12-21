# sandbox_telemetry_parse — 2026-12-21 15:58:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6687510 lines=14509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6524 |
| `process_role_sample` | 6524 |
| `store_fuse_start` | 1449 |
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
| `chromeBrowserPssKb` | {'int': 6524} |
| `chromeGpuPssKb` | {'int': 6524} |
| `chromeOtherPssKb` | {'int': 6524} |
| `chromeProcesses` | {'int': 6524} |
| `chromeProfiles` | {'int': 6524} |
| `chromeRendererMaxPssKb` | {'int': 6524} |
| `chromeRendererPssKb` | {'int': 6524} |
| `chromeRenderers` | {'int': 6524} |
| `chromeTabs` | {'int': 6524} |
| `chromeTabsProbedProfiles` | {'int': 6524} |
| `chromeUtilityPssKb` | {'int': 6524} |
| `desktopPssKb` | {'int': 6524} |
| `hostPssKb` | {'int': 6524} |
| `kind` | {'str': 6524} |
| `memAvailableKb` | {'int': 6524} |
| `memTotalKb` | {'int': 6524} |
| `otherPssKb` | {'int': 6524} |
| `processes` | {'int': 6524} |
| `pssFallbackProcesses` | {'int': 6524} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6524} |
| `boundedLogPssKb` | {'int': 6524} |
| `boxNodeOtherPssKb` | {'int': 6524} |
| `cookiePersistPssKb` | {'int': 6524} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6524} |
| `execDaemonWindowProcesses` | {'int': 6524} |
| `execDaemonWindowPssKb` | {'int': 6524} |
| `kind` | {'str': 6524} |
| `playwrightServerPssKb` | {'int': 6524} |
| `playwrightWorkerPssKb` | {'int': 6524} |
| `sandHostPssKb` | {'int': 6524} |
| `sessionSyncPssKb` | {'int': 6524} |
| `supervisorPssKb` | {'int': 6524} |
| `uaGovernorPssKb` | {'int': 6524} |
| `unrecognizedNodeProcesses` | {'int': 6524} |
| `unrecognizedNodePssKb` | {'int': 6524} |
| `webBotAuthPssKb` | {'int': 6524} |
| `windowRouterPssKb` | {'int': 6524} |
| `xfcePanelPssKb` | {'int': 6524} |
| `xvfbPssKb` | {'int': 6524} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1449} |
| `kind` | {'str': 1449} |
| `source` | {'str': 1449} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6524 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
