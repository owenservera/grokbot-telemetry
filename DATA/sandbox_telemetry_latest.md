# sandbox_telemetry_parse — 2027-01-02 12:26:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7740590 lines=11058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4993 |
| `process_role_sample` | 4993 |
| `store_fuse_start` | 1060 |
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
| `chromeBrowserPssKb` | {'int': 4993} |
| `chromeGpuPssKb` | {'int': 4993} |
| `chromeOtherPssKb` | {'int': 4993} |
| `chromeProcesses` | {'int': 4993} |
| `chromeProfiles` | {'int': 4993} |
| `chromeRendererMaxPssKb` | {'int': 4993} |
| `chromeRendererPssKb` | {'int': 4993} |
| `chromeRenderers` | {'int': 4993} |
| `chromeTabs` | {'int': 4993} |
| `chromeTabsProbedProfiles` | {'int': 4993} |
| `chromeUtilityPssKb` | {'int': 4993} |
| `desktopPssKb` | {'int': 4993} |
| `hostPssKb` | {'int': 4993} |
| `initMode` | {'str': 4993} |
| `kind` | {'str': 4993} |
| `memAvailableKb` | {'int': 4993} |
| `memTotalKb` | {'int': 4993} |
| `memoryTuning` | {'bool': 4993} |
| `otherPssKb` | {'int': 4993} |
| `processes` | {'int': 4993} |
| `pssFallbackProcesses` | {'int': 4993} |
| `pssShmemKb` | {'int': 4993} |
| `shmemKb` | {'int': 4993} |
| `systemdProcesses` | {'int': 4993} |
| `systemdPssKb` | {'int': 4993} |
| `tmpfsDevShmKb` | {'int': 4993} |
| `tmpfsOtherKb` | {'int': 4993} |
| `tmpfsRunKb` | {'int': 4993} |
| `tmpfsRunUserKb` | {'int': 4993} |
| `tmpfsTailnetKb` | {'int': 4993} |
| `tmpfsTotalUsedKb` | {'int': 4993} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4993} |
| `boundedLogPssKb` | {'int': 4993} |
| `boxNodeOtherPssKb` | {'int': 4993} |
| `boxSystemPssKb` | {'int': 4993} |
| `cookiePersistPssKb` | {'int': 4993} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4993} |
| `desktopOtherPssKb` | {'int': 4993} |
| `egressTunnelPssKb` | {'int': 4993} |
| `execDaemonPrimaryPssKb` | {'int': 4993} |
| `execDaemonWindowProcesses` | {'int': 4993} |
| `execDaemonWindowPssKb` | {'int': 4993} |
| `exitWatchPssKb` | {'int': 4993} |
| `kind` | {'str': 4993} |
| `memoryTuning` | {'bool': 4993} |
| `memoryWatchPssKb` | {'int': 4993} |
| `picomPssKb` | {'int': 4993} |
| `playwrightServerPssKb` | {'int': 4993} |
| `playwrightWorkerPssKb` | {'int': 4993} |
| `sandHostPssKb` | {'int': 4993} |
| `sessionSyncPssKb` | {'int': 4993} |
| `storeFusePssKb` | {'int': 4993} |
| `supervisorPssKb` | {'int': 4993} |
| `systemdJournaldPssKb` | {'int': 4993} |
| `systemdOtherPssKb` | {'int': 4993} |
| `trustAnchorsPssKb` | {'int': 4993} |
| `uaGovernorPssKb` | {'int': 4993} |
| `unrecognizedNodeProcesses` | {'int': 4993} |
| `unrecognizedNodePssKb` | {'int': 4993} |
| `unrecognizedOtherPssKb` | {'int': 4993} |
| `webBotAuthPssKb` | {'int': 4993} |
| `websockifyPssKb` | {'int': 4993} |
| `windowRouterPssKb` | {'int': 4993} |
| `x11vncPssKb` | {'int': 4993} |
| `xfcePanelPssKb` | {'int': 4993} |
| `xfwm4PssKb` | {'int': 4993} |
| `xvfbPssKb` | {'int': 4993} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1060} |
| `kind` | {'str': 1060} |
| `source` | {'str': 1060} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4993 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
