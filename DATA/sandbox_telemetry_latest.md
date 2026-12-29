# sandbox_telemetry_parse — 2026-12-29 06:08:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1065522 lines=1525
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 687 |
| `process_role_sample` | 687 |
| `store_fuse_start` | 143 |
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
| `chromeBrowserPssKb` | {'int': 687} |
| `chromeGpuPssKb` | {'int': 687} |
| `chromeOtherPssKb` | {'int': 687} |
| `chromeProcesses` | {'int': 687} |
| `chromeProfiles` | {'int': 687} |
| `chromeRendererMaxPssKb` | {'int': 687} |
| `chromeRendererPssKb` | {'int': 687} |
| `chromeRenderers` | {'int': 687} |
| `chromeTabs` | {'int': 687} |
| `chromeTabsProbedProfiles` | {'int': 687} |
| `chromeUtilityPssKb` | {'int': 687} |
| `desktopPssKb` | {'int': 687} |
| `hostPssKb` | {'int': 687} |
| `initMode` | {'str': 687} |
| `kind` | {'str': 687} |
| `memAvailableKb` | {'int': 687} |
| `memTotalKb` | {'int': 687} |
| `memoryTuning` | {'bool': 687} |
| `otherPssKb` | {'int': 687} |
| `processes` | {'int': 687} |
| `pssFallbackProcesses` | {'int': 687} |
| `pssShmemKb` | {'int': 687} |
| `shmemKb` | {'int': 687} |
| `systemdProcesses` | {'int': 687} |
| `systemdPssKb` | {'int': 687} |
| `tmpfsDevShmKb` | {'int': 687} |
| `tmpfsOtherKb` | {'int': 687} |
| `tmpfsRunKb` | {'int': 687} |
| `tmpfsRunUserKb` | {'int': 687} |
| `tmpfsTailnetKb` | {'int': 687} |
| `tmpfsTotalUsedKb` | {'int': 687} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 687} |
| `boundedLogPssKb` | {'int': 687} |
| `boxNodeOtherPssKb` | {'int': 687} |
| `boxSystemPssKb` | {'int': 687} |
| `cookiePersistPssKb` | {'int': 687} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 687} |
| `desktopOtherPssKb` | {'int': 687} |
| `egressTunnelPssKb` | {'int': 687} |
| `execDaemonPrimaryPssKb` | {'int': 687} |
| `execDaemonWindowProcesses` | {'int': 687} |
| `execDaemonWindowPssKb` | {'int': 687} |
| `exitWatchPssKb` | {'int': 687} |
| `kind` | {'str': 687} |
| `memoryTuning` | {'bool': 687} |
| `memoryWatchPssKb` | {'int': 687} |
| `picomPssKb` | {'int': 687} |
| `playwrightServerPssKb` | {'int': 687} |
| `playwrightWorkerPssKb` | {'int': 687} |
| `sandHostPssKb` | {'int': 687} |
| `sessionSyncPssKb` | {'int': 687} |
| `storeFusePssKb` | {'int': 687} |
| `supervisorPssKb` | {'int': 687} |
| `systemdJournaldPssKb` | {'int': 687} |
| `systemdOtherPssKb` | {'int': 687} |
| `trustAnchorsPssKb` | {'int': 687} |
| `uaGovernorPssKb` | {'int': 687} |
| `unrecognizedNodeProcesses` | {'int': 687} |
| `unrecognizedNodePssKb` | {'int': 687} |
| `unrecognizedOtherPssKb` | {'int': 687} |
| `webBotAuthPssKb` | {'int': 687} |
| `websockifyPssKb` | {'int': 687} |
| `windowRouterPssKb` | {'int': 687} |
| `x11vncPssKb` | {'int': 687} |
| `xfcePanelPssKb` | {'int': 687} |
| `xfwm4PssKb` | {'int': 687} |
| `xvfbPssKb` | {'int': 687} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 143} |
| `kind` | {'str': 143} |
| `source` | {'str': 143} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=687 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
