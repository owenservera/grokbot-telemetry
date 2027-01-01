# sandbox_telemetry_parse — 2027-01-01 03:49:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5625210 lines=8027
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3629 |
| `process_role_sample` | 3629 |
| `store_fuse_start` | 757 |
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
| `chromeBrowserPssKb` | {'int': 3629} |
| `chromeGpuPssKb` | {'int': 3629} |
| `chromeOtherPssKb` | {'int': 3629} |
| `chromeProcesses` | {'int': 3629} |
| `chromeProfiles` | {'int': 3629} |
| `chromeRendererMaxPssKb` | {'int': 3629} |
| `chromeRendererPssKb` | {'int': 3629} |
| `chromeRenderers` | {'int': 3629} |
| `chromeTabs` | {'int': 3629} |
| `chromeTabsProbedProfiles` | {'int': 3629} |
| `chromeUtilityPssKb` | {'int': 3629} |
| `desktopPssKb` | {'int': 3629} |
| `hostPssKb` | {'int': 3629} |
| `initMode` | {'str': 3629} |
| `kind` | {'str': 3629} |
| `memAvailableKb` | {'int': 3629} |
| `memTotalKb` | {'int': 3629} |
| `memoryTuning` | {'bool': 3629} |
| `otherPssKb` | {'int': 3629} |
| `processes` | {'int': 3629} |
| `pssFallbackProcesses` | {'int': 3629} |
| `pssShmemKb` | {'int': 3629} |
| `shmemKb` | {'int': 3629} |
| `systemdProcesses` | {'int': 3629} |
| `systemdPssKb` | {'int': 3629} |
| `tmpfsDevShmKb` | {'int': 3629} |
| `tmpfsOtherKb` | {'int': 3629} |
| `tmpfsRunKb` | {'int': 3629} |
| `tmpfsRunUserKb` | {'int': 3629} |
| `tmpfsTailnetKb` | {'int': 3629} |
| `tmpfsTotalUsedKb` | {'int': 3629} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3629} |
| `boundedLogPssKb` | {'int': 3629} |
| `boxNodeOtherPssKb` | {'int': 3629} |
| `boxSystemPssKb` | {'int': 3629} |
| `cookiePersistPssKb` | {'int': 3629} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3629} |
| `desktopOtherPssKb` | {'int': 3629} |
| `egressTunnelPssKb` | {'int': 3629} |
| `execDaemonPrimaryPssKb` | {'int': 3629} |
| `execDaemonWindowProcesses` | {'int': 3629} |
| `execDaemonWindowPssKb` | {'int': 3629} |
| `exitWatchPssKb` | {'int': 3629} |
| `kind` | {'str': 3629} |
| `memoryTuning` | {'bool': 3629} |
| `memoryWatchPssKb` | {'int': 3629} |
| `picomPssKb` | {'int': 3629} |
| `playwrightServerPssKb` | {'int': 3629} |
| `playwrightWorkerPssKb` | {'int': 3629} |
| `sandHostPssKb` | {'int': 3629} |
| `sessionSyncPssKb` | {'int': 3629} |
| `storeFusePssKb` | {'int': 3629} |
| `supervisorPssKb` | {'int': 3629} |
| `systemdJournaldPssKb` | {'int': 3629} |
| `systemdOtherPssKb` | {'int': 3629} |
| `trustAnchorsPssKb` | {'int': 3629} |
| `uaGovernorPssKb` | {'int': 3629} |
| `unrecognizedNodeProcesses` | {'int': 3629} |
| `unrecognizedNodePssKb` | {'int': 3629} |
| `unrecognizedOtherPssKb` | {'int': 3629} |
| `webBotAuthPssKb` | {'int': 3629} |
| `websockifyPssKb` | {'int': 3629} |
| `windowRouterPssKb` | {'int': 3629} |
| `x11vncPssKb` | {'int': 3629} |
| `xfcePanelPssKb` | {'int': 3629} |
| `xfwm4PssKb` | {'int': 3629} |
| `xvfbPssKb` | {'int': 3629} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 757} |
| `kind` | {'str': 757} |
| `source` | {'str': 757} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3629 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
