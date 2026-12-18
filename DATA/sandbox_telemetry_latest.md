# sandbox_telemetry_parse — 2026-12-18 10:30:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5717218 lines=12397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5576 |
| `process_role_sample` | 5576 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5576} |
| `chromeGpuPssKb` | {'int': 5576} |
| `chromeOtherPssKb` | {'int': 5576} |
| `chromeProcesses` | {'int': 5576} |
| `chromeProfiles` | {'int': 5576} |
| `chromeRendererMaxPssKb` | {'int': 5576} |
| `chromeRendererPssKb` | {'int': 5576} |
| `chromeRenderers` | {'int': 5576} |
| `chromeTabs` | {'int': 5576} |
| `chromeTabsProbedProfiles` | {'int': 5576} |
| `chromeUtilityPssKb` | {'int': 5576} |
| `desktopPssKb` | {'int': 5576} |
| `hostPssKb` | {'int': 5576} |
| `kind` | {'str': 5576} |
| `memAvailableKb` | {'int': 5576} |
| `memTotalKb` | {'int': 5576} |
| `otherPssKb` | {'int': 5576} |
| `processes` | {'int': 5576} |
| `pssFallbackProcesses` | {'int': 5576} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5576} |
| `boundedLogPssKb` | {'int': 5576} |
| `boxNodeOtherPssKb` | {'int': 5576} |
| `cookiePersistPssKb` | {'int': 5576} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5576} |
| `execDaemonWindowProcesses` | {'int': 5576} |
| `execDaemonWindowPssKb` | {'int': 5576} |
| `kind` | {'str': 5576} |
| `playwrightServerPssKb` | {'int': 5576} |
| `playwrightWorkerPssKb` | {'int': 5576} |
| `sandHostPssKb` | {'int': 5576} |
| `sessionSyncPssKb` | {'int': 5576} |
| `supervisorPssKb` | {'int': 5576} |
| `uaGovernorPssKb` | {'int': 5576} |
| `unrecognizedNodeProcesses` | {'int': 5576} |
| `unrecognizedNodePssKb` | {'int': 5576} |
| `webBotAuthPssKb` | {'int': 5576} |
| `windowRouterPssKb` | {'int': 5576} |
| `xfcePanelPssKb` | {'int': 5576} |
| `xvfbPssKb` | {'int': 5576} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5576 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
