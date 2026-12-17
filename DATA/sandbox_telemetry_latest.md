# sandbox_telemetry_parse — 2026-12-17 13:43:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4797810 lines=10419
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4678 |
| `process_role_sample` | 4678 |
| `store_fuse_start` | 1053 |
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
| `chromeBrowserPssKb` | {'int': 4678} |
| `chromeGpuPssKb` | {'int': 4678} |
| `chromeOtherPssKb` | {'int': 4678} |
| `chromeProcesses` | {'int': 4678} |
| `chromeProfiles` | {'int': 4678} |
| `chromeRendererMaxPssKb` | {'int': 4678} |
| `chromeRendererPssKb` | {'int': 4678} |
| `chromeRenderers` | {'int': 4678} |
| `chromeTabs` | {'int': 4678} |
| `chromeTabsProbedProfiles` | {'int': 4678} |
| `chromeUtilityPssKb` | {'int': 4678} |
| `desktopPssKb` | {'int': 4678} |
| `hostPssKb` | {'int': 4678} |
| `kind` | {'str': 4678} |
| `memAvailableKb` | {'int': 4678} |
| `memTotalKb` | {'int': 4678} |
| `otherPssKb` | {'int': 4678} |
| `processes` | {'int': 4678} |
| `pssFallbackProcesses` | {'int': 4678} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4678} |
| `boundedLogPssKb` | {'int': 4678} |
| `boxNodeOtherPssKb` | {'int': 4678} |
| `cookiePersistPssKb` | {'int': 4678} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4678} |
| `execDaemonWindowProcesses` | {'int': 4678} |
| `execDaemonWindowPssKb` | {'int': 4678} |
| `kind` | {'str': 4678} |
| `playwrightServerPssKb` | {'int': 4678} |
| `playwrightWorkerPssKb` | {'int': 4678} |
| `sandHostPssKb` | {'int': 4678} |
| `sessionSyncPssKb` | {'int': 4678} |
| `supervisorPssKb` | {'int': 4678} |
| `uaGovernorPssKb` | {'int': 4678} |
| `unrecognizedNodeProcesses` | {'int': 4678} |
| `unrecognizedNodePssKb` | {'int': 4678} |
| `webBotAuthPssKb` | {'int': 4678} |
| `windowRouterPssKb` | {'int': 4678} |
| `xfcePanelPssKb` | {'int': 4678} |
| `xvfbPssKb` | {'int': 4678} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1053} |
| `kind` | {'str': 1053} |
| `source` | {'str': 1053} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4678 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
