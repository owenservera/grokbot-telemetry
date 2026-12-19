# sandbox_telemetry_parse — 2026-12-19 05:28:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6503260 lines=14112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6344 |
| `process_role_sample` | 6344 |
| `store_fuse_start` | 1414 |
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
| `chromeBrowserPssKb` | {'int': 6344} |
| `chromeGpuPssKb` | {'int': 6344} |
| `chromeOtherPssKb` | {'int': 6344} |
| `chromeProcesses` | {'int': 6344} |
| `chromeProfiles` | {'int': 6344} |
| `chromeRendererMaxPssKb` | {'int': 6344} |
| `chromeRendererPssKb` | {'int': 6344} |
| `chromeRenderers` | {'int': 6344} |
| `chromeTabs` | {'int': 6344} |
| `chromeTabsProbedProfiles` | {'int': 6344} |
| `chromeUtilityPssKb` | {'int': 6344} |
| `desktopPssKb` | {'int': 6344} |
| `hostPssKb` | {'int': 6344} |
| `kind` | {'str': 6344} |
| `memAvailableKb` | {'int': 6344} |
| `memTotalKb` | {'int': 6344} |
| `otherPssKb` | {'int': 6344} |
| `processes` | {'int': 6344} |
| `pssFallbackProcesses` | {'int': 6344} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6344} |
| `boundedLogPssKb` | {'int': 6344} |
| `boxNodeOtherPssKb` | {'int': 6344} |
| `cookiePersistPssKb` | {'int': 6344} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6344} |
| `execDaemonWindowProcesses` | {'int': 6344} |
| `execDaemonWindowPssKb` | {'int': 6344} |
| `kind` | {'str': 6344} |
| `playwrightServerPssKb` | {'int': 6344} |
| `playwrightWorkerPssKb` | {'int': 6344} |
| `sandHostPssKb` | {'int': 6344} |
| `sessionSyncPssKb` | {'int': 6344} |
| `supervisorPssKb` | {'int': 6344} |
| `uaGovernorPssKb` | {'int': 6344} |
| `unrecognizedNodeProcesses` | {'int': 6344} |
| `unrecognizedNodePssKb` | {'int': 6344} |
| `webBotAuthPssKb` | {'int': 6344} |
| `windowRouterPssKb` | {'int': 6344} |
| `xfcePanelPssKb` | {'int': 6344} |
| `xvfbPssKb` | {'int': 6344} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1414} |
| `kind` | {'str': 1414} |
| `source` | {'str': 1414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6344 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
