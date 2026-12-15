# sandbox_telemetry_parse — 2026-12-15 12:26:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2582341 lines=5670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2519 |
| `process_role_sample` | 2519 |
| `store_fuse_start` | 624 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2519} |
| `chromeGpuPssKb` | {'int': 2519} |
| `chromeOtherPssKb` | {'int': 2519} |
| `chromeProcesses` | {'int': 2519} |
| `chromeProfiles` | {'int': 2519} |
| `chromeRendererMaxPssKb` | {'int': 2519} |
| `chromeRendererPssKb` | {'int': 2519} |
| `chromeRenderers` | {'int': 2519} |
| `chromeTabs` | {'int': 2519} |
| `chromeTabsProbedProfiles` | {'int': 2519} |
| `chromeUtilityPssKb` | {'int': 2519} |
| `desktopPssKb` | {'int': 2519} |
| `hostPssKb` | {'int': 2519} |
| `kind` | {'str': 2519} |
| `memAvailableKb` | {'int': 2519} |
| `memTotalKb` | {'int': 2519} |
| `otherPssKb` | {'int': 2519} |
| `processes` | {'int': 2519} |
| `pssFallbackProcesses` | {'int': 2519} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2519} |
| `boundedLogPssKb` | {'int': 2519} |
| `boxNodeOtherPssKb` | {'int': 2519} |
| `cookiePersistPssKb` | {'int': 2519} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2519} |
| `execDaemonWindowProcesses` | {'int': 2519} |
| `execDaemonWindowPssKb` | {'int': 2519} |
| `kind` | {'str': 2519} |
| `playwrightServerPssKb` | {'int': 2519} |
| `playwrightWorkerPssKb` | {'int': 2519} |
| `sandHostPssKb` | {'int': 2519} |
| `sessionSyncPssKb` | {'int': 2519} |
| `supervisorPssKb` | {'int': 2519} |
| `uaGovernorPssKb` | {'int': 2519} |
| `unrecognizedNodeProcesses` | {'int': 2519} |
| `unrecognizedNodePssKb` | {'int': 2519} |
| `webBotAuthPssKb` | {'int': 2519} |
| `windowRouterPssKb` | {'int': 2519} |
| `xfcePanelPssKb` | {'int': 2519} |
| `xvfbPssKb` | {'int': 2519} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 624} |
| `kind` | {'str': 624} |
| `source` | {'str': 624} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2519 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
