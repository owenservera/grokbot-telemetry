# sandbox_telemetry_parse — 2026-12-18 11:48:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5772547 lines=12517
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5630 |
| `process_role_sample` | 5630 |
| `store_fuse_start` | 1247 |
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
| `chromeBrowserPssKb` | {'int': 5630} |
| `chromeGpuPssKb` | {'int': 5630} |
| `chromeOtherPssKb` | {'int': 5630} |
| `chromeProcesses` | {'int': 5630} |
| `chromeProfiles` | {'int': 5630} |
| `chromeRendererMaxPssKb` | {'int': 5630} |
| `chromeRendererPssKb` | {'int': 5630} |
| `chromeRenderers` | {'int': 5630} |
| `chromeTabs` | {'int': 5630} |
| `chromeTabsProbedProfiles` | {'int': 5630} |
| `chromeUtilityPssKb` | {'int': 5630} |
| `desktopPssKb` | {'int': 5630} |
| `hostPssKb` | {'int': 5630} |
| `kind` | {'str': 5630} |
| `memAvailableKb` | {'int': 5630} |
| `memTotalKb` | {'int': 5630} |
| `otherPssKb` | {'int': 5630} |
| `processes` | {'int': 5630} |
| `pssFallbackProcesses` | {'int': 5630} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5630} |
| `boundedLogPssKb` | {'int': 5630} |
| `boxNodeOtherPssKb` | {'int': 5630} |
| `cookiePersistPssKb` | {'int': 5630} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5630} |
| `execDaemonWindowProcesses` | {'int': 5630} |
| `execDaemonWindowPssKb` | {'int': 5630} |
| `kind` | {'str': 5630} |
| `playwrightServerPssKb` | {'int': 5630} |
| `playwrightWorkerPssKb` | {'int': 5630} |
| `sandHostPssKb` | {'int': 5630} |
| `sessionSyncPssKb` | {'int': 5630} |
| `supervisorPssKb` | {'int': 5630} |
| `uaGovernorPssKb` | {'int': 5630} |
| `unrecognizedNodeProcesses` | {'int': 5630} |
| `unrecognizedNodePssKb` | {'int': 5630} |
| `webBotAuthPssKb` | {'int': 5630} |
| `windowRouterPssKb` | {'int': 5630} |
| `xfcePanelPssKb` | {'int': 5630} |
| `xvfbPssKb` | {'int': 5630} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1247} |
| `kind` | {'str': 1247} |
| `source` | {'str': 1247} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5630 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
