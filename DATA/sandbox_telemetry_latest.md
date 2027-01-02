# sandbox_telemetry_parse — 2027-01-02 10:08:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7574838 lines=10823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4886 |
| `process_role_sample` | 4886 |
| `store_fuse_start` | 1039 |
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
| `chromeBrowserPssKb` | {'int': 4886} |
| `chromeGpuPssKb` | {'int': 4886} |
| `chromeOtherPssKb` | {'int': 4886} |
| `chromeProcesses` | {'int': 4886} |
| `chromeProfiles` | {'int': 4886} |
| `chromeRendererMaxPssKb` | {'int': 4886} |
| `chromeRendererPssKb` | {'int': 4886} |
| `chromeRenderers` | {'int': 4886} |
| `chromeTabs` | {'int': 4886} |
| `chromeTabsProbedProfiles` | {'int': 4886} |
| `chromeUtilityPssKb` | {'int': 4886} |
| `desktopPssKb` | {'int': 4886} |
| `hostPssKb` | {'int': 4886} |
| `initMode` | {'str': 4886} |
| `kind` | {'str': 4886} |
| `memAvailableKb` | {'int': 4886} |
| `memTotalKb` | {'int': 4886} |
| `memoryTuning` | {'bool': 4886} |
| `otherPssKb` | {'int': 4886} |
| `processes` | {'int': 4886} |
| `pssFallbackProcesses` | {'int': 4886} |
| `pssShmemKb` | {'int': 4886} |
| `shmemKb` | {'int': 4886} |
| `systemdProcesses` | {'int': 4886} |
| `systemdPssKb` | {'int': 4886} |
| `tmpfsDevShmKb` | {'int': 4886} |
| `tmpfsOtherKb` | {'int': 4886} |
| `tmpfsRunKb` | {'int': 4886} |
| `tmpfsRunUserKb` | {'int': 4886} |
| `tmpfsTailnetKb` | {'int': 4886} |
| `tmpfsTotalUsedKb` | {'int': 4886} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4886} |
| `boundedLogPssKb` | {'int': 4886} |
| `boxNodeOtherPssKb` | {'int': 4886} |
| `boxSystemPssKb` | {'int': 4886} |
| `cookiePersistPssKb` | {'int': 4886} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4886} |
| `desktopOtherPssKb` | {'int': 4886} |
| `egressTunnelPssKb` | {'int': 4886} |
| `execDaemonPrimaryPssKb` | {'int': 4886} |
| `execDaemonWindowProcesses` | {'int': 4886} |
| `execDaemonWindowPssKb` | {'int': 4886} |
| `exitWatchPssKb` | {'int': 4886} |
| `kind` | {'str': 4886} |
| `memoryTuning` | {'bool': 4886} |
| `memoryWatchPssKb` | {'int': 4886} |
| `picomPssKb` | {'int': 4886} |
| `playwrightServerPssKb` | {'int': 4886} |
| `playwrightWorkerPssKb` | {'int': 4886} |
| `sandHostPssKb` | {'int': 4886} |
| `sessionSyncPssKb` | {'int': 4886} |
| `storeFusePssKb` | {'int': 4886} |
| `supervisorPssKb` | {'int': 4886} |
| `systemdJournaldPssKb` | {'int': 4886} |
| `systemdOtherPssKb` | {'int': 4886} |
| `trustAnchorsPssKb` | {'int': 4886} |
| `uaGovernorPssKb` | {'int': 4886} |
| `unrecognizedNodeProcesses` | {'int': 4886} |
| `unrecognizedNodePssKb` | {'int': 4886} |
| `unrecognizedOtherPssKb` | {'int': 4886} |
| `webBotAuthPssKb` | {'int': 4886} |
| `websockifyPssKb` | {'int': 4886} |
| `windowRouterPssKb` | {'int': 4886} |
| `x11vncPssKb` | {'int': 4886} |
| `xfcePanelPssKb` | {'int': 4886} |
| `xfwm4PssKb` | {'int': 4886} |
| `xvfbPssKb` | {'int': 4886} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1039} |
| `kind` | {'str': 1039} |
| `source` | {'str': 1039} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4886 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
