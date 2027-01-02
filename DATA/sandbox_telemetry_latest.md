# sandbox_telemetry_parse — 2027-01-02 05:07:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7253800 lines=10363
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4679 |
| `process_role_sample` | 4679 |
| `store_fuse_start` | 993 |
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
| `chromeBrowserPssKb` | {'int': 4679} |
| `chromeGpuPssKb` | {'int': 4679} |
| `chromeOtherPssKb` | {'int': 4679} |
| `chromeProcesses` | {'int': 4679} |
| `chromeProfiles` | {'int': 4679} |
| `chromeRendererMaxPssKb` | {'int': 4679} |
| `chromeRendererPssKb` | {'int': 4679} |
| `chromeRenderers` | {'int': 4679} |
| `chromeTabs` | {'int': 4679} |
| `chromeTabsProbedProfiles` | {'int': 4679} |
| `chromeUtilityPssKb` | {'int': 4679} |
| `desktopPssKb` | {'int': 4679} |
| `hostPssKb` | {'int': 4679} |
| `initMode` | {'str': 4679} |
| `kind` | {'str': 4679} |
| `memAvailableKb` | {'int': 4679} |
| `memTotalKb` | {'int': 4679} |
| `memoryTuning` | {'bool': 4679} |
| `otherPssKb` | {'int': 4679} |
| `processes` | {'int': 4679} |
| `pssFallbackProcesses` | {'int': 4679} |
| `pssShmemKb` | {'int': 4679} |
| `shmemKb` | {'int': 4679} |
| `systemdProcesses` | {'int': 4679} |
| `systemdPssKb` | {'int': 4679} |
| `tmpfsDevShmKb` | {'int': 4679} |
| `tmpfsOtherKb` | {'int': 4679} |
| `tmpfsRunKb` | {'int': 4679} |
| `tmpfsRunUserKb` | {'int': 4679} |
| `tmpfsTailnetKb` | {'int': 4679} |
| `tmpfsTotalUsedKb` | {'int': 4679} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4679} |
| `boundedLogPssKb` | {'int': 4679} |
| `boxNodeOtherPssKb` | {'int': 4679} |
| `boxSystemPssKb` | {'int': 4679} |
| `cookiePersistPssKb` | {'int': 4679} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4679} |
| `desktopOtherPssKb` | {'int': 4679} |
| `egressTunnelPssKb` | {'int': 4679} |
| `execDaemonPrimaryPssKb` | {'int': 4679} |
| `execDaemonWindowProcesses` | {'int': 4679} |
| `execDaemonWindowPssKb` | {'int': 4679} |
| `exitWatchPssKb` | {'int': 4679} |
| `kind` | {'str': 4679} |
| `memoryTuning` | {'bool': 4679} |
| `memoryWatchPssKb` | {'int': 4679} |
| `picomPssKb` | {'int': 4679} |
| `playwrightServerPssKb` | {'int': 4679} |
| `playwrightWorkerPssKb` | {'int': 4679} |
| `sandHostPssKb` | {'int': 4679} |
| `sessionSyncPssKb` | {'int': 4679} |
| `storeFusePssKb` | {'int': 4679} |
| `supervisorPssKb` | {'int': 4679} |
| `systemdJournaldPssKb` | {'int': 4679} |
| `systemdOtherPssKb` | {'int': 4679} |
| `trustAnchorsPssKb` | {'int': 4679} |
| `uaGovernorPssKb` | {'int': 4679} |
| `unrecognizedNodeProcesses` | {'int': 4679} |
| `unrecognizedNodePssKb` | {'int': 4679} |
| `unrecognizedOtherPssKb` | {'int': 4679} |
| `webBotAuthPssKb` | {'int': 4679} |
| `websockifyPssKb` | {'int': 4679} |
| `windowRouterPssKb` | {'int': 4679} |
| `x11vncPssKb` | {'int': 4679} |
| `xfcePanelPssKb` | {'int': 4679} |
| `xfwm4PssKb` | {'int': 4679} |
| `xvfbPssKb` | {'int': 4679} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 993} |
| `kind` | {'str': 993} |
| `source` | {'str': 993} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4679 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
