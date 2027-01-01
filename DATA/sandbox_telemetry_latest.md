# sandbox_telemetry_parse — 2027-01-01 11:37:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6131347 lines=8759
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3955 |
| `process_role_sample` | 3955 |
| `store_fuse_start` | 837 |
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
| `chromeBrowserPssKb` | {'int': 3955} |
| `chromeGpuPssKb` | {'int': 3955} |
| `chromeOtherPssKb` | {'int': 3955} |
| `chromeProcesses` | {'int': 3955} |
| `chromeProfiles` | {'int': 3955} |
| `chromeRendererMaxPssKb` | {'int': 3955} |
| `chromeRendererPssKb` | {'int': 3955} |
| `chromeRenderers` | {'int': 3955} |
| `chromeTabs` | {'int': 3955} |
| `chromeTabsProbedProfiles` | {'int': 3955} |
| `chromeUtilityPssKb` | {'int': 3955} |
| `desktopPssKb` | {'int': 3955} |
| `hostPssKb` | {'int': 3955} |
| `initMode` | {'str': 3955} |
| `kind` | {'str': 3955} |
| `memAvailableKb` | {'int': 3955} |
| `memTotalKb` | {'int': 3955} |
| `memoryTuning` | {'bool': 3955} |
| `otherPssKb` | {'int': 3955} |
| `processes` | {'int': 3955} |
| `pssFallbackProcesses` | {'int': 3955} |
| `pssShmemKb` | {'int': 3955} |
| `shmemKb` | {'int': 3955} |
| `systemdProcesses` | {'int': 3955} |
| `systemdPssKb` | {'int': 3955} |
| `tmpfsDevShmKb` | {'int': 3955} |
| `tmpfsOtherKb` | {'int': 3955} |
| `tmpfsRunKb` | {'int': 3955} |
| `tmpfsRunUserKb` | {'int': 3955} |
| `tmpfsTailnetKb` | {'int': 3955} |
| `tmpfsTotalUsedKb` | {'int': 3955} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3955} |
| `boundedLogPssKb` | {'int': 3955} |
| `boxNodeOtherPssKb` | {'int': 3955} |
| `boxSystemPssKb` | {'int': 3955} |
| `cookiePersistPssKb` | {'int': 3955} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3955} |
| `desktopOtherPssKb` | {'int': 3955} |
| `egressTunnelPssKb` | {'int': 3955} |
| `execDaemonPrimaryPssKb` | {'int': 3955} |
| `execDaemonWindowProcesses` | {'int': 3955} |
| `execDaemonWindowPssKb` | {'int': 3955} |
| `exitWatchPssKb` | {'int': 3955} |
| `kind` | {'str': 3955} |
| `memoryTuning` | {'bool': 3955} |
| `memoryWatchPssKb` | {'int': 3955} |
| `picomPssKb` | {'int': 3955} |
| `playwrightServerPssKb` | {'int': 3955} |
| `playwrightWorkerPssKb` | {'int': 3955} |
| `sandHostPssKb` | {'int': 3955} |
| `sessionSyncPssKb` | {'int': 3955} |
| `storeFusePssKb` | {'int': 3955} |
| `supervisorPssKb` | {'int': 3955} |
| `systemdJournaldPssKb` | {'int': 3955} |
| `systemdOtherPssKb` | {'int': 3955} |
| `trustAnchorsPssKb` | {'int': 3955} |
| `uaGovernorPssKb` | {'int': 3955} |
| `unrecognizedNodeProcesses` | {'int': 3955} |
| `unrecognizedNodePssKb` | {'int': 3955} |
| `unrecognizedOtherPssKb` | {'int': 3955} |
| `webBotAuthPssKb` | {'int': 3955} |
| `websockifyPssKb` | {'int': 3955} |
| `windowRouterPssKb` | {'int': 3955} |
| `x11vncPssKb` | {'int': 3955} |
| `xfcePanelPssKb` | {'int': 3955} |
| `xfwm4PssKb` | {'int': 3955} |
| `xvfbPssKb` | {'int': 3955} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 837} |
| `kind` | {'str': 837} |
| `source` | {'str': 837} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3955 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
