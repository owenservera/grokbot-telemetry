# sandbox_telemetry_parse — 2026-12-30 05:34:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2624511 lines=3729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1694 |
| `process_role_sample` | 1694 |
| `store_fuse_start` | 333 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1694} |
| `chromeGpuPssKb` | {'int': 1694} |
| `chromeOtherPssKb` | {'int': 1694} |
| `chromeProcesses` | {'int': 1694} |
| `chromeProfiles` | {'int': 1694} |
| `chromeRendererMaxPssKb` | {'int': 1694} |
| `chromeRendererPssKb` | {'int': 1694} |
| `chromeRenderers` | {'int': 1694} |
| `chromeTabs` | {'int': 1694} |
| `chromeTabsProbedProfiles` | {'int': 1694} |
| `chromeUtilityPssKb` | {'int': 1694} |
| `desktopPssKb` | {'int': 1694} |
| `hostPssKb` | {'int': 1694} |
| `initMode` | {'str': 1694} |
| `kind` | {'str': 1694} |
| `memAvailableKb` | {'int': 1694} |
| `memTotalKb` | {'int': 1694} |
| `memoryTuning` | {'bool': 1694} |
| `otherPssKb` | {'int': 1694} |
| `processes` | {'int': 1694} |
| `pssFallbackProcesses` | {'int': 1694} |
| `pssShmemKb` | {'int': 1694} |
| `shmemKb` | {'int': 1694} |
| `systemdProcesses` | {'int': 1694} |
| `systemdPssKb` | {'int': 1694} |
| `tmpfsDevShmKb` | {'int': 1694} |
| `tmpfsOtherKb` | {'int': 1694} |
| `tmpfsRunKb` | {'int': 1694} |
| `tmpfsRunUserKb` | {'int': 1694} |
| `tmpfsTailnetKb` | {'int': 1694} |
| `tmpfsTotalUsedKb` | {'int': 1694} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1694} |
| `boundedLogPssKb` | {'int': 1694} |
| `boxNodeOtherPssKb` | {'int': 1694} |
| `boxSystemPssKb` | {'int': 1694} |
| `cookiePersistPssKb` | {'int': 1694} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1694} |
| `desktopOtherPssKb` | {'int': 1694} |
| `egressTunnelPssKb` | {'int': 1694} |
| `execDaemonPrimaryPssKb` | {'int': 1694} |
| `execDaemonWindowProcesses` | {'int': 1694} |
| `execDaemonWindowPssKb` | {'int': 1694} |
| `exitWatchPssKb` | {'int': 1694} |
| `kind` | {'str': 1694} |
| `memoryTuning` | {'bool': 1694} |
| `memoryWatchPssKb` | {'int': 1694} |
| `picomPssKb` | {'int': 1694} |
| `playwrightServerPssKb` | {'int': 1694} |
| `playwrightWorkerPssKb` | {'int': 1694} |
| `sandHostPssKb` | {'int': 1694} |
| `sessionSyncPssKb` | {'int': 1694} |
| `storeFusePssKb` | {'int': 1694} |
| `supervisorPssKb` | {'int': 1694} |
| `systemdJournaldPssKb` | {'int': 1694} |
| `systemdOtherPssKb` | {'int': 1694} |
| `trustAnchorsPssKb` | {'int': 1694} |
| `uaGovernorPssKb` | {'int': 1694} |
| `unrecognizedNodeProcesses` | {'int': 1694} |
| `unrecognizedNodePssKb` | {'int': 1694} |
| `unrecognizedOtherPssKb` | {'int': 1694} |
| `webBotAuthPssKb` | {'int': 1694} |
| `websockifyPssKb` | {'int': 1694} |
| `windowRouterPssKb` | {'int': 1694} |
| `x11vncPssKb` | {'int': 1694} |
| `xfcePanelPssKb` | {'int': 1694} |
| `xfwm4PssKb` | {'int': 1694} |
| `xvfbPssKb` | {'int': 1694} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1694 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
