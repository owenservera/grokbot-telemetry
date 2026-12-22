# sandbox_telemetry_parse — 2026-12-22 14:28:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7638655 lines=16568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7453 |
| `process_role_sample` | 7453 |
| `store_fuse_start` | 1650 |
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
| `chromeBrowserPssKb` | {'int': 7453} |
| `chromeGpuPssKb` | {'int': 7453} |
| `chromeOtherPssKb` | {'int': 7453} |
| `chromeProcesses` | {'int': 7453} |
| `chromeProfiles` | {'int': 7453} |
| `chromeRendererMaxPssKb` | {'int': 7453} |
| `chromeRendererPssKb` | {'int': 7453} |
| `chromeRenderers` | {'int': 7453} |
| `chromeTabs` | {'int': 7453} |
| `chromeTabsProbedProfiles` | {'int': 7453} |
| `chromeUtilityPssKb` | {'int': 7453} |
| `desktopPssKb` | {'int': 7453} |
| `hostPssKb` | {'int': 7453} |
| `kind` | {'str': 7453} |
| `memAvailableKb` | {'int': 7453} |
| `memTotalKb` | {'int': 7453} |
| `otherPssKb` | {'int': 7453} |
| `processes` | {'int': 7453} |
| `pssFallbackProcesses` | {'int': 7453} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7453} |
| `boundedLogPssKb` | {'int': 7453} |
| `boxNodeOtherPssKb` | {'int': 7453} |
| `cookiePersistPssKb` | {'int': 7453} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7453} |
| `execDaemonWindowProcesses` | {'int': 7453} |
| `execDaemonWindowPssKb` | {'int': 7453} |
| `kind` | {'str': 7453} |
| `playwrightServerPssKb` | {'int': 7453} |
| `playwrightWorkerPssKb` | {'int': 7453} |
| `sandHostPssKb` | {'int': 7453} |
| `sessionSyncPssKb` | {'int': 7453} |
| `supervisorPssKb` | {'int': 7453} |
| `uaGovernorPssKb` | {'int': 7453} |
| `unrecognizedNodeProcesses` | {'int': 7453} |
| `unrecognizedNodePssKb` | {'int': 7453} |
| `webBotAuthPssKb` | {'int': 7453} |
| `windowRouterPssKb` | {'int': 7453} |
| `xfcePanelPssKb` | {'int': 7453} |
| `xvfbPssKb` | {'int': 7453} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1650} |
| `kind` | {'str': 1650} |
| `source` | {'str': 1650} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7453 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
