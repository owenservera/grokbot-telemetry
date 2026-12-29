# sandbox_telemetry_parse — 2026-12-29 11:06:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1405830 lines=2003
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 907 |
| `process_role_sample` | 907 |
| `store_fuse_start` | 181 |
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
| `chromeBrowserPssKb` | {'int': 907} |
| `chromeGpuPssKb` | {'int': 907} |
| `chromeOtherPssKb` | {'int': 907} |
| `chromeProcesses` | {'int': 907} |
| `chromeProfiles` | {'int': 907} |
| `chromeRendererMaxPssKb` | {'int': 907} |
| `chromeRendererPssKb` | {'int': 907} |
| `chromeRenderers` | {'int': 907} |
| `chromeTabs` | {'int': 907} |
| `chromeTabsProbedProfiles` | {'int': 907} |
| `chromeUtilityPssKb` | {'int': 907} |
| `desktopPssKb` | {'int': 907} |
| `hostPssKb` | {'int': 907} |
| `initMode` | {'str': 907} |
| `kind` | {'str': 907} |
| `memAvailableKb` | {'int': 907} |
| `memTotalKb` | {'int': 907} |
| `memoryTuning` | {'bool': 907} |
| `otherPssKb` | {'int': 907} |
| `processes` | {'int': 907} |
| `pssFallbackProcesses` | {'int': 907} |
| `pssShmemKb` | {'int': 907} |
| `shmemKb` | {'int': 907} |
| `systemdProcesses` | {'int': 907} |
| `systemdPssKb` | {'int': 907} |
| `tmpfsDevShmKb` | {'int': 907} |
| `tmpfsOtherKb` | {'int': 907} |
| `tmpfsRunKb` | {'int': 907} |
| `tmpfsRunUserKb` | {'int': 907} |
| `tmpfsTailnetKb` | {'int': 907} |
| `tmpfsTotalUsedKb` | {'int': 907} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 907} |
| `boundedLogPssKb` | {'int': 907} |
| `boxNodeOtherPssKb` | {'int': 907} |
| `boxSystemPssKb` | {'int': 907} |
| `cookiePersistPssKb` | {'int': 907} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 907} |
| `desktopOtherPssKb` | {'int': 907} |
| `egressTunnelPssKb` | {'int': 907} |
| `execDaemonPrimaryPssKb` | {'int': 907} |
| `execDaemonWindowProcesses` | {'int': 907} |
| `execDaemonWindowPssKb` | {'int': 907} |
| `exitWatchPssKb` | {'int': 907} |
| `kind` | {'str': 907} |
| `memoryTuning` | {'bool': 907} |
| `memoryWatchPssKb` | {'int': 907} |
| `picomPssKb` | {'int': 907} |
| `playwrightServerPssKb` | {'int': 907} |
| `playwrightWorkerPssKb` | {'int': 907} |
| `sandHostPssKb` | {'int': 907} |
| `sessionSyncPssKb` | {'int': 907} |
| `storeFusePssKb` | {'int': 907} |
| `supervisorPssKb` | {'int': 907} |
| `systemdJournaldPssKb` | {'int': 907} |
| `systemdOtherPssKb` | {'int': 907} |
| `trustAnchorsPssKb` | {'int': 907} |
| `uaGovernorPssKb` | {'int': 907} |
| `unrecognizedNodeProcesses` | {'int': 907} |
| `unrecognizedNodePssKb` | {'int': 907} |
| `unrecognizedOtherPssKb` | {'int': 907} |
| `webBotAuthPssKb` | {'int': 907} |
| `websockifyPssKb` | {'int': 907} |
| `windowRouterPssKb` | {'int': 907} |
| `x11vncPssKb` | {'int': 907} |
| `xfcePanelPssKb` | {'int': 907} |
| `xfwm4PssKb` | {'int': 907} |
| `xvfbPssKb` | {'int': 907} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 181} |
| `kind` | {'str': 181} |
| `source` | {'str': 181} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=907 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
