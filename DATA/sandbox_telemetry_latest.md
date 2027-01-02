# sandbox_telemetry_parse — 2027-01-02 11:53:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7698719 lines=10998
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4966 |
| `process_role_sample` | 4966 |
| `store_fuse_start` | 1054 |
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
| `chromeBrowserPssKb` | {'int': 4966} |
| `chromeGpuPssKb` | {'int': 4966} |
| `chromeOtherPssKb` | {'int': 4966} |
| `chromeProcesses` | {'int': 4966} |
| `chromeProfiles` | {'int': 4966} |
| `chromeRendererMaxPssKb` | {'int': 4966} |
| `chromeRendererPssKb` | {'int': 4966} |
| `chromeRenderers` | {'int': 4966} |
| `chromeTabs` | {'int': 4966} |
| `chromeTabsProbedProfiles` | {'int': 4966} |
| `chromeUtilityPssKb` | {'int': 4966} |
| `desktopPssKb` | {'int': 4966} |
| `hostPssKb` | {'int': 4966} |
| `initMode` | {'str': 4966} |
| `kind` | {'str': 4966} |
| `memAvailableKb` | {'int': 4966} |
| `memTotalKb` | {'int': 4966} |
| `memoryTuning` | {'bool': 4966} |
| `otherPssKb` | {'int': 4966} |
| `processes` | {'int': 4966} |
| `pssFallbackProcesses` | {'int': 4966} |
| `pssShmemKb` | {'int': 4966} |
| `shmemKb` | {'int': 4966} |
| `systemdProcesses` | {'int': 4966} |
| `systemdPssKb` | {'int': 4966} |
| `tmpfsDevShmKb` | {'int': 4966} |
| `tmpfsOtherKb` | {'int': 4966} |
| `tmpfsRunKb` | {'int': 4966} |
| `tmpfsRunUserKb` | {'int': 4966} |
| `tmpfsTailnetKb` | {'int': 4966} |
| `tmpfsTotalUsedKb` | {'int': 4966} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4966} |
| `boundedLogPssKb` | {'int': 4966} |
| `boxNodeOtherPssKb` | {'int': 4966} |
| `boxSystemPssKb` | {'int': 4966} |
| `cookiePersistPssKb` | {'int': 4966} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4966} |
| `desktopOtherPssKb` | {'int': 4966} |
| `egressTunnelPssKb` | {'int': 4966} |
| `execDaemonPrimaryPssKb` | {'int': 4966} |
| `execDaemonWindowProcesses` | {'int': 4966} |
| `execDaemonWindowPssKb` | {'int': 4966} |
| `exitWatchPssKb` | {'int': 4966} |
| `kind` | {'str': 4966} |
| `memoryTuning` | {'bool': 4966} |
| `memoryWatchPssKb` | {'int': 4966} |
| `picomPssKb` | {'int': 4966} |
| `playwrightServerPssKb` | {'int': 4966} |
| `playwrightWorkerPssKb` | {'int': 4966} |
| `sandHostPssKb` | {'int': 4966} |
| `sessionSyncPssKb` | {'int': 4966} |
| `storeFusePssKb` | {'int': 4966} |
| `supervisorPssKb` | {'int': 4966} |
| `systemdJournaldPssKb` | {'int': 4966} |
| `systemdOtherPssKb` | {'int': 4966} |
| `trustAnchorsPssKb` | {'int': 4966} |
| `uaGovernorPssKb` | {'int': 4966} |
| `unrecognizedNodeProcesses` | {'int': 4966} |
| `unrecognizedNodePssKb` | {'int': 4966} |
| `unrecognizedOtherPssKb` | {'int': 4966} |
| `webBotAuthPssKb` | {'int': 4966} |
| `websockifyPssKb` | {'int': 4966} |
| `windowRouterPssKb` | {'int': 4966} |
| `x11vncPssKb` | {'int': 4966} |
| `xfcePanelPssKb` | {'int': 4966} |
| `xfwm4PssKb` | {'int': 4966} |
| `xvfbPssKb` | {'int': 4966} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1054} |
| `kind` | {'str': 1054} |
| `source` | {'str': 1054} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4966 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
