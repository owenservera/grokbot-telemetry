# sandbox_telemetry_parse — 2026-12-22 03:16:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7181623 lines=15573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7008 |
| `process_role_sample` | 7008 |
| `store_fuse_start` | 1545 |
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
| `chromeBrowserPssKb` | {'int': 7008} |
| `chromeGpuPssKb` | {'int': 7008} |
| `chromeOtherPssKb` | {'int': 7008} |
| `chromeProcesses` | {'int': 7008} |
| `chromeProfiles` | {'int': 7008} |
| `chromeRendererMaxPssKb` | {'int': 7008} |
| `chromeRendererPssKb` | {'int': 7008} |
| `chromeRenderers` | {'int': 7008} |
| `chromeTabs` | {'int': 7008} |
| `chromeTabsProbedProfiles` | {'int': 7008} |
| `chromeUtilityPssKb` | {'int': 7008} |
| `desktopPssKb` | {'int': 7008} |
| `hostPssKb` | {'int': 7008} |
| `kind` | {'str': 7008} |
| `memAvailableKb` | {'int': 7008} |
| `memTotalKb` | {'int': 7008} |
| `otherPssKb` | {'int': 7008} |
| `processes` | {'int': 7008} |
| `pssFallbackProcesses` | {'int': 7008} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7008} |
| `boundedLogPssKb` | {'int': 7008} |
| `boxNodeOtherPssKb` | {'int': 7008} |
| `cookiePersistPssKb` | {'int': 7008} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7008} |
| `execDaemonWindowProcesses` | {'int': 7008} |
| `execDaemonWindowPssKb` | {'int': 7008} |
| `kind` | {'str': 7008} |
| `playwrightServerPssKb` | {'int': 7008} |
| `playwrightWorkerPssKb` | {'int': 7008} |
| `sandHostPssKb` | {'int': 7008} |
| `sessionSyncPssKb` | {'int': 7008} |
| `supervisorPssKb` | {'int': 7008} |
| `uaGovernorPssKb` | {'int': 7008} |
| `unrecognizedNodeProcesses` | {'int': 7008} |
| `unrecognizedNodePssKb` | {'int': 7008} |
| `webBotAuthPssKb` | {'int': 7008} |
| `windowRouterPssKb` | {'int': 7008} |
| `xfcePanelPssKb` | {'int': 7008} |
| `xvfbPssKb` | {'int': 7008} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1545} |
| `kind` | {'str': 1545} |
| `source` | {'str': 1545} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7008 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
