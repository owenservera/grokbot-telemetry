# sandbox_telemetry_parse — 2027-01-02 06:39:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7356195 lines=10510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4745 |
| `process_role_sample` | 4745 |
| `store_fuse_start` | 1008 |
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
| `chromeBrowserPssKb` | {'int': 4745} |
| `chromeGpuPssKb` | {'int': 4745} |
| `chromeOtherPssKb` | {'int': 4745} |
| `chromeProcesses` | {'int': 4745} |
| `chromeProfiles` | {'int': 4745} |
| `chromeRendererMaxPssKb` | {'int': 4745} |
| `chromeRendererPssKb` | {'int': 4745} |
| `chromeRenderers` | {'int': 4745} |
| `chromeTabs` | {'int': 4745} |
| `chromeTabsProbedProfiles` | {'int': 4745} |
| `chromeUtilityPssKb` | {'int': 4745} |
| `desktopPssKb` | {'int': 4745} |
| `hostPssKb` | {'int': 4745} |
| `initMode` | {'str': 4745} |
| `kind` | {'str': 4745} |
| `memAvailableKb` | {'int': 4745} |
| `memTotalKb` | {'int': 4745} |
| `memoryTuning` | {'bool': 4745} |
| `otherPssKb` | {'int': 4745} |
| `processes` | {'int': 4745} |
| `pssFallbackProcesses` | {'int': 4745} |
| `pssShmemKb` | {'int': 4745} |
| `shmemKb` | {'int': 4745} |
| `systemdProcesses` | {'int': 4745} |
| `systemdPssKb` | {'int': 4745} |
| `tmpfsDevShmKb` | {'int': 4745} |
| `tmpfsOtherKb` | {'int': 4745} |
| `tmpfsRunKb` | {'int': 4745} |
| `tmpfsRunUserKb` | {'int': 4745} |
| `tmpfsTailnetKb` | {'int': 4745} |
| `tmpfsTotalUsedKb` | {'int': 4745} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4745} |
| `boundedLogPssKb` | {'int': 4745} |
| `boxNodeOtherPssKb` | {'int': 4745} |
| `boxSystemPssKb` | {'int': 4745} |
| `cookiePersistPssKb` | {'int': 4745} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4745} |
| `desktopOtherPssKb` | {'int': 4745} |
| `egressTunnelPssKb` | {'int': 4745} |
| `execDaemonPrimaryPssKb` | {'int': 4745} |
| `execDaemonWindowProcesses` | {'int': 4745} |
| `execDaemonWindowPssKb` | {'int': 4745} |
| `exitWatchPssKb` | {'int': 4745} |
| `kind` | {'str': 4745} |
| `memoryTuning` | {'bool': 4745} |
| `memoryWatchPssKb` | {'int': 4745} |
| `picomPssKb` | {'int': 4745} |
| `playwrightServerPssKb` | {'int': 4745} |
| `playwrightWorkerPssKb` | {'int': 4745} |
| `sandHostPssKb` | {'int': 4745} |
| `sessionSyncPssKb` | {'int': 4745} |
| `storeFusePssKb` | {'int': 4745} |
| `supervisorPssKb` | {'int': 4745} |
| `systemdJournaldPssKb` | {'int': 4745} |
| `systemdOtherPssKb` | {'int': 4745} |
| `trustAnchorsPssKb` | {'int': 4745} |
| `uaGovernorPssKb` | {'int': 4745} |
| `unrecognizedNodeProcesses` | {'int': 4745} |
| `unrecognizedNodePssKb` | {'int': 4745} |
| `unrecognizedOtherPssKb` | {'int': 4745} |
| `webBotAuthPssKb` | {'int': 4745} |
| `websockifyPssKb` | {'int': 4745} |
| `windowRouterPssKb` | {'int': 4745} |
| `x11vncPssKb` | {'int': 4745} |
| `xfcePanelPssKb` | {'int': 4745} |
| `xfwm4PssKb` | {'int': 4745} |
| `xvfbPssKb` | {'int': 4745} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1008} |
| `kind` | {'str': 1008} |
| `source` | {'str': 1008} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4745 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
