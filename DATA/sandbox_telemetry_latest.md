# sandbox_telemetry_parse — 2026-12-31 08:59:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4413330 lines=6281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2848 |
| `process_role_sample` | 2848 |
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
| `chromeBrowserPssKb` | {'int': 2848} |
| `chromeGpuPssKb` | {'int': 2848} |
| `chromeOtherPssKb` | {'int': 2848} |
| `chromeProcesses` | {'int': 2848} |
| `chromeProfiles` | {'int': 2848} |
| `chromeRendererMaxPssKb` | {'int': 2848} |
| `chromeRendererPssKb` | {'int': 2848} |
| `chromeRenderers` | {'int': 2848} |
| `chromeTabs` | {'int': 2848} |
| `chromeTabsProbedProfiles` | {'int': 2848} |
| `chromeUtilityPssKb` | {'int': 2848} |
| `desktopPssKb` | {'int': 2848} |
| `hostPssKb` | {'int': 2848} |
| `initMode` | {'str': 2848} |
| `kind` | {'str': 2848} |
| `memAvailableKb` | {'int': 2848} |
| `memTotalKb` | {'int': 2848} |
| `memoryTuning` | {'bool': 2848} |
| `otherPssKb` | {'int': 2848} |
| `processes` | {'int': 2848} |
| `pssFallbackProcesses` | {'int': 2848} |
| `pssShmemKb` | {'int': 2848} |
| `shmemKb` | {'int': 2848} |
| `systemdProcesses` | {'int': 2848} |
| `systemdPssKb` | {'int': 2848} |
| `tmpfsDevShmKb` | {'int': 2848} |
| `tmpfsOtherKb` | {'int': 2848} |
| `tmpfsRunKb` | {'int': 2848} |
| `tmpfsRunUserKb` | {'int': 2848} |
| `tmpfsTailnetKb` | {'int': 2848} |
| `tmpfsTotalUsedKb` | {'int': 2848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2848} |
| `boundedLogPssKb` | {'int': 2848} |
| `boxNodeOtherPssKb` | {'int': 2848} |
| `boxSystemPssKb` | {'int': 2848} |
| `cookiePersistPssKb` | {'int': 2848} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2848} |
| `desktopOtherPssKb` | {'int': 2848} |
| `egressTunnelPssKb` | {'int': 2848} |
| `execDaemonPrimaryPssKb` | {'int': 2848} |
| `execDaemonWindowProcesses` | {'int': 2848} |
| `execDaemonWindowPssKb` | {'int': 2848} |
| `exitWatchPssKb` | {'int': 2848} |
| `kind` | {'str': 2848} |
| `memoryTuning` | {'bool': 2848} |
| `memoryWatchPssKb` | {'int': 2848} |
| `picomPssKb` | {'int': 2848} |
| `playwrightServerPssKb` | {'int': 2848} |
| `playwrightWorkerPssKb` | {'int': 2848} |
| `sandHostPssKb` | {'int': 2848} |
| `sessionSyncPssKb` | {'int': 2848} |
| `storeFusePssKb` | {'int': 2848} |
| `supervisorPssKb` | {'int': 2848} |
| `systemdJournaldPssKb` | {'int': 2848} |
| `systemdOtherPssKb` | {'int': 2848} |
| `trustAnchorsPssKb` | {'int': 2848} |
| `uaGovernorPssKb` | {'int': 2848} |
| `unrecognizedNodeProcesses` | {'int': 2848} |
| `unrecognizedNodePssKb` | {'int': 2848} |
| `unrecognizedOtherPssKb` | {'int': 2848} |
| `webBotAuthPssKb` | {'int': 2848} |
| `websockifyPssKb` | {'int': 2848} |
| `windowRouterPssKb` | {'int': 2848} |
| `x11vncPssKb` | {'int': 2848} |
| `xfcePanelPssKb` | {'int': 2848} |
| `xfwm4PssKb` | {'int': 2848} |
| `xvfbPssKb` | {'int': 2848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 573} |
| `kind` | {'str': 573} |
| `source` | {'str': 573} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
