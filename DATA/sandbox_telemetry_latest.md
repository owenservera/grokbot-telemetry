# sandbox_telemetry_parse — 2026-12-21 20:30:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6888411 lines=14938
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6721 |
| `process_role_sample` | 6721 |
| `store_fuse_start` | 1484 |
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
| `chromeBrowserPssKb` | {'int': 6721} |
| `chromeGpuPssKb` | {'int': 6721} |
| `chromeOtherPssKb` | {'int': 6721} |
| `chromeProcesses` | {'int': 6721} |
| `chromeProfiles` | {'int': 6721} |
| `chromeRendererMaxPssKb` | {'int': 6721} |
| `chromeRendererPssKb` | {'int': 6721} |
| `chromeRenderers` | {'int': 6721} |
| `chromeTabs` | {'int': 6721} |
| `chromeTabsProbedProfiles` | {'int': 6721} |
| `chromeUtilityPssKb` | {'int': 6721} |
| `desktopPssKb` | {'int': 6721} |
| `hostPssKb` | {'int': 6721} |
| `kind` | {'str': 6721} |
| `memAvailableKb` | {'int': 6721} |
| `memTotalKb` | {'int': 6721} |
| `otherPssKb` | {'int': 6721} |
| `processes` | {'int': 6721} |
| `pssFallbackProcesses` | {'int': 6721} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6721} |
| `boundedLogPssKb` | {'int': 6721} |
| `boxNodeOtherPssKb` | {'int': 6721} |
| `cookiePersistPssKb` | {'int': 6721} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6721} |
| `execDaemonWindowProcesses` | {'int': 6721} |
| `execDaemonWindowPssKb` | {'int': 6721} |
| `kind` | {'str': 6721} |
| `playwrightServerPssKb` | {'int': 6721} |
| `playwrightWorkerPssKb` | {'int': 6721} |
| `sandHostPssKb` | {'int': 6721} |
| `sessionSyncPssKb` | {'int': 6721} |
| `supervisorPssKb` | {'int': 6721} |
| `uaGovernorPssKb` | {'int': 6721} |
| `unrecognizedNodeProcesses` | {'int': 6721} |
| `unrecognizedNodePssKb` | {'int': 6721} |
| `webBotAuthPssKb` | {'int': 6721} |
| `windowRouterPssKb` | {'int': 6721} |
| `xfcePanelPssKb` | {'int': 6721} |
| `xvfbPssKb` | {'int': 6721} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1484} |
| `kind` | {'str': 1484} |
| `source` | {'str': 1484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6721 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
