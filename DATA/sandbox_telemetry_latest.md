# sandbox_telemetry_parse — 2027-01-02 10:53:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7636521 lines=10907
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4926 |
| `process_role_sample` | 4926 |
| `store_fuse_start` | 1043 |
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
| `chromeBrowserPssKb` | {'int': 4926} |
| `chromeGpuPssKb` | {'int': 4926} |
| `chromeOtherPssKb` | {'int': 4926} |
| `chromeProcesses` | {'int': 4926} |
| `chromeProfiles` | {'int': 4926} |
| `chromeRendererMaxPssKb` | {'int': 4926} |
| `chromeRendererPssKb` | {'int': 4926} |
| `chromeRenderers` | {'int': 4926} |
| `chromeTabs` | {'int': 4926} |
| `chromeTabsProbedProfiles` | {'int': 4926} |
| `chromeUtilityPssKb` | {'int': 4926} |
| `desktopPssKb` | {'int': 4926} |
| `hostPssKb` | {'int': 4926} |
| `initMode` | {'str': 4926} |
| `kind` | {'str': 4926} |
| `memAvailableKb` | {'int': 4926} |
| `memTotalKb` | {'int': 4926} |
| `memoryTuning` | {'bool': 4926} |
| `otherPssKb` | {'int': 4926} |
| `processes` | {'int': 4926} |
| `pssFallbackProcesses` | {'int': 4926} |
| `pssShmemKb` | {'int': 4926} |
| `shmemKb` | {'int': 4926} |
| `systemdProcesses` | {'int': 4926} |
| `systemdPssKb` | {'int': 4926} |
| `tmpfsDevShmKb` | {'int': 4926} |
| `tmpfsOtherKb` | {'int': 4926} |
| `tmpfsRunKb` | {'int': 4926} |
| `tmpfsRunUserKb` | {'int': 4926} |
| `tmpfsTailnetKb` | {'int': 4926} |
| `tmpfsTotalUsedKb` | {'int': 4926} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4926} |
| `boundedLogPssKb` | {'int': 4926} |
| `boxNodeOtherPssKb` | {'int': 4926} |
| `boxSystemPssKb` | {'int': 4926} |
| `cookiePersistPssKb` | {'int': 4926} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4926} |
| `desktopOtherPssKb` | {'int': 4926} |
| `egressTunnelPssKb` | {'int': 4926} |
| `execDaemonPrimaryPssKb` | {'int': 4926} |
| `execDaemonWindowProcesses` | {'int': 4926} |
| `execDaemonWindowPssKb` | {'int': 4926} |
| `exitWatchPssKb` | {'int': 4926} |
| `kind` | {'str': 4926} |
| `memoryTuning` | {'bool': 4926} |
| `memoryWatchPssKb` | {'int': 4926} |
| `picomPssKb` | {'int': 4926} |
| `playwrightServerPssKb` | {'int': 4926} |
| `playwrightWorkerPssKb` | {'int': 4926} |
| `sandHostPssKb` | {'int': 4926} |
| `sessionSyncPssKb` | {'int': 4926} |
| `storeFusePssKb` | {'int': 4926} |
| `supervisorPssKb` | {'int': 4926} |
| `systemdJournaldPssKb` | {'int': 4926} |
| `systemdOtherPssKb` | {'int': 4926} |
| `trustAnchorsPssKb` | {'int': 4926} |
| `uaGovernorPssKb` | {'int': 4926} |
| `unrecognizedNodeProcesses` | {'int': 4926} |
| `unrecognizedNodePssKb` | {'int': 4926} |
| `unrecognizedOtherPssKb` | {'int': 4926} |
| `webBotAuthPssKb` | {'int': 4926} |
| `websockifyPssKb` | {'int': 4926} |
| `windowRouterPssKb` | {'int': 4926} |
| `x11vncPssKb` | {'int': 4926} |
| `xfcePanelPssKb` | {'int': 4926} |
| `xfwm4PssKb` | {'int': 4926} |
| `xvfbPssKb` | {'int': 4926} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1043} |
| `kind` | {'str': 1043} |
| `source` | {'str': 1043} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4926 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
