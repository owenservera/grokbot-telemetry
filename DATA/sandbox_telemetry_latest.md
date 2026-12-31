# sandbox_telemetry_parse — 2026-12-31 20:57:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5178726 lines=7388
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3341 |
| `process_role_sample` | 3341 |
| `store_fuse_start` | 694 |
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
| `chromeBrowserPssKb` | {'int': 3341} |
| `chromeGpuPssKb` | {'int': 3341} |
| `chromeOtherPssKb` | {'int': 3341} |
| `chromeProcesses` | {'int': 3341} |
| `chromeProfiles` | {'int': 3341} |
| `chromeRendererMaxPssKb` | {'int': 3341} |
| `chromeRendererPssKb` | {'int': 3341} |
| `chromeRenderers` | {'int': 3341} |
| `chromeTabs` | {'int': 3341} |
| `chromeTabsProbedProfiles` | {'int': 3341} |
| `chromeUtilityPssKb` | {'int': 3341} |
| `desktopPssKb` | {'int': 3341} |
| `hostPssKb` | {'int': 3341} |
| `initMode` | {'str': 3341} |
| `kind` | {'str': 3341} |
| `memAvailableKb` | {'int': 3341} |
| `memTotalKb` | {'int': 3341} |
| `memoryTuning` | {'bool': 3341} |
| `otherPssKb` | {'int': 3341} |
| `processes` | {'int': 3341} |
| `pssFallbackProcesses` | {'int': 3341} |
| `pssShmemKb` | {'int': 3341} |
| `shmemKb` | {'int': 3341} |
| `systemdProcesses` | {'int': 3341} |
| `systemdPssKb` | {'int': 3341} |
| `tmpfsDevShmKb` | {'int': 3341} |
| `tmpfsOtherKb` | {'int': 3341} |
| `tmpfsRunKb` | {'int': 3341} |
| `tmpfsRunUserKb` | {'int': 3341} |
| `tmpfsTailnetKb` | {'int': 3341} |
| `tmpfsTotalUsedKb` | {'int': 3341} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3341} |
| `boundedLogPssKb` | {'int': 3341} |
| `boxNodeOtherPssKb` | {'int': 3341} |
| `boxSystemPssKb` | {'int': 3341} |
| `cookiePersistPssKb` | {'int': 3341} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3341} |
| `desktopOtherPssKb` | {'int': 3341} |
| `egressTunnelPssKb` | {'int': 3341} |
| `execDaemonPrimaryPssKb` | {'int': 3341} |
| `execDaemonWindowProcesses` | {'int': 3341} |
| `execDaemonWindowPssKb` | {'int': 3341} |
| `exitWatchPssKb` | {'int': 3341} |
| `kind` | {'str': 3341} |
| `memoryTuning` | {'bool': 3341} |
| `memoryWatchPssKb` | {'int': 3341} |
| `picomPssKb` | {'int': 3341} |
| `playwrightServerPssKb` | {'int': 3341} |
| `playwrightWorkerPssKb` | {'int': 3341} |
| `sandHostPssKb` | {'int': 3341} |
| `sessionSyncPssKb` | {'int': 3341} |
| `storeFusePssKb` | {'int': 3341} |
| `supervisorPssKb` | {'int': 3341} |
| `systemdJournaldPssKb` | {'int': 3341} |
| `systemdOtherPssKb` | {'int': 3341} |
| `trustAnchorsPssKb` | {'int': 3341} |
| `uaGovernorPssKb` | {'int': 3341} |
| `unrecognizedNodeProcesses` | {'int': 3341} |
| `unrecognizedNodePssKb` | {'int': 3341} |
| `unrecognizedOtherPssKb` | {'int': 3341} |
| `webBotAuthPssKb` | {'int': 3341} |
| `websockifyPssKb` | {'int': 3341} |
| `windowRouterPssKb` | {'int': 3341} |
| `x11vncPssKb` | {'int': 3341} |
| `xfcePanelPssKb` | {'int': 3341} |
| `xfwm4PssKb` | {'int': 3341} |
| `xvfbPssKb` | {'int': 3341} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 694} |
| `kind` | {'str': 694} |
| `source` | {'str': 694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3341 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
