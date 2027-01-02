# sandbox_telemetry_parse — 2027-01-02 08:02:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7438577 lines=10630
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4798 |
| `process_role_sample` | 4798 |
| `store_fuse_start` | 1022 |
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
| `chromeBrowserPssKb` | {'int': 4798} |
| `chromeGpuPssKb` | {'int': 4798} |
| `chromeOtherPssKb` | {'int': 4798} |
| `chromeProcesses` | {'int': 4798} |
| `chromeProfiles` | {'int': 4798} |
| `chromeRendererMaxPssKb` | {'int': 4798} |
| `chromeRendererPssKb` | {'int': 4798} |
| `chromeRenderers` | {'int': 4798} |
| `chromeTabs` | {'int': 4798} |
| `chromeTabsProbedProfiles` | {'int': 4798} |
| `chromeUtilityPssKb` | {'int': 4798} |
| `desktopPssKb` | {'int': 4798} |
| `hostPssKb` | {'int': 4798} |
| `initMode` | {'str': 4798} |
| `kind` | {'str': 4798} |
| `memAvailableKb` | {'int': 4798} |
| `memTotalKb` | {'int': 4798} |
| `memoryTuning` | {'bool': 4798} |
| `otherPssKb` | {'int': 4798} |
| `processes` | {'int': 4798} |
| `pssFallbackProcesses` | {'int': 4798} |
| `pssShmemKb` | {'int': 4798} |
| `shmemKb` | {'int': 4798} |
| `systemdProcesses` | {'int': 4798} |
| `systemdPssKb` | {'int': 4798} |
| `tmpfsDevShmKb` | {'int': 4798} |
| `tmpfsOtherKb` | {'int': 4798} |
| `tmpfsRunKb` | {'int': 4798} |
| `tmpfsRunUserKb` | {'int': 4798} |
| `tmpfsTailnetKb` | {'int': 4798} |
| `tmpfsTotalUsedKb` | {'int': 4798} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4798} |
| `boundedLogPssKb` | {'int': 4798} |
| `boxNodeOtherPssKb` | {'int': 4798} |
| `boxSystemPssKb` | {'int': 4798} |
| `cookiePersistPssKb` | {'int': 4798} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4798} |
| `desktopOtherPssKb` | {'int': 4798} |
| `egressTunnelPssKb` | {'int': 4798} |
| `execDaemonPrimaryPssKb` | {'int': 4798} |
| `execDaemonWindowProcesses` | {'int': 4798} |
| `execDaemonWindowPssKb` | {'int': 4798} |
| `exitWatchPssKb` | {'int': 4798} |
| `kind` | {'str': 4798} |
| `memoryTuning` | {'bool': 4798} |
| `memoryWatchPssKb` | {'int': 4798} |
| `picomPssKb` | {'int': 4798} |
| `playwrightServerPssKb` | {'int': 4798} |
| `playwrightWorkerPssKb` | {'int': 4798} |
| `sandHostPssKb` | {'int': 4798} |
| `sessionSyncPssKb` | {'int': 4798} |
| `storeFusePssKb` | {'int': 4798} |
| `supervisorPssKb` | {'int': 4798} |
| `systemdJournaldPssKb` | {'int': 4798} |
| `systemdOtherPssKb` | {'int': 4798} |
| `trustAnchorsPssKb` | {'int': 4798} |
| `uaGovernorPssKb` | {'int': 4798} |
| `unrecognizedNodeProcesses` | {'int': 4798} |
| `unrecognizedNodePssKb` | {'int': 4798} |
| `unrecognizedOtherPssKb` | {'int': 4798} |
| `webBotAuthPssKb` | {'int': 4798} |
| `websockifyPssKb` | {'int': 4798} |
| `windowRouterPssKb` | {'int': 4798} |
| `x11vncPssKb` | {'int': 4798} |
| `xfcePanelPssKb` | {'int': 4798} |
| `xfwm4PssKb` | {'int': 4798} |
| `xvfbPssKb` | {'int': 4798} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1022} |
| `kind` | {'str': 1022} |
| `source` | {'str': 1022} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4798 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
