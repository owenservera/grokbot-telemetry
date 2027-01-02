# sandbox_telemetry_parse — 2027-01-02 10:43:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7622706 lines=10889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4917 |
| `process_role_sample` | 4917 |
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
| `chromeBrowserPssKb` | {'int': 4917} |
| `chromeGpuPssKb` | {'int': 4917} |
| `chromeOtherPssKb` | {'int': 4917} |
| `chromeProcesses` | {'int': 4917} |
| `chromeProfiles` | {'int': 4917} |
| `chromeRendererMaxPssKb` | {'int': 4917} |
| `chromeRendererPssKb` | {'int': 4917} |
| `chromeRenderers` | {'int': 4917} |
| `chromeTabs` | {'int': 4917} |
| `chromeTabsProbedProfiles` | {'int': 4917} |
| `chromeUtilityPssKb` | {'int': 4917} |
| `desktopPssKb` | {'int': 4917} |
| `hostPssKb` | {'int': 4917} |
| `initMode` | {'str': 4917} |
| `kind` | {'str': 4917} |
| `memAvailableKb` | {'int': 4917} |
| `memTotalKb` | {'int': 4917} |
| `memoryTuning` | {'bool': 4917} |
| `otherPssKb` | {'int': 4917} |
| `processes` | {'int': 4917} |
| `pssFallbackProcesses` | {'int': 4917} |
| `pssShmemKb` | {'int': 4917} |
| `shmemKb` | {'int': 4917} |
| `systemdProcesses` | {'int': 4917} |
| `systemdPssKb` | {'int': 4917} |
| `tmpfsDevShmKb` | {'int': 4917} |
| `tmpfsOtherKb` | {'int': 4917} |
| `tmpfsRunKb` | {'int': 4917} |
| `tmpfsRunUserKb` | {'int': 4917} |
| `tmpfsTailnetKb` | {'int': 4917} |
| `tmpfsTotalUsedKb` | {'int': 4917} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4917} |
| `boundedLogPssKb` | {'int': 4917} |
| `boxNodeOtherPssKb` | {'int': 4917} |
| `boxSystemPssKb` | {'int': 4917} |
| `cookiePersistPssKb` | {'int': 4917} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4917} |
| `desktopOtherPssKb` | {'int': 4917} |
| `egressTunnelPssKb` | {'int': 4917} |
| `execDaemonPrimaryPssKb` | {'int': 4917} |
| `execDaemonWindowProcesses` | {'int': 4917} |
| `execDaemonWindowPssKb` | {'int': 4917} |
| `exitWatchPssKb` | {'int': 4917} |
| `kind` | {'str': 4917} |
| `memoryTuning` | {'bool': 4917} |
| `memoryWatchPssKb` | {'int': 4917} |
| `picomPssKb` | {'int': 4917} |
| `playwrightServerPssKb` | {'int': 4917} |
| `playwrightWorkerPssKb` | {'int': 4917} |
| `sandHostPssKb` | {'int': 4917} |
| `sessionSyncPssKb` | {'int': 4917} |
| `storeFusePssKb` | {'int': 4917} |
| `supervisorPssKb` | {'int': 4917} |
| `systemdJournaldPssKb` | {'int': 4917} |
| `systemdOtherPssKb` | {'int': 4917} |
| `trustAnchorsPssKb` | {'int': 4917} |
| `uaGovernorPssKb` | {'int': 4917} |
| `unrecognizedNodeProcesses` | {'int': 4917} |
| `unrecognizedNodePssKb` | {'int': 4917} |
| `unrecognizedOtherPssKb` | {'int': 4917} |
| `webBotAuthPssKb` | {'int': 4917} |
| `websockifyPssKb` | {'int': 4917} |
| `windowRouterPssKb` | {'int': 4917} |
| `x11vncPssKb` | {'int': 4917} |
| `xfcePanelPssKb` | {'int': 4917} |
| `xfwm4PssKb` | {'int': 4917} |
| `xvfbPssKb` | {'int': 4917} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1043} |
| `kind` | {'str': 1043} |
| `source` | {'str': 1043} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4917 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
