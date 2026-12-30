# sandbox_telemetry_parse — 2026-12-30 13:29:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3164739 lines=4491
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2043 |
| `process_role_sample` | 2043 |
| `store_fuse_start` | 397 |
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
| `chromeBrowserPssKb` | {'int': 2043} |
| `chromeGpuPssKb` | {'int': 2043} |
| `chromeOtherPssKb` | {'int': 2043} |
| `chromeProcesses` | {'int': 2043} |
| `chromeProfiles` | {'int': 2043} |
| `chromeRendererMaxPssKb` | {'int': 2043} |
| `chromeRendererPssKb` | {'int': 2043} |
| `chromeRenderers` | {'int': 2043} |
| `chromeTabs` | {'int': 2043} |
| `chromeTabsProbedProfiles` | {'int': 2043} |
| `chromeUtilityPssKb` | {'int': 2043} |
| `desktopPssKb` | {'int': 2043} |
| `hostPssKb` | {'int': 2043} |
| `initMode` | {'str': 2043} |
| `kind` | {'str': 2043} |
| `memAvailableKb` | {'int': 2043} |
| `memTotalKb` | {'int': 2043} |
| `memoryTuning` | {'bool': 2043} |
| `otherPssKb` | {'int': 2043} |
| `processes` | {'int': 2043} |
| `pssFallbackProcesses` | {'int': 2043} |
| `pssShmemKb` | {'int': 2043} |
| `shmemKb` | {'int': 2043} |
| `systemdProcesses` | {'int': 2043} |
| `systemdPssKb` | {'int': 2043} |
| `tmpfsDevShmKb` | {'int': 2043} |
| `tmpfsOtherKb` | {'int': 2043} |
| `tmpfsRunKb` | {'int': 2043} |
| `tmpfsRunUserKb` | {'int': 2043} |
| `tmpfsTailnetKb` | {'int': 2043} |
| `tmpfsTotalUsedKb` | {'int': 2043} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2043} |
| `boundedLogPssKb` | {'int': 2043} |
| `boxNodeOtherPssKb` | {'int': 2043} |
| `boxSystemPssKb` | {'int': 2043} |
| `cookiePersistPssKb` | {'int': 2043} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2043} |
| `desktopOtherPssKb` | {'int': 2043} |
| `egressTunnelPssKb` | {'int': 2043} |
| `execDaemonPrimaryPssKb` | {'int': 2043} |
| `execDaemonWindowProcesses` | {'int': 2043} |
| `execDaemonWindowPssKb` | {'int': 2043} |
| `exitWatchPssKb` | {'int': 2043} |
| `kind` | {'str': 2043} |
| `memoryTuning` | {'bool': 2043} |
| `memoryWatchPssKb` | {'int': 2043} |
| `picomPssKb` | {'int': 2043} |
| `playwrightServerPssKb` | {'int': 2043} |
| `playwrightWorkerPssKb` | {'int': 2043} |
| `sandHostPssKb` | {'int': 2043} |
| `sessionSyncPssKb` | {'int': 2043} |
| `storeFusePssKb` | {'int': 2043} |
| `supervisorPssKb` | {'int': 2043} |
| `systemdJournaldPssKb` | {'int': 2043} |
| `systemdOtherPssKb` | {'int': 2043} |
| `trustAnchorsPssKb` | {'int': 2043} |
| `uaGovernorPssKb` | {'int': 2043} |
| `unrecognizedNodeProcesses` | {'int': 2043} |
| `unrecognizedNodePssKb` | {'int': 2043} |
| `unrecognizedOtherPssKb` | {'int': 2043} |
| `webBotAuthPssKb` | {'int': 2043} |
| `websockifyPssKb` | {'int': 2043} |
| `windowRouterPssKb` | {'int': 2043} |
| `x11vncPssKb` | {'int': 2043} |
| `xfcePanelPssKb` | {'int': 2043} |
| `xfwm4PssKb` | {'int': 2043} |
| `xvfbPssKb` | {'int': 2043} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 397} |
| `kind` | {'str': 397} |
| `source` | {'str': 397} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2043 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
