# sandbox_telemetry_parse — 2027-01-02 15:49:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7948476 lines=11355
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5127 |
| `process_role_sample` | 5127 |
| `store_fuse_start` | 1089 |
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
| `chromeBrowserPssKb` | {'int': 5127} |
| `chromeGpuPssKb` | {'int': 5127} |
| `chromeOtherPssKb` | {'int': 5127} |
| `chromeProcesses` | {'int': 5127} |
| `chromeProfiles` | {'int': 5127} |
| `chromeRendererMaxPssKb` | {'int': 5127} |
| `chromeRendererPssKb` | {'int': 5127} |
| `chromeRenderers` | {'int': 5127} |
| `chromeTabs` | {'int': 5127} |
| `chromeTabsProbedProfiles` | {'int': 5127} |
| `chromeUtilityPssKb` | {'int': 5127} |
| `desktopPssKb` | {'int': 5127} |
| `hostPssKb` | {'int': 5127} |
| `initMode` | {'str': 5127} |
| `kind` | {'str': 5127} |
| `memAvailableKb` | {'int': 5127} |
| `memTotalKb` | {'int': 5127} |
| `memoryTuning` | {'bool': 5127} |
| `otherPssKb` | {'int': 5127} |
| `processes` | {'int': 5127} |
| `pssFallbackProcesses` | {'int': 5127} |
| `pssShmemKb` | {'int': 5127} |
| `shmemKb` | {'int': 5127} |
| `systemdProcesses` | {'int': 5127} |
| `systemdPssKb` | {'int': 5127} |
| `tmpfsDevShmKb` | {'int': 5127} |
| `tmpfsOtherKb` | {'int': 5127} |
| `tmpfsRunKb` | {'int': 5127} |
| `tmpfsRunUserKb` | {'int': 5127} |
| `tmpfsTailnetKb` | {'int': 5127} |
| `tmpfsTotalUsedKb` | {'int': 5127} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5127} |
| `boundedLogPssKb` | {'int': 5127} |
| `boxNodeOtherPssKb` | {'int': 5127} |
| `boxSystemPssKb` | {'int': 5127} |
| `cookiePersistPssKb` | {'int': 5127} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5127} |
| `desktopOtherPssKb` | {'int': 5127} |
| `egressTunnelPssKb` | {'int': 5127} |
| `execDaemonPrimaryPssKb` | {'int': 5127} |
| `execDaemonWindowProcesses` | {'int': 5127} |
| `execDaemonWindowPssKb` | {'int': 5127} |
| `exitWatchPssKb` | {'int': 5127} |
| `kind` | {'str': 5127} |
| `memoryTuning` | {'bool': 5127} |
| `memoryWatchPssKb` | {'int': 5127} |
| `picomPssKb` | {'int': 5127} |
| `playwrightServerPssKb` | {'int': 5127} |
| `playwrightWorkerPssKb` | {'int': 5127} |
| `sandHostPssKb` | {'int': 5127} |
| `sessionSyncPssKb` | {'int': 5127} |
| `storeFusePssKb` | {'int': 5127} |
| `supervisorPssKb` | {'int': 5127} |
| `systemdJournaldPssKb` | {'int': 5127} |
| `systemdOtherPssKb` | {'int': 5127} |
| `trustAnchorsPssKb` | {'int': 5127} |
| `uaGovernorPssKb` | {'int': 5127} |
| `unrecognizedNodeProcesses` | {'int': 5127} |
| `unrecognizedNodePssKb` | {'int': 5127} |
| `unrecognizedOtherPssKb` | {'int': 5127} |
| `webBotAuthPssKb` | {'int': 5127} |
| `websockifyPssKb` | {'int': 5127} |
| `windowRouterPssKb` | {'int': 5127} |
| `x11vncPssKb` | {'int': 5127} |
| `xfcePanelPssKb` | {'int': 5127} |
| `xfwm4PssKb` | {'int': 5127} |
| `xvfbPssKb` | {'int': 5127} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5127 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
