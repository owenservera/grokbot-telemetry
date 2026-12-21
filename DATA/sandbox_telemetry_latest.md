# sandbox_telemetry_parse — 2026-12-21 17:43:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6774042 lines=14691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6609 |
| `process_role_sample` | 6609 |
| `store_fuse_start` | 1461 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6609} |
| `chromeGpuPssKb` | {'int': 6609} |
| `chromeOtherPssKb` | {'int': 6609} |
| `chromeProcesses` | {'int': 6609} |
| `chromeProfiles` | {'int': 6609} |
| `chromeRendererMaxPssKb` | {'int': 6609} |
| `chromeRendererPssKb` | {'int': 6609} |
| `chromeRenderers` | {'int': 6609} |
| `chromeTabs` | {'int': 6609} |
| `chromeTabsProbedProfiles` | {'int': 6609} |
| `chromeUtilityPssKb` | {'int': 6609} |
| `desktopPssKb` | {'int': 6609} |
| `hostPssKb` | {'int': 6609} |
| `kind` | {'str': 6609} |
| `memAvailableKb` | {'int': 6609} |
| `memTotalKb` | {'int': 6609} |
| `otherPssKb` | {'int': 6609} |
| `processes` | {'int': 6609} |
| `pssFallbackProcesses` | {'int': 6609} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6609} |
| `boundedLogPssKb` | {'int': 6609} |
| `boxNodeOtherPssKb` | {'int': 6609} |
| `cookiePersistPssKb` | {'int': 6609} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6609} |
| `execDaemonWindowProcesses` | {'int': 6609} |
| `execDaemonWindowPssKb` | {'int': 6609} |
| `kind` | {'str': 6609} |
| `playwrightServerPssKb` | {'int': 6609} |
| `playwrightWorkerPssKb` | {'int': 6609} |
| `sandHostPssKb` | {'int': 6609} |
| `sessionSyncPssKb` | {'int': 6609} |
| `supervisorPssKb` | {'int': 6609} |
| `uaGovernorPssKb` | {'int': 6609} |
| `unrecognizedNodeProcesses` | {'int': 6609} |
| `unrecognizedNodePssKb` | {'int': 6609} |
| `webBotAuthPssKb` | {'int': 6609} |
| `windowRouterPssKb` | {'int': 6609} |
| `xfcePanelPssKb` | {'int': 6609} |
| `xvfbPssKb` | {'int': 6609} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1461} |
| `kind` | {'str': 1461} |
| `source` | {'str': 1461} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6609 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
