# sandbox_telemetry_parse — 2027-01-01 08:50:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5955908 lines=8505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3842 |
| `process_role_sample` | 3842 |
| `store_fuse_start` | 809 |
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
| `chromeBrowserPssKb` | {'int': 3842} |
| `chromeGpuPssKb` | {'int': 3842} |
| `chromeOtherPssKb` | {'int': 3842} |
| `chromeProcesses` | {'int': 3842} |
| `chromeProfiles` | {'int': 3842} |
| `chromeRendererMaxPssKb` | {'int': 3842} |
| `chromeRendererPssKb` | {'int': 3842} |
| `chromeRenderers` | {'int': 3842} |
| `chromeTabs` | {'int': 3842} |
| `chromeTabsProbedProfiles` | {'int': 3842} |
| `chromeUtilityPssKb` | {'int': 3842} |
| `desktopPssKb` | {'int': 3842} |
| `hostPssKb` | {'int': 3842} |
| `initMode` | {'str': 3842} |
| `kind` | {'str': 3842} |
| `memAvailableKb` | {'int': 3842} |
| `memTotalKb` | {'int': 3842} |
| `memoryTuning` | {'bool': 3842} |
| `otherPssKb` | {'int': 3842} |
| `processes` | {'int': 3842} |
| `pssFallbackProcesses` | {'int': 3842} |
| `pssShmemKb` | {'int': 3842} |
| `shmemKb` | {'int': 3842} |
| `systemdProcesses` | {'int': 3842} |
| `systemdPssKb` | {'int': 3842} |
| `tmpfsDevShmKb` | {'int': 3842} |
| `tmpfsOtherKb` | {'int': 3842} |
| `tmpfsRunKb` | {'int': 3842} |
| `tmpfsRunUserKb` | {'int': 3842} |
| `tmpfsTailnetKb` | {'int': 3842} |
| `tmpfsTotalUsedKb` | {'int': 3842} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3842} |
| `boundedLogPssKb` | {'int': 3842} |
| `boxNodeOtherPssKb` | {'int': 3842} |
| `boxSystemPssKb` | {'int': 3842} |
| `cookiePersistPssKb` | {'int': 3842} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3842} |
| `desktopOtherPssKb` | {'int': 3842} |
| `egressTunnelPssKb` | {'int': 3842} |
| `execDaemonPrimaryPssKb` | {'int': 3842} |
| `execDaemonWindowProcesses` | {'int': 3842} |
| `execDaemonWindowPssKb` | {'int': 3842} |
| `exitWatchPssKb` | {'int': 3842} |
| `kind` | {'str': 3842} |
| `memoryTuning` | {'bool': 3842} |
| `memoryWatchPssKb` | {'int': 3842} |
| `picomPssKb` | {'int': 3842} |
| `playwrightServerPssKb` | {'int': 3842} |
| `playwrightWorkerPssKb` | {'int': 3842} |
| `sandHostPssKb` | {'int': 3842} |
| `sessionSyncPssKb` | {'int': 3842} |
| `storeFusePssKb` | {'int': 3842} |
| `supervisorPssKb` | {'int': 3842} |
| `systemdJournaldPssKb` | {'int': 3842} |
| `systemdOtherPssKb` | {'int': 3842} |
| `trustAnchorsPssKb` | {'int': 3842} |
| `uaGovernorPssKb` | {'int': 3842} |
| `unrecognizedNodeProcesses` | {'int': 3842} |
| `unrecognizedNodePssKb` | {'int': 3842} |
| `unrecognizedOtherPssKb` | {'int': 3842} |
| `webBotAuthPssKb` | {'int': 3842} |
| `websockifyPssKb` | {'int': 3842} |
| `windowRouterPssKb` | {'int': 3842} |
| `x11vncPssKb` | {'int': 3842} |
| `xfcePanelPssKb` | {'int': 3842} |
| `xfwm4PssKb` | {'int': 3842} |
| `xvfbPssKb` | {'int': 3842} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 809} |
| `kind` | {'str': 809} |
| `source` | {'str': 809} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3842 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
