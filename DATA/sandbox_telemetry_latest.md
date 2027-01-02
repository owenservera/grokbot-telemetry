# sandbox_telemetry_parse — 2027-01-02 08:53:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7492705 lines=10706
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4833 |
| `process_role_sample` | 4833 |
| `store_fuse_start` | 1028 |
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
| `chromeBrowserPssKb` | {'int': 4833} |
| `chromeGpuPssKb` | {'int': 4833} |
| `chromeOtherPssKb` | {'int': 4833} |
| `chromeProcesses` | {'int': 4833} |
| `chromeProfiles` | {'int': 4833} |
| `chromeRendererMaxPssKb` | {'int': 4833} |
| `chromeRendererPssKb` | {'int': 4833} |
| `chromeRenderers` | {'int': 4833} |
| `chromeTabs` | {'int': 4833} |
| `chromeTabsProbedProfiles` | {'int': 4833} |
| `chromeUtilityPssKb` | {'int': 4833} |
| `desktopPssKb` | {'int': 4833} |
| `hostPssKb` | {'int': 4833} |
| `initMode` | {'str': 4833} |
| `kind` | {'str': 4833} |
| `memAvailableKb` | {'int': 4833} |
| `memTotalKb` | {'int': 4833} |
| `memoryTuning` | {'bool': 4833} |
| `otherPssKb` | {'int': 4833} |
| `processes` | {'int': 4833} |
| `pssFallbackProcesses` | {'int': 4833} |
| `pssShmemKb` | {'int': 4833} |
| `shmemKb` | {'int': 4833} |
| `systemdProcesses` | {'int': 4833} |
| `systemdPssKb` | {'int': 4833} |
| `tmpfsDevShmKb` | {'int': 4833} |
| `tmpfsOtherKb` | {'int': 4833} |
| `tmpfsRunKb` | {'int': 4833} |
| `tmpfsRunUserKb` | {'int': 4833} |
| `tmpfsTailnetKb` | {'int': 4833} |
| `tmpfsTotalUsedKb` | {'int': 4833} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4833} |
| `boundedLogPssKb` | {'int': 4833} |
| `boxNodeOtherPssKb` | {'int': 4833} |
| `boxSystemPssKb` | {'int': 4833} |
| `cookiePersistPssKb` | {'int': 4833} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4833} |
| `desktopOtherPssKb` | {'int': 4833} |
| `egressTunnelPssKb` | {'int': 4833} |
| `execDaemonPrimaryPssKb` | {'int': 4833} |
| `execDaemonWindowProcesses` | {'int': 4833} |
| `execDaemonWindowPssKb` | {'int': 4833} |
| `exitWatchPssKb` | {'int': 4833} |
| `kind` | {'str': 4833} |
| `memoryTuning` | {'bool': 4833} |
| `memoryWatchPssKb` | {'int': 4833} |
| `picomPssKb` | {'int': 4833} |
| `playwrightServerPssKb` | {'int': 4833} |
| `playwrightWorkerPssKb` | {'int': 4833} |
| `sandHostPssKb` | {'int': 4833} |
| `sessionSyncPssKb` | {'int': 4833} |
| `storeFusePssKb` | {'int': 4833} |
| `supervisorPssKb` | {'int': 4833} |
| `systemdJournaldPssKb` | {'int': 4833} |
| `systemdOtherPssKb` | {'int': 4833} |
| `trustAnchorsPssKb` | {'int': 4833} |
| `uaGovernorPssKb` | {'int': 4833} |
| `unrecognizedNodeProcesses` | {'int': 4833} |
| `unrecognizedNodePssKb` | {'int': 4833} |
| `unrecognizedOtherPssKb` | {'int': 4833} |
| `webBotAuthPssKb` | {'int': 4833} |
| `websockifyPssKb` | {'int': 4833} |
| `windowRouterPssKb` | {'int': 4833} |
| `x11vncPssKb` | {'int': 4833} |
| `xfcePanelPssKb` | {'int': 4833} |
| `xfwm4PssKb` | {'int': 4833} |
| `xvfbPssKb` | {'int': 4833} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1028} |
| `kind` | {'str': 1028} |
| `source` | {'str': 1028} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4833 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
