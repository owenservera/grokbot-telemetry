# sandbox_telemetry_parse — 2026-12-15 22:48:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3041207 lines=6657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2966 |
| `process_role_sample` | 2966 |
| `store_fuse_start` | 715 |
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
| `chromeBrowserPssKb` | {'int': 2966} |
| `chromeGpuPssKb` | {'int': 2966} |
| `chromeOtherPssKb` | {'int': 2966} |
| `chromeProcesses` | {'int': 2966} |
| `chromeProfiles` | {'int': 2966} |
| `chromeRendererMaxPssKb` | {'int': 2966} |
| `chromeRendererPssKb` | {'int': 2966} |
| `chromeRenderers` | {'int': 2966} |
| `chromeTabs` | {'int': 2966} |
| `chromeTabsProbedProfiles` | {'int': 2966} |
| `chromeUtilityPssKb` | {'int': 2966} |
| `desktopPssKb` | {'int': 2966} |
| `hostPssKb` | {'int': 2966} |
| `kind` | {'str': 2966} |
| `memAvailableKb` | {'int': 2966} |
| `memTotalKb` | {'int': 2966} |
| `otherPssKb` | {'int': 2966} |
| `processes` | {'int': 2966} |
| `pssFallbackProcesses` | {'int': 2966} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2966} |
| `boundedLogPssKb` | {'int': 2966} |
| `boxNodeOtherPssKb` | {'int': 2966} |
| `cookiePersistPssKb` | {'int': 2966} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2966} |
| `execDaemonWindowProcesses` | {'int': 2966} |
| `execDaemonWindowPssKb` | {'int': 2966} |
| `kind` | {'str': 2966} |
| `playwrightServerPssKb` | {'int': 2966} |
| `playwrightWorkerPssKb` | {'int': 2966} |
| `sandHostPssKb` | {'int': 2966} |
| `sessionSyncPssKb` | {'int': 2966} |
| `supervisorPssKb` | {'int': 2966} |
| `uaGovernorPssKb` | {'int': 2966} |
| `unrecognizedNodeProcesses` | {'int': 2966} |
| `unrecognizedNodePssKb` | {'int': 2966} |
| `webBotAuthPssKb` | {'int': 2966} |
| `windowRouterPssKb` | {'int': 2966} |
| `xfcePanelPssKb` | {'int': 2966} |
| `xvfbPssKb` | {'int': 2966} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 715} |
| `kind` | {'str': 715} |
| `source` | {'str': 715} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2966 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
