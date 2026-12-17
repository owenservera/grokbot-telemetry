# sandbox_telemetry_parse — 2026-12-17 16:23:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4912135 lines=10669
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4789 |
| `process_role_sample` | 4789 |
| `store_fuse_start` | 1081 |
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
| `chromeBrowserPssKb` | {'int': 4789} |
| `chromeGpuPssKb` | {'int': 4789} |
| `chromeOtherPssKb` | {'int': 4789} |
| `chromeProcesses` | {'int': 4789} |
| `chromeProfiles` | {'int': 4789} |
| `chromeRendererMaxPssKb` | {'int': 4789} |
| `chromeRendererPssKb` | {'int': 4789} |
| `chromeRenderers` | {'int': 4789} |
| `chromeTabs` | {'int': 4789} |
| `chromeTabsProbedProfiles` | {'int': 4789} |
| `chromeUtilityPssKb` | {'int': 4789} |
| `desktopPssKb` | {'int': 4789} |
| `hostPssKb` | {'int': 4789} |
| `kind` | {'str': 4789} |
| `memAvailableKb` | {'int': 4789} |
| `memTotalKb` | {'int': 4789} |
| `otherPssKb` | {'int': 4789} |
| `processes` | {'int': 4789} |
| `pssFallbackProcesses` | {'int': 4789} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4789} |
| `boundedLogPssKb` | {'int': 4789} |
| `boxNodeOtherPssKb` | {'int': 4789} |
| `cookiePersistPssKb` | {'int': 4789} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4789} |
| `execDaemonWindowProcesses` | {'int': 4789} |
| `execDaemonWindowPssKb` | {'int': 4789} |
| `kind` | {'str': 4789} |
| `playwrightServerPssKb` | {'int': 4789} |
| `playwrightWorkerPssKb` | {'int': 4789} |
| `sandHostPssKb` | {'int': 4789} |
| `sessionSyncPssKb` | {'int': 4789} |
| `supervisorPssKb` | {'int': 4789} |
| `uaGovernorPssKb` | {'int': 4789} |
| `unrecognizedNodeProcesses` | {'int': 4789} |
| `unrecognizedNodePssKb` | {'int': 4789} |
| `webBotAuthPssKb` | {'int': 4789} |
| `windowRouterPssKb` | {'int': 4789} |
| `xfcePanelPssKb` | {'int': 4789} |
| `xvfbPssKb` | {'int': 4789} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1081} |
| `kind` | {'str': 1081} |
| `source` | {'str': 1081} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4789 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
