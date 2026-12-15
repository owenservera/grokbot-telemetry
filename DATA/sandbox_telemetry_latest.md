# sandbox_telemetry_parse — 2026-12-15 22:43:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3037089 lines=6648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2962 |
| `process_role_sample` | 2962 |
| `store_fuse_start` | 714 |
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
| `chromeBrowserPssKb` | {'int': 2962} |
| `chromeGpuPssKb` | {'int': 2962} |
| `chromeOtherPssKb` | {'int': 2962} |
| `chromeProcesses` | {'int': 2962} |
| `chromeProfiles` | {'int': 2962} |
| `chromeRendererMaxPssKb` | {'int': 2962} |
| `chromeRendererPssKb` | {'int': 2962} |
| `chromeRenderers` | {'int': 2962} |
| `chromeTabs` | {'int': 2962} |
| `chromeTabsProbedProfiles` | {'int': 2962} |
| `chromeUtilityPssKb` | {'int': 2962} |
| `desktopPssKb` | {'int': 2962} |
| `hostPssKb` | {'int': 2962} |
| `kind` | {'str': 2962} |
| `memAvailableKb` | {'int': 2962} |
| `memTotalKb` | {'int': 2962} |
| `otherPssKb` | {'int': 2962} |
| `processes` | {'int': 2962} |
| `pssFallbackProcesses` | {'int': 2962} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2962} |
| `boundedLogPssKb` | {'int': 2962} |
| `boxNodeOtherPssKb` | {'int': 2962} |
| `cookiePersistPssKb` | {'int': 2962} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2962} |
| `execDaemonWindowProcesses` | {'int': 2962} |
| `execDaemonWindowPssKb` | {'int': 2962} |
| `kind` | {'str': 2962} |
| `playwrightServerPssKb` | {'int': 2962} |
| `playwrightWorkerPssKb` | {'int': 2962} |
| `sandHostPssKb` | {'int': 2962} |
| `sessionSyncPssKb` | {'int': 2962} |
| `supervisorPssKb` | {'int': 2962} |
| `uaGovernorPssKb` | {'int': 2962} |
| `unrecognizedNodeProcesses` | {'int': 2962} |
| `unrecognizedNodePssKb` | {'int': 2962} |
| `webBotAuthPssKb` | {'int': 2962} |
| `windowRouterPssKb` | {'int': 2962} |
| `xfcePanelPssKb` | {'int': 2962} |
| `xvfbPssKb` | {'int': 2962} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 714} |
| `kind` | {'str': 714} |
| `source` | {'str': 714} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2962 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
