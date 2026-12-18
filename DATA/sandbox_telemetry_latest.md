# sandbox_telemetry_parse — 2026-12-18 07:13:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5566492 lines=12076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5428 |
| `process_role_sample` | 5428 |
| `store_fuse_start` | 1210 |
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
| `chromeBrowserPssKb` | {'int': 5428} |
| `chromeGpuPssKb` | {'int': 5428} |
| `chromeOtherPssKb` | {'int': 5428} |
| `chromeProcesses` | {'int': 5428} |
| `chromeProfiles` | {'int': 5428} |
| `chromeRendererMaxPssKb` | {'int': 5428} |
| `chromeRendererPssKb` | {'int': 5428} |
| `chromeRenderers` | {'int': 5428} |
| `chromeTabs` | {'int': 5428} |
| `chromeTabsProbedProfiles` | {'int': 5428} |
| `chromeUtilityPssKb` | {'int': 5428} |
| `desktopPssKb` | {'int': 5428} |
| `hostPssKb` | {'int': 5428} |
| `kind` | {'str': 5428} |
| `memAvailableKb` | {'int': 5428} |
| `memTotalKb` | {'int': 5428} |
| `otherPssKb` | {'int': 5428} |
| `processes` | {'int': 5428} |
| `pssFallbackProcesses` | {'int': 5428} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5428} |
| `boundedLogPssKb` | {'int': 5428} |
| `boxNodeOtherPssKb` | {'int': 5428} |
| `cookiePersistPssKb` | {'int': 5428} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5428} |
| `execDaemonWindowProcesses` | {'int': 5428} |
| `execDaemonWindowPssKb` | {'int': 5428} |
| `kind` | {'str': 5428} |
| `playwrightServerPssKb` | {'int': 5428} |
| `playwrightWorkerPssKb` | {'int': 5428} |
| `sandHostPssKb` | {'int': 5428} |
| `sessionSyncPssKb` | {'int': 5428} |
| `supervisorPssKb` | {'int': 5428} |
| `uaGovernorPssKb` | {'int': 5428} |
| `unrecognizedNodeProcesses` | {'int': 5428} |
| `unrecognizedNodePssKb` | {'int': 5428} |
| `webBotAuthPssKb` | {'int': 5428} |
| `windowRouterPssKb` | {'int': 5428} |
| `xfcePanelPssKb` | {'int': 5428} |
| `xvfbPssKb` | {'int': 5428} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1210} |
| `kind` | {'str': 1210} |
| `source` | {'str': 1210} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5428 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
