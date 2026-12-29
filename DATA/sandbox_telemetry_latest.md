# sandbox_telemetry_parse — 2026-12-29 06:09:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1067055 lines=1527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 688 |
| `process_role_sample` | 688 |
| `store_fuse_start` | 143 |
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
| `chromeBrowserPssKb` | {'int': 688} |
| `chromeGpuPssKb` | {'int': 688} |
| `chromeOtherPssKb` | {'int': 688} |
| `chromeProcesses` | {'int': 688} |
| `chromeProfiles` | {'int': 688} |
| `chromeRendererMaxPssKb` | {'int': 688} |
| `chromeRendererPssKb` | {'int': 688} |
| `chromeRenderers` | {'int': 688} |
| `chromeTabs` | {'int': 688} |
| `chromeTabsProbedProfiles` | {'int': 688} |
| `chromeUtilityPssKb` | {'int': 688} |
| `desktopPssKb` | {'int': 688} |
| `hostPssKb` | {'int': 688} |
| `initMode` | {'str': 688} |
| `kind` | {'str': 688} |
| `memAvailableKb` | {'int': 688} |
| `memTotalKb` | {'int': 688} |
| `memoryTuning` | {'bool': 688} |
| `otherPssKb` | {'int': 688} |
| `processes` | {'int': 688} |
| `pssFallbackProcesses` | {'int': 688} |
| `pssShmemKb` | {'int': 688} |
| `shmemKb` | {'int': 688} |
| `systemdProcesses` | {'int': 688} |
| `systemdPssKb` | {'int': 688} |
| `tmpfsDevShmKb` | {'int': 688} |
| `tmpfsOtherKb` | {'int': 688} |
| `tmpfsRunKb` | {'int': 688} |
| `tmpfsRunUserKb` | {'int': 688} |
| `tmpfsTailnetKb` | {'int': 688} |
| `tmpfsTotalUsedKb` | {'int': 688} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 688} |
| `boundedLogPssKb` | {'int': 688} |
| `boxNodeOtherPssKb` | {'int': 688} |
| `boxSystemPssKb` | {'int': 688} |
| `cookiePersistPssKb` | {'int': 688} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 688} |
| `desktopOtherPssKb` | {'int': 688} |
| `egressTunnelPssKb` | {'int': 688} |
| `execDaemonPrimaryPssKb` | {'int': 688} |
| `execDaemonWindowProcesses` | {'int': 688} |
| `execDaemonWindowPssKb` | {'int': 688} |
| `exitWatchPssKb` | {'int': 688} |
| `kind` | {'str': 688} |
| `memoryTuning` | {'bool': 688} |
| `memoryWatchPssKb` | {'int': 688} |
| `picomPssKb` | {'int': 688} |
| `playwrightServerPssKb` | {'int': 688} |
| `playwrightWorkerPssKb` | {'int': 688} |
| `sandHostPssKb` | {'int': 688} |
| `sessionSyncPssKb` | {'int': 688} |
| `storeFusePssKb` | {'int': 688} |
| `supervisorPssKb` | {'int': 688} |
| `systemdJournaldPssKb` | {'int': 688} |
| `systemdOtherPssKb` | {'int': 688} |
| `trustAnchorsPssKb` | {'int': 688} |
| `uaGovernorPssKb` | {'int': 688} |
| `unrecognizedNodeProcesses` | {'int': 688} |
| `unrecognizedNodePssKb` | {'int': 688} |
| `unrecognizedOtherPssKb` | {'int': 688} |
| `webBotAuthPssKb` | {'int': 688} |
| `websockifyPssKb` | {'int': 688} |
| `windowRouterPssKb` | {'int': 688} |
| `x11vncPssKb` | {'int': 688} |
| `xfcePanelPssKb` | {'int': 688} |
| `xfwm4PssKb` | {'int': 688} |
| `xvfbPssKb` | {'int': 688} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 143} |
| `kind` | {'str': 143} |
| `source` | {'str': 143} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=688 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
