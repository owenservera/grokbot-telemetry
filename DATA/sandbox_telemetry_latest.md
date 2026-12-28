# sandbox_telemetry_parse — 2026-12-28 22:18:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=532312 lines=767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 343 |
| `process_role_sample` | 343 |
| `store_fuse_start` | 73 |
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
| `chromeBrowserPssKb` | {'int': 343} |
| `chromeGpuPssKb` | {'int': 343} |
| `chromeOtherPssKb` | {'int': 343} |
| `chromeProcesses` | {'int': 343} |
| `chromeProfiles` | {'int': 343} |
| `chromeRendererMaxPssKb` | {'int': 343} |
| `chromeRendererPssKb` | {'int': 343} |
| `chromeRenderers` | {'int': 343} |
| `chromeTabs` | {'int': 343} |
| `chromeTabsProbedProfiles` | {'int': 343} |
| `chromeUtilityPssKb` | {'int': 343} |
| `desktopPssKb` | {'int': 343} |
| `hostPssKb` | {'int': 343} |
| `initMode` | {'str': 343} |
| `kind` | {'str': 343} |
| `memAvailableKb` | {'int': 343} |
| `memTotalKb` | {'int': 343} |
| `memoryTuning` | {'bool': 343} |
| `otherPssKb` | {'int': 343} |
| `processes` | {'int': 343} |
| `pssFallbackProcesses` | {'int': 343} |
| `pssShmemKb` | {'int': 343} |
| `shmemKb` | {'int': 343} |
| `systemdProcesses` | {'int': 343} |
| `systemdPssKb` | {'int': 343} |
| `tmpfsDevShmKb` | {'int': 343} |
| `tmpfsOtherKb` | {'int': 343} |
| `tmpfsRunKb` | {'int': 343} |
| `tmpfsRunUserKb` | {'int': 343} |
| `tmpfsTailnetKb` | {'int': 343} |
| `tmpfsTotalUsedKb` | {'int': 343} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 343} |
| `boundedLogPssKb` | {'int': 343} |
| `boxNodeOtherPssKb` | {'int': 343} |
| `boxSystemPssKb` | {'int': 343} |
| `cookiePersistPssKb` | {'int': 343} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 343} |
| `desktopOtherPssKb` | {'int': 343} |
| `egressTunnelPssKb` | {'int': 343} |
| `execDaemonPrimaryPssKb` | {'int': 343} |
| `execDaemonWindowProcesses` | {'int': 343} |
| `execDaemonWindowPssKb` | {'int': 343} |
| `exitWatchPssKb` | {'int': 343} |
| `kind` | {'str': 343} |
| `memoryTuning` | {'bool': 343} |
| `memoryWatchPssKb` | {'int': 343} |
| `picomPssKb` | {'int': 343} |
| `playwrightServerPssKb` | {'int': 343} |
| `playwrightWorkerPssKb` | {'int': 343} |
| `sandHostPssKb` | {'int': 343} |
| `sessionSyncPssKb` | {'int': 343} |
| `storeFusePssKb` | {'int': 343} |
| `supervisorPssKb` | {'int': 343} |
| `systemdJournaldPssKb` | {'int': 343} |
| `systemdOtherPssKb` | {'int': 343} |
| `trustAnchorsPssKb` | {'int': 343} |
| `uaGovernorPssKb` | {'int': 343} |
| `unrecognizedNodeProcesses` | {'int': 343} |
| `unrecognizedNodePssKb` | {'int': 343} |
| `unrecognizedOtherPssKb` | {'int': 343} |
| `webBotAuthPssKb` | {'int': 343} |
| `websockifyPssKb` | {'int': 343} |
| `windowRouterPssKb` | {'int': 343} |
| `x11vncPssKb` | {'int': 343} |
| `xfcePanelPssKb` | {'int': 343} |
| `xfwm4PssKb` | {'int': 343} |
| `xvfbPssKb` | {'int': 343} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 73} |
| `kind` | {'str': 73} |
| `source` | {'str': 73} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=343 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
