# sandbox_telemetry_parse — 2026-12-18 01:19:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5305222 lines=11514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5172 |
| `process_role_sample` | 5172 |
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
| `chromeBrowserPssKb` | {'int': 5172} |
| `chromeGpuPssKb` | {'int': 5172} |
| `chromeOtherPssKb` | {'int': 5172} |
| `chromeProcesses` | {'int': 5172} |
| `chromeProfiles` | {'int': 5172} |
| `chromeRendererMaxPssKb` | {'int': 5172} |
| `chromeRendererPssKb` | {'int': 5172} |
| `chromeRenderers` | {'int': 5172} |
| `chromeTabs` | {'int': 5172} |
| `chromeTabsProbedProfiles` | {'int': 5172} |
| `chromeUtilityPssKb` | {'int': 5172} |
| `desktopPssKb` | {'int': 5172} |
| `hostPssKb` | {'int': 5172} |
| `kind` | {'str': 5172} |
| `memAvailableKb` | {'int': 5172} |
| `memTotalKb` | {'int': 5172} |
| `otherPssKb` | {'int': 5172} |
| `processes` | {'int': 5172} |
| `pssFallbackProcesses` | {'int': 5172} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5172} |
| `boundedLogPssKb` | {'int': 5172} |
| `boxNodeOtherPssKb` | {'int': 5172} |
| `cookiePersistPssKb` | {'int': 5172} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5172} |
| `execDaemonWindowProcesses` | {'int': 5172} |
| `execDaemonWindowPssKb` | {'int': 5172} |
| `kind` | {'str': 5172} |
| `playwrightServerPssKb` | {'int': 5172} |
| `playwrightWorkerPssKb` | {'int': 5172} |
| `sandHostPssKb` | {'int': 5172} |
| `sessionSyncPssKb` | {'int': 5172} |
| `supervisorPssKb` | {'int': 5172} |
| `uaGovernorPssKb` | {'int': 5172} |
| `unrecognizedNodeProcesses` | {'int': 5172} |
| `unrecognizedNodePssKb` | {'int': 5172} |
| `webBotAuthPssKb` | {'int': 5172} |
| `windowRouterPssKb` | {'int': 5172} |
| `xfcePanelPssKb` | {'int': 5172} |
| `xvfbPssKb` | {'int': 5172} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1160} |
| `kind` | {'str': 1160} |
| `source` | {'str': 1160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5172 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
