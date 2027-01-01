# sandbox_telemetry_parse — 2027-01-01 10:43:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6075293 lines=8676
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3919 |
| `process_role_sample` | 3919 |
| `store_fuse_start` | 826 |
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
| `chromeBrowserPssKb` | {'int': 3919} |
| `chromeGpuPssKb` | {'int': 3919} |
| `chromeOtherPssKb` | {'int': 3919} |
| `chromeProcesses` | {'int': 3919} |
| `chromeProfiles` | {'int': 3919} |
| `chromeRendererMaxPssKb` | {'int': 3919} |
| `chromeRendererPssKb` | {'int': 3919} |
| `chromeRenderers` | {'int': 3919} |
| `chromeTabs` | {'int': 3919} |
| `chromeTabsProbedProfiles` | {'int': 3919} |
| `chromeUtilityPssKb` | {'int': 3919} |
| `desktopPssKb` | {'int': 3919} |
| `hostPssKb` | {'int': 3919} |
| `initMode` | {'str': 3919} |
| `kind` | {'str': 3919} |
| `memAvailableKb` | {'int': 3919} |
| `memTotalKb` | {'int': 3919} |
| `memoryTuning` | {'bool': 3919} |
| `otherPssKb` | {'int': 3919} |
| `processes` | {'int': 3919} |
| `pssFallbackProcesses` | {'int': 3919} |
| `pssShmemKb` | {'int': 3919} |
| `shmemKb` | {'int': 3919} |
| `systemdProcesses` | {'int': 3919} |
| `systemdPssKb` | {'int': 3919} |
| `tmpfsDevShmKb` | {'int': 3919} |
| `tmpfsOtherKb` | {'int': 3919} |
| `tmpfsRunKb` | {'int': 3919} |
| `tmpfsRunUserKb` | {'int': 3919} |
| `tmpfsTailnetKb` | {'int': 3919} |
| `tmpfsTotalUsedKb` | {'int': 3919} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3919} |
| `boundedLogPssKb` | {'int': 3919} |
| `boxNodeOtherPssKb` | {'int': 3919} |
| `boxSystemPssKb` | {'int': 3919} |
| `cookiePersistPssKb` | {'int': 3919} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3919} |
| `desktopOtherPssKb` | {'int': 3919} |
| `egressTunnelPssKb` | {'int': 3919} |
| `execDaemonPrimaryPssKb` | {'int': 3919} |
| `execDaemonWindowProcesses` | {'int': 3919} |
| `execDaemonWindowPssKb` | {'int': 3919} |
| `exitWatchPssKb` | {'int': 3919} |
| `kind` | {'str': 3919} |
| `memoryTuning` | {'bool': 3919} |
| `memoryWatchPssKb` | {'int': 3919} |
| `picomPssKb` | {'int': 3919} |
| `playwrightServerPssKb` | {'int': 3919} |
| `playwrightWorkerPssKb` | {'int': 3919} |
| `sandHostPssKb` | {'int': 3919} |
| `sessionSyncPssKb` | {'int': 3919} |
| `storeFusePssKb` | {'int': 3919} |
| `supervisorPssKb` | {'int': 3919} |
| `systemdJournaldPssKb` | {'int': 3919} |
| `systemdOtherPssKb` | {'int': 3919} |
| `trustAnchorsPssKb` | {'int': 3919} |
| `uaGovernorPssKb` | {'int': 3919} |
| `unrecognizedNodeProcesses` | {'int': 3919} |
| `unrecognizedNodePssKb` | {'int': 3919} |
| `unrecognizedOtherPssKb` | {'int': 3919} |
| `webBotAuthPssKb` | {'int': 3919} |
| `websockifyPssKb` | {'int': 3919} |
| `windowRouterPssKb` | {'int': 3919} |
| `x11vncPssKb` | {'int': 3919} |
| `xfcePanelPssKb` | {'int': 3919} |
| `xfwm4PssKb` | {'int': 3919} |
| `xvfbPssKb` | {'int': 3919} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 826} |
| `kind` | {'str': 826} |
| `source` | {'str': 826} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3919 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
