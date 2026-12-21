# sandbox_telemetry_parse — 2026-12-21 20:43:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6901562 lines=14965
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6734 |
| `process_role_sample` | 6734 |
| `store_fuse_start` | 1485 |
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
| `chromeBrowserPssKb` | {'int': 6734} |
| `chromeGpuPssKb` | {'int': 6734} |
| `chromeOtherPssKb` | {'int': 6734} |
| `chromeProcesses` | {'int': 6734} |
| `chromeProfiles` | {'int': 6734} |
| `chromeRendererMaxPssKb` | {'int': 6734} |
| `chromeRendererPssKb` | {'int': 6734} |
| `chromeRenderers` | {'int': 6734} |
| `chromeTabs` | {'int': 6734} |
| `chromeTabsProbedProfiles` | {'int': 6734} |
| `chromeUtilityPssKb` | {'int': 6734} |
| `desktopPssKb` | {'int': 6734} |
| `hostPssKb` | {'int': 6734} |
| `kind` | {'str': 6734} |
| `memAvailableKb` | {'int': 6734} |
| `memTotalKb` | {'int': 6734} |
| `otherPssKb` | {'int': 6734} |
| `processes` | {'int': 6734} |
| `pssFallbackProcesses` | {'int': 6734} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6734} |
| `boundedLogPssKb` | {'int': 6734} |
| `boxNodeOtherPssKb` | {'int': 6734} |
| `cookiePersistPssKb` | {'int': 6734} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6734} |
| `execDaemonWindowProcesses` | {'int': 6734} |
| `execDaemonWindowPssKb` | {'int': 6734} |
| `kind` | {'str': 6734} |
| `playwrightServerPssKb` | {'int': 6734} |
| `playwrightWorkerPssKb` | {'int': 6734} |
| `sandHostPssKb` | {'int': 6734} |
| `sessionSyncPssKb` | {'int': 6734} |
| `supervisorPssKb` | {'int': 6734} |
| `uaGovernorPssKb` | {'int': 6734} |
| `unrecognizedNodeProcesses` | {'int': 6734} |
| `unrecognizedNodePssKb` | {'int': 6734} |
| `webBotAuthPssKb` | {'int': 6734} |
| `windowRouterPssKb` | {'int': 6734} |
| `xfcePanelPssKb` | {'int': 6734} |
| `xvfbPssKb` | {'int': 6734} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1485} |
| `kind` | {'str': 1485} |
| `source` | {'str': 1485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6734 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
