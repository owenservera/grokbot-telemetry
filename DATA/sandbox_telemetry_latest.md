# sandbox_telemetry_parse — 2026-12-19 04:15:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6454091 lines=14004
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6296 |
| `process_role_sample` | 6296 |
| `store_fuse_start` | 1402 |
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
| `chromeBrowserPssKb` | {'int': 6296} |
| `chromeGpuPssKb` | {'int': 6296} |
| `chromeOtherPssKb` | {'int': 6296} |
| `chromeProcesses` | {'int': 6296} |
| `chromeProfiles` | {'int': 6296} |
| `chromeRendererMaxPssKb` | {'int': 6296} |
| `chromeRendererPssKb` | {'int': 6296} |
| `chromeRenderers` | {'int': 6296} |
| `chromeTabs` | {'int': 6296} |
| `chromeTabsProbedProfiles` | {'int': 6296} |
| `chromeUtilityPssKb` | {'int': 6296} |
| `desktopPssKb` | {'int': 6296} |
| `hostPssKb` | {'int': 6296} |
| `kind` | {'str': 6296} |
| `memAvailableKb` | {'int': 6296} |
| `memTotalKb` | {'int': 6296} |
| `otherPssKb` | {'int': 6296} |
| `processes` | {'int': 6296} |
| `pssFallbackProcesses` | {'int': 6296} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6296} |
| `boundedLogPssKb` | {'int': 6296} |
| `boxNodeOtherPssKb` | {'int': 6296} |
| `cookiePersistPssKb` | {'int': 6296} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6296} |
| `execDaemonWindowProcesses` | {'int': 6296} |
| `execDaemonWindowPssKb` | {'int': 6296} |
| `kind` | {'str': 6296} |
| `playwrightServerPssKb` | {'int': 6296} |
| `playwrightWorkerPssKb` | {'int': 6296} |
| `sandHostPssKb` | {'int': 6296} |
| `sessionSyncPssKb` | {'int': 6296} |
| `supervisorPssKb` | {'int': 6296} |
| `uaGovernorPssKb` | {'int': 6296} |
| `unrecognizedNodeProcesses` | {'int': 6296} |
| `unrecognizedNodePssKb` | {'int': 6296} |
| `webBotAuthPssKb` | {'int': 6296} |
| `windowRouterPssKb` | {'int': 6296} |
| `xfcePanelPssKb` | {'int': 6296} |
| `xvfbPssKb` | {'int': 6296} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1402} |
| `kind` | {'str': 1402} |
| `source` | {'str': 1402} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6296 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
