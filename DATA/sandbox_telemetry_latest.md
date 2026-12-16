# sandbox_telemetry_parse — 2026-12-16 01:22:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3151494 lines=6899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3073 |
| `process_role_sample` | 3073 |
| `store_fuse_start` | 743 |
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
| `chromeBrowserPssKb` | {'int': 3073} |
| `chromeGpuPssKb` | {'int': 3073} |
| `chromeOtherPssKb` | {'int': 3073} |
| `chromeProcesses` | {'int': 3073} |
| `chromeProfiles` | {'int': 3073} |
| `chromeRendererMaxPssKb` | {'int': 3073} |
| `chromeRendererPssKb` | {'int': 3073} |
| `chromeRenderers` | {'int': 3073} |
| `chromeTabs` | {'int': 3073} |
| `chromeTabsProbedProfiles` | {'int': 3073} |
| `chromeUtilityPssKb` | {'int': 3073} |
| `desktopPssKb` | {'int': 3073} |
| `hostPssKb` | {'int': 3073} |
| `kind` | {'str': 3073} |
| `memAvailableKb` | {'int': 3073} |
| `memTotalKb` | {'int': 3073} |
| `otherPssKb` | {'int': 3073} |
| `processes` | {'int': 3073} |
| `pssFallbackProcesses` | {'int': 3073} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3073} |
| `boundedLogPssKb` | {'int': 3073} |
| `boxNodeOtherPssKb` | {'int': 3073} |
| `cookiePersistPssKb` | {'int': 3073} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3073} |
| `execDaemonWindowProcesses` | {'int': 3073} |
| `execDaemonWindowPssKb` | {'int': 3073} |
| `kind` | {'str': 3073} |
| `playwrightServerPssKb` | {'int': 3073} |
| `playwrightWorkerPssKb` | {'int': 3073} |
| `sandHostPssKb` | {'int': 3073} |
| `sessionSyncPssKb` | {'int': 3073} |
| `supervisorPssKb` | {'int': 3073} |
| `uaGovernorPssKb` | {'int': 3073} |
| `unrecognizedNodeProcesses` | {'int': 3073} |
| `unrecognizedNodePssKb` | {'int': 3073} |
| `webBotAuthPssKb` | {'int': 3073} |
| `windowRouterPssKb` | {'int': 3073} |
| `xfcePanelPssKb` | {'int': 3073} |
| `xvfbPssKb` | {'int': 3073} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 743} |
| `kind` | {'str': 743} |
| `source` | {'str': 743} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3073 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
