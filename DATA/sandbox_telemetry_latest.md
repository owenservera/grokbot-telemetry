# sandbox_telemetry_parse — 2026-12-21 22:42:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6988254 lines=15151
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6819 |
| `process_role_sample` | 6819 |
| `store_fuse_start` | 1501 |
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
| `chromeBrowserPssKb` | {'int': 6819} |
| `chromeGpuPssKb` | {'int': 6819} |
| `chromeOtherPssKb` | {'int': 6819} |
| `chromeProcesses` | {'int': 6819} |
| `chromeProfiles` | {'int': 6819} |
| `chromeRendererMaxPssKb` | {'int': 6819} |
| `chromeRendererPssKb` | {'int': 6819} |
| `chromeRenderers` | {'int': 6819} |
| `chromeTabs` | {'int': 6819} |
| `chromeTabsProbedProfiles` | {'int': 6819} |
| `chromeUtilityPssKb` | {'int': 6819} |
| `desktopPssKb` | {'int': 6819} |
| `hostPssKb` | {'int': 6819} |
| `kind` | {'str': 6819} |
| `memAvailableKb` | {'int': 6819} |
| `memTotalKb` | {'int': 6819} |
| `otherPssKb` | {'int': 6819} |
| `processes` | {'int': 6819} |
| `pssFallbackProcesses` | {'int': 6819} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6819} |
| `boundedLogPssKb` | {'int': 6819} |
| `boxNodeOtherPssKb` | {'int': 6819} |
| `cookiePersistPssKb` | {'int': 6819} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6819} |
| `execDaemonWindowProcesses` | {'int': 6819} |
| `execDaemonWindowPssKb` | {'int': 6819} |
| `kind` | {'str': 6819} |
| `playwrightServerPssKb` | {'int': 6819} |
| `playwrightWorkerPssKb` | {'int': 6819} |
| `sandHostPssKb` | {'int': 6819} |
| `sessionSyncPssKb` | {'int': 6819} |
| `supervisorPssKb` | {'int': 6819} |
| `uaGovernorPssKb` | {'int': 6819} |
| `unrecognizedNodeProcesses` | {'int': 6819} |
| `unrecognizedNodePssKb` | {'int': 6819} |
| `webBotAuthPssKb` | {'int': 6819} |
| `windowRouterPssKb` | {'int': 6819} |
| `xfcePanelPssKb` | {'int': 6819} |
| `xvfbPssKb` | {'int': 6819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1501} |
| `kind` | {'str': 1501} |
| `source` | {'str': 1501} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6819 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
