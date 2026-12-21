# sandbox_telemetry_parse — 2026-12-21 22:05:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6957707 lines=15086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6789 |
| `process_role_sample` | 6789 |
| `store_fuse_start` | 1496 |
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
| `chromeBrowserPssKb` | {'int': 6789} |
| `chromeGpuPssKb` | {'int': 6789} |
| `chromeOtherPssKb` | {'int': 6789} |
| `chromeProcesses` | {'int': 6789} |
| `chromeProfiles` | {'int': 6789} |
| `chromeRendererMaxPssKb` | {'int': 6789} |
| `chromeRendererPssKb` | {'int': 6789} |
| `chromeRenderers` | {'int': 6789} |
| `chromeTabs` | {'int': 6789} |
| `chromeTabsProbedProfiles` | {'int': 6789} |
| `chromeUtilityPssKb` | {'int': 6789} |
| `desktopPssKb` | {'int': 6789} |
| `hostPssKb` | {'int': 6789} |
| `kind` | {'str': 6789} |
| `memAvailableKb` | {'int': 6789} |
| `memTotalKb` | {'int': 6789} |
| `otherPssKb` | {'int': 6789} |
| `processes` | {'int': 6789} |
| `pssFallbackProcesses` | {'int': 6789} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6789} |
| `boundedLogPssKb` | {'int': 6789} |
| `boxNodeOtherPssKb` | {'int': 6789} |
| `cookiePersistPssKb` | {'int': 6789} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6789} |
| `execDaemonWindowProcesses` | {'int': 6789} |
| `execDaemonWindowPssKb` | {'int': 6789} |
| `kind` | {'str': 6789} |
| `playwrightServerPssKb` | {'int': 6789} |
| `playwrightWorkerPssKb` | {'int': 6789} |
| `sandHostPssKb` | {'int': 6789} |
| `sessionSyncPssKb` | {'int': 6789} |
| `supervisorPssKb` | {'int': 6789} |
| `uaGovernorPssKb` | {'int': 6789} |
| `unrecognizedNodeProcesses` | {'int': 6789} |
| `unrecognizedNodePssKb` | {'int': 6789} |
| `webBotAuthPssKb` | {'int': 6789} |
| `windowRouterPssKb` | {'int': 6789} |
| `xfcePanelPssKb` | {'int': 6789} |
| `xvfbPssKb` | {'int': 6789} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1496} |
| `kind` | {'str': 1496} |
| `source` | {'str': 1496} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6789 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
