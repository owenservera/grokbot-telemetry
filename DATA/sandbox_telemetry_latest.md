# sandbox_telemetry_parse — 2026-12-17 06:01:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4431905 lines=9639
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4321 |
| `process_role_sample` | 4321 |
| `store_fuse_start` | 987 |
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
| `chromeBrowserPssKb` | {'int': 4321} |
| `chromeGpuPssKb` | {'int': 4321} |
| `chromeOtherPssKb` | {'int': 4321} |
| `chromeProcesses` | {'int': 4321} |
| `chromeProfiles` | {'int': 4321} |
| `chromeRendererMaxPssKb` | {'int': 4321} |
| `chromeRendererPssKb` | {'int': 4321} |
| `chromeRenderers` | {'int': 4321} |
| `chromeTabs` | {'int': 4321} |
| `chromeTabsProbedProfiles` | {'int': 4321} |
| `chromeUtilityPssKb` | {'int': 4321} |
| `desktopPssKb` | {'int': 4321} |
| `hostPssKb` | {'int': 4321} |
| `kind` | {'str': 4321} |
| `memAvailableKb` | {'int': 4321} |
| `memTotalKb` | {'int': 4321} |
| `otherPssKb` | {'int': 4321} |
| `processes` | {'int': 4321} |
| `pssFallbackProcesses` | {'int': 4321} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4321} |
| `boundedLogPssKb` | {'int': 4321} |
| `boxNodeOtherPssKb` | {'int': 4321} |
| `cookiePersistPssKb` | {'int': 4321} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4321} |
| `execDaemonWindowProcesses` | {'int': 4321} |
| `execDaemonWindowPssKb` | {'int': 4321} |
| `kind` | {'str': 4321} |
| `playwrightServerPssKb` | {'int': 4321} |
| `playwrightWorkerPssKb` | {'int': 4321} |
| `sandHostPssKb` | {'int': 4321} |
| `sessionSyncPssKb` | {'int': 4321} |
| `supervisorPssKb` | {'int': 4321} |
| `uaGovernorPssKb` | {'int': 4321} |
| `unrecognizedNodeProcesses` | {'int': 4321} |
| `unrecognizedNodePssKb` | {'int': 4321} |
| `webBotAuthPssKb` | {'int': 4321} |
| `windowRouterPssKb` | {'int': 4321} |
| `xfcePanelPssKb` | {'int': 4321} |
| `xvfbPssKb` | {'int': 4321} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 987} |
| `kind` | {'str': 987} |
| `source` | {'str': 987} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4321 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
