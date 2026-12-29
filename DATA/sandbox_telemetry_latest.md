# sandbox_telemetry_parse — 2026-12-29 01:31:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=767642 lines=1097
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 495 |
| `process_role_sample` | 495 |
| `store_fuse_start` | 99 |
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
| `chromeBrowserPssKb` | {'int': 495} |
| `chromeGpuPssKb` | {'int': 495} |
| `chromeOtherPssKb` | {'int': 495} |
| `chromeProcesses` | {'int': 495} |
| `chromeProfiles` | {'int': 495} |
| `chromeRendererMaxPssKb` | {'int': 495} |
| `chromeRendererPssKb` | {'int': 495} |
| `chromeRenderers` | {'int': 495} |
| `chromeTabs` | {'int': 495} |
| `chromeTabsProbedProfiles` | {'int': 495} |
| `chromeUtilityPssKb` | {'int': 495} |
| `desktopPssKb` | {'int': 495} |
| `hostPssKb` | {'int': 495} |
| `initMode` | {'str': 495} |
| `kind` | {'str': 495} |
| `memAvailableKb` | {'int': 495} |
| `memTotalKb` | {'int': 495} |
| `memoryTuning` | {'bool': 495} |
| `otherPssKb` | {'int': 495} |
| `processes` | {'int': 495} |
| `pssFallbackProcesses` | {'int': 495} |
| `pssShmemKb` | {'int': 495} |
| `shmemKb` | {'int': 495} |
| `systemdProcesses` | {'int': 495} |
| `systemdPssKb` | {'int': 495} |
| `tmpfsDevShmKb` | {'int': 495} |
| `tmpfsOtherKb` | {'int': 495} |
| `tmpfsRunKb` | {'int': 495} |
| `tmpfsRunUserKb` | {'int': 495} |
| `tmpfsTailnetKb` | {'int': 495} |
| `tmpfsTotalUsedKb` | {'int': 495} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 495} |
| `boundedLogPssKb` | {'int': 495} |
| `boxNodeOtherPssKb` | {'int': 495} |
| `boxSystemPssKb` | {'int': 495} |
| `cookiePersistPssKb` | {'int': 495} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 495} |
| `desktopOtherPssKb` | {'int': 495} |
| `egressTunnelPssKb` | {'int': 495} |
| `execDaemonPrimaryPssKb` | {'int': 495} |
| `execDaemonWindowProcesses` | {'int': 495} |
| `execDaemonWindowPssKb` | {'int': 495} |
| `exitWatchPssKb` | {'int': 495} |
| `kind` | {'str': 495} |
| `memoryTuning` | {'bool': 495} |
| `memoryWatchPssKb` | {'int': 495} |
| `picomPssKb` | {'int': 495} |
| `playwrightServerPssKb` | {'int': 495} |
| `playwrightWorkerPssKb` | {'int': 495} |
| `sandHostPssKb` | {'int': 495} |
| `sessionSyncPssKb` | {'int': 495} |
| `storeFusePssKb` | {'int': 495} |
| `supervisorPssKb` | {'int': 495} |
| `systemdJournaldPssKb` | {'int': 495} |
| `systemdOtherPssKb` | {'int': 495} |
| `trustAnchorsPssKb` | {'int': 495} |
| `uaGovernorPssKb` | {'int': 495} |
| `unrecognizedNodeProcesses` | {'int': 495} |
| `unrecognizedNodePssKb` | {'int': 495} |
| `unrecognizedOtherPssKb` | {'int': 495} |
| `webBotAuthPssKb` | {'int': 495} |
| `websockifyPssKb` | {'int': 495} |
| `windowRouterPssKb` | {'int': 495} |
| `x11vncPssKb` | {'int': 495} |
| `xfcePanelPssKb` | {'int': 495} |
| `xfwm4PssKb` | {'int': 495} |
| `xvfbPssKb` | {'int': 495} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 99} |
| `kind` | {'str': 99} |
| `source` | {'str': 99} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=495 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
