# sandbox_telemetry_parse — 2027-01-01 19:04:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6595348 lines=9428
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4254 |
| `process_role_sample` | 4254 |
| `store_fuse_start` | 908 |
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
| `chromeBrowserPssKb` | {'int': 4254} |
| `chromeGpuPssKb` | {'int': 4254} |
| `chromeOtherPssKb` | {'int': 4254} |
| `chromeProcesses` | {'int': 4254} |
| `chromeProfiles` | {'int': 4254} |
| `chromeRendererMaxPssKb` | {'int': 4254} |
| `chromeRendererPssKb` | {'int': 4254} |
| `chromeRenderers` | {'int': 4254} |
| `chromeTabs` | {'int': 4254} |
| `chromeTabsProbedProfiles` | {'int': 4254} |
| `chromeUtilityPssKb` | {'int': 4254} |
| `desktopPssKb` | {'int': 4254} |
| `hostPssKb` | {'int': 4254} |
| `initMode` | {'str': 4254} |
| `kind` | {'str': 4254} |
| `memAvailableKb` | {'int': 4254} |
| `memTotalKb` | {'int': 4254} |
| `memoryTuning` | {'bool': 4254} |
| `otherPssKb` | {'int': 4254} |
| `processes` | {'int': 4254} |
| `pssFallbackProcesses` | {'int': 4254} |
| `pssShmemKb` | {'int': 4254} |
| `shmemKb` | {'int': 4254} |
| `systemdProcesses` | {'int': 4254} |
| `systemdPssKb` | {'int': 4254} |
| `tmpfsDevShmKb` | {'int': 4254} |
| `tmpfsOtherKb` | {'int': 4254} |
| `tmpfsRunKb` | {'int': 4254} |
| `tmpfsRunUserKb` | {'int': 4254} |
| `tmpfsTailnetKb` | {'int': 4254} |
| `tmpfsTotalUsedKb` | {'int': 4254} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4254} |
| `boundedLogPssKb` | {'int': 4254} |
| `boxNodeOtherPssKb` | {'int': 4254} |
| `boxSystemPssKb` | {'int': 4254} |
| `cookiePersistPssKb` | {'int': 4254} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4254} |
| `desktopOtherPssKb` | {'int': 4254} |
| `egressTunnelPssKb` | {'int': 4254} |
| `execDaemonPrimaryPssKb` | {'int': 4254} |
| `execDaemonWindowProcesses` | {'int': 4254} |
| `execDaemonWindowPssKb` | {'int': 4254} |
| `exitWatchPssKb` | {'int': 4254} |
| `kind` | {'str': 4254} |
| `memoryTuning` | {'bool': 4254} |
| `memoryWatchPssKb` | {'int': 4254} |
| `picomPssKb` | {'int': 4254} |
| `playwrightServerPssKb` | {'int': 4254} |
| `playwrightWorkerPssKb` | {'int': 4254} |
| `sandHostPssKb` | {'int': 4254} |
| `sessionSyncPssKb` | {'int': 4254} |
| `storeFusePssKb` | {'int': 4254} |
| `supervisorPssKb` | {'int': 4254} |
| `systemdJournaldPssKb` | {'int': 4254} |
| `systemdOtherPssKb` | {'int': 4254} |
| `trustAnchorsPssKb` | {'int': 4254} |
| `uaGovernorPssKb` | {'int': 4254} |
| `unrecognizedNodeProcesses` | {'int': 4254} |
| `unrecognizedNodePssKb` | {'int': 4254} |
| `unrecognizedOtherPssKb` | {'int': 4254} |
| `webBotAuthPssKb` | {'int': 4254} |
| `websockifyPssKb` | {'int': 4254} |
| `windowRouterPssKb` | {'int': 4254} |
| `x11vncPssKb` | {'int': 4254} |
| `xfcePanelPssKb` | {'int': 4254} |
| `xfwm4PssKb` | {'int': 4254} |
| `xvfbPssKb` | {'int': 4254} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 908} |
| `kind` | {'str': 908} |
| `source` | {'str': 908} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4254 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
