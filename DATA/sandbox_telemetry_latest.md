# sandbox_telemetry_parse — 2027-01-01 17:02:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6478447 lines=9253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4179 |
| `process_role_sample` | 4179 |
| `store_fuse_start` | 883 |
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
| `chromeBrowserPssKb` | {'int': 4179} |
| `chromeGpuPssKb` | {'int': 4179} |
| `chromeOtherPssKb` | {'int': 4179} |
| `chromeProcesses` | {'int': 4179} |
| `chromeProfiles` | {'int': 4179} |
| `chromeRendererMaxPssKb` | {'int': 4179} |
| `chromeRendererPssKb` | {'int': 4179} |
| `chromeRenderers` | {'int': 4179} |
| `chromeTabs` | {'int': 4179} |
| `chromeTabsProbedProfiles` | {'int': 4179} |
| `chromeUtilityPssKb` | {'int': 4179} |
| `desktopPssKb` | {'int': 4179} |
| `hostPssKb` | {'int': 4179} |
| `initMode` | {'str': 4179} |
| `kind` | {'str': 4179} |
| `memAvailableKb` | {'int': 4179} |
| `memTotalKb` | {'int': 4179} |
| `memoryTuning` | {'bool': 4179} |
| `otherPssKb` | {'int': 4179} |
| `processes` | {'int': 4179} |
| `pssFallbackProcesses` | {'int': 4179} |
| `pssShmemKb` | {'int': 4179} |
| `shmemKb` | {'int': 4179} |
| `systemdProcesses` | {'int': 4179} |
| `systemdPssKb` | {'int': 4179} |
| `tmpfsDevShmKb` | {'int': 4179} |
| `tmpfsOtherKb` | {'int': 4179} |
| `tmpfsRunKb` | {'int': 4179} |
| `tmpfsRunUserKb` | {'int': 4179} |
| `tmpfsTailnetKb` | {'int': 4179} |
| `tmpfsTotalUsedKb` | {'int': 4179} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4179} |
| `boundedLogPssKb` | {'int': 4179} |
| `boxNodeOtherPssKb` | {'int': 4179} |
| `boxSystemPssKb` | {'int': 4179} |
| `cookiePersistPssKb` | {'int': 4179} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4179} |
| `desktopOtherPssKb` | {'int': 4179} |
| `egressTunnelPssKb` | {'int': 4179} |
| `execDaemonPrimaryPssKb` | {'int': 4179} |
| `execDaemonWindowProcesses` | {'int': 4179} |
| `execDaemonWindowPssKb` | {'int': 4179} |
| `exitWatchPssKb` | {'int': 4179} |
| `kind` | {'str': 4179} |
| `memoryTuning` | {'bool': 4179} |
| `memoryWatchPssKb` | {'int': 4179} |
| `picomPssKb` | {'int': 4179} |
| `playwrightServerPssKb` | {'int': 4179} |
| `playwrightWorkerPssKb` | {'int': 4179} |
| `sandHostPssKb` | {'int': 4179} |
| `sessionSyncPssKb` | {'int': 4179} |
| `storeFusePssKb` | {'int': 4179} |
| `supervisorPssKb` | {'int': 4179} |
| `systemdJournaldPssKb` | {'int': 4179} |
| `systemdOtherPssKb` | {'int': 4179} |
| `trustAnchorsPssKb` | {'int': 4179} |
| `uaGovernorPssKb` | {'int': 4179} |
| `unrecognizedNodeProcesses` | {'int': 4179} |
| `unrecognizedNodePssKb` | {'int': 4179} |
| `unrecognizedOtherPssKb` | {'int': 4179} |
| `webBotAuthPssKb` | {'int': 4179} |
| `websockifyPssKb` | {'int': 4179} |
| `windowRouterPssKb` | {'int': 4179} |
| `x11vncPssKb` | {'int': 4179} |
| `xfcePanelPssKb` | {'int': 4179} |
| `xfwm4PssKb` | {'int': 4179} |
| `xvfbPssKb` | {'int': 4179} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 883} |
| `kind` | {'str': 883} |
| `source` | {'str': 883} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4179 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
