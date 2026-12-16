# sandbox_telemetry_parse — 2026-12-16 22:48:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4098459 lines=8925
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3996 |
| `process_role_sample` | 3996 |
| `store_fuse_start` | 923 |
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
| `chromeBrowserPssKb` | {'int': 3996} |
| `chromeGpuPssKb` | {'int': 3996} |
| `chromeOtherPssKb` | {'int': 3996} |
| `chromeProcesses` | {'int': 3996} |
| `chromeProfiles` | {'int': 3996} |
| `chromeRendererMaxPssKb` | {'int': 3996} |
| `chromeRendererPssKb` | {'int': 3996} |
| `chromeRenderers` | {'int': 3996} |
| `chromeTabs` | {'int': 3996} |
| `chromeTabsProbedProfiles` | {'int': 3996} |
| `chromeUtilityPssKb` | {'int': 3996} |
| `desktopPssKb` | {'int': 3996} |
| `hostPssKb` | {'int': 3996} |
| `kind` | {'str': 3996} |
| `memAvailableKb` | {'int': 3996} |
| `memTotalKb` | {'int': 3996} |
| `otherPssKb` | {'int': 3996} |
| `processes` | {'int': 3996} |
| `pssFallbackProcesses` | {'int': 3996} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3996} |
| `boundedLogPssKb` | {'int': 3996} |
| `boxNodeOtherPssKb` | {'int': 3996} |
| `cookiePersistPssKb` | {'int': 3996} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3996} |
| `execDaemonWindowProcesses` | {'int': 3996} |
| `execDaemonWindowPssKb` | {'int': 3996} |
| `kind` | {'str': 3996} |
| `playwrightServerPssKb` | {'int': 3996} |
| `playwrightWorkerPssKb` | {'int': 3996} |
| `sandHostPssKb` | {'int': 3996} |
| `sessionSyncPssKb` | {'int': 3996} |
| `supervisorPssKb` | {'int': 3996} |
| `uaGovernorPssKb` | {'int': 3996} |
| `unrecognizedNodeProcesses` | {'int': 3996} |
| `unrecognizedNodePssKb` | {'int': 3996} |
| `webBotAuthPssKb` | {'int': 3996} |
| `windowRouterPssKb` | {'int': 3996} |
| `xfcePanelPssKb` | {'int': 3996} |
| `xvfbPssKb` | {'int': 3996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 923} |
| `kind` | {'str': 923} |
| `source` | {'str': 923} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3996 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
