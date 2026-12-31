# sandbox_telemetry_parse — 2026-12-31 12:28:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4654913 lines=6623
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3004 |
| `process_role_sample` | 3004 |
| `store_fuse_start` | 603 |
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
| `chromeBrowserPssKb` | {'int': 3004} |
| `chromeGpuPssKb` | {'int': 3004} |
| `chromeOtherPssKb` | {'int': 3004} |
| `chromeProcesses` | {'int': 3004} |
| `chromeProfiles` | {'int': 3004} |
| `chromeRendererMaxPssKb` | {'int': 3004} |
| `chromeRendererPssKb` | {'int': 3004} |
| `chromeRenderers` | {'int': 3004} |
| `chromeTabs` | {'int': 3004} |
| `chromeTabsProbedProfiles` | {'int': 3004} |
| `chromeUtilityPssKb` | {'int': 3004} |
| `desktopPssKb` | {'int': 3004} |
| `hostPssKb` | {'int': 3004} |
| `initMode` | {'str': 3004} |
| `kind` | {'str': 3004} |
| `memAvailableKb` | {'int': 3004} |
| `memTotalKb` | {'int': 3004} |
| `memoryTuning` | {'bool': 3004} |
| `otherPssKb` | {'int': 3004} |
| `processes` | {'int': 3004} |
| `pssFallbackProcesses` | {'int': 3004} |
| `pssShmemKb` | {'int': 3004} |
| `shmemKb` | {'int': 3004} |
| `systemdProcesses` | {'int': 3004} |
| `systemdPssKb` | {'int': 3004} |
| `tmpfsDevShmKb` | {'int': 3004} |
| `tmpfsOtherKb` | {'int': 3004} |
| `tmpfsRunKb` | {'int': 3004} |
| `tmpfsRunUserKb` | {'int': 3004} |
| `tmpfsTailnetKb` | {'int': 3004} |
| `tmpfsTotalUsedKb` | {'int': 3004} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3004} |
| `boundedLogPssKb` | {'int': 3004} |
| `boxNodeOtherPssKb` | {'int': 3004} |
| `boxSystemPssKb` | {'int': 3004} |
| `cookiePersistPssKb` | {'int': 3004} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3004} |
| `desktopOtherPssKb` | {'int': 3004} |
| `egressTunnelPssKb` | {'int': 3004} |
| `execDaemonPrimaryPssKb` | {'int': 3004} |
| `execDaemonWindowProcesses` | {'int': 3004} |
| `execDaemonWindowPssKb` | {'int': 3004} |
| `exitWatchPssKb` | {'int': 3004} |
| `kind` | {'str': 3004} |
| `memoryTuning` | {'bool': 3004} |
| `memoryWatchPssKb` | {'int': 3004} |
| `picomPssKb` | {'int': 3004} |
| `playwrightServerPssKb` | {'int': 3004} |
| `playwrightWorkerPssKb` | {'int': 3004} |
| `sandHostPssKb` | {'int': 3004} |
| `sessionSyncPssKb` | {'int': 3004} |
| `storeFusePssKb` | {'int': 3004} |
| `supervisorPssKb` | {'int': 3004} |
| `systemdJournaldPssKb` | {'int': 3004} |
| `systemdOtherPssKb` | {'int': 3004} |
| `trustAnchorsPssKb` | {'int': 3004} |
| `uaGovernorPssKb` | {'int': 3004} |
| `unrecognizedNodeProcesses` | {'int': 3004} |
| `unrecognizedNodePssKb` | {'int': 3004} |
| `unrecognizedOtherPssKb` | {'int': 3004} |
| `webBotAuthPssKb` | {'int': 3004} |
| `websockifyPssKb` | {'int': 3004} |
| `windowRouterPssKb` | {'int': 3004} |
| `x11vncPssKb` | {'int': 3004} |
| `xfcePanelPssKb` | {'int': 3004} |
| `xfwm4PssKb` | {'int': 3004} |
| `xvfbPssKb` | {'int': 3004} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 603} |
| `kind` | {'str': 603} |
| `source` | {'str': 603} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3004 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
