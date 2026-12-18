# sandbox_telemetry_parse — 2026-12-18 02:15:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5350979 lines=11610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5217 |
| `process_role_sample` | 5217 |
| `store_fuse_start` | 1166 |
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
| `chromeBrowserPssKb` | {'int': 5217} |
| `chromeGpuPssKb` | {'int': 5217} |
| `chromeOtherPssKb` | {'int': 5217} |
| `chromeProcesses` | {'int': 5217} |
| `chromeProfiles` | {'int': 5217} |
| `chromeRendererMaxPssKb` | {'int': 5217} |
| `chromeRendererPssKb` | {'int': 5217} |
| `chromeRenderers` | {'int': 5217} |
| `chromeTabs` | {'int': 5217} |
| `chromeTabsProbedProfiles` | {'int': 5217} |
| `chromeUtilityPssKb` | {'int': 5217} |
| `desktopPssKb` | {'int': 5217} |
| `hostPssKb` | {'int': 5217} |
| `kind` | {'str': 5217} |
| `memAvailableKb` | {'int': 5217} |
| `memTotalKb` | {'int': 5217} |
| `otherPssKb` | {'int': 5217} |
| `processes` | {'int': 5217} |
| `pssFallbackProcesses` | {'int': 5217} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5217} |
| `boundedLogPssKb` | {'int': 5217} |
| `boxNodeOtherPssKb` | {'int': 5217} |
| `cookiePersistPssKb` | {'int': 5217} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5217} |
| `execDaemonWindowProcesses` | {'int': 5217} |
| `execDaemonWindowPssKb` | {'int': 5217} |
| `kind` | {'str': 5217} |
| `playwrightServerPssKb` | {'int': 5217} |
| `playwrightWorkerPssKb` | {'int': 5217} |
| `sandHostPssKb` | {'int': 5217} |
| `sessionSyncPssKb` | {'int': 5217} |
| `supervisorPssKb` | {'int': 5217} |
| `uaGovernorPssKb` | {'int': 5217} |
| `unrecognizedNodeProcesses` | {'int': 5217} |
| `unrecognizedNodePssKb` | {'int': 5217} |
| `webBotAuthPssKb` | {'int': 5217} |
| `windowRouterPssKb` | {'int': 5217} |
| `xfcePanelPssKb` | {'int': 5217} |
| `xvfbPssKb` | {'int': 5217} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1166} |
| `kind` | {'str': 1166} |
| `source` | {'str': 1166} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5217 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
