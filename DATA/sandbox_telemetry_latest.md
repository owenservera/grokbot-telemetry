# sandbox_telemetry_parse — 2026-12-29 04:40:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=979961 lines=1399
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 632 |
| `process_role_sample` | 632 |
| `store_fuse_start` | 127 |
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
| `chromeBrowserPssKb` | {'int': 632} |
| `chromeGpuPssKb` | {'int': 632} |
| `chromeOtherPssKb` | {'int': 632} |
| `chromeProcesses` | {'int': 632} |
| `chromeProfiles` | {'int': 632} |
| `chromeRendererMaxPssKb` | {'int': 632} |
| `chromeRendererPssKb` | {'int': 632} |
| `chromeRenderers` | {'int': 632} |
| `chromeTabs` | {'int': 632} |
| `chromeTabsProbedProfiles` | {'int': 632} |
| `chromeUtilityPssKb` | {'int': 632} |
| `desktopPssKb` | {'int': 632} |
| `hostPssKb` | {'int': 632} |
| `initMode` | {'str': 632} |
| `kind` | {'str': 632} |
| `memAvailableKb` | {'int': 632} |
| `memTotalKb` | {'int': 632} |
| `memoryTuning` | {'bool': 632} |
| `otherPssKb` | {'int': 632} |
| `processes` | {'int': 632} |
| `pssFallbackProcesses` | {'int': 632} |
| `pssShmemKb` | {'int': 632} |
| `shmemKb` | {'int': 632} |
| `systemdProcesses` | {'int': 632} |
| `systemdPssKb` | {'int': 632} |
| `tmpfsDevShmKb` | {'int': 632} |
| `tmpfsOtherKb` | {'int': 632} |
| `tmpfsRunKb` | {'int': 632} |
| `tmpfsRunUserKb` | {'int': 632} |
| `tmpfsTailnetKb` | {'int': 632} |
| `tmpfsTotalUsedKb` | {'int': 632} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 632} |
| `boundedLogPssKb` | {'int': 632} |
| `boxNodeOtherPssKb` | {'int': 632} |
| `boxSystemPssKb` | {'int': 632} |
| `cookiePersistPssKb` | {'int': 632} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 632} |
| `desktopOtherPssKb` | {'int': 632} |
| `egressTunnelPssKb` | {'int': 632} |
| `execDaemonPrimaryPssKb` | {'int': 632} |
| `execDaemonWindowProcesses` | {'int': 632} |
| `execDaemonWindowPssKb` | {'int': 632} |
| `exitWatchPssKb` | {'int': 632} |
| `kind` | {'str': 632} |
| `memoryTuning` | {'bool': 632} |
| `memoryWatchPssKb` | {'int': 632} |
| `picomPssKb` | {'int': 632} |
| `playwrightServerPssKb` | {'int': 632} |
| `playwrightWorkerPssKb` | {'int': 632} |
| `sandHostPssKb` | {'int': 632} |
| `sessionSyncPssKb` | {'int': 632} |
| `storeFusePssKb` | {'int': 632} |
| `supervisorPssKb` | {'int': 632} |
| `systemdJournaldPssKb` | {'int': 632} |
| `systemdOtherPssKb` | {'int': 632} |
| `trustAnchorsPssKb` | {'int': 632} |
| `uaGovernorPssKb` | {'int': 632} |
| `unrecognizedNodeProcesses` | {'int': 632} |
| `unrecognizedNodePssKb` | {'int': 632} |
| `unrecognizedOtherPssKb` | {'int': 632} |
| `webBotAuthPssKb` | {'int': 632} |
| `websockifyPssKb` | {'int': 632} |
| `windowRouterPssKb` | {'int': 632} |
| `x11vncPssKb` | {'int': 632} |
| `xfcePanelPssKb` | {'int': 632} |
| `xfwm4PssKb` | {'int': 632} |
| `xvfbPssKb` | {'int': 632} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=632 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
