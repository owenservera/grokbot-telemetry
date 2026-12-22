# sandbox_telemetry_parse — 2026-12-22 13:30:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7596599 lines=16478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7412 |
| `process_role_sample` | 7412 |
| `store_fuse_start` | 1642 |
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
| `chromeBrowserPssKb` | {'int': 7412} |
| `chromeGpuPssKb` | {'int': 7412} |
| `chromeOtherPssKb` | {'int': 7412} |
| `chromeProcesses` | {'int': 7412} |
| `chromeProfiles` | {'int': 7412} |
| `chromeRendererMaxPssKb` | {'int': 7412} |
| `chromeRendererPssKb` | {'int': 7412} |
| `chromeRenderers` | {'int': 7412} |
| `chromeTabs` | {'int': 7412} |
| `chromeTabsProbedProfiles` | {'int': 7412} |
| `chromeUtilityPssKb` | {'int': 7412} |
| `desktopPssKb` | {'int': 7412} |
| `hostPssKb` | {'int': 7412} |
| `kind` | {'str': 7412} |
| `memAvailableKb` | {'int': 7412} |
| `memTotalKb` | {'int': 7412} |
| `otherPssKb` | {'int': 7412} |
| `processes` | {'int': 7412} |
| `pssFallbackProcesses` | {'int': 7412} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7412} |
| `boundedLogPssKb` | {'int': 7412} |
| `boxNodeOtherPssKb` | {'int': 7412} |
| `cookiePersistPssKb` | {'int': 7412} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7412} |
| `execDaemonWindowProcesses` | {'int': 7412} |
| `execDaemonWindowPssKb` | {'int': 7412} |
| `kind` | {'str': 7412} |
| `playwrightServerPssKb` | {'int': 7412} |
| `playwrightWorkerPssKb` | {'int': 7412} |
| `sandHostPssKb` | {'int': 7412} |
| `sessionSyncPssKb` | {'int': 7412} |
| `supervisorPssKb` | {'int': 7412} |
| `uaGovernorPssKb` | {'int': 7412} |
| `unrecognizedNodeProcesses` | {'int': 7412} |
| `unrecognizedNodePssKb` | {'int': 7412} |
| `webBotAuthPssKb` | {'int': 7412} |
| `windowRouterPssKb` | {'int': 7412} |
| `xfcePanelPssKb` | {'int': 7412} |
| `xvfbPssKb` | {'int': 7412} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1642} |
| `kind` | {'str': 1642} |
| `source` | {'str': 1642} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7412 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
