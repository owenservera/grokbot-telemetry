# sandbox_telemetry_parse — 2026-12-31 08:16:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4372893 lines=6222
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2822 |
| `process_role_sample` | 2822 |
| `store_fuse_start` | 566 |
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
| `chromeBrowserPssKb` | {'int': 2822} |
| `chromeGpuPssKb` | {'int': 2822} |
| `chromeOtherPssKb` | {'int': 2822} |
| `chromeProcesses` | {'int': 2822} |
| `chromeProfiles` | {'int': 2822} |
| `chromeRendererMaxPssKb` | {'int': 2822} |
| `chromeRendererPssKb` | {'int': 2822} |
| `chromeRenderers` | {'int': 2822} |
| `chromeTabs` | {'int': 2822} |
| `chromeTabsProbedProfiles` | {'int': 2822} |
| `chromeUtilityPssKb` | {'int': 2822} |
| `desktopPssKb` | {'int': 2822} |
| `hostPssKb` | {'int': 2822} |
| `initMode` | {'str': 2822} |
| `kind` | {'str': 2822} |
| `memAvailableKb` | {'int': 2822} |
| `memTotalKb` | {'int': 2822} |
| `memoryTuning` | {'bool': 2822} |
| `otherPssKb` | {'int': 2822} |
| `processes` | {'int': 2822} |
| `pssFallbackProcesses` | {'int': 2822} |
| `pssShmemKb` | {'int': 2822} |
| `shmemKb` | {'int': 2822} |
| `systemdProcesses` | {'int': 2822} |
| `systemdPssKb` | {'int': 2822} |
| `tmpfsDevShmKb` | {'int': 2822} |
| `tmpfsOtherKb` | {'int': 2822} |
| `tmpfsRunKb` | {'int': 2822} |
| `tmpfsRunUserKb` | {'int': 2822} |
| `tmpfsTailnetKb` | {'int': 2822} |
| `tmpfsTotalUsedKb` | {'int': 2822} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2822} |
| `boundedLogPssKb` | {'int': 2822} |
| `boxNodeOtherPssKb` | {'int': 2822} |
| `boxSystemPssKb` | {'int': 2822} |
| `cookiePersistPssKb` | {'int': 2822} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2822} |
| `desktopOtherPssKb` | {'int': 2822} |
| `egressTunnelPssKb` | {'int': 2822} |
| `execDaemonPrimaryPssKb` | {'int': 2822} |
| `execDaemonWindowProcesses` | {'int': 2822} |
| `execDaemonWindowPssKb` | {'int': 2822} |
| `exitWatchPssKb` | {'int': 2822} |
| `kind` | {'str': 2822} |
| `memoryTuning` | {'bool': 2822} |
| `memoryWatchPssKb` | {'int': 2822} |
| `picomPssKb` | {'int': 2822} |
| `playwrightServerPssKb` | {'int': 2822} |
| `playwrightWorkerPssKb` | {'int': 2822} |
| `sandHostPssKb` | {'int': 2822} |
| `sessionSyncPssKb` | {'int': 2822} |
| `storeFusePssKb` | {'int': 2822} |
| `supervisorPssKb` | {'int': 2822} |
| `systemdJournaldPssKb` | {'int': 2822} |
| `systemdOtherPssKb` | {'int': 2822} |
| `trustAnchorsPssKb` | {'int': 2822} |
| `uaGovernorPssKb` | {'int': 2822} |
| `unrecognizedNodeProcesses` | {'int': 2822} |
| `unrecognizedNodePssKb` | {'int': 2822} |
| `unrecognizedOtherPssKb` | {'int': 2822} |
| `webBotAuthPssKb` | {'int': 2822} |
| `websockifyPssKb` | {'int': 2822} |
| `windowRouterPssKb` | {'int': 2822} |
| `x11vncPssKb` | {'int': 2822} |
| `xfcePanelPssKb` | {'int': 2822} |
| `xfwm4PssKb` | {'int': 2822} |
| `xvfbPssKb` | {'int': 2822} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 566} |
| `kind` | {'str': 566} |
| `source` | {'str': 566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2822 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
