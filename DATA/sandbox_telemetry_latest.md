# sandbox_telemetry_parse — 2027-01-01 13:58:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6268115 lines=8959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4043 |
| `process_role_sample` | 4043 |
| `store_fuse_start` | 861 |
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
| `chromeBrowserPssKb` | {'int': 4043} |
| `chromeGpuPssKb` | {'int': 4043} |
| `chromeOtherPssKb` | {'int': 4043} |
| `chromeProcesses` | {'int': 4043} |
| `chromeProfiles` | {'int': 4043} |
| `chromeRendererMaxPssKb` | {'int': 4043} |
| `chromeRendererPssKb` | {'int': 4043} |
| `chromeRenderers` | {'int': 4043} |
| `chromeTabs` | {'int': 4043} |
| `chromeTabsProbedProfiles` | {'int': 4043} |
| `chromeUtilityPssKb` | {'int': 4043} |
| `desktopPssKb` | {'int': 4043} |
| `hostPssKb` | {'int': 4043} |
| `initMode` | {'str': 4043} |
| `kind` | {'str': 4043} |
| `memAvailableKb` | {'int': 4043} |
| `memTotalKb` | {'int': 4043} |
| `memoryTuning` | {'bool': 4043} |
| `otherPssKb` | {'int': 4043} |
| `processes` | {'int': 4043} |
| `pssFallbackProcesses` | {'int': 4043} |
| `pssShmemKb` | {'int': 4043} |
| `shmemKb` | {'int': 4043} |
| `systemdProcesses` | {'int': 4043} |
| `systemdPssKb` | {'int': 4043} |
| `tmpfsDevShmKb` | {'int': 4043} |
| `tmpfsOtherKb` | {'int': 4043} |
| `tmpfsRunKb` | {'int': 4043} |
| `tmpfsRunUserKb` | {'int': 4043} |
| `tmpfsTailnetKb` | {'int': 4043} |
| `tmpfsTotalUsedKb` | {'int': 4043} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4043} |
| `boundedLogPssKb` | {'int': 4043} |
| `boxNodeOtherPssKb` | {'int': 4043} |
| `boxSystemPssKb` | {'int': 4043} |
| `cookiePersistPssKb` | {'int': 4043} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4043} |
| `desktopOtherPssKb` | {'int': 4043} |
| `egressTunnelPssKb` | {'int': 4043} |
| `execDaemonPrimaryPssKb` | {'int': 4043} |
| `execDaemonWindowProcesses` | {'int': 4043} |
| `execDaemonWindowPssKb` | {'int': 4043} |
| `exitWatchPssKb` | {'int': 4043} |
| `kind` | {'str': 4043} |
| `memoryTuning` | {'bool': 4043} |
| `memoryWatchPssKb` | {'int': 4043} |
| `picomPssKb` | {'int': 4043} |
| `playwrightServerPssKb` | {'int': 4043} |
| `playwrightWorkerPssKb` | {'int': 4043} |
| `sandHostPssKb` | {'int': 4043} |
| `sessionSyncPssKb` | {'int': 4043} |
| `storeFusePssKb` | {'int': 4043} |
| `supervisorPssKb` | {'int': 4043} |
| `systemdJournaldPssKb` | {'int': 4043} |
| `systemdOtherPssKb` | {'int': 4043} |
| `trustAnchorsPssKb` | {'int': 4043} |
| `uaGovernorPssKb` | {'int': 4043} |
| `unrecognizedNodeProcesses` | {'int': 4043} |
| `unrecognizedNodePssKb` | {'int': 4043} |
| `unrecognizedOtherPssKb` | {'int': 4043} |
| `webBotAuthPssKb` | {'int': 4043} |
| `websockifyPssKb` | {'int': 4043} |
| `windowRouterPssKb` | {'int': 4043} |
| `x11vncPssKb` | {'int': 4043} |
| `xfcePanelPssKb` | {'int': 4043} |
| `xfwm4PssKb` | {'int': 4043} |
| `xvfbPssKb` | {'int': 4043} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 861} |
| `kind` | {'str': 861} |
| `source` | {'str': 861} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4043 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
