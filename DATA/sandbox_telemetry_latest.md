# sandbox_telemetry_parse — 2027-01-01 11:06:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6103203 lines=8716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3937 |
| `process_role_sample` | 3937 |
| `store_fuse_start` | 830 |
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
| `chromeBrowserPssKb` | {'int': 3937} |
| `chromeGpuPssKb` | {'int': 3937} |
| `chromeOtherPssKb` | {'int': 3937} |
| `chromeProcesses` | {'int': 3937} |
| `chromeProfiles` | {'int': 3937} |
| `chromeRendererMaxPssKb` | {'int': 3937} |
| `chromeRendererPssKb` | {'int': 3937} |
| `chromeRenderers` | {'int': 3937} |
| `chromeTabs` | {'int': 3937} |
| `chromeTabsProbedProfiles` | {'int': 3937} |
| `chromeUtilityPssKb` | {'int': 3937} |
| `desktopPssKb` | {'int': 3937} |
| `hostPssKb` | {'int': 3937} |
| `initMode` | {'str': 3937} |
| `kind` | {'str': 3937} |
| `memAvailableKb` | {'int': 3937} |
| `memTotalKb` | {'int': 3937} |
| `memoryTuning` | {'bool': 3937} |
| `otherPssKb` | {'int': 3937} |
| `processes` | {'int': 3937} |
| `pssFallbackProcesses` | {'int': 3937} |
| `pssShmemKb` | {'int': 3937} |
| `shmemKb` | {'int': 3937} |
| `systemdProcesses` | {'int': 3937} |
| `systemdPssKb` | {'int': 3937} |
| `tmpfsDevShmKb` | {'int': 3937} |
| `tmpfsOtherKb` | {'int': 3937} |
| `tmpfsRunKb` | {'int': 3937} |
| `tmpfsRunUserKb` | {'int': 3937} |
| `tmpfsTailnetKb` | {'int': 3937} |
| `tmpfsTotalUsedKb` | {'int': 3937} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3937} |
| `boundedLogPssKb` | {'int': 3937} |
| `boxNodeOtherPssKb` | {'int': 3937} |
| `boxSystemPssKb` | {'int': 3937} |
| `cookiePersistPssKb` | {'int': 3937} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3937} |
| `desktopOtherPssKb` | {'int': 3937} |
| `egressTunnelPssKb` | {'int': 3937} |
| `execDaemonPrimaryPssKb` | {'int': 3937} |
| `execDaemonWindowProcesses` | {'int': 3937} |
| `execDaemonWindowPssKb` | {'int': 3937} |
| `exitWatchPssKb` | {'int': 3937} |
| `kind` | {'str': 3937} |
| `memoryTuning` | {'bool': 3937} |
| `memoryWatchPssKb` | {'int': 3937} |
| `picomPssKb` | {'int': 3937} |
| `playwrightServerPssKb` | {'int': 3937} |
| `playwrightWorkerPssKb` | {'int': 3937} |
| `sandHostPssKb` | {'int': 3937} |
| `sessionSyncPssKb` | {'int': 3937} |
| `storeFusePssKb` | {'int': 3937} |
| `supervisorPssKb` | {'int': 3937} |
| `systemdJournaldPssKb` | {'int': 3937} |
| `systemdOtherPssKb` | {'int': 3937} |
| `trustAnchorsPssKb` | {'int': 3937} |
| `uaGovernorPssKb` | {'int': 3937} |
| `unrecognizedNodeProcesses` | {'int': 3937} |
| `unrecognizedNodePssKb` | {'int': 3937} |
| `unrecognizedOtherPssKb` | {'int': 3937} |
| `webBotAuthPssKb` | {'int': 3937} |
| `websockifyPssKb` | {'int': 3937} |
| `windowRouterPssKb` | {'int': 3937} |
| `x11vncPssKb` | {'int': 3937} |
| `xfcePanelPssKb` | {'int': 3937} |
| `xfwm4PssKb` | {'int': 3937} |
| `xvfbPssKb` | {'int': 3937} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 830} |
| `kind` | {'str': 830} |
| `source` | {'str': 830} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3937 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
