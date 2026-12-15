# sandbox_telemetry_parse — 2026-12-15 12:12:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2573026 lines=5649
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2510 |
| `process_role_sample` | 2510 |
| `store_fuse_start` | 621 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2510} |
| `chromeGpuPssKb` | {'int': 2510} |
| `chromeOtherPssKb` | {'int': 2510} |
| `chromeProcesses` | {'int': 2510} |
| `chromeProfiles` | {'int': 2510} |
| `chromeRendererMaxPssKb` | {'int': 2510} |
| `chromeRendererPssKb` | {'int': 2510} |
| `chromeRenderers` | {'int': 2510} |
| `chromeTabs` | {'int': 2510} |
| `chromeTabsProbedProfiles` | {'int': 2510} |
| `chromeUtilityPssKb` | {'int': 2510} |
| `desktopPssKb` | {'int': 2510} |
| `hostPssKb` | {'int': 2510} |
| `kind` | {'str': 2510} |
| `memAvailableKb` | {'int': 2510} |
| `memTotalKb` | {'int': 2510} |
| `otherPssKb` | {'int': 2510} |
| `processes` | {'int': 2510} |
| `pssFallbackProcesses` | {'int': 2510} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2510} |
| `boundedLogPssKb` | {'int': 2510} |
| `boxNodeOtherPssKb` | {'int': 2510} |
| `cookiePersistPssKb` | {'int': 2510} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2510} |
| `execDaemonWindowProcesses` | {'int': 2510} |
| `execDaemonWindowPssKb` | {'int': 2510} |
| `kind` | {'str': 2510} |
| `playwrightServerPssKb` | {'int': 2510} |
| `playwrightWorkerPssKb` | {'int': 2510} |
| `sandHostPssKb` | {'int': 2510} |
| `sessionSyncPssKb` | {'int': 2510} |
| `supervisorPssKb` | {'int': 2510} |
| `uaGovernorPssKb` | {'int': 2510} |
| `unrecognizedNodeProcesses` | {'int': 2510} |
| `unrecognizedNodePssKb` | {'int': 2510} |
| `webBotAuthPssKb` | {'int': 2510} |
| `windowRouterPssKb` | {'int': 2510} |
| `xfcePanelPssKb` | {'int': 2510} |
| `xvfbPssKb` | {'int': 2510} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 621} |
| `kind` | {'str': 621} |
| `source` | {'str': 621} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2510 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
