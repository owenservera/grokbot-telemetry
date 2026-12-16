# sandbox_telemetry_parse — 2026-12-16 16:07:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3790072 lines=8270
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3695 |
| `process_role_sample` | 3695 |
| `store_fuse_start` | 870 |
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
| `chromeBrowserPssKb` | {'int': 3695} |
| `chromeGpuPssKb` | {'int': 3695} |
| `chromeOtherPssKb` | {'int': 3695} |
| `chromeProcesses` | {'int': 3695} |
| `chromeProfiles` | {'int': 3695} |
| `chromeRendererMaxPssKb` | {'int': 3695} |
| `chromeRendererPssKb` | {'int': 3695} |
| `chromeRenderers` | {'int': 3695} |
| `chromeTabs` | {'int': 3695} |
| `chromeTabsProbedProfiles` | {'int': 3695} |
| `chromeUtilityPssKb` | {'int': 3695} |
| `desktopPssKb` | {'int': 3695} |
| `hostPssKb` | {'int': 3695} |
| `kind` | {'str': 3695} |
| `memAvailableKb` | {'int': 3695} |
| `memTotalKb` | {'int': 3695} |
| `otherPssKb` | {'int': 3695} |
| `processes` | {'int': 3695} |
| `pssFallbackProcesses` | {'int': 3695} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3695} |
| `boundedLogPssKb` | {'int': 3695} |
| `boxNodeOtherPssKb` | {'int': 3695} |
| `cookiePersistPssKb` | {'int': 3695} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3695} |
| `execDaemonWindowProcesses` | {'int': 3695} |
| `execDaemonWindowPssKb` | {'int': 3695} |
| `kind` | {'str': 3695} |
| `playwrightServerPssKb` | {'int': 3695} |
| `playwrightWorkerPssKb` | {'int': 3695} |
| `sandHostPssKb` | {'int': 3695} |
| `sessionSyncPssKb` | {'int': 3695} |
| `supervisorPssKb` | {'int': 3695} |
| `uaGovernorPssKb` | {'int': 3695} |
| `unrecognizedNodeProcesses` | {'int': 3695} |
| `unrecognizedNodePssKb` | {'int': 3695} |
| `webBotAuthPssKb` | {'int': 3695} |
| `windowRouterPssKb` | {'int': 3695} |
| `xfcePanelPssKb` | {'int': 3695} |
| `xvfbPssKb` | {'int': 3695} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 870} |
| `kind` | {'str': 870} |
| `source` | {'str': 870} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3695 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
