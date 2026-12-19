# sandbox_telemetry_parse — 2026-12-19 04:27:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6463362 lines=14025
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6305 |
| `process_role_sample` | 6305 |
| `store_fuse_start` | 1405 |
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
| `chromeBrowserPssKb` | {'int': 6305} |
| `chromeGpuPssKb` | {'int': 6305} |
| `chromeOtherPssKb` | {'int': 6305} |
| `chromeProcesses` | {'int': 6305} |
| `chromeProfiles` | {'int': 6305} |
| `chromeRendererMaxPssKb` | {'int': 6305} |
| `chromeRendererPssKb` | {'int': 6305} |
| `chromeRenderers` | {'int': 6305} |
| `chromeTabs` | {'int': 6305} |
| `chromeTabsProbedProfiles` | {'int': 6305} |
| `chromeUtilityPssKb` | {'int': 6305} |
| `desktopPssKb` | {'int': 6305} |
| `hostPssKb` | {'int': 6305} |
| `kind` | {'str': 6305} |
| `memAvailableKb` | {'int': 6305} |
| `memTotalKb` | {'int': 6305} |
| `otherPssKb` | {'int': 6305} |
| `processes` | {'int': 6305} |
| `pssFallbackProcesses` | {'int': 6305} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6305} |
| `boundedLogPssKb` | {'int': 6305} |
| `boxNodeOtherPssKb` | {'int': 6305} |
| `cookiePersistPssKb` | {'int': 6305} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6305} |
| `execDaemonWindowProcesses` | {'int': 6305} |
| `execDaemonWindowPssKb` | {'int': 6305} |
| `kind` | {'str': 6305} |
| `playwrightServerPssKb` | {'int': 6305} |
| `playwrightWorkerPssKb` | {'int': 6305} |
| `sandHostPssKb` | {'int': 6305} |
| `sessionSyncPssKb` | {'int': 6305} |
| `supervisorPssKb` | {'int': 6305} |
| `uaGovernorPssKb` | {'int': 6305} |
| `unrecognizedNodeProcesses` | {'int': 6305} |
| `unrecognizedNodePssKb` | {'int': 6305} |
| `webBotAuthPssKb` | {'int': 6305} |
| `windowRouterPssKb` | {'int': 6305} |
| `xfcePanelPssKb` | {'int': 6305} |
| `xvfbPssKb` | {'int': 6305} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1405} |
| `kind` | {'str': 1405} |
| `source` | {'str': 1405} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6305 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
