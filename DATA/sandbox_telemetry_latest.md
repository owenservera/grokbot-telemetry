# sandbox_telemetry_parse — 2027-01-01 06:22:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5791526 lines=8270
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3736 |
| `process_role_sample` | 3736 |
| `store_fuse_start` | 786 |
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
| `chromeBrowserPssKb` | {'int': 3736} |
| `chromeGpuPssKb` | {'int': 3736} |
| `chromeOtherPssKb` | {'int': 3736} |
| `chromeProcesses` | {'int': 3736} |
| `chromeProfiles` | {'int': 3736} |
| `chromeRendererMaxPssKb` | {'int': 3736} |
| `chromeRendererPssKb` | {'int': 3736} |
| `chromeRenderers` | {'int': 3736} |
| `chromeTabs` | {'int': 3736} |
| `chromeTabsProbedProfiles` | {'int': 3736} |
| `chromeUtilityPssKb` | {'int': 3736} |
| `desktopPssKb` | {'int': 3736} |
| `hostPssKb` | {'int': 3736} |
| `initMode` | {'str': 3736} |
| `kind` | {'str': 3736} |
| `memAvailableKb` | {'int': 3736} |
| `memTotalKb` | {'int': 3736} |
| `memoryTuning` | {'bool': 3736} |
| `otherPssKb` | {'int': 3736} |
| `processes` | {'int': 3736} |
| `pssFallbackProcesses` | {'int': 3736} |
| `pssShmemKb` | {'int': 3736} |
| `shmemKb` | {'int': 3736} |
| `systemdProcesses` | {'int': 3736} |
| `systemdPssKb` | {'int': 3736} |
| `tmpfsDevShmKb` | {'int': 3736} |
| `tmpfsOtherKb` | {'int': 3736} |
| `tmpfsRunKb` | {'int': 3736} |
| `tmpfsRunUserKb` | {'int': 3736} |
| `tmpfsTailnetKb` | {'int': 3736} |
| `tmpfsTotalUsedKb` | {'int': 3736} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3736} |
| `boundedLogPssKb` | {'int': 3736} |
| `boxNodeOtherPssKb` | {'int': 3736} |
| `boxSystemPssKb` | {'int': 3736} |
| `cookiePersistPssKb` | {'int': 3736} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3736} |
| `desktopOtherPssKb` | {'int': 3736} |
| `egressTunnelPssKb` | {'int': 3736} |
| `execDaemonPrimaryPssKb` | {'int': 3736} |
| `execDaemonWindowProcesses` | {'int': 3736} |
| `execDaemonWindowPssKb` | {'int': 3736} |
| `exitWatchPssKb` | {'int': 3736} |
| `kind` | {'str': 3736} |
| `memoryTuning` | {'bool': 3736} |
| `memoryWatchPssKb` | {'int': 3736} |
| `picomPssKb` | {'int': 3736} |
| `playwrightServerPssKb` | {'int': 3736} |
| `playwrightWorkerPssKb` | {'int': 3736} |
| `sandHostPssKb` | {'int': 3736} |
| `sessionSyncPssKb` | {'int': 3736} |
| `storeFusePssKb` | {'int': 3736} |
| `supervisorPssKb` | {'int': 3736} |
| `systemdJournaldPssKb` | {'int': 3736} |
| `systemdOtherPssKb` | {'int': 3736} |
| `trustAnchorsPssKb` | {'int': 3736} |
| `uaGovernorPssKb` | {'int': 3736} |
| `unrecognizedNodeProcesses` | {'int': 3736} |
| `unrecognizedNodePssKb` | {'int': 3736} |
| `unrecognizedOtherPssKb` | {'int': 3736} |
| `webBotAuthPssKb` | {'int': 3736} |
| `websockifyPssKb` | {'int': 3736} |
| `windowRouterPssKb` | {'int': 3736} |
| `x11vncPssKb` | {'int': 3736} |
| `xfcePanelPssKb` | {'int': 3736} |
| `xfwm4PssKb` | {'int': 3736} |
| `xvfbPssKb` | {'int': 3736} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 786} |
| `kind` | {'str': 786} |
| `source` | {'str': 786} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3736 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
