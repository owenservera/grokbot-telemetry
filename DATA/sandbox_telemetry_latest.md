# sandbox_telemetry_parse — 2026-12-29 22:53:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2187544 lines=3108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1412 |
| `process_role_sample` | 1412 |
| `store_fuse_start` | 276 |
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
| `chromeBrowserPssKb` | {'int': 1412} |
| `chromeGpuPssKb` | {'int': 1412} |
| `chromeOtherPssKb` | {'int': 1412} |
| `chromeProcesses` | {'int': 1412} |
| `chromeProfiles` | {'int': 1412} |
| `chromeRendererMaxPssKb` | {'int': 1412} |
| `chromeRendererPssKb` | {'int': 1412} |
| `chromeRenderers` | {'int': 1412} |
| `chromeTabs` | {'int': 1412} |
| `chromeTabsProbedProfiles` | {'int': 1412} |
| `chromeUtilityPssKb` | {'int': 1412} |
| `desktopPssKb` | {'int': 1412} |
| `hostPssKb` | {'int': 1412} |
| `initMode` | {'str': 1412} |
| `kind` | {'str': 1412} |
| `memAvailableKb` | {'int': 1412} |
| `memTotalKb` | {'int': 1412} |
| `memoryTuning` | {'bool': 1412} |
| `otherPssKb` | {'int': 1412} |
| `processes` | {'int': 1412} |
| `pssFallbackProcesses` | {'int': 1412} |
| `pssShmemKb` | {'int': 1412} |
| `shmemKb` | {'int': 1412} |
| `systemdProcesses` | {'int': 1412} |
| `systemdPssKb` | {'int': 1412} |
| `tmpfsDevShmKb` | {'int': 1412} |
| `tmpfsOtherKb` | {'int': 1412} |
| `tmpfsRunKb` | {'int': 1412} |
| `tmpfsRunUserKb` | {'int': 1412} |
| `tmpfsTailnetKb` | {'int': 1412} |
| `tmpfsTotalUsedKb` | {'int': 1412} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1412} |
| `boundedLogPssKb` | {'int': 1412} |
| `boxNodeOtherPssKb` | {'int': 1412} |
| `boxSystemPssKb` | {'int': 1412} |
| `cookiePersistPssKb` | {'int': 1412} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1412} |
| `desktopOtherPssKb` | {'int': 1412} |
| `egressTunnelPssKb` | {'int': 1412} |
| `execDaemonPrimaryPssKb` | {'int': 1412} |
| `execDaemonWindowProcesses` | {'int': 1412} |
| `execDaemonWindowPssKb` | {'int': 1412} |
| `exitWatchPssKb` | {'int': 1412} |
| `kind` | {'str': 1412} |
| `memoryTuning` | {'bool': 1412} |
| `memoryWatchPssKb` | {'int': 1412} |
| `picomPssKb` | {'int': 1412} |
| `playwrightServerPssKb` | {'int': 1412} |
| `playwrightWorkerPssKb` | {'int': 1412} |
| `sandHostPssKb` | {'int': 1412} |
| `sessionSyncPssKb` | {'int': 1412} |
| `storeFusePssKb` | {'int': 1412} |
| `supervisorPssKb` | {'int': 1412} |
| `systemdJournaldPssKb` | {'int': 1412} |
| `systemdOtherPssKb` | {'int': 1412} |
| `trustAnchorsPssKb` | {'int': 1412} |
| `uaGovernorPssKb` | {'int': 1412} |
| `unrecognizedNodeProcesses` | {'int': 1412} |
| `unrecognizedNodePssKb` | {'int': 1412} |
| `unrecognizedOtherPssKb` | {'int': 1412} |
| `webBotAuthPssKb` | {'int': 1412} |
| `websockifyPssKb` | {'int': 1412} |
| `windowRouterPssKb` | {'int': 1412} |
| `x11vncPssKb` | {'int': 1412} |
| `xfcePanelPssKb` | {'int': 1412} |
| `xfwm4PssKb` | {'int': 1412} |
| `xvfbPssKb` | {'int': 1412} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 276} |
| `kind` | {'str': 276} |
| `source` | {'str': 276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1412 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
