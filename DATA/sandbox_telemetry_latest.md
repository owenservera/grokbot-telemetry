# sandbox_telemetry_parse — 2026-12-22 16:57:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7733546 lines=16777
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7545 |
| `process_role_sample` | 7545 |
| `store_fuse_start` | 1675 |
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
| `chromeBrowserPssKb` | {'int': 7545} |
| `chromeGpuPssKb` | {'int': 7545} |
| `chromeOtherPssKb` | {'int': 7545} |
| `chromeProcesses` | {'int': 7545} |
| `chromeProfiles` | {'int': 7545} |
| `chromeRendererMaxPssKb` | {'int': 7545} |
| `chromeRendererPssKb` | {'int': 7545} |
| `chromeRenderers` | {'int': 7545} |
| `chromeTabs` | {'int': 7545} |
| `chromeTabsProbedProfiles` | {'int': 7545} |
| `chromeUtilityPssKb` | {'int': 7545} |
| `desktopPssKb` | {'int': 7545} |
| `hostPssKb` | {'int': 7545} |
| `kind` | {'str': 7545} |
| `memAvailableKb` | {'int': 7545} |
| `memTotalKb` | {'int': 7545} |
| `otherPssKb` | {'int': 7545} |
| `processes` | {'int': 7545} |
| `pssFallbackProcesses` | {'int': 7545} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7545} |
| `boundedLogPssKb` | {'int': 7545} |
| `boxNodeOtherPssKb` | {'int': 7545} |
| `cookiePersistPssKb` | {'int': 7545} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7545} |
| `execDaemonWindowProcesses` | {'int': 7545} |
| `execDaemonWindowPssKb` | {'int': 7545} |
| `kind` | {'str': 7545} |
| `playwrightServerPssKb` | {'int': 7545} |
| `playwrightWorkerPssKb` | {'int': 7545} |
| `sandHostPssKb` | {'int': 7545} |
| `sessionSyncPssKb` | {'int': 7545} |
| `supervisorPssKb` | {'int': 7545} |
| `uaGovernorPssKb` | {'int': 7545} |
| `unrecognizedNodeProcesses` | {'int': 7545} |
| `unrecognizedNodePssKb` | {'int': 7545} |
| `webBotAuthPssKb` | {'int': 7545} |
| `windowRouterPssKb` | {'int': 7545} |
| `xfcePanelPssKb` | {'int': 7545} |
| `xvfbPssKb` | {'int': 7545} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1675} |
| `kind` | {'str': 1675} |
| `source` | {'str': 1675} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7545 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
