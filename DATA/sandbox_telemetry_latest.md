# sandbox_telemetry_parse — 2026-12-18 08:08:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5609330 lines=12168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5470 |
| `process_role_sample` | 5470 |
| `store_fuse_start` | 1218 |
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
| `chromeBrowserPssKb` | {'int': 5470} |
| `chromeGpuPssKb` | {'int': 5470} |
| `chromeOtherPssKb` | {'int': 5470} |
| `chromeProcesses` | {'int': 5470} |
| `chromeProfiles` | {'int': 5470} |
| `chromeRendererMaxPssKb` | {'int': 5470} |
| `chromeRendererPssKb` | {'int': 5470} |
| `chromeRenderers` | {'int': 5470} |
| `chromeTabs` | {'int': 5470} |
| `chromeTabsProbedProfiles` | {'int': 5470} |
| `chromeUtilityPssKb` | {'int': 5470} |
| `desktopPssKb` | {'int': 5470} |
| `hostPssKb` | {'int': 5470} |
| `kind` | {'str': 5470} |
| `memAvailableKb` | {'int': 5470} |
| `memTotalKb` | {'int': 5470} |
| `otherPssKb` | {'int': 5470} |
| `processes` | {'int': 5470} |
| `pssFallbackProcesses` | {'int': 5470} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5470} |
| `boundedLogPssKb` | {'int': 5470} |
| `boxNodeOtherPssKb` | {'int': 5470} |
| `cookiePersistPssKb` | {'int': 5470} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5470} |
| `execDaemonWindowProcesses` | {'int': 5470} |
| `execDaemonWindowPssKb` | {'int': 5470} |
| `kind` | {'str': 5470} |
| `playwrightServerPssKb` | {'int': 5470} |
| `playwrightWorkerPssKb` | {'int': 5470} |
| `sandHostPssKb` | {'int': 5470} |
| `sessionSyncPssKb` | {'int': 5470} |
| `supervisorPssKb` | {'int': 5470} |
| `uaGovernorPssKb` | {'int': 5470} |
| `unrecognizedNodeProcesses` | {'int': 5470} |
| `unrecognizedNodePssKb` | {'int': 5470} |
| `webBotAuthPssKb` | {'int': 5470} |
| `windowRouterPssKb` | {'int': 5470} |
| `xfcePanelPssKb` | {'int': 5470} |
| `xvfbPssKb` | {'int': 5470} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1218} |
| `kind` | {'str': 1218} |
| `source` | {'str': 1218} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5470 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
