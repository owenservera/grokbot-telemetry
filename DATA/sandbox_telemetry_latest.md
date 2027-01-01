# sandbox_telemetry_parse — 2027-01-01 02:47:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5555558 lines=7929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3584 |
| `process_role_sample` | 3584 |
| `store_fuse_start` | 749 |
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
| `chromeBrowserPssKb` | {'int': 3584} |
| `chromeGpuPssKb` | {'int': 3584} |
| `chromeOtherPssKb` | {'int': 3584} |
| `chromeProcesses` | {'int': 3584} |
| `chromeProfiles` | {'int': 3584} |
| `chromeRendererMaxPssKb` | {'int': 3584} |
| `chromeRendererPssKb` | {'int': 3584} |
| `chromeRenderers` | {'int': 3584} |
| `chromeTabs` | {'int': 3584} |
| `chromeTabsProbedProfiles` | {'int': 3584} |
| `chromeUtilityPssKb` | {'int': 3584} |
| `desktopPssKb` | {'int': 3584} |
| `hostPssKb` | {'int': 3584} |
| `initMode` | {'str': 3584} |
| `kind` | {'str': 3584} |
| `memAvailableKb` | {'int': 3584} |
| `memTotalKb` | {'int': 3584} |
| `memoryTuning` | {'bool': 3584} |
| `otherPssKb` | {'int': 3584} |
| `processes` | {'int': 3584} |
| `pssFallbackProcesses` | {'int': 3584} |
| `pssShmemKb` | {'int': 3584} |
| `shmemKb` | {'int': 3584} |
| `systemdProcesses` | {'int': 3584} |
| `systemdPssKb` | {'int': 3584} |
| `tmpfsDevShmKb` | {'int': 3584} |
| `tmpfsOtherKb` | {'int': 3584} |
| `tmpfsRunKb` | {'int': 3584} |
| `tmpfsRunUserKb` | {'int': 3584} |
| `tmpfsTailnetKb` | {'int': 3584} |
| `tmpfsTotalUsedKb` | {'int': 3584} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3584} |
| `boundedLogPssKb` | {'int': 3584} |
| `boxNodeOtherPssKb` | {'int': 3584} |
| `boxSystemPssKb` | {'int': 3584} |
| `cookiePersistPssKb` | {'int': 3584} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3584} |
| `desktopOtherPssKb` | {'int': 3584} |
| `egressTunnelPssKb` | {'int': 3584} |
| `execDaemonPrimaryPssKb` | {'int': 3584} |
| `execDaemonWindowProcesses` | {'int': 3584} |
| `execDaemonWindowPssKb` | {'int': 3584} |
| `exitWatchPssKb` | {'int': 3584} |
| `kind` | {'str': 3584} |
| `memoryTuning` | {'bool': 3584} |
| `memoryWatchPssKb` | {'int': 3584} |
| `picomPssKb` | {'int': 3584} |
| `playwrightServerPssKb` | {'int': 3584} |
| `playwrightWorkerPssKb` | {'int': 3584} |
| `sandHostPssKb` | {'int': 3584} |
| `sessionSyncPssKb` | {'int': 3584} |
| `storeFusePssKb` | {'int': 3584} |
| `supervisorPssKb` | {'int': 3584} |
| `systemdJournaldPssKb` | {'int': 3584} |
| `systemdOtherPssKb` | {'int': 3584} |
| `trustAnchorsPssKb` | {'int': 3584} |
| `uaGovernorPssKb` | {'int': 3584} |
| `unrecognizedNodeProcesses` | {'int': 3584} |
| `unrecognizedNodePssKb` | {'int': 3584} |
| `unrecognizedOtherPssKb` | {'int': 3584} |
| `webBotAuthPssKb` | {'int': 3584} |
| `websockifyPssKb` | {'int': 3584} |
| `windowRouterPssKb` | {'int': 3584} |
| `x11vncPssKb` | {'int': 3584} |
| `xfcePanelPssKb` | {'int': 3584} |
| `xfwm4PssKb` | {'int': 3584} |
| `xvfbPssKb` | {'int': 3584} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 749} |
| `kind` | {'str': 749} |
| `source` | {'str': 749} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3584 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
