# sandbox_telemetry_parse — 2027-01-01 01:52:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5502513 lines=7849
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3550 |
| `process_role_sample` | 3550 |
| `store_fuse_start` | 737 |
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
| `chromeBrowserPssKb` | {'int': 3550} |
| `chromeGpuPssKb` | {'int': 3550} |
| `chromeOtherPssKb` | {'int': 3550} |
| `chromeProcesses` | {'int': 3550} |
| `chromeProfiles` | {'int': 3550} |
| `chromeRendererMaxPssKb` | {'int': 3550} |
| `chromeRendererPssKb` | {'int': 3550} |
| `chromeRenderers` | {'int': 3550} |
| `chromeTabs` | {'int': 3550} |
| `chromeTabsProbedProfiles` | {'int': 3550} |
| `chromeUtilityPssKb` | {'int': 3550} |
| `desktopPssKb` | {'int': 3550} |
| `hostPssKb` | {'int': 3550} |
| `initMode` | {'str': 3550} |
| `kind` | {'str': 3550} |
| `memAvailableKb` | {'int': 3550} |
| `memTotalKb` | {'int': 3550} |
| `memoryTuning` | {'bool': 3550} |
| `otherPssKb` | {'int': 3550} |
| `processes` | {'int': 3550} |
| `pssFallbackProcesses` | {'int': 3550} |
| `pssShmemKb` | {'int': 3550} |
| `shmemKb` | {'int': 3550} |
| `systemdProcesses` | {'int': 3550} |
| `systemdPssKb` | {'int': 3550} |
| `tmpfsDevShmKb` | {'int': 3550} |
| `tmpfsOtherKb` | {'int': 3550} |
| `tmpfsRunKb` | {'int': 3550} |
| `tmpfsRunUserKb` | {'int': 3550} |
| `tmpfsTailnetKb` | {'int': 3550} |
| `tmpfsTotalUsedKb` | {'int': 3550} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3550} |
| `boundedLogPssKb` | {'int': 3550} |
| `boxNodeOtherPssKb` | {'int': 3550} |
| `boxSystemPssKb` | {'int': 3550} |
| `cookiePersistPssKb` | {'int': 3550} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3550} |
| `desktopOtherPssKb` | {'int': 3550} |
| `egressTunnelPssKb` | {'int': 3550} |
| `execDaemonPrimaryPssKb` | {'int': 3550} |
| `execDaemonWindowProcesses` | {'int': 3550} |
| `execDaemonWindowPssKb` | {'int': 3550} |
| `exitWatchPssKb` | {'int': 3550} |
| `kind` | {'str': 3550} |
| `memoryTuning` | {'bool': 3550} |
| `memoryWatchPssKb` | {'int': 3550} |
| `picomPssKb` | {'int': 3550} |
| `playwrightServerPssKb` | {'int': 3550} |
| `playwrightWorkerPssKb` | {'int': 3550} |
| `sandHostPssKb` | {'int': 3550} |
| `sessionSyncPssKb` | {'int': 3550} |
| `storeFusePssKb` | {'int': 3550} |
| `supervisorPssKb` | {'int': 3550} |
| `systemdJournaldPssKb` | {'int': 3550} |
| `systemdOtherPssKb` | {'int': 3550} |
| `trustAnchorsPssKb` | {'int': 3550} |
| `uaGovernorPssKb` | {'int': 3550} |
| `unrecognizedNodeProcesses` | {'int': 3550} |
| `unrecognizedNodePssKb` | {'int': 3550} |
| `unrecognizedOtherPssKb` | {'int': 3550} |
| `webBotAuthPssKb` | {'int': 3550} |
| `websockifyPssKb` | {'int': 3550} |
| `windowRouterPssKb` | {'int': 3550} |
| `x11vncPssKb` | {'int': 3550} |
| `xfcePanelPssKb` | {'int': 3550} |
| `xfwm4PssKb` | {'int': 3550} |
| `xvfbPssKb` | {'int': 3550} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 737} |
| `kind` | {'str': 737} |
| `source` | {'str': 737} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3550 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
