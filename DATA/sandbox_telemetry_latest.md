# sandbox_telemetry_parse — 2026-12-18 04:07:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5431783 lines=11786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5296 |
| `process_role_sample` | 5296 |
| `store_fuse_start` | 1184 |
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
| `chromeBrowserPssKb` | {'int': 5296} |
| `chromeGpuPssKb` | {'int': 5296} |
| `chromeOtherPssKb` | {'int': 5296} |
| `chromeProcesses` | {'int': 5296} |
| `chromeProfiles` | {'int': 5296} |
| `chromeRendererMaxPssKb` | {'int': 5296} |
| `chromeRendererPssKb` | {'int': 5296} |
| `chromeRenderers` | {'int': 5296} |
| `chromeTabs` | {'int': 5296} |
| `chromeTabsProbedProfiles` | {'int': 5296} |
| `chromeUtilityPssKb` | {'int': 5296} |
| `desktopPssKb` | {'int': 5296} |
| `hostPssKb` | {'int': 5296} |
| `kind` | {'str': 5296} |
| `memAvailableKb` | {'int': 5296} |
| `memTotalKb` | {'int': 5296} |
| `otherPssKb` | {'int': 5296} |
| `processes` | {'int': 5296} |
| `pssFallbackProcesses` | {'int': 5296} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5296} |
| `boundedLogPssKb` | {'int': 5296} |
| `boxNodeOtherPssKb` | {'int': 5296} |
| `cookiePersistPssKb` | {'int': 5296} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5296} |
| `execDaemonWindowProcesses` | {'int': 5296} |
| `execDaemonWindowPssKb` | {'int': 5296} |
| `kind` | {'str': 5296} |
| `playwrightServerPssKb` | {'int': 5296} |
| `playwrightWorkerPssKb` | {'int': 5296} |
| `sandHostPssKb` | {'int': 5296} |
| `sessionSyncPssKb` | {'int': 5296} |
| `supervisorPssKb` | {'int': 5296} |
| `uaGovernorPssKb` | {'int': 5296} |
| `unrecognizedNodeProcesses` | {'int': 5296} |
| `unrecognizedNodePssKb` | {'int': 5296} |
| `webBotAuthPssKb` | {'int': 5296} |
| `windowRouterPssKb` | {'int': 5296} |
| `xfcePanelPssKb` | {'int': 5296} |
| `xvfbPssKb` | {'int': 5296} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1184} |
| `kind` | {'str': 1184} |
| `source` | {'str': 1184} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5296 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
