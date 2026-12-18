# sandbox_telemetry_parse — 2026-12-18 01:14:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5299156 lines=11502
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5166 |
| `process_role_sample` | 5166 |
| `store_fuse_start` | 1160 |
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
| `chromeBrowserPssKb` | {'int': 5166} |
| `chromeGpuPssKb` | {'int': 5166} |
| `chromeOtherPssKb` | {'int': 5166} |
| `chromeProcesses` | {'int': 5166} |
| `chromeProfiles` | {'int': 5166} |
| `chromeRendererMaxPssKb` | {'int': 5166} |
| `chromeRendererPssKb` | {'int': 5166} |
| `chromeRenderers` | {'int': 5166} |
| `chromeTabs` | {'int': 5166} |
| `chromeTabsProbedProfiles` | {'int': 5166} |
| `chromeUtilityPssKb` | {'int': 5166} |
| `desktopPssKb` | {'int': 5166} |
| `hostPssKb` | {'int': 5166} |
| `kind` | {'str': 5166} |
| `memAvailableKb` | {'int': 5166} |
| `memTotalKb` | {'int': 5166} |
| `otherPssKb` | {'int': 5166} |
| `processes` | {'int': 5166} |
| `pssFallbackProcesses` | {'int': 5166} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5166} |
| `boundedLogPssKb` | {'int': 5166} |
| `boxNodeOtherPssKb` | {'int': 5166} |
| `cookiePersistPssKb` | {'int': 5166} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5166} |
| `execDaemonWindowProcesses` | {'int': 5166} |
| `execDaemonWindowPssKb` | {'int': 5166} |
| `kind` | {'str': 5166} |
| `playwrightServerPssKb` | {'int': 5166} |
| `playwrightWorkerPssKb` | {'int': 5166} |
| `sandHostPssKb` | {'int': 5166} |
| `sessionSyncPssKb` | {'int': 5166} |
| `supervisorPssKb` | {'int': 5166} |
| `uaGovernorPssKb` | {'int': 5166} |
| `unrecognizedNodeProcesses` | {'int': 5166} |
| `unrecognizedNodePssKb` | {'int': 5166} |
| `webBotAuthPssKb` | {'int': 5166} |
| `windowRouterPssKb` | {'int': 5166} |
| `xfcePanelPssKb` | {'int': 5166} |
| `xvfbPssKb` | {'int': 5166} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1160} |
| `kind` | {'str': 1160} |
| `source` | {'str': 1160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5166 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
