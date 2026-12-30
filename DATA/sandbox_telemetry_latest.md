# sandbox_telemetry_parse — 2026-12-30 06:46:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2721499 lines=3860
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1757 |
| `process_role_sample` | 1757 |
| `store_fuse_start` | 338 |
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
| `chromeBrowserPssKb` | {'int': 1757} |
| `chromeGpuPssKb` | {'int': 1757} |
| `chromeOtherPssKb` | {'int': 1757} |
| `chromeProcesses` | {'int': 1757} |
| `chromeProfiles` | {'int': 1757} |
| `chromeRendererMaxPssKb` | {'int': 1757} |
| `chromeRendererPssKb` | {'int': 1757} |
| `chromeRenderers` | {'int': 1757} |
| `chromeTabs` | {'int': 1757} |
| `chromeTabsProbedProfiles` | {'int': 1757} |
| `chromeUtilityPssKb` | {'int': 1757} |
| `desktopPssKb` | {'int': 1757} |
| `hostPssKb` | {'int': 1757} |
| `initMode` | {'str': 1757} |
| `kind` | {'str': 1757} |
| `memAvailableKb` | {'int': 1757} |
| `memTotalKb` | {'int': 1757} |
| `memoryTuning` | {'bool': 1757} |
| `otherPssKb` | {'int': 1757} |
| `processes` | {'int': 1757} |
| `pssFallbackProcesses` | {'int': 1757} |
| `pssShmemKb` | {'int': 1757} |
| `shmemKb` | {'int': 1757} |
| `systemdProcesses` | {'int': 1757} |
| `systemdPssKb` | {'int': 1757} |
| `tmpfsDevShmKb` | {'int': 1757} |
| `tmpfsOtherKb` | {'int': 1757} |
| `tmpfsRunKb` | {'int': 1757} |
| `tmpfsRunUserKb` | {'int': 1757} |
| `tmpfsTailnetKb` | {'int': 1757} |
| `tmpfsTotalUsedKb` | {'int': 1757} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1757} |
| `boundedLogPssKb` | {'int': 1757} |
| `boxNodeOtherPssKb` | {'int': 1757} |
| `boxSystemPssKb` | {'int': 1757} |
| `cookiePersistPssKb` | {'int': 1757} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1757} |
| `desktopOtherPssKb` | {'int': 1757} |
| `egressTunnelPssKb` | {'int': 1757} |
| `execDaemonPrimaryPssKb` | {'int': 1757} |
| `execDaemonWindowProcesses` | {'int': 1757} |
| `execDaemonWindowPssKb` | {'int': 1757} |
| `exitWatchPssKb` | {'int': 1757} |
| `kind` | {'str': 1757} |
| `memoryTuning` | {'bool': 1757} |
| `memoryWatchPssKb` | {'int': 1757} |
| `picomPssKb` | {'int': 1757} |
| `playwrightServerPssKb` | {'int': 1757} |
| `playwrightWorkerPssKb` | {'int': 1757} |
| `sandHostPssKb` | {'int': 1757} |
| `sessionSyncPssKb` | {'int': 1757} |
| `storeFusePssKb` | {'int': 1757} |
| `supervisorPssKb` | {'int': 1757} |
| `systemdJournaldPssKb` | {'int': 1757} |
| `systemdOtherPssKb` | {'int': 1757} |
| `trustAnchorsPssKb` | {'int': 1757} |
| `uaGovernorPssKb` | {'int': 1757} |
| `unrecognizedNodeProcesses` | {'int': 1757} |
| `unrecognizedNodePssKb` | {'int': 1757} |
| `unrecognizedOtherPssKb` | {'int': 1757} |
| `webBotAuthPssKb` | {'int': 1757} |
| `websockifyPssKb` | {'int': 1757} |
| `windowRouterPssKb` | {'int': 1757} |
| `x11vncPssKb` | {'int': 1757} |
| `xfcePanelPssKb` | {'int': 1757} |
| `xfwm4PssKb` | {'int': 1757} |
| `xvfbPssKb` | {'int': 1757} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 338} |
| `kind` | {'str': 338} |
| `source` | {'str': 338} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1757 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
