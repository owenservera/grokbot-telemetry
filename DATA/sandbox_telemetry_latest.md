# sandbox_telemetry_parse — 2026-12-22 13:35:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7601659 lines=16488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7417 |
| `process_role_sample` | 7417 |
| `store_fuse_start` | 1642 |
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
| `chromeBrowserPssKb` | {'int': 7417} |
| `chromeGpuPssKb` | {'int': 7417} |
| `chromeOtherPssKb` | {'int': 7417} |
| `chromeProcesses` | {'int': 7417} |
| `chromeProfiles` | {'int': 7417} |
| `chromeRendererMaxPssKb` | {'int': 7417} |
| `chromeRendererPssKb` | {'int': 7417} |
| `chromeRenderers` | {'int': 7417} |
| `chromeTabs` | {'int': 7417} |
| `chromeTabsProbedProfiles` | {'int': 7417} |
| `chromeUtilityPssKb` | {'int': 7417} |
| `desktopPssKb` | {'int': 7417} |
| `hostPssKb` | {'int': 7417} |
| `kind` | {'str': 7417} |
| `memAvailableKb` | {'int': 7417} |
| `memTotalKb` | {'int': 7417} |
| `otherPssKb` | {'int': 7417} |
| `processes` | {'int': 7417} |
| `pssFallbackProcesses` | {'int': 7417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7417} |
| `boundedLogPssKb` | {'int': 7417} |
| `boxNodeOtherPssKb` | {'int': 7417} |
| `cookiePersistPssKb` | {'int': 7417} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7417} |
| `execDaemonWindowProcesses` | {'int': 7417} |
| `execDaemonWindowPssKb` | {'int': 7417} |
| `kind` | {'str': 7417} |
| `playwrightServerPssKb` | {'int': 7417} |
| `playwrightWorkerPssKb` | {'int': 7417} |
| `sandHostPssKb` | {'int': 7417} |
| `sessionSyncPssKb` | {'int': 7417} |
| `supervisorPssKb` | {'int': 7417} |
| `uaGovernorPssKb` | {'int': 7417} |
| `unrecognizedNodeProcesses` | {'int': 7417} |
| `unrecognizedNodePssKb` | {'int': 7417} |
| `webBotAuthPssKb` | {'int': 7417} |
| `windowRouterPssKb` | {'int': 7417} |
| `xfcePanelPssKb` | {'int': 7417} |
| `xvfbPssKb` | {'int': 7417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1642} |
| `kind` | {'str': 1642} |
| `source` | {'str': 1642} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
