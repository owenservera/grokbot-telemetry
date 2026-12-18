# sandbox_telemetry_parse — 2026-12-18 18:17:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6027019 lines=13080
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5878 |
| `process_role_sample` | 5878 |
| `store_fuse_start` | 1314 |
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
| `chromeBrowserPssKb` | {'int': 5878} |
| `chromeGpuPssKb` | {'int': 5878} |
| `chromeOtherPssKb` | {'int': 5878} |
| `chromeProcesses` | {'int': 5878} |
| `chromeProfiles` | {'int': 5878} |
| `chromeRendererMaxPssKb` | {'int': 5878} |
| `chromeRendererPssKb` | {'int': 5878} |
| `chromeRenderers` | {'int': 5878} |
| `chromeTabs` | {'int': 5878} |
| `chromeTabsProbedProfiles` | {'int': 5878} |
| `chromeUtilityPssKb` | {'int': 5878} |
| `desktopPssKb` | {'int': 5878} |
| `hostPssKb` | {'int': 5878} |
| `kind` | {'str': 5878} |
| `memAvailableKb` | {'int': 5878} |
| `memTotalKb` | {'int': 5878} |
| `otherPssKb` | {'int': 5878} |
| `processes` | {'int': 5878} |
| `pssFallbackProcesses` | {'int': 5878} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5878} |
| `boundedLogPssKb` | {'int': 5878} |
| `boxNodeOtherPssKb` | {'int': 5878} |
| `cookiePersistPssKb` | {'int': 5878} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5878} |
| `execDaemonWindowProcesses` | {'int': 5878} |
| `execDaemonWindowPssKb` | {'int': 5878} |
| `kind` | {'str': 5878} |
| `playwrightServerPssKb` | {'int': 5878} |
| `playwrightWorkerPssKb` | {'int': 5878} |
| `sandHostPssKb` | {'int': 5878} |
| `sessionSyncPssKb` | {'int': 5878} |
| `supervisorPssKb` | {'int': 5878} |
| `uaGovernorPssKb` | {'int': 5878} |
| `unrecognizedNodeProcesses` | {'int': 5878} |
| `unrecognizedNodePssKb` | {'int': 5878} |
| `webBotAuthPssKb` | {'int': 5878} |
| `windowRouterPssKb` | {'int': 5878} |
| `xfcePanelPssKb` | {'int': 5878} |
| `xvfbPssKb` | {'int': 5878} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1314} |
| `kind` | {'str': 1314} |
| `source` | {'str': 1314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5878 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
