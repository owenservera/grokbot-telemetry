# sandbox_telemetry_parse — 2027-01-01 10:54:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6087638 lines=8693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3927 |
| `process_role_sample` | 3927 |
| `store_fuse_start` | 827 |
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
| `chromeBrowserPssKb` | {'int': 3927} |
| `chromeGpuPssKb` | {'int': 3927} |
| `chromeOtherPssKb` | {'int': 3927} |
| `chromeProcesses` | {'int': 3927} |
| `chromeProfiles` | {'int': 3927} |
| `chromeRendererMaxPssKb` | {'int': 3927} |
| `chromeRendererPssKb` | {'int': 3927} |
| `chromeRenderers` | {'int': 3927} |
| `chromeTabs` | {'int': 3927} |
| `chromeTabsProbedProfiles` | {'int': 3927} |
| `chromeUtilityPssKb` | {'int': 3927} |
| `desktopPssKb` | {'int': 3927} |
| `hostPssKb` | {'int': 3927} |
| `initMode` | {'str': 3927} |
| `kind` | {'str': 3927} |
| `memAvailableKb` | {'int': 3927} |
| `memTotalKb` | {'int': 3927} |
| `memoryTuning` | {'bool': 3927} |
| `otherPssKb` | {'int': 3927} |
| `processes` | {'int': 3927} |
| `pssFallbackProcesses` | {'int': 3927} |
| `pssShmemKb` | {'int': 3927} |
| `shmemKb` | {'int': 3927} |
| `systemdProcesses` | {'int': 3927} |
| `systemdPssKb` | {'int': 3927} |
| `tmpfsDevShmKb` | {'int': 3927} |
| `tmpfsOtherKb` | {'int': 3927} |
| `tmpfsRunKb` | {'int': 3927} |
| `tmpfsRunUserKb` | {'int': 3927} |
| `tmpfsTailnetKb` | {'int': 3927} |
| `tmpfsTotalUsedKb` | {'int': 3927} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3927} |
| `boundedLogPssKb` | {'int': 3927} |
| `boxNodeOtherPssKb` | {'int': 3927} |
| `boxSystemPssKb` | {'int': 3927} |
| `cookiePersistPssKb` | {'int': 3927} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3927} |
| `desktopOtherPssKb` | {'int': 3927} |
| `egressTunnelPssKb` | {'int': 3927} |
| `execDaemonPrimaryPssKb` | {'int': 3927} |
| `execDaemonWindowProcesses` | {'int': 3927} |
| `execDaemonWindowPssKb` | {'int': 3927} |
| `exitWatchPssKb` | {'int': 3927} |
| `kind` | {'str': 3927} |
| `memoryTuning` | {'bool': 3927} |
| `memoryWatchPssKb` | {'int': 3927} |
| `picomPssKb` | {'int': 3927} |
| `playwrightServerPssKb` | {'int': 3927} |
| `playwrightWorkerPssKb` | {'int': 3927} |
| `sandHostPssKb` | {'int': 3927} |
| `sessionSyncPssKb` | {'int': 3927} |
| `storeFusePssKb` | {'int': 3927} |
| `supervisorPssKb` | {'int': 3927} |
| `systemdJournaldPssKb` | {'int': 3927} |
| `systemdOtherPssKb` | {'int': 3927} |
| `trustAnchorsPssKb` | {'int': 3927} |
| `uaGovernorPssKb` | {'int': 3927} |
| `unrecognizedNodeProcesses` | {'int': 3927} |
| `unrecognizedNodePssKb` | {'int': 3927} |
| `unrecognizedOtherPssKb` | {'int': 3927} |
| `webBotAuthPssKb` | {'int': 3927} |
| `websockifyPssKb` | {'int': 3927} |
| `windowRouterPssKb` | {'int': 3927} |
| `x11vncPssKb` | {'int': 3927} |
| `xfcePanelPssKb` | {'int': 3927} |
| `xfwm4PssKb` | {'int': 3927} |
| `xvfbPssKb` | {'int': 3927} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 827} |
| `kind` | {'str': 827} |
| `source` | {'str': 827} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3927 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
