# sandbox_telemetry_parse — 2027-01-02 03:59:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7174757 lines=10251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4628 |
| `process_role_sample` | 4628 |
| `store_fuse_start` | 983 |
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
| `chromeBrowserPssKb` | {'int': 4628} |
| `chromeGpuPssKb` | {'int': 4628} |
| `chromeOtherPssKb` | {'int': 4628} |
| `chromeProcesses` | {'int': 4628} |
| `chromeProfiles` | {'int': 4628} |
| `chromeRendererMaxPssKb` | {'int': 4628} |
| `chromeRendererPssKb` | {'int': 4628} |
| `chromeRenderers` | {'int': 4628} |
| `chromeTabs` | {'int': 4628} |
| `chromeTabsProbedProfiles` | {'int': 4628} |
| `chromeUtilityPssKb` | {'int': 4628} |
| `desktopPssKb` | {'int': 4628} |
| `hostPssKb` | {'int': 4628} |
| `initMode` | {'str': 4628} |
| `kind` | {'str': 4628} |
| `memAvailableKb` | {'int': 4628} |
| `memTotalKb` | {'int': 4628} |
| `memoryTuning` | {'bool': 4628} |
| `otherPssKb` | {'int': 4628} |
| `processes` | {'int': 4628} |
| `pssFallbackProcesses` | {'int': 4628} |
| `pssShmemKb` | {'int': 4628} |
| `shmemKb` | {'int': 4628} |
| `systemdProcesses` | {'int': 4628} |
| `systemdPssKb` | {'int': 4628} |
| `tmpfsDevShmKb` | {'int': 4628} |
| `tmpfsOtherKb` | {'int': 4628} |
| `tmpfsRunKb` | {'int': 4628} |
| `tmpfsRunUserKb` | {'int': 4628} |
| `tmpfsTailnetKb` | {'int': 4628} |
| `tmpfsTotalUsedKb` | {'int': 4628} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4628} |
| `boundedLogPssKb` | {'int': 4628} |
| `boxNodeOtherPssKb` | {'int': 4628} |
| `boxSystemPssKb` | {'int': 4628} |
| `cookiePersistPssKb` | {'int': 4628} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4628} |
| `desktopOtherPssKb` | {'int': 4628} |
| `egressTunnelPssKb` | {'int': 4628} |
| `execDaemonPrimaryPssKb` | {'int': 4628} |
| `execDaemonWindowProcesses` | {'int': 4628} |
| `execDaemonWindowPssKb` | {'int': 4628} |
| `exitWatchPssKb` | {'int': 4628} |
| `kind` | {'str': 4628} |
| `memoryTuning` | {'bool': 4628} |
| `memoryWatchPssKb` | {'int': 4628} |
| `picomPssKb` | {'int': 4628} |
| `playwrightServerPssKb` | {'int': 4628} |
| `playwrightWorkerPssKb` | {'int': 4628} |
| `sandHostPssKb` | {'int': 4628} |
| `sessionSyncPssKb` | {'int': 4628} |
| `storeFusePssKb` | {'int': 4628} |
| `supervisorPssKb` | {'int': 4628} |
| `systemdJournaldPssKb` | {'int': 4628} |
| `systemdOtherPssKb` | {'int': 4628} |
| `trustAnchorsPssKb` | {'int': 4628} |
| `uaGovernorPssKb` | {'int': 4628} |
| `unrecognizedNodeProcesses` | {'int': 4628} |
| `unrecognizedNodePssKb` | {'int': 4628} |
| `unrecognizedOtherPssKb` | {'int': 4628} |
| `webBotAuthPssKb` | {'int': 4628} |
| `websockifyPssKb` | {'int': 4628} |
| `windowRouterPssKb` | {'int': 4628} |
| `x11vncPssKb` | {'int': 4628} |
| `xfcePanelPssKb` | {'int': 4628} |
| `xfwm4PssKb` | {'int': 4628} |
| `xvfbPssKb` | {'int': 4628} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 983} |
| `kind` | {'str': 983} |
| `source` | {'str': 983} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4628 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
