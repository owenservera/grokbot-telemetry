# sandbox_telemetry_parse — 2027-01-02 16:15:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7982376 lines=11401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5149 |
| `process_role_sample` | 5149 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 5149} |
| `chromeGpuPssKb` | {'int': 5149} |
| `chromeOtherPssKb` | {'int': 5149} |
| `chromeProcesses` | {'int': 5149} |
| `chromeProfiles` | {'int': 5149} |
| `chromeRendererMaxPssKb` | {'int': 5149} |
| `chromeRendererPssKb` | {'int': 5149} |
| `chromeRenderers` | {'int': 5149} |
| `chromeTabs` | {'int': 5149} |
| `chromeTabsProbedProfiles` | {'int': 5149} |
| `chromeUtilityPssKb` | {'int': 5149} |
| `desktopPssKb` | {'int': 5149} |
| `hostPssKb` | {'int': 5149} |
| `initMode` | {'str': 5149} |
| `kind` | {'str': 5149} |
| `memAvailableKb` | {'int': 5149} |
| `memTotalKb` | {'int': 5149} |
| `memoryTuning` | {'bool': 5149} |
| `otherPssKb` | {'int': 5149} |
| `processes` | {'int': 5149} |
| `pssFallbackProcesses` | {'int': 5149} |
| `pssShmemKb` | {'int': 5149} |
| `shmemKb` | {'int': 5149} |
| `systemdProcesses` | {'int': 5149} |
| `systemdPssKb` | {'int': 5149} |
| `tmpfsDevShmKb` | {'int': 5149} |
| `tmpfsOtherKb` | {'int': 5149} |
| `tmpfsRunKb` | {'int': 5149} |
| `tmpfsRunUserKb` | {'int': 5149} |
| `tmpfsTailnetKb` | {'int': 5149} |
| `tmpfsTotalUsedKb` | {'int': 5149} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5149} |
| `boundedLogPssKb` | {'int': 5149} |
| `boxNodeOtherPssKb` | {'int': 5149} |
| `boxSystemPssKb` | {'int': 5149} |
| `cookiePersistPssKb` | {'int': 5149} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5149} |
| `desktopOtherPssKb` | {'int': 5149} |
| `egressTunnelPssKb` | {'int': 5149} |
| `execDaemonPrimaryPssKb` | {'int': 5149} |
| `execDaemonWindowProcesses` | {'int': 5149} |
| `execDaemonWindowPssKb` | {'int': 5149} |
| `exitWatchPssKb` | {'int': 5149} |
| `kind` | {'str': 5149} |
| `memoryTuning` | {'bool': 5149} |
| `memoryWatchPssKb` | {'int': 5149} |
| `picomPssKb` | {'int': 5149} |
| `playwrightServerPssKb` | {'int': 5149} |
| `playwrightWorkerPssKb` | {'int': 5149} |
| `sandHostPssKb` | {'int': 5149} |
| `sessionSyncPssKb` | {'int': 5149} |
| `storeFusePssKb` | {'int': 5149} |
| `supervisorPssKb` | {'int': 5149} |
| `systemdJournaldPssKb` | {'int': 5149} |
| `systemdOtherPssKb` | {'int': 5149} |
| `trustAnchorsPssKb` | {'int': 5149} |
| `uaGovernorPssKb` | {'int': 5149} |
| `unrecognizedNodeProcesses` | {'int': 5149} |
| `unrecognizedNodePssKb` | {'int': 5149} |
| `unrecognizedOtherPssKb` | {'int': 5149} |
| `webBotAuthPssKb` | {'int': 5149} |
| `websockifyPssKb` | {'int': 5149} |
| `windowRouterPssKb` | {'int': 5149} |
| `x11vncPssKb` | {'int': 5149} |
| `xfcePanelPssKb` | {'int': 5149} |
| `xfwm4PssKb` | {'int': 5149} |
| `xvfbPssKb` | {'int': 5149} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5149 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
