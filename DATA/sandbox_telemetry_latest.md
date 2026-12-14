# sandbox_telemetry_parse — 2026-12-14 14:32:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1647246 lines=3641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1609 |
| `process_role_sample` | 1609 |
| `store_fuse_start` | 415 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1609} |
| `chromeGpuPssKb` | {'int': 1609} |
| `chromeOtherPssKb` | {'int': 1609} |
| `chromeProcesses` | {'int': 1609} |
| `chromeProfiles` | {'int': 1609} |
| `chromeRendererMaxPssKb` | {'int': 1609} |
| `chromeRendererPssKb` | {'int': 1609} |
| `chromeRenderers` | {'int': 1609} |
| `chromeTabs` | {'int': 1609} |
| `chromeTabsProbedProfiles` | {'int': 1609} |
| `chromeUtilityPssKb` | {'int': 1609} |
| `desktopPssKb` | {'int': 1609} |
| `hostPssKb` | {'int': 1609} |
| `kind` | {'str': 1609} |
| `memAvailableKb` | {'int': 1609} |
| `memTotalKb` | {'int': 1609} |
| `otherPssKb` | {'int': 1609} |
| `processes` | {'int': 1609} |
| `pssFallbackProcesses` | {'int': 1609} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1609} |
| `boundedLogPssKb` | {'int': 1609} |
| `boxNodeOtherPssKb` | {'int': 1609} |
| `cookiePersistPssKb` | {'int': 1609} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1609} |
| `execDaemonWindowProcesses` | {'int': 1609} |
| `execDaemonWindowPssKb` | {'int': 1609} |
| `kind` | {'str': 1609} |
| `playwrightServerPssKb` | {'int': 1609} |
| `playwrightWorkerPssKb` | {'int': 1609} |
| `sandHostPssKb` | {'int': 1609} |
| `sessionSyncPssKb` | {'int': 1609} |
| `supervisorPssKb` | {'int': 1609} |
| `uaGovernorPssKb` | {'int': 1609} |
| `unrecognizedNodeProcesses` | {'int': 1609} |
| `unrecognizedNodePssKb` | {'int': 1609} |
| `webBotAuthPssKb` | {'int': 1609} |
| `windowRouterPssKb` | {'int': 1609} |
| `xfcePanelPssKb` | {'int': 1609} |
| `xvfbPssKb` | {'int': 1609} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 415} |
| `kind` | {'str': 415} |
| `source` | {'str': 415} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1609 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
