# sandbox_telemetry_parse — 2026-12-31 08:58:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4411797 lines=6279
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2847 |
| `process_role_sample` | 2847 |
| `store_fuse_start` | 573 |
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
| `chromeBrowserPssKb` | {'int': 2847} |
| `chromeGpuPssKb` | {'int': 2847} |
| `chromeOtherPssKb` | {'int': 2847} |
| `chromeProcesses` | {'int': 2847} |
| `chromeProfiles` | {'int': 2847} |
| `chromeRendererMaxPssKb` | {'int': 2847} |
| `chromeRendererPssKb` | {'int': 2847} |
| `chromeRenderers` | {'int': 2847} |
| `chromeTabs` | {'int': 2847} |
| `chromeTabsProbedProfiles` | {'int': 2847} |
| `chromeUtilityPssKb` | {'int': 2847} |
| `desktopPssKb` | {'int': 2847} |
| `hostPssKb` | {'int': 2847} |
| `initMode` | {'str': 2847} |
| `kind` | {'str': 2847} |
| `memAvailableKb` | {'int': 2847} |
| `memTotalKb` | {'int': 2847} |
| `memoryTuning` | {'bool': 2847} |
| `otherPssKb` | {'int': 2847} |
| `processes` | {'int': 2847} |
| `pssFallbackProcesses` | {'int': 2847} |
| `pssShmemKb` | {'int': 2847} |
| `shmemKb` | {'int': 2847} |
| `systemdProcesses` | {'int': 2847} |
| `systemdPssKb` | {'int': 2847} |
| `tmpfsDevShmKb` | {'int': 2847} |
| `tmpfsOtherKb` | {'int': 2847} |
| `tmpfsRunKb` | {'int': 2847} |
| `tmpfsRunUserKb` | {'int': 2847} |
| `tmpfsTailnetKb` | {'int': 2847} |
| `tmpfsTotalUsedKb` | {'int': 2847} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2847} |
| `boundedLogPssKb` | {'int': 2847} |
| `boxNodeOtherPssKb` | {'int': 2847} |
| `boxSystemPssKb` | {'int': 2847} |
| `cookiePersistPssKb` | {'int': 2847} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2847} |
| `desktopOtherPssKb` | {'int': 2847} |
| `egressTunnelPssKb` | {'int': 2847} |
| `execDaemonPrimaryPssKb` | {'int': 2847} |
| `execDaemonWindowProcesses` | {'int': 2847} |
| `execDaemonWindowPssKb` | {'int': 2847} |
| `exitWatchPssKb` | {'int': 2847} |
| `kind` | {'str': 2847} |
| `memoryTuning` | {'bool': 2847} |
| `memoryWatchPssKb` | {'int': 2847} |
| `picomPssKb` | {'int': 2847} |
| `playwrightServerPssKb` | {'int': 2847} |
| `playwrightWorkerPssKb` | {'int': 2847} |
| `sandHostPssKb` | {'int': 2847} |
| `sessionSyncPssKb` | {'int': 2847} |
| `storeFusePssKb` | {'int': 2847} |
| `supervisorPssKb` | {'int': 2847} |
| `systemdJournaldPssKb` | {'int': 2847} |
| `systemdOtherPssKb` | {'int': 2847} |
| `trustAnchorsPssKb` | {'int': 2847} |
| `uaGovernorPssKb` | {'int': 2847} |
| `unrecognizedNodeProcesses` | {'int': 2847} |
| `unrecognizedNodePssKb` | {'int': 2847} |
| `unrecognizedOtherPssKb` | {'int': 2847} |
| `webBotAuthPssKb` | {'int': 2847} |
| `websockifyPssKb` | {'int': 2847} |
| `windowRouterPssKb` | {'int': 2847} |
| `x11vncPssKb` | {'int': 2847} |
| `xfcePanelPssKb` | {'int': 2847} |
| `xfwm4PssKb` | {'int': 2847} |
| `xvfbPssKb` | {'int': 2847} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 573} |
| `kind` | {'str': 573} |
| `source` | {'str': 573} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2847 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
