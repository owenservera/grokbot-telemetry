# sandbox_telemetry_parse — 2026-12-22 14:32:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7640753 lines=16573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7455 |
| `process_role_sample` | 7455 |
| `store_fuse_start` | 1651 |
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
| `chromeBrowserPssKb` | {'int': 7455} |
| `chromeGpuPssKb` | {'int': 7455} |
| `chromeOtherPssKb` | {'int': 7455} |
| `chromeProcesses` | {'int': 7455} |
| `chromeProfiles` | {'int': 7455} |
| `chromeRendererMaxPssKb` | {'int': 7455} |
| `chromeRendererPssKb` | {'int': 7455} |
| `chromeRenderers` | {'int': 7455} |
| `chromeTabs` | {'int': 7455} |
| `chromeTabsProbedProfiles` | {'int': 7455} |
| `chromeUtilityPssKb` | {'int': 7455} |
| `desktopPssKb` | {'int': 7455} |
| `hostPssKb` | {'int': 7455} |
| `kind` | {'str': 7455} |
| `memAvailableKb` | {'int': 7455} |
| `memTotalKb` | {'int': 7455} |
| `otherPssKb` | {'int': 7455} |
| `processes` | {'int': 7455} |
| `pssFallbackProcesses` | {'int': 7455} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7455} |
| `boundedLogPssKb` | {'int': 7455} |
| `boxNodeOtherPssKb` | {'int': 7455} |
| `cookiePersistPssKb` | {'int': 7455} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7455} |
| `execDaemonWindowProcesses` | {'int': 7455} |
| `execDaemonWindowPssKb` | {'int': 7455} |
| `kind` | {'str': 7455} |
| `playwrightServerPssKb` | {'int': 7455} |
| `playwrightWorkerPssKb` | {'int': 7455} |
| `sandHostPssKb` | {'int': 7455} |
| `sessionSyncPssKb` | {'int': 7455} |
| `supervisorPssKb` | {'int': 7455} |
| `uaGovernorPssKb` | {'int': 7455} |
| `unrecognizedNodeProcesses` | {'int': 7455} |
| `unrecognizedNodePssKb` | {'int': 7455} |
| `webBotAuthPssKb` | {'int': 7455} |
| `windowRouterPssKb` | {'int': 7455} |
| `xfcePanelPssKb` | {'int': 7455} |
| `xvfbPssKb` | {'int': 7455} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1651} |
| `kind` | {'str': 1651} |
| `source` | {'str': 1651} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7455 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
