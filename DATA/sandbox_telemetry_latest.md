# sandbox_telemetry_parse — 2026-12-16 07:26:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3400809 lines=7444
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3315 |
| `process_role_sample` | 3315 |
| `store_fuse_start` | 804 |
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
| `chromeBrowserPssKb` | {'int': 3315} |
| `chromeGpuPssKb` | {'int': 3315} |
| `chromeOtherPssKb` | {'int': 3315} |
| `chromeProcesses` | {'int': 3315} |
| `chromeProfiles` | {'int': 3315} |
| `chromeRendererMaxPssKb` | {'int': 3315} |
| `chromeRendererPssKb` | {'int': 3315} |
| `chromeRenderers` | {'int': 3315} |
| `chromeTabs` | {'int': 3315} |
| `chromeTabsProbedProfiles` | {'int': 3315} |
| `chromeUtilityPssKb` | {'int': 3315} |
| `desktopPssKb` | {'int': 3315} |
| `hostPssKb` | {'int': 3315} |
| `kind` | {'str': 3315} |
| `memAvailableKb` | {'int': 3315} |
| `memTotalKb` | {'int': 3315} |
| `otherPssKb` | {'int': 3315} |
| `processes` | {'int': 3315} |
| `pssFallbackProcesses` | {'int': 3315} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3315} |
| `boundedLogPssKb` | {'int': 3315} |
| `boxNodeOtherPssKb` | {'int': 3315} |
| `cookiePersistPssKb` | {'int': 3315} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3315} |
| `execDaemonWindowProcesses` | {'int': 3315} |
| `execDaemonWindowPssKb` | {'int': 3315} |
| `kind` | {'str': 3315} |
| `playwrightServerPssKb` | {'int': 3315} |
| `playwrightWorkerPssKb` | {'int': 3315} |
| `sandHostPssKb` | {'int': 3315} |
| `sessionSyncPssKb` | {'int': 3315} |
| `supervisorPssKb` | {'int': 3315} |
| `uaGovernorPssKb` | {'int': 3315} |
| `unrecognizedNodeProcesses` | {'int': 3315} |
| `unrecognizedNodePssKb` | {'int': 3315} |
| `webBotAuthPssKb` | {'int': 3315} |
| `windowRouterPssKb` | {'int': 3315} |
| `xfcePanelPssKb` | {'int': 3315} |
| `xvfbPssKb` | {'int': 3315} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 804} |
| `kind` | {'str': 804} |
| `source` | {'str': 804} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3315 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
