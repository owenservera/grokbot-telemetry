# sandbox_telemetry_parse — 2026-12-21 20:09:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6870156 lines=14900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6703 |
| `process_role_sample` | 6703 |
| `store_fuse_start` | 1482 |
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
| `chromeBrowserPssKb` | {'int': 6703} |
| `chromeGpuPssKb` | {'int': 6703} |
| `chromeOtherPssKb` | {'int': 6703} |
| `chromeProcesses` | {'int': 6703} |
| `chromeProfiles` | {'int': 6703} |
| `chromeRendererMaxPssKb` | {'int': 6703} |
| `chromeRendererPssKb` | {'int': 6703} |
| `chromeRenderers` | {'int': 6703} |
| `chromeTabs` | {'int': 6703} |
| `chromeTabsProbedProfiles` | {'int': 6703} |
| `chromeUtilityPssKb` | {'int': 6703} |
| `desktopPssKb` | {'int': 6703} |
| `hostPssKb` | {'int': 6703} |
| `kind` | {'str': 6703} |
| `memAvailableKb` | {'int': 6703} |
| `memTotalKb` | {'int': 6703} |
| `otherPssKb` | {'int': 6703} |
| `processes` | {'int': 6703} |
| `pssFallbackProcesses` | {'int': 6703} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6703} |
| `boundedLogPssKb` | {'int': 6703} |
| `boxNodeOtherPssKb` | {'int': 6703} |
| `cookiePersistPssKb` | {'int': 6703} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6703} |
| `execDaemonWindowProcesses` | {'int': 6703} |
| `execDaemonWindowPssKb` | {'int': 6703} |
| `kind` | {'str': 6703} |
| `playwrightServerPssKb` | {'int': 6703} |
| `playwrightWorkerPssKb` | {'int': 6703} |
| `sandHostPssKb` | {'int': 6703} |
| `sessionSyncPssKb` | {'int': 6703} |
| `supervisorPssKb` | {'int': 6703} |
| `uaGovernorPssKb` | {'int': 6703} |
| `unrecognizedNodeProcesses` | {'int': 6703} |
| `unrecognizedNodePssKb` | {'int': 6703} |
| `webBotAuthPssKb` | {'int': 6703} |
| `windowRouterPssKb` | {'int': 6703} |
| `xfcePanelPssKb` | {'int': 6703} |
| `xvfbPssKb` | {'int': 6703} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1482} |
| `kind` | {'str': 1482} |
| `source` | {'str': 1482} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6703 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
