# sandbox_telemetry_parse — 2026-12-17 20:18:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5089689 lines=11051
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4962 |
| `process_role_sample` | 4962 |
| `store_fuse_start` | 1117 |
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
| `chromeBrowserPssKb` | {'int': 4962} |
| `chromeGpuPssKb` | {'int': 4962} |
| `chromeOtherPssKb` | {'int': 4962} |
| `chromeProcesses` | {'int': 4962} |
| `chromeProfiles` | {'int': 4962} |
| `chromeRendererMaxPssKb` | {'int': 4962} |
| `chromeRendererPssKb` | {'int': 4962} |
| `chromeRenderers` | {'int': 4962} |
| `chromeTabs` | {'int': 4962} |
| `chromeTabsProbedProfiles` | {'int': 4962} |
| `chromeUtilityPssKb` | {'int': 4962} |
| `desktopPssKb` | {'int': 4962} |
| `hostPssKb` | {'int': 4962} |
| `kind` | {'str': 4962} |
| `memAvailableKb` | {'int': 4962} |
| `memTotalKb` | {'int': 4962} |
| `otherPssKb` | {'int': 4962} |
| `processes` | {'int': 4962} |
| `pssFallbackProcesses` | {'int': 4962} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4962} |
| `boundedLogPssKb` | {'int': 4962} |
| `boxNodeOtherPssKb` | {'int': 4962} |
| `cookiePersistPssKb` | {'int': 4962} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4962} |
| `execDaemonWindowProcesses` | {'int': 4962} |
| `execDaemonWindowPssKb` | {'int': 4962} |
| `kind` | {'str': 4962} |
| `playwrightServerPssKb` | {'int': 4962} |
| `playwrightWorkerPssKb` | {'int': 4962} |
| `sandHostPssKb` | {'int': 4962} |
| `sessionSyncPssKb` | {'int': 4962} |
| `supervisorPssKb` | {'int': 4962} |
| `uaGovernorPssKb` | {'int': 4962} |
| `unrecognizedNodeProcesses` | {'int': 4962} |
| `unrecognizedNodePssKb` | {'int': 4962} |
| `webBotAuthPssKb` | {'int': 4962} |
| `windowRouterPssKb` | {'int': 4962} |
| `xfcePanelPssKb` | {'int': 4962} |
| `xvfbPssKb` | {'int': 4962} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1117} |
| `kind` | {'str': 1117} |
| `source` | {'str': 1117} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4962 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
