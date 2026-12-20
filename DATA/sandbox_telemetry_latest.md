# sandbox_telemetry_parse — 2026-12-20 04:26:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6578088 lines=14276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6417 |
| `process_role_sample` | 6417 |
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
| `chromeBrowserPssKb` | {'int': 6417} |
| `chromeGpuPssKb` | {'int': 6417} |
| `chromeOtherPssKb` | {'int': 6417} |
| `chromeProcesses` | {'int': 6417} |
| `chromeProfiles` | {'int': 6417} |
| `chromeRendererMaxPssKb` | {'int': 6417} |
| `chromeRendererPssKb` | {'int': 6417} |
| `chromeRenderers` | {'int': 6417} |
| `chromeTabs` | {'int': 6417} |
| `chromeTabsProbedProfiles` | {'int': 6417} |
| `chromeUtilityPssKb` | {'int': 6417} |
| `desktopPssKb` | {'int': 6417} |
| `hostPssKb` | {'int': 6417} |
| `kind` | {'str': 6417} |
| `memAvailableKb` | {'int': 6417} |
| `memTotalKb` | {'int': 6417} |
| `otherPssKb` | {'int': 6417} |
| `processes` | {'int': 6417} |
| `pssFallbackProcesses` | {'int': 6417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6417} |
| `boundedLogPssKb` | {'int': 6417} |
| `boxNodeOtherPssKb` | {'int': 6417} |
| `cookiePersistPssKb` | {'int': 6417} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6417} |
| `execDaemonWindowProcesses` | {'int': 6417} |
| `execDaemonWindowPssKb` | {'int': 6417} |
| `kind` | {'str': 6417} |
| `playwrightServerPssKb` | {'int': 6417} |
| `playwrightWorkerPssKb` | {'int': 6417} |
| `sandHostPssKb` | {'int': 6417} |
| `sessionSyncPssKb` | {'int': 6417} |
| `supervisorPssKb` | {'int': 6417} |
| `uaGovernorPssKb` | {'int': 6417} |
| `unrecognizedNodeProcesses` | {'int': 6417} |
| `unrecognizedNodePssKb` | {'int': 6417} |
| `webBotAuthPssKb` | {'int': 6417} |
| `windowRouterPssKb` | {'int': 6417} |
| `xfcePanelPssKb` | {'int': 6417} |
| `xvfbPssKb` | {'int': 6417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1430} |
| `kind` | {'str': 1430} |
| `source` | {'str': 1430} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
