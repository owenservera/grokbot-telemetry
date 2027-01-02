# sandbox_telemetry_parse — 2027-01-02 04:50:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7239770 lines=10342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4670 |
| `process_role_sample` | 4670 |
| `store_fuse_start` | 990 |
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
| `chromeBrowserPssKb` | {'int': 4670} |
| `chromeGpuPssKb` | {'int': 4670} |
| `chromeOtherPssKb` | {'int': 4670} |
| `chromeProcesses` | {'int': 4670} |
| `chromeProfiles` | {'int': 4670} |
| `chromeRendererMaxPssKb` | {'int': 4670} |
| `chromeRendererPssKb` | {'int': 4670} |
| `chromeRenderers` | {'int': 4670} |
| `chromeTabs` | {'int': 4670} |
| `chromeTabsProbedProfiles` | {'int': 4670} |
| `chromeUtilityPssKb` | {'int': 4670} |
| `desktopPssKb` | {'int': 4670} |
| `hostPssKb` | {'int': 4670} |
| `initMode` | {'str': 4670} |
| `kind` | {'str': 4670} |
| `memAvailableKb` | {'int': 4670} |
| `memTotalKb` | {'int': 4670} |
| `memoryTuning` | {'bool': 4670} |
| `otherPssKb` | {'int': 4670} |
| `processes` | {'int': 4670} |
| `pssFallbackProcesses` | {'int': 4670} |
| `pssShmemKb` | {'int': 4670} |
| `shmemKb` | {'int': 4670} |
| `systemdProcesses` | {'int': 4670} |
| `systemdPssKb` | {'int': 4670} |
| `tmpfsDevShmKb` | {'int': 4670} |
| `tmpfsOtherKb` | {'int': 4670} |
| `tmpfsRunKb` | {'int': 4670} |
| `tmpfsRunUserKb` | {'int': 4670} |
| `tmpfsTailnetKb` | {'int': 4670} |
| `tmpfsTotalUsedKb` | {'int': 4670} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4670} |
| `boundedLogPssKb` | {'int': 4670} |
| `boxNodeOtherPssKb` | {'int': 4670} |
| `boxSystemPssKb` | {'int': 4670} |
| `cookiePersistPssKb` | {'int': 4670} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4670} |
| `desktopOtherPssKb` | {'int': 4670} |
| `egressTunnelPssKb` | {'int': 4670} |
| `execDaemonPrimaryPssKb` | {'int': 4670} |
| `execDaemonWindowProcesses` | {'int': 4670} |
| `execDaemonWindowPssKb` | {'int': 4670} |
| `exitWatchPssKb` | {'int': 4670} |
| `kind` | {'str': 4670} |
| `memoryTuning` | {'bool': 4670} |
| `memoryWatchPssKb` | {'int': 4670} |
| `picomPssKb` | {'int': 4670} |
| `playwrightServerPssKb` | {'int': 4670} |
| `playwrightWorkerPssKb` | {'int': 4670} |
| `sandHostPssKb` | {'int': 4670} |
| `sessionSyncPssKb` | {'int': 4670} |
| `storeFusePssKb` | {'int': 4670} |
| `supervisorPssKb` | {'int': 4670} |
| `systemdJournaldPssKb` | {'int': 4670} |
| `systemdOtherPssKb` | {'int': 4670} |
| `trustAnchorsPssKb` | {'int': 4670} |
| `uaGovernorPssKb` | {'int': 4670} |
| `unrecognizedNodeProcesses` | {'int': 4670} |
| `unrecognizedNodePssKb` | {'int': 4670} |
| `unrecognizedOtherPssKb` | {'int': 4670} |
| `webBotAuthPssKb` | {'int': 4670} |
| `websockifyPssKb` | {'int': 4670} |
| `windowRouterPssKb` | {'int': 4670} |
| `x11vncPssKb` | {'int': 4670} |
| `xfcePanelPssKb` | {'int': 4670} |
| `xfwm4PssKb` | {'int': 4670} |
| `xvfbPssKb` | {'int': 4670} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 990} |
| `kind` | {'str': 990} |
| `source` | {'str': 990} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4670 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
