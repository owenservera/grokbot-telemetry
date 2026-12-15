# sandbox_telemetry_parse — 2026-12-15 12:07:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2571942 lines=5646
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2509 |
| `process_role_sample` | 2509 |
| `store_fuse_start` | 620 |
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
| `chromeBrowserPssKb` | {'int': 2509} |
| `chromeGpuPssKb` | {'int': 2509} |
| `chromeOtherPssKb` | {'int': 2509} |
| `chromeProcesses` | {'int': 2509} |
| `chromeProfiles` | {'int': 2509} |
| `chromeRendererMaxPssKb` | {'int': 2509} |
| `chromeRendererPssKb` | {'int': 2509} |
| `chromeRenderers` | {'int': 2509} |
| `chromeTabs` | {'int': 2509} |
| `chromeTabsProbedProfiles` | {'int': 2509} |
| `chromeUtilityPssKb` | {'int': 2509} |
| `desktopPssKb` | {'int': 2509} |
| `hostPssKb` | {'int': 2509} |
| `kind` | {'str': 2509} |
| `memAvailableKb` | {'int': 2509} |
| `memTotalKb` | {'int': 2509} |
| `otherPssKb` | {'int': 2509} |
| `processes` | {'int': 2509} |
| `pssFallbackProcesses` | {'int': 2509} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2509} |
| `boundedLogPssKb` | {'int': 2509} |
| `boxNodeOtherPssKb` | {'int': 2509} |
| `cookiePersistPssKb` | {'int': 2509} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2509} |
| `execDaemonWindowProcesses` | {'int': 2509} |
| `execDaemonWindowPssKb` | {'int': 2509} |
| `kind` | {'str': 2509} |
| `playwrightServerPssKb` | {'int': 2509} |
| `playwrightWorkerPssKb` | {'int': 2509} |
| `sandHostPssKb` | {'int': 2509} |
| `sessionSyncPssKb` | {'int': 2509} |
| `supervisorPssKb` | {'int': 2509} |
| `uaGovernorPssKb` | {'int': 2509} |
| `unrecognizedNodeProcesses` | {'int': 2509} |
| `unrecognizedNodePssKb` | {'int': 2509} |
| `webBotAuthPssKb` | {'int': 2509} |
| `windowRouterPssKb` | {'int': 2509} |
| `xfcePanelPssKb` | {'int': 2509} |
| `xvfbPssKb` | {'int': 2509} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 620} |
| `kind` | {'str': 620} |
| `source` | {'str': 620} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2509 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
