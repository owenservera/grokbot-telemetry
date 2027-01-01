# sandbox_telemetry_parse — 2027-01-01 21:05:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6730167 lines=9620
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4341 |
| `process_role_sample` | 4341 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4341} |
| `chromeGpuPssKb` | {'int': 4341} |
| `chromeOtherPssKb` | {'int': 4341} |
| `chromeProcesses` | {'int': 4341} |
| `chromeProfiles` | {'int': 4341} |
| `chromeRendererMaxPssKb` | {'int': 4341} |
| `chromeRendererPssKb` | {'int': 4341} |
| `chromeRenderers` | {'int': 4341} |
| `chromeTabs` | {'int': 4341} |
| `chromeTabsProbedProfiles` | {'int': 4341} |
| `chromeUtilityPssKb` | {'int': 4341} |
| `desktopPssKb` | {'int': 4341} |
| `hostPssKb` | {'int': 4341} |
| `initMode` | {'str': 4341} |
| `kind` | {'str': 4341} |
| `memAvailableKb` | {'int': 4341} |
| `memTotalKb` | {'int': 4341} |
| `memoryTuning` | {'bool': 4341} |
| `otherPssKb` | {'int': 4341} |
| `processes` | {'int': 4341} |
| `pssFallbackProcesses` | {'int': 4341} |
| `pssShmemKb` | {'int': 4341} |
| `shmemKb` | {'int': 4341} |
| `systemdProcesses` | {'int': 4341} |
| `systemdPssKb` | {'int': 4341} |
| `tmpfsDevShmKb` | {'int': 4341} |
| `tmpfsOtherKb` | {'int': 4341} |
| `tmpfsRunKb` | {'int': 4341} |
| `tmpfsRunUserKb` | {'int': 4341} |
| `tmpfsTailnetKb` | {'int': 4341} |
| `tmpfsTotalUsedKb` | {'int': 4341} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4341} |
| `boundedLogPssKb` | {'int': 4341} |
| `boxNodeOtherPssKb` | {'int': 4341} |
| `boxSystemPssKb` | {'int': 4341} |
| `cookiePersistPssKb` | {'int': 4341} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4341} |
| `desktopOtherPssKb` | {'int': 4341} |
| `egressTunnelPssKb` | {'int': 4341} |
| `execDaemonPrimaryPssKb` | {'int': 4341} |
| `execDaemonWindowProcesses` | {'int': 4341} |
| `execDaemonWindowPssKb` | {'int': 4341} |
| `exitWatchPssKb` | {'int': 4341} |
| `kind` | {'str': 4341} |
| `memoryTuning` | {'bool': 4341} |
| `memoryWatchPssKb` | {'int': 4341} |
| `picomPssKb` | {'int': 4341} |
| `playwrightServerPssKb` | {'int': 4341} |
| `playwrightWorkerPssKb` | {'int': 4341} |
| `sandHostPssKb` | {'int': 4341} |
| `sessionSyncPssKb` | {'int': 4341} |
| `storeFusePssKb` | {'int': 4341} |
| `supervisorPssKb` | {'int': 4341} |
| `systemdJournaldPssKb` | {'int': 4341} |
| `systemdOtherPssKb` | {'int': 4341} |
| `trustAnchorsPssKb` | {'int': 4341} |
| `uaGovernorPssKb` | {'int': 4341} |
| `unrecognizedNodeProcesses` | {'int': 4341} |
| `unrecognizedNodePssKb` | {'int': 4341} |
| `unrecognizedOtherPssKb` | {'int': 4341} |
| `webBotAuthPssKb` | {'int': 4341} |
| `websockifyPssKb` | {'int': 4341} |
| `windowRouterPssKb` | {'int': 4341} |
| `x11vncPssKb` | {'int': 4341} |
| `xfcePanelPssKb` | {'int': 4341} |
| `xfwm4PssKb` | {'int': 4341} |
| `xvfbPssKb` | {'int': 4341} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4341 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
