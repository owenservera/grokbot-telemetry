# sandbox_telemetry_parse — 2026-12-18 22:03:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6182524 lines=13418
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6030 |
| `process_role_sample` | 6030 |
| `store_fuse_start` | 1348 |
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
| `chromeBrowserPssKb` | {'int': 6030} |
| `chromeGpuPssKb` | {'int': 6030} |
| `chromeOtherPssKb` | {'int': 6030} |
| `chromeProcesses` | {'int': 6030} |
| `chromeProfiles` | {'int': 6030} |
| `chromeRendererMaxPssKb` | {'int': 6030} |
| `chromeRendererPssKb` | {'int': 6030} |
| `chromeRenderers` | {'int': 6030} |
| `chromeTabs` | {'int': 6030} |
| `chromeTabsProbedProfiles` | {'int': 6030} |
| `chromeUtilityPssKb` | {'int': 6030} |
| `desktopPssKb` | {'int': 6030} |
| `hostPssKb` | {'int': 6030} |
| `kind` | {'str': 6030} |
| `memAvailableKb` | {'int': 6030} |
| `memTotalKb` | {'int': 6030} |
| `otherPssKb` | {'int': 6030} |
| `processes` | {'int': 6030} |
| `pssFallbackProcesses` | {'int': 6030} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6030} |
| `boundedLogPssKb` | {'int': 6030} |
| `boxNodeOtherPssKb` | {'int': 6030} |
| `cookiePersistPssKb` | {'int': 6030} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6030} |
| `execDaemonWindowProcesses` | {'int': 6030} |
| `execDaemonWindowPssKb` | {'int': 6030} |
| `kind` | {'str': 6030} |
| `playwrightServerPssKb` | {'int': 6030} |
| `playwrightWorkerPssKb` | {'int': 6030} |
| `sandHostPssKb` | {'int': 6030} |
| `sessionSyncPssKb` | {'int': 6030} |
| `supervisorPssKb` | {'int': 6030} |
| `uaGovernorPssKb` | {'int': 6030} |
| `unrecognizedNodeProcesses` | {'int': 6030} |
| `unrecognizedNodePssKb` | {'int': 6030} |
| `webBotAuthPssKb` | {'int': 6030} |
| `windowRouterPssKb` | {'int': 6030} |
| `xfcePanelPssKb` | {'int': 6030} |
| `xvfbPssKb` | {'int': 6030} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1348} |
| `kind` | {'str': 1348} |
| `source` | {'str': 1348} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6030 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
