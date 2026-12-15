# sandbox_telemetry_parse — 2026-12-15 11:43:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2553462 lines=5606
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2491 |
| `process_role_sample` | 2491 |
| `store_fuse_start` | 616 |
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
| `chromeBrowserPssKb` | {'int': 2491} |
| `chromeGpuPssKb` | {'int': 2491} |
| `chromeOtherPssKb` | {'int': 2491} |
| `chromeProcesses` | {'int': 2491} |
| `chromeProfiles` | {'int': 2491} |
| `chromeRendererMaxPssKb` | {'int': 2491} |
| `chromeRendererPssKb` | {'int': 2491} |
| `chromeRenderers` | {'int': 2491} |
| `chromeTabs` | {'int': 2491} |
| `chromeTabsProbedProfiles` | {'int': 2491} |
| `chromeUtilityPssKb` | {'int': 2491} |
| `desktopPssKb` | {'int': 2491} |
| `hostPssKb` | {'int': 2491} |
| `kind` | {'str': 2491} |
| `memAvailableKb` | {'int': 2491} |
| `memTotalKb` | {'int': 2491} |
| `otherPssKb` | {'int': 2491} |
| `processes` | {'int': 2491} |
| `pssFallbackProcesses` | {'int': 2491} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2491} |
| `boundedLogPssKb` | {'int': 2491} |
| `boxNodeOtherPssKb` | {'int': 2491} |
| `cookiePersistPssKb` | {'int': 2491} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2491} |
| `execDaemonWindowProcesses` | {'int': 2491} |
| `execDaemonWindowPssKb` | {'int': 2491} |
| `kind` | {'str': 2491} |
| `playwrightServerPssKb` | {'int': 2491} |
| `playwrightWorkerPssKb` | {'int': 2491} |
| `sandHostPssKb` | {'int': 2491} |
| `sessionSyncPssKb` | {'int': 2491} |
| `supervisorPssKb` | {'int': 2491} |
| `uaGovernorPssKb` | {'int': 2491} |
| `unrecognizedNodeProcesses` | {'int': 2491} |
| `unrecognizedNodePssKb` | {'int': 2491} |
| `webBotAuthPssKb` | {'int': 2491} |
| `windowRouterPssKb` | {'int': 2491} |
| `xfcePanelPssKb` | {'int': 2491} |
| `xvfbPssKb` | {'int': 2491} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 616} |
| `kind` | {'str': 616} |
| `source` | {'str': 616} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2491 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
