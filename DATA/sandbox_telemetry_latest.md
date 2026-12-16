# sandbox_telemetry_parse — 2026-12-16 12:50:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3636439 lines=7944
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3545 |
| `process_role_sample` | 3545 |
| `store_fuse_start` | 844 |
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
| `chromeBrowserPssKb` | {'int': 3545} |
| `chromeGpuPssKb` | {'int': 3545} |
| `chromeOtherPssKb` | {'int': 3545} |
| `chromeProcesses` | {'int': 3545} |
| `chromeProfiles` | {'int': 3545} |
| `chromeRendererMaxPssKb` | {'int': 3545} |
| `chromeRendererPssKb` | {'int': 3545} |
| `chromeRenderers` | {'int': 3545} |
| `chromeTabs` | {'int': 3545} |
| `chromeTabsProbedProfiles` | {'int': 3545} |
| `chromeUtilityPssKb` | {'int': 3545} |
| `desktopPssKb` | {'int': 3545} |
| `hostPssKb` | {'int': 3545} |
| `kind` | {'str': 3545} |
| `memAvailableKb` | {'int': 3545} |
| `memTotalKb` | {'int': 3545} |
| `otherPssKb` | {'int': 3545} |
| `processes` | {'int': 3545} |
| `pssFallbackProcesses` | {'int': 3545} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3545} |
| `boundedLogPssKb` | {'int': 3545} |
| `boxNodeOtherPssKb` | {'int': 3545} |
| `cookiePersistPssKb` | {'int': 3545} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3545} |
| `execDaemonWindowProcesses` | {'int': 3545} |
| `execDaemonWindowPssKb` | {'int': 3545} |
| `kind` | {'str': 3545} |
| `playwrightServerPssKb` | {'int': 3545} |
| `playwrightWorkerPssKb` | {'int': 3545} |
| `sandHostPssKb` | {'int': 3545} |
| `sessionSyncPssKb` | {'int': 3545} |
| `supervisorPssKb` | {'int': 3545} |
| `uaGovernorPssKb` | {'int': 3545} |
| `unrecognizedNodeProcesses` | {'int': 3545} |
| `unrecognizedNodePssKb` | {'int': 3545} |
| `webBotAuthPssKb` | {'int': 3545} |
| `windowRouterPssKb` | {'int': 3545} |
| `xfcePanelPssKb` | {'int': 3545} |
| `xvfbPssKb` | {'int': 3545} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 844} |
| `kind` | {'str': 844} |
| `source` | {'str': 844} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3545 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
