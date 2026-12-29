# sandbox_telemetry_parse — 2026-12-29 20:13:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2007999 lines=2855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1296 |
| `process_role_sample` | 1296 |
| `store_fuse_start` | 255 |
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
| `chromeBrowserPssKb` | {'int': 1296} |
| `chromeGpuPssKb` | {'int': 1296} |
| `chromeOtherPssKb` | {'int': 1296} |
| `chromeProcesses` | {'int': 1296} |
| `chromeProfiles` | {'int': 1296} |
| `chromeRendererMaxPssKb` | {'int': 1296} |
| `chromeRendererPssKb` | {'int': 1296} |
| `chromeRenderers` | {'int': 1296} |
| `chromeTabs` | {'int': 1296} |
| `chromeTabsProbedProfiles` | {'int': 1296} |
| `chromeUtilityPssKb` | {'int': 1296} |
| `desktopPssKb` | {'int': 1296} |
| `hostPssKb` | {'int': 1296} |
| `initMode` | {'str': 1296} |
| `kind` | {'str': 1296} |
| `memAvailableKb` | {'int': 1296} |
| `memTotalKb` | {'int': 1296} |
| `memoryTuning` | {'bool': 1296} |
| `otherPssKb` | {'int': 1296} |
| `processes` | {'int': 1296} |
| `pssFallbackProcesses` | {'int': 1296} |
| `pssShmemKb` | {'int': 1296} |
| `shmemKb` | {'int': 1296} |
| `systemdProcesses` | {'int': 1296} |
| `systemdPssKb` | {'int': 1296} |
| `tmpfsDevShmKb` | {'int': 1296} |
| `tmpfsOtherKb` | {'int': 1296} |
| `tmpfsRunKb` | {'int': 1296} |
| `tmpfsRunUserKb` | {'int': 1296} |
| `tmpfsTailnetKb` | {'int': 1296} |
| `tmpfsTotalUsedKb` | {'int': 1296} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1296} |
| `boundedLogPssKb` | {'int': 1296} |
| `boxNodeOtherPssKb` | {'int': 1296} |
| `boxSystemPssKb` | {'int': 1296} |
| `cookiePersistPssKb` | {'int': 1296} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1296} |
| `desktopOtherPssKb` | {'int': 1296} |
| `egressTunnelPssKb` | {'int': 1296} |
| `execDaemonPrimaryPssKb` | {'int': 1296} |
| `execDaemonWindowProcesses` | {'int': 1296} |
| `execDaemonWindowPssKb` | {'int': 1296} |
| `exitWatchPssKb` | {'int': 1296} |
| `kind` | {'str': 1296} |
| `memoryTuning` | {'bool': 1296} |
| `memoryWatchPssKb` | {'int': 1296} |
| `picomPssKb` | {'int': 1296} |
| `playwrightServerPssKb` | {'int': 1296} |
| `playwrightWorkerPssKb` | {'int': 1296} |
| `sandHostPssKb` | {'int': 1296} |
| `sessionSyncPssKb` | {'int': 1296} |
| `storeFusePssKb` | {'int': 1296} |
| `supervisorPssKb` | {'int': 1296} |
| `systemdJournaldPssKb` | {'int': 1296} |
| `systemdOtherPssKb` | {'int': 1296} |
| `trustAnchorsPssKb` | {'int': 1296} |
| `uaGovernorPssKb` | {'int': 1296} |
| `unrecognizedNodeProcesses` | {'int': 1296} |
| `unrecognizedNodePssKb` | {'int': 1296} |
| `unrecognizedOtherPssKb` | {'int': 1296} |
| `webBotAuthPssKb` | {'int': 1296} |
| `websockifyPssKb` | {'int': 1296} |
| `windowRouterPssKb` | {'int': 1296} |
| `x11vncPssKb` | {'int': 1296} |
| `xfcePanelPssKb` | {'int': 1296} |
| `xfwm4PssKb` | {'int': 1296} |
| `xvfbPssKb` | {'int': 1296} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 255} |
| `kind` | {'str': 255} |
| `source` | {'str': 255} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1296 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
