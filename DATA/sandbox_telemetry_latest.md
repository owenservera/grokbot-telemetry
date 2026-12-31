# sandbox_telemetry_parse — 2026-12-31 13:25:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4717053 lines=6711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3043 |
| `process_role_sample` | 3043 |
| `store_fuse_start` | 613 |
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
| `chromeBrowserPssKb` | {'int': 3043} |
| `chromeGpuPssKb` | {'int': 3043} |
| `chromeOtherPssKb` | {'int': 3043} |
| `chromeProcesses` | {'int': 3043} |
| `chromeProfiles` | {'int': 3043} |
| `chromeRendererMaxPssKb` | {'int': 3043} |
| `chromeRendererPssKb` | {'int': 3043} |
| `chromeRenderers` | {'int': 3043} |
| `chromeTabs` | {'int': 3043} |
| `chromeTabsProbedProfiles` | {'int': 3043} |
| `chromeUtilityPssKb` | {'int': 3043} |
| `desktopPssKb` | {'int': 3043} |
| `hostPssKb` | {'int': 3043} |
| `initMode` | {'str': 3043} |
| `kind` | {'str': 3043} |
| `memAvailableKb` | {'int': 3043} |
| `memTotalKb` | {'int': 3043} |
| `memoryTuning` | {'bool': 3043} |
| `otherPssKb` | {'int': 3043} |
| `processes` | {'int': 3043} |
| `pssFallbackProcesses` | {'int': 3043} |
| `pssShmemKb` | {'int': 3043} |
| `shmemKb` | {'int': 3043} |
| `systemdProcesses` | {'int': 3043} |
| `systemdPssKb` | {'int': 3043} |
| `tmpfsDevShmKb` | {'int': 3043} |
| `tmpfsOtherKb` | {'int': 3043} |
| `tmpfsRunKb` | {'int': 3043} |
| `tmpfsRunUserKb` | {'int': 3043} |
| `tmpfsTailnetKb` | {'int': 3043} |
| `tmpfsTotalUsedKb` | {'int': 3043} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3043} |
| `boundedLogPssKb` | {'int': 3043} |
| `boxNodeOtherPssKb` | {'int': 3043} |
| `boxSystemPssKb` | {'int': 3043} |
| `cookiePersistPssKb` | {'int': 3043} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3043} |
| `desktopOtherPssKb` | {'int': 3043} |
| `egressTunnelPssKb` | {'int': 3043} |
| `execDaemonPrimaryPssKb` | {'int': 3043} |
| `execDaemonWindowProcesses` | {'int': 3043} |
| `execDaemonWindowPssKb` | {'int': 3043} |
| `exitWatchPssKb` | {'int': 3043} |
| `kind` | {'str': 3043} |
| `memoryTuning` | {'bool': 3043} |
| `memoryWatchPssKb` | {'int': 3043} |
| `picomPssKb` | {'int': 3043} |
| `playwrightServerPssKb` | {'int': 3043} |
| `playwrightWorkerPssKb` | {'int': 3043} |
| `sandHostPssKb` | {'int': 3043} |
| `sessionSyncPssKb` | {'int': 3043} |
| `storeFusePssKb` | {'int': 3043} |
| `supervisorPssKb` | {'int': 3043} |
| `systemdJournaldPssKb` | {'int': 3043} |
| `systemdOtherPssKb` | {'int': 3043} |
| `trustAnchorsPssKb` | {'int': 3043} |
| `uaGovernorPssKb` | {'int': 3043} |
| `unrecognizedNodeProcesses` | {'int': 3043} |
| `unrecognizedNodePssKb` | {'int': 3043} |
| `unrecognizedOtherPssKb` | {'int': 3043} |
| `webBotAuthPssKb` | {'int': 3043} |
| `websockifyPssKb` | {'int': 3043} |
| `windowRouterPssKb` | {'int': 3043} |
| `x11vncPssKb` | {'int': 3043} |
| `xfcePanelPssKb` | {'int': 3043} |
| `xfwm4PssKb` | {'int': 3043} |
| `xvfbPssKb` | {'int': 3043} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 613} |
| `kind` | {'str': 613} |
| `source` | {'str': 613} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3043 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
