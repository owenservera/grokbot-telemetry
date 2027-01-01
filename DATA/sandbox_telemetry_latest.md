# sandbox_telemetry_parse — 2027-01-01 09:11:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5976144 lines=8535
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3855 |
| `process_role_sample` | 3855 |
| `store_fuse_start` | 813 |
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
| `chromeBrowserPssKb` | {'int': 3855} |
| `chromeGpuPssKb` | {'int': 3855} |
| `chromeOtherPssKb` | {'int': 3855} |
| `chromeProcesses` | {'int': 3855} |
| `chromeProfiles` | {'int': 3855} |
| `chromeRendererMaxPssKb` | {'int': 3855} |
| `chromeRendererPssKb` | {'int': 3855} |
| `chromeRenderers` | {'int': 3855} |
| `chromeTabs` | {'int': 3855} |
| `chromeTabsProbedProfiles` | {'int': 3855} |
| `chromeUtilityPssKb` | {'int': 3855} |
| `desktopPssKb` | {'int': 3855} |
| `hostPssKb` | {'int': 3855} |
| `initMode` | {'str': 3855} |
| `kind` | {'str': 3855} |
| `memAvailableKb` | {'int': 3855} |
| `memTotalKb` | {'int': 3855} |
| `memoryTuning` | {'bool': 3855} |
| `otherPssKb` | {'int': 3855} |
| `processes` | {'int': 3855} |
| `pssFallbackProcesses` | {'int': 3855} |
| `pssShmemKb` | {'int': 3855} |
| `shmemKb` | {'int': 3855} |
| `systemdProcesses` | {'int': 3855} |
| `systemdPssKb` | {'int': 3855} |
| `tmpfsDevShmKb` | {'int': 3855} |
| `tmpfsOtherKb` | {'int': 3855} |
| `tmpfsRunKb` | {'int': 3855} |
| `tmpfsRunUserKb` | {'int': 3855} |
| `tmpfsTailnetKb` | {'int': 3855} |
| `tmpfsTotalUsedKb` | {'int': 3855} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3855} |
| `boundedLogPssKb` | {'int': 3855} |
| `boxNodeOtherPssKb` | {'int': 3855} |
| `boxSystemPssKb` | {'int': 3855} |
| `cookiePersistPssKb` | {'int': 3855} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3855} |
| `desktopOtherPssKb` | {'int': 3855} |
| `egressTunnelPssKb` | {'int': 3855} |
| `execDaemonPrimaryPssKb` | {'int': 3855} |
| `execDaemonWindowProcesses` | {'int': 3855} |
| `execDaemonWindowPssKb` | {'int': 3855} |
| `exitWatchPssKb` | {'int': 3855} |
| `kind` | {'str': 3855} |
| `memoryTuning` | {'bool': 3855} |
| `memoryWatchPssKb` | {'int': 3855} |
| `picomPssKb` | {'int': 3855} |
| `playwrightServerPssKb` | {'int': 3855} |
| `playwrightWorkerPssKb` | {'int': 3855} |
| `sandHostPssKb` | {'int': 3855} |
| `sessionSyncPssKb` | {'int': 3855} |
| `storeFusePssKb` | {'int': 3855} |
| `supervisorPssKb` | {'int': 3855} |
| `systemdJournaldPssKb` | {'int': 3855} |
| `systemdOtherPssKb` | {'int': 3855} |
| `trustAnchorsPssKb` | {'int': 3855} |
| `uaGovernorPssKb` | {'int': 3855} |
| `unrecognizedNodeProcesses` | {'int': 3855} |
| `unrecognizedNodePssKb` | {'int': 3855} |
| `unrecognizedOtherPssKb` | {'int': 3855} |
| `webBotAuthPssKb` | {'int': 3855} |
| `websockifyPssKb` | {'int': 3855} |
| `windowRouterPssKb` | {'int': 3855} |
| `x11vncPssKb` | {'int': 3855} |
| `xfcePanelPssKb` | {'int': 3855} |
| `xfwm4PssKb` | {'int': 3855} |
| `xvfbPssKb` | {'int': 3855} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 813} |
| `kind` | {'str': 813} |
| `source` | {'str': 813} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3855 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
