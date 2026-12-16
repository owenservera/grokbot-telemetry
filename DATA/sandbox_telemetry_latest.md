# sandbox_telemetry_parse — 2026-12-16 01:06:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3142172 lines=6878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3064 |
| `process_role_sample` | 3064 |
| `store_fuse_start` | 740 |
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
| `chromeBrowserPssKb` | {'int': 3064} |
| `chromeGpuPssKb` | {'int': 3064} |
| `chromeOtherPssKb` | {'int': 3064} |
| `chromeProcesses` | {'int': 3064} |
| `chromeProfiles` | {'int': 3064} |
| `chromeRendererMaxPssKb` | {'int': 3064} |
| `chromeRendererPssKb` | {'int': 3064} |
| `chromeRenderers` | {'int': 3064} |
| `chromeTabs` | {'int': 3064} |
| `chromeTabsProbedProfiles` | {'int': 3064} |
| `chromeUtilityPssKb` | {'int': 3064} |
| `desktopPssKb` | {'int': 3064} |
| `hostPssKb` | {'int': 3064} |
| `kind` | {'str': 3064} |
| `memAvailableKb` | {'int': 3064} |
| `memTotalKb` | {'int': 3064} |
| `otherPssKb` | {'int': 3064} |
| `processes` | {'int': 3064} |
| `pssFallbackProcesses` | {'int': 3064} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3064} |
| `boundedLogPssKb` | {'int': 3064} |
| `boxNodeOtherPssKb` | {'int': 3064} |
| `cookiePersistPssKb` | {'int': 3064} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3064} |
| `execDaemonWindowProcesses` | {'int': 3064} |
| `execDaemonWindowPssKb` | {'int': 3064} |
| `kind` | {'str': 3064} |
| `playwrightServerPssKb` | {'int': 3064} |
| `playwrightWorkerPssKb` | {'int': 3064} |
| `sandHostPssKb` | {'int': 3064} |
| `sessionSyncPssKb` | {'int': 3064} |
| `supervisorPssKb` | {'int': 3064} |
| `uaGovernorPssKb` | {'int': 3064} |
| `unrecognizedNodeProcesses` | {'int': 3064} |
| `unrecognizedNodePssKb` | {'int': 3064} |
| `webBotAuthPssKb` | {'int': 3064} |
| `windowRouterPssKb` | {'int': 3064} |
| `xfcePanelPssKb` | {'int': 3064} |
| `xvfbPssKb` | {'int': 3064} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 740} |
| `kind` | {'str': 740} |
| `source` | {'str': 740} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3064 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
