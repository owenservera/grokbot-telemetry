# sandbox_telemetry_parse — 2026-12-31 12:43:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4672093 lines=6649
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3015 |
| `process_role_sample` | 3015 |
| `store_fuse_start` | 607 |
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
| `chromeBrowserPssKb` | {'int': 3015} |
| `chromeGpuPssKb` | {'int': 3015} |
| `chromeOtherPssKb` | {'int': 3015} |
| `chromeProcesses` | {'int': 3015} |
| `chromeProfiles` | {'int': 3015} |
| `chromeRendererMaxPssKb` | {'int': 3015} |
| `chromeRendererPssKb` | {'int': 3015} |
| `chromeRenderers` | {'int': 3015} |
| `chromeTabs` | {'int': 3015} |
| `chromeTabsProbedProfiles` | {'int': 3015} |
| `chromeUtilityPssKb` | {'int': 3015} |
| `desktopPssKb` | {'int': 3015} |
| `hostPssKb` | {'int': 3015} |
| `initMode` | {'str': 3015} |
| `kind` | {'str': 3015} |
| `memAvailableKb` | {'int': 3015} |
| `memTotalKb` | {'int': 3015} |
| `memoryTuning` | {'bool': 3015} |
| `otherPssKb` | {'int': 3015} |
| `processes` | {'int': 3015} |
| `pssFallbackProcesses` | {'int': 3015} |
| `pssShmemKb` | {'int': 3015} |
| `shmemKb` | {'int': 3015} |
| `systemdProcesses` | {'int': 3015} |
| `systemdPssKb` | {'int': 3015} |
| `tmpfsDevShmKb` | {'int': 3015} |
| `tmpfsOtherKb` | {'int': 3015} |
| `tmpfsRunKb` | {'int': 3015} |
| `tmpfsRunUserKb` | {'int': 3015} |
| `tmpfsTailnetKb` | {'int': 3015} |
| `tmpfsTotalUsedKb` | {'int': 3015} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3015} |
| `boundedLogPssKb` | {'int': 3015} |
| `boxNodeOtherPssKb` | {'int': 3015} |
| `boxSystemPssKb` | {'int': 3015} |
| `cookiePersistPssKb` | {'int': 3015} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3015} |
| `desktopOtherPssKb` | {'int': 3015} |
| `egressTunnelPssKb` | {'int': 3015} |
| `execDaemonPrimaryPssKb` | {'int': 3015} |
| `execDaemonWindowProcesses` | {'int': 3015} |
| `execDaemonWindowPssKb` | {'int': 3015} |
| `exitWatchPssKb` | {'int': 3015} |
| `kind` | {'str': 3015} |
| `memoryTuning` | {'bool': 3015} |
| `memoryWatchPssKb` | {'int': 3015} |
| `picomPssKb` | {'int': 3015} |
| `playwrightServerPssKb` | {'int': 3015} |
| `playwrightWorkerPssKb` | {'int': 3015} |
| `sandHostPssKb` | {'int': 3015} |
| `sessionSyncPssKb` | {'int': 3015} |
| `storeFusePssKb` | {'int': 3015} |
| `supervisorPssKb` | {'int': 3015} |
| `systemdJournaldPssKb` | {'int': 3015} |
| `systemdOtherPssKb` | {'int': 3015} |
| `trustAnchorsPssKb` | {'int': 3015} |
| `uaGovernorPssKb` | {'int': 3015} |
| `unrecognizedNodeProcesses` | {'int': 3015} |
| `unrecognizedNodePssKb` | {'int': 3015} |
| `unrecognizedOtherPssKb` | {'int': 3015} |
| `webBotAuthPssKb` | {'int': 3015} |
| `websockifyPssKb` | {'int': 3015} |
| `windowRouterPssKb` | {'int': 3015} |
| `x11vncPssKb` | {'int': 3015} |
| `xfcePanelPssKb` | {'int': 3015} |
| `xfwm4PssKb` | {'int': 3015} |
| `xvfbPssKb` | {'int': 3015} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 607} |
| `kind` | {'str': 607} |
| `source` | {'str': 607} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3015 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
