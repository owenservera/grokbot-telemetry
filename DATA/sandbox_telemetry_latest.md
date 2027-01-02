# sandbox_telemetry_parse — 2027-01-02 17:26:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8070801 lines=11527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5206 |
| `process_role_sample` | 5206 |
| `store_fuse_start` | 1101 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5206} |
| `chromeGpuPssKb` | {'int': 5206} |
| `chromeOtherPssKb` | {'int': 5206} |
| `chromeProcesses` | {'int': 5206} |
| `chromeProfiles` | {'int': 5206} |
| `chromeRendererMaxPssKb` | {'int': 5206} |
| `chromeRendererPssKb` | {'int': 5206} |
| `chromeRenderers` | {'int': 5206} |
| `chromeTabs` | {'int': 5206} |
| `chromeTabsProbedProfiles` | {'int': 5206} |
| `chromeUtilityPssKb` | {'int': 5206} |
| `desktopPssKb` | {'int': 5206} |
| `hostPssKb` | {'int': 5206} |
| `initMode` | {'str': 5206} |
| `kind` | {'str': 5206} |
| `memAvailableKb` | {'int': 5206} |
| `memTotalKb` | {'int': 5206} |
| `memoryTuning` | {'bool': 5206} |
| `otherPssKb` | {'int': 5206} |
| `processes` | {'int': 5206} |
| `pssFallbackProcesses` | {'int': 5206} |
| `pssShmemKb` | {'int': 5206} |
| `shmemKb` | {'int': 5206} |
| `systemdProcesses` | {'int': 5206} |
| `systemdPssKb` | {'int': 5206} |
| `tmpfsDevShmKb` | {'int': 5206} |
| `tmpfsOtherKb` | {'int': 5206} |
| `tmpfsRunKb` | {'int': 5206} |
| `tmpfsRunUserKb` | {'int': 5206} |
| `tmpfsTailnetKb` | {'int': 5206} |
| `tmpfsTotalUsedKb` | {'int': 5206} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5206} |
| `boundedLogPssKb` | {'int': 5206} |
| `boxNodeOtherPssKb` | {'int': 5206} |
| `boxSystemPssKb` | {'int': 5206} |
| `cookiePersistPssKb` | {'int': 5206} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5206} |
| `desktopOtherPssKb` | {'int': 5206} |
| `egressTunnelPssKb` | {'int': 5206} |
| `execDaemonPrimaryPssKb` | {'int': 5206} |
| `execDaemonWindowProcesses` | {'int': 5206} |
| `execDaemonWindowPssKb` | {'int': 5206} |
| `exitWatchPssKb` | {'int': 5206} |
| `kind` | {'str': 5206} |
| `memoryTuning` | {'bool': 5206} |
| `memoryWatchPssKb` | {'int': 5206} |
| `picomPssKb` | {'int': 5206} |
| `playwrightServerPssKb` | {'int': 5206} |
| `playwrightWorkerPssKb` | {'int': 5206} |
| `sandHostPssKb` | {'int': 5206} |
| `sessionSyncPssKb` | {'int': 5206} |
| `storeFusePssKb` | {'int': 5206} |
| `supervisorPssKb` | {'int': 5206} |
| `systemdJournaldPssKb` | {'int': 5206} |
| `systemdOtherPssKb` | {'int': 5206} |
| `trustAnchorsPssKb` | {'int': 5206} |
| `uaGovernorPssKb` | {'int': 5206} |
| `unrecognizedNodeProcesses` | {'int': 5206} |
| `unrecognizedNodePssKb` | {'int': 5206} |
| `unrecognizedOtherPssKb` | {'int': 5206} |
| `webBotAuthPssKb` | {'int': 5206} |
| `websockifyPssKb` | {'int': 5206} |
| `windowRouterPssKb` | {'int': 5206} |
| `x11vncPssKb` | {'int': 5206} |
| `xfcePanelPssKb` | {'int': 5206} |
| `xfwm4PssKb` | {'int': 5206} |
| `xvfbPssKb` | {'int': 5206} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1101} |
| `kind` | {'str': 1101} |
| `source` | {'str': 1101} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5206 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
