# sandbox_telemetry_parse — 2026-12-31 11:00:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4557284 lines=6484
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2941 |
| `process_role_sample` | 2941 |
| `store_fuse_start` | 590 |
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
| `chromeBrowserPssKb` | {'int': 2941} |
| `chromeGpuPssKb` | {'int': 2941} |
| `chromeOtherPssKb` | {'int': 2941} |
| `chromeProcesses` | {'int': 2941} |
| `chromeProfiles` | {'int': 2941} |
| `chromeRendererMaxPssKb` | {'int': 2941} |
| `chromeRendererPssKb` | {'int': 2941} |
| `chromeRenderers` | {'int': 2941} |
| `chromeTabs` | {'int': 2941} |
| `chromeTabsProbedProfiles` | {'int': 2941} |
| `chromeUtilityPssKb` | {'int': 2941} |
| `desktopPssKb` | {'int': 2941} |
| `hostPssKb` | {'int': 2941} |
| `initMode` | {'str': 2941} |
| `kind` | {'str': 2941} |
| `memAvailableKb` | {'int': 2941} |
| `memTotalKb` | {'int': 2941} |
| `memoryTuning` | {'bool': 2941} |
| `otherPssKb` | {'int': 2941} |
| `processes` | {'int': 2941} |
| `pssFallbackProcesses` | {'int': 2941} |
| `pssShmemKb` | {'int': 2941} |
| `shmemKb` | {'int': 2941} |
| `systemdProcesses` | {'int': 2941} |
| `systemdPssKb` | {'int': 2941} |
| `tmpfsDevShmKb` | {'int': 2941} |
| `tmpfsOtherKb` | {'int': 2941} |
| `tmpfsRunKb` | {'int': 2941} |
| `tmpfsRunUserKb` | {'int': 2941} |
| `tmpfsTailnetKb` | {'int': 2941} |
| `tmpfsTotalUsedKb` | {'int': 2941} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2941} |
| `boundedLogPssKb` | {'int': 2941} |
| `boxNodeOtherPssKb` | {'int': 2941} |
| `boxSystemPssKb` | {'int': 2941} |
| `cookiePersistPssKb` | {'int': 2941} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2941} |
| `desktopOtherPssKb` | {'int': 2941} |
| `egressTunnelPssKb` | {'int': 2941} |
| `execDaemonPrimaryPssKb` | {'int': 2941} |
| `execDaemonWindowProcesses` | {'int': 2941} |
| `execDaemonWindowPssKb` | {'int': 2941} |
| `exitWatchPssKb` | {'int': 2941} |
| `kind` | {'str': 2941} |
| `memoryTuning` | {'bool': 2941} |
| `memoryWatchPssKb` | {'int': 2941} |
| `picomPssKb` | {'int': 2941} |
| `playwrightServerPssKb` | {'int': 2941} |
| `playwrightWorkerPssKb` | {'int': 2941} |
| `sandHostPssKb` | {'int': 2941} |
| `sessionSyncPssKb` | {'int': 2941} |
| `storeFusePssKb` | {'int': 2941} |
| `supervisorPssKb` | {'int': 2941} |
| `systemdJournaldPssKb` | {'int': 2941} |
| `systemdOtherPssKb` | {'int': 2941} |
| `trustAnchorsPssKb` | {'int': 2941} |
| `uaGovernorPssKb` | {'int': 2941} |
| `unrecognizedNodeProcesses` | {'int': 2941} |
| `unrecognizedNodePssKb` | {'int': 2941} |
| `unrecognizedOtherPssKb` | {'int': 2941} |
| `webBotAuthPssKb` | {'int': 2941} |
| `websockifyPssKb` | {'int': 2941} |
| `windowRouterPssKb` | {'int': 2941} |
| `x11vncPssKb` | {'int': 2941} |
| `xfcePanelPssKb` | {'int': 2941} |
| `xfwm4PssKb` | {'int': 2941} |
| `xvfbPssKb` | {'int': 2941} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 590} |
| `kind` | {'str': 590} |
| `source` | {'str': 590} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2941 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
