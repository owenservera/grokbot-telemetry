# sandbox_telemetry_parse — 2026-12-29 14:35:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1616799 lines=2308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1043 |
| `process_role_sample` | 1043 |
| `store_fuse_start` | 214 |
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
| `chromeBrowserPssKb` | {'int': 1043} |
| `chromeGpuPssKb` | {'int': 1043} |
| `chromeOtherPssKb` | {'int': 1043} |
| `chromeProcesses` | {'int': 1043} |
| `chromeProfiles` | {'int': 1043} |
| `chromeRendererMaxPssKb` | {'int': 1043} |
| `chromeRendererPssKb` | {'int': 1043} |
| `chromeRenderers` | {'int': 1043} |
| `chromeTabs` | {'int': 1043} |
| `chromeTabsProbedProfiles` | {'int': 1043} |
| `chromeUtilityPssKb` | {'int': 1043} |
| `desktopPssKb` | {'int': 1043} |
| `hostPssKb` | {'int': 1043} |
| `initMode` | {'str': 1043} |
| `kind` | {'str': 1043} |
| `memAvailableKb` | {'int': 1043} |
| `memTotalKb` | {'int': 1043} |
| `memoryTuning` | {'bool': 1043} |
| `otherPssKb` | {'int': 1043} |
| `processes` | {'int': 1043} |
| `pssFallbackProcesses` | {'int': 1043} |
| `pssShmemKb` | {'int': 1043} |
| `shmemKb` | {'int': 1043} |
| `systemdProcesses` | {'int': 1043} |
| `systemdPssKb` | {'int': 1043} |
| `tmpfsDevShmKb` | {'int': 1043} |
| `tmpfsOtherKb` | {'int': 1043} |
| `tmpfsRunKb` | {'int': 1043} |
| `tmpfsRunUserKb` | {'int': 1043} |
| `tmpfsTailnetKb` | {'int': 1043} |
| `tmpfsTotalUsedKb` | {'int': 1043} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1043} |
| `boundedLogPssKb` | {'int': 1043} |
| `boxNodeOtherPssKb` | {'int': 1043} |
| `boxSystemPssKb` | {'int': 1043} |
| `cookiePersistPssKb` | {'int': 1043} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1043} |
| `desktopOtherPssKb` | {'int': 1043} |
| `egressTunnelPssKb` | {'int': 1043} |
| `execDaemonPrimaryPssKb` | {'int': 1043} |
| `execDaemonWindowProcesses` | {'int': 1043} |
| `execDaemonWindowPssKb` | {'int': 1043} |
| `exitWatchPssKb` | {'int': 1043} |
| `kind` | {'str': 1043} |
| `memoryTuning` | {'bool': 1043} |
| `memoryWatchPssKb` | {'int': 1043} |
| `picomPssKb` | {'int': 1043} |
| `playwrightServerPssKb` | {'int': 1043} |
| `playwrightWorkerPssKb` | {'int': 1043} |
| `sandHostPssKb` | {'int': 1043} |
| `sessionSyncPssKb` | {'int': 1043} |
| `storeFusePssKb` | {'int': 1043} |
| `supervisorPssKb` | {'int': 1043} |
| `systemdJournaldPssKb` | {'int': 1043} |
| `systemdOtherPssKb` | {'int': 1043} |
| `trustAnchorsPssKb` | {'int': 1043} |
| `uaGovernorPssKb` | {'int': 1043} |
| `unrecognizedNodeProcesses` | {'int': 1043} |
| `unrecognizedNodePssKb` | {'int': 1043} |
| `unrecognizedOtherPssKb` | {'int': 1043} |
| `webBotAuthPssKb` | {'int': 1043} |
| `websockifyPssKb` | {'int': 1043} |
| `windowRouterPssKb` | {'int': 1043} |
| `x11vncPssKb` | {'int': 1043} |
| `xfcePanelPssKb` | {'int': 1043} |
| `xfwm4PssKb` | {'int': 1043} |
| `xvfbPssKb` | {'int': 1043} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 214} |
| `kind` | {'str': 214} |
| `source` | {'str': 214} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1043 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
