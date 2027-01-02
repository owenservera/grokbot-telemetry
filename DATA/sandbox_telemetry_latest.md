# sandbox_telemetry_parse — 2027-01-02 10:49:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7631916 lines=10901
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4923 |
| `process_role_sample` | 4923 |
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
| `chromeBrowserPssKb` | {'int': 4923} |
| `chromeGpuPssKb` | {'int': 4923} |
| `chromeOtherPssKb` | {'int': 4923} |
| `chromeProcesses` | {'int': 4923} |
| `chromeProfiles` | {'int': 4923} |
| `chromeRendererMaxPssKb` | {'int': 4923} |
| `chromeRendererPssKb` | {'int': 4923} |
| `chromeRenderers` | {'int': 4923} |
| `chromeTabs` | {'int': 4923} |
| `chromeTabsProbedProfiles` | {'int': 4923} |
| `chromeUtilityPssKb` | {'int': 4923} |
| `desktopPssKb` | {'int': 4923} |
| `hostPssKb` | {'int': 4923} |
| `initMode` | {'str': 4923} |
| `kind` | {'str': 4923} |
| `memAvailableKb` | {'int': 4923} |
| `memTotalKb` | {'int': 4923} |
| `memoryTuning` | {'bool': 4923} |
| `otherPssKb` | {'int': 4923} |
| `processes` | {'int': 4923} |
| `pssFallbackProcesses` | {'int': 4923} |
| `pssShmemKb` | {'int': 4923} |
| `shmemKb` | {'int': 4923} |
| `systemdProcesses` | {'int': 4923} |
| `systemdPssKb` | {'int': 4923} |
| `tmpfsDevShmKb` | {'int': 4923} |
| `tmpfsOtherKb` | {'int': 4923} |
| `tmpfsRunKb` | {'int': 4923} |
| `tmpfsRunUserKb` | {'int': 4923} |
| `tmpfsTailnetKb` | {'int': 4923} |
| `tmpfsTotalUsedKb` | {'int': 4923} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4923} |
| `boundedLogPssKb` | {'int': 4923} |
| `boxNodeOtherPssKb` | {'int': 4923} |
| `boxSystemPssKb` | {'int': 4923} |
| `cookiePersistPssKb` | {'int': 4923} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4923} |
| `desktopOtherPssKb` | {'int': 4923} |
| `egressTunnelPssKb` | {'int': 4923} |
| `execDaemonPrimaryPssKb` | {'int': 4923} |
| `execDaemonWindowProcesses` | {'int': 4923} |
| `execDaemonWindowPssKb` | {'int': 4923} |
| `exitWatchPssKb` | {'int': 4923} |
| `kind` | {'str': 4923} |
| `memoryTuning` | {'bool': 4923} |
| `memoryWatchPssKb` | {'int': 4923} |
| `picomPssKb` | {'int': 4923} |
| `playwrightServerPssKb` | {'int': 4923} |
| `playwrightWorkerPssKb` | {'int': 4923} |
| `sandHostPssKb` | {'int': 4923} |
| `sessionSyncPssKb` | {'int': 4923} |
| `storeFusePssKb` | {'int': 4923} |
| `supervisorPssKb` | {'int': 4923} |
| `systemdJournaldPssKb` | {'int': 4923} |
| `systemdOtherPssKb` | {'int': 4923} |
| `trustAnchorsPssKb` | {'int': 4923} |
| `uaGovernorPssKb` | {'int': 4923} |
| `unrecognizedNodeProcesses` | {'int': 4923} |
| `unrecognizedNodePssKb` | {'int': 4923} |
| `unrecognizedOtherPssKb` | {'int': 4923} |
| `webBotAuthPssKb` | {'int': 4923} |
| `websockifyPssKb` | {'int': 4923} |
| `windowRouterPssKb` | {'int': 4923} |
| `x11vncPssKb` | {'int': 4923} |
| `xfcePanelPssKb` | {'int': 4923} |
| `xfwm4PssKb` | {'int': 4923} |
| `xvfbPssKb` | {'int': 4923} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1043} |
| `kind` | {'str': 1043} |
| `source` | {'str': 1043} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4923 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
