# sandbox_telemetry_parse — 2026-12-18 01:45:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5328549 lines=11562
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5195 |
| `process_role_sample` | 5195 |
| `store_fuse_start` | 1162 |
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
| `chromeBrowserPssKb` | {'int': 5195} |
| `chromeGpuPssKb` | {'int': 5195} |
| `chromeOtherPssKb` | {'int': 5195} |
| `chromeProcesses` | {'int': 5195} |
| `chromeProfiles` | {'int': 5195} |
| `chromeRendererMaxPssKb` | {'int': 5195} |
| `chromeRendererPssKb` | {'int': 5195} |
| `chromeRenderers` | {'int': 5195} |
| `chromeTabs` | {'int': 5195} |
| `chromeTabsProbedProfiles` | {'int': 5195} |
| `chromeUtilityPssKb` | {'int': 5195} |
| `desktopPssKb` | {'int': 5195} |
| `hostPssKb` | {'int': 5195} |
| `kind` | {'str': 5195} |
| `memAvailableKb` | {'int': 5195} |
| `memTotalKb` | {'int': 5195} |
| `otherPssKb` | {'int': 5195} |
| `processes` | {'int': 5195} |
| `pssFallbackProcesses` | {'int': 5195} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5195} |
| `boundedLogPssKb` | {'int': 5195} |
| `boxNodeOtherPssKb` | {'int': 5195} |
| `cookiePersistPssKb` | {'int': 5195} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5195} |
| `execDaemonWindowProcesses` | {'int': 5195} |
| `execDaemonWindowPssKb` | {'int': 5195} |
| `kind` | {'str': 5195} |
| `playwrightServerPssKb` | {'int': 5195} |
| `playwrightWorkerPssKb` | {'int': 5195} |
| `sandHostPssKb` | {'int': 5195} |
| `sessionSyncPssKb` | {'int': 5195} |
| `supervisorPssKb` | {'int': 5195} |
| `uaGovernorPssKb` | {'int': 5195} |
| `unrecognizedNodeProcesses` | {'int': 5195} |
| `unrecognizedNodePssKb` | {'int': 5195} |
| `webBotAuthPssKb` | {'int': 5195} |
| `windowRouterPssKb` | {'int': 5195} |
| `xfcePanelPssKb` | {'int': 5195} |
| `xvfbPssKb` | {'int': 5195} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1162} |
| `kind` | {'str': 1162} |
| `source` | {'str': 1162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5195 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
