# sandbox_telemetry_parse — 2026-12-20 04:20:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6572022 lines=14264
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6411 |
| `process_role_sample` | 6411 |
| `store_fuse_start` | 1430 |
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
| `chromeBrowserPssKb` | {'int': 6411} |
| `chromeGpuPssKb` | {'int': 6411} |
| `chromeOtherPssKb` | {'int': 6411} |
| `chromeProcesses` | {'int': 6411} |
| `chromeProfiles` | {'int': 6411} |
| `chromeRendererMaxPssKb` | {'int': 6411} |
| `chromeRendererPssKb` | {'int': 6411} |
| `chromeRenderers` | {'int': 6411} |
| `chromeTabs` | {'int': 6411} |
| `chromeTabsProbedProfiles` | {'int': 6411} |
| `chromeUtilityPssKb` | {'int': 6411} |
| `desktopPssKb` | {'int': 6411} |
| `hostPssKb` | {'int': 6411} |
| `kind` | {'str': 6411} |
| `memAvailableKb` | {'int': 6411} |
| `memTotalKb` | {'int': 6411} |
| `otherPssKb` | {'int': 6411} |
| `processes` | {'int': 6411} |
| `pssFallbackProcesses` | {'int': 6411} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6411} |
| `boundedLogPssKb` | {'int': 6411} |
| `boxNodeOtherPssKb` | {'int': 6411} |
| `cookiePersistPssKb` | {'int': 6411} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6411} |
| `execDaemonWindowProcesses` | {'int': 6411} |
| `execDaemonWindowPssKb` | {'int': 6411} |
| `kind` | {'str': 6411} |
| `playwrightServerPssKb` | {'int': 6411} |
| `playwrightWorkerPssKb` | {'int': 6411} |
| `sandHostPssKb` | {'int': 6411} |
| `sessionSyncPssKb` | {'int': 6411} |
| `supervisorPssKb` | {'int': 6411} |
| `uaGovernorPssKb` | {'int': 6411} |
| `unrecognizedNodeProcesses` | {'int': 6411} |
| `unrecognizedNodePssKb` | {'int': 6411} |
| `webBotAuthPssKb` | {'int': 6411} |
| `windowRouterPssKb` | {'int': 6411} |
| `xfcePanelPssKb` | {'int': 6411} |
| `xvfbPssKb` | {'int': 6411} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1430} |
| `kind` | {'str': 1430} |
| `source` | {'str': 1430} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6411 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
