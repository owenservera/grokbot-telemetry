# sandbox_telemetry_parse — 2026-12-18 03:19:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5393112 lines=11704
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5258 |
| `process_role_sample` | 5258 |
| `store_fuse_start` | 1178 |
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
| `chromeBrowserPssKb` | {'int': 5258} |
| `chromeGpuPssKb` | {'int': 5258} |
| `chromeOtherPssKb` | {'int': 5258} |
| `chromeProcesses` | {'int': 5258} |
| `chromeProfiles` | {'int': 5258} |
| `chromeRendererMaxPssKb` | {'int': 5258} |
| `chromeRendererPssKb` | {'int': 5258} |
| `chromeRenderers` | {'int': 5258} |
| `chromeTabs` | {'int': 5258} |
| `chromeTabsProbedProfiles` | {'int': 5258} |
| `chromeUtilityPssKb` | {'int': 5258} |
| `desktopPssKb` | {'int': 5258} |
| `hostPssKb` | {'int': 5258} |
| `kind` | {'str': 5258} |
| `memAvailableKb` | {'int': 5258} |
| `memTotalKb` | {'int': 5258} |
| `otherPssKb` | {'int': 5258} |
| `processes` | {'int': 5258} |
| `pssFallbackProcesses` | {'int': 5258} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5258} |
| `boundedLogPssKb` | {'int': 5258} |
| `boxNodeOtherPssKb` | {'int': 5258} |
| `cookiePersistPssKb` | {'int': 5258} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5258} |
| `execDaemonWindowProcesses` | {'int': 5258} |
| `execDaemonWindowPssKb` | {'int': 5258} |
| `kind` | {'str': 5258} |
| `playwrightServerPssKb` | {'int': 5258} |
| `playwrightWorkerPssKb` | {'int': 5258} |
| `sandHostPssKb` | {'int': 5258} |
| `sessionSyncPssKb` | {'int': 5258} |
| `supervisorPssKb` | {'int': 5258} |
| `uaGovernorPssKb` | {'int': 5258} |
| `unrecognizedNodeProcesses` | {'int': 5258} |
| `unrecognizedNodePssKb` | {'int': 5258} |
| `webBotAuthPssKb` | {'int': 5258} |
| `windowRouterPssKb` | {'int': 5258} |
| `xfcePanelPssKb` | {'int': 5258} |
| `xvfbPssKb` | {'int': 5258} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1178} |
| `kind` | {'str': 1178} |
| `source` | {'str': 1178} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5258 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
