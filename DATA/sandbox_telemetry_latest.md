# sandbox_telemetry_parse — 2026-12-22 15:55:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7697262 lines=16695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7510 |
| `process_role_sample` | 7510 |
| `store_fuse_start` | 1663 |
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
| `chromeBrowserPssKb` | {'int': 7510} |
| `chromeGpuPssKb` | {'int': 7510} |
| `chromeOtherPssKb` | {'int': 7510} |
| `chromeProcesses` | {'int': 7510} |
| `chromeProfiles` | {'int': 7510} |
| `chromeRendererMaxPssKb` | {'int': 7510} |
| `chromeRendererPssKb` | {'int': 7510} |
| `chromeRenderers` | {'int': 7510} |
| `chromeTabs` | {'int': 7510} |
| `chromeTabsProbedProfiles` | {'int': 7510} |
| `chromeUtilityPssKb` | {'int': 7510} |
| `desktopPssKb` | {'int': 7510} |
| `hostPssKb` | {'int': 7510} |
| `kind` | {'str': 7510} |
| `memAvailableKb` | {'int': 7510} |
| `memTotalKb` | {'int': 7510} |
| `otherPssKb` | {'int': 7510} |
| `processes` | {'int': 7510} |
| `pssFallbackProcesses` | {'int': 7510} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7510} |
| `boundedLogPssKb` | {'int': 7510} |
| `boxNodeOtherPssKb` | {'int': 7510} |
| `cookiePersistPssKb` | {'int': 7510} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7510} |
| `execDaemonWindowProcesses` | {'int': 7510} |
| `execDaemonWindowPssKb` | {'int': 7510} |
| `kind` | {'str': 7510} |
| `playwrightServerPssKb` | {'int': 7510} |
| `playwrightWorkerPssKb` | {'int': 7510} |
| `sandHostPssKb` | {'int': 7510} |
| `sessionSyncPssKb` | {'int': 7510} |
| `supervisorPssKb` | {'int': 7510} |
| `uaGovernorPssKb` | {'int': 7510} |
| `unrecognizedNodeProcesses` | {'int': 7510} |
| `unrecognizedNodePssKb` | {'int': 7510} |
| `webBotAuthPssKb` | {'int': 7510} |
| `windowRouterPssKb` | {'int': 7510} |
| `xfcePanelPssKb` | {'int': 7510} |
| `xvfbPssKb` | {'int': 7510} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1663} |
| `kind` | {'str': 1663} |
| `source` | {'str': 1663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7510 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
