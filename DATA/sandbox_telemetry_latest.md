# sandbox_telemetry_parse — 2027-01-01 13:04:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6210678 lines=8876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4006 |
| `process_role_sample` | 4006 |
| `store_fuse_start` | 852 |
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
| `chromeBrowserPssKb` | {'int': 4006} |
| `chromeGpuPssKb` | {'int': 4006} |
| `chromeOtherPssKb` | {'int': 4006} |
| `chromeProcesses` | {'int': 4006} |
| `chromeProfiles` | {'int': 4006} |
| `chromeRendererMaxPssKb` | {'int': 4006} |
| `chromeRendererPssKb` | {'int': 4006} |
| `chromeRenderers` | {'int': 4006} |
| `chromeTabs` | {'int': 4006} |
| `chromeTabsProbedProfiles` | {'int': 4006} |
| `chromeUtilityPssKb` | {'int': 4006} |
| `desktopPssKb` | {'int': 4006} |
| `hostPssKb` | {'int': 4006} |
| `initMode` | {'str': 4006} |
| `kind` | {'str': 4006} |
| `memAvailableKb` | {'int': 4006} |
| `memTotalKb` | {'int': 4006} |
| `memoryTuning` | {'bool': 4006} |
| `otherPssKb` | {'int': 4006} |
| `processes` | {'int': 4006} |
| `pssFallbackProcesses` | {'int': 4006} |
| `pssShmemKb` | {'int': 4006} |
| `shmemKb` | {'int': 4006} |
| `systemdProcesses` | {'int': 4006} |
| `systemdPssKb` | {'int': 4006} |
| `tmpfsDevShmKb` | {'int': 4006} |
| `tmpfsOtherKb` | {'int': 4006} |
| `tmpfsRunKb` | {'int': 4006} |
| `tmpfsRunUserKb` | {'int': 4006} |
| `tmpfsTailnetKb` | {'int': 4006} |
| `tmpfsTotalUsedKb` | {'int': 4006} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4006} |
| `boundedLogPssKb` | {'int': 4006} |
| `boxNodeOtherPssKb` | {'int': 4006} |
| `boxSystemPssKb` | {'int': 4006} |
| `cookiePersistPssKb` | {'int': 4006} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4006} |
| `desktopOtherPssKb` | {'int': 4006} |
| `egressTunnelPssKb` | {'int': 4006} |
| `execDaemonPrimaryPssKb` | {'int': 4006} |
| `execDaemonWindowProcesses` | {'int': 4006} |
| `execDaemonWindowPssKb` | {'int': 4006} |
| `exitWatchPssKb` | {'int': 4006} |
| `kind` | {'str': 4006} |
| `memoryTuning` | {'bool': 4006} |
| `memoryWatchPssKb` | {'int': 4006} |
| `picomPssKb` | {'int': 4006} |
| `playwrightServerPssKb` | {'int': 4006} |
| `playwrightWorkerPssKb` | {'int': 4006} |
| `sandHostPssKb` | {'int': 4006} |
| `sessionSyncPssKb` | {'int': 4006} |
| `storeFusePssKb` | {'int': 4006} |
| `supervisorPssKb` | {'int': 4006} |
| `systemdJournaldPssKb` | {'int': 4006} |
| `systemdOtherPssKb` | {'int': 4006} |
| `trustAnchorsPssKb` | {'int': 4006} |
| `uaGovernorPssKb` | {'int': 4006} |
| `unrecognizedNodeProcesses` | {'int': 4006} |
| `unrecognizedNodePssKb` | {'int': 4006} |
| `unrecognizedOtherPssKb` | {'int': 4006} |
| `webBotAuthPssKb` | {'int': 4006} |
| `websockifyPssKb` | {'int': 4006} |
| `windowRouterPssKb` | {'int': 4006} |
| `x11vncPssKb` | {'int': 4006} |
| `xfcePanelPssKb` | {'int': 4006} |
| `xfwm4PssKb` | {'int': 4006} |
| `xvfbPssKb` | {'int': 4006} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 852} |
| `kind` | {'str': 852} |
| `source` | {'str': 852} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4006 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
