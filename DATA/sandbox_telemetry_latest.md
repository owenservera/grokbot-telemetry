# sandbox_telemetry_parse — 2026-12-31 23:52:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5369345 lines=7660
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3464 |
| `process_role_sample` | 3464 |
| `store_fuse_start` | 720 |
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
| `chromeBrowserPssKb` | {'int': 3464} |
| `chromeGpuPssKb` | {'int': 3464} |
| `chromeOtherPssKb` | {'int': 3464} |
| `chromeProcesses` | {'int': 3464} |
| `chromeProfiles` | {'int': 3464} |
| `chromeRendererMaxPssKb` | {'int': 3464} |
| `chromeRendererPssKb` | {'int': 3464} |
| `chromeRenderers` | {'int': 3464} |
| `chromeTabs` | {'int': 3464} |
| `chromeTabsProbedProfiles` | {'int': 3464} |
| `chromeUtilityPssKb` | {'int': 3464} |
| `desktopPssKb` | {'int': 3464} |
| `hostPssKb` | {'int': 3464} |
| `initMode` | {'str': 3464} |
| `kind` | {'str': 3464} |
| `memAvailableKb` | {'int': 3464} |
| `memTotalKb` | {'int': 3464} |
| `memoryTuning` | {'bool': 3464} |
| `otherPssKb` | {'int': 3464} |
| `processes` | {'int': 3464} |
| `pssFallbackProcesses` | {'int': 3464} |
| `pssShmemKb` | {'int': 3464} |
| `shmemKb` | {'int': 3464} |
| `systemdProcesses` | {'int': 3464} |
| `systemdPssKb` | {'int': 3464} |
| `tmpfsDevShmKb` | {'int': 3464} |
| `tmpfsOtherKb` | {'int': 3464} |
| `tmpfsRunKb` | {'int': 3464} |
| `tmpfsRunUserKb` | {'int': 3464} |
| `tmpfsTailnetKb` | {'int': 3464} |
| `tmpfsTotalUsedKb` | {'int': 3464} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3464} |
| `boundedLogPssKb` | {'int': 3464} |
| `boxNodeOtherPssKb` | {'int': 3464} |
| `boxSystemPssKb` | {'int': 3464} |
| `cookiePersistPssKb` | {'int': 3464} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3464} |
| `desktopOtherPssKb` | {'int': 3464} |
| `egressTunnelPssKb` | {'int': 3464} |
| `execDaemonPrimaryPssKb` | {'int': 3464} |
| `execDaemonWindowProcesses` | {'int': 3464} |
| `execDaemonWindowPssKb` | {'int': 3464} |
| `exitWatchPssKb` | {'int': 3464} |
| `kind` | {'str': 3464} |
| `memoryTuning` | {'bool': 3464} |
| `memoryWatchPssKb` | {'int': 3464} |
| `picomPssKb` | {'int': 3464} |
| `playwrightServerPssKb` | {'int': 3464} |
| `playwrightWorkerPssKb` | {'int': 3464} |
| `sandHostPssKb` | {'int': 3464} |
| `sessionSyncPssKb` | {'int': 3464} |
| `storeFusePssKb` | {'int': 3464} |
| `supervisorPssKb` | {'int': 3464} |
| `systemdJournaldPssKb` | {'int': 3464} |
| `systemdOtherPssKb` | {'int': 3464} |
| `trustAnchorsPssKb` | {'int': 3464} |
| `uaGovernorPssKb` | {'int': 3464} |
| `unrecognizedNodeProcesses` | {'int': 3464} |
| `unrecognizedNodePssKb` | {'int': 3464} |
| `unrecognizedOtherPssKb` | {'int': 3464} |
| `webBotAuthPssKb` | {'int': 3464} |
| `websockifyPssKb` | {'int': 3464} |
| `windowRouterPssKb` | {'int': 3464} |
| `x11vncPssKb` | {'int': 3464} |
| `xfcePanelPssKb` | {'int': 3464} |
| `xfwm4PssKb` | {'int': 3464} |
| `xvfbPssKb` | {'int': 3464} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 720} |
| `kind` | {'str': 720} |
| `source` | {'str': 720} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3464 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
