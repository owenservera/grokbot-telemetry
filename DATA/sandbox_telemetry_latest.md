# sandbox_telemetry_parse — 2026-12-31 05:08:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4170004 lines=5935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2691 |
| `process_role_sample` | 2691 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2691} |
| `chromeGpuPssKb` | {'int': 2691} |
| `chromeOtherPssKb` | {'int': 2691} |
| `chromeProcesses` | {'int': 2691} |
| `chromeProfiles` | {'int': 2691} |
| `chromeRendererMaxPssKb` | {'int': 2691} |
| `chromeRendererPssKb` | {'int': 2691} |
| `chromeRenderers` | {'int': 2691} |
| `chromeTabs` | {'int': 2691} |
| `chromeTabsProbedProfiles` | {'int': 2691} |
| `chromeUtilityPssKb` | {'int': 2691} |
| `desktopPssKb` | {'int': 2691} |
| `hostPssKb` | {'int': 2691} |
| `initMode` | {'str': 2691} |
| `kind` | {'str': 2691} |
| `memAvailableKb` | {'int': 2691} |
| `memTotalKb` | {'int': 2691} |
| `memoryTuning` | {'bool': 2691} |
| `otherPssKb` | {'int': 2691} |
| `processes` | {'int': 2691} |
| `pssFallbackProcesses` | {'int': 2691} |
| `pssShmemKb` | {'int': 2691} |
| `shmemKb` | {'int': 2691} |
| `systemdProcesses` | {'int': 2691} |
| `systemdPssKb` | {'int': 2691} |
| `tmpfsDevShmKb` | {'int': 2691} |
| `tmpfsOtherKb` | {'int': 2691} |
| `tmpfsRunKb` | {'int': 2691} |
| `tmpfsRunUserKb` | {'int': 2691} |
| `tmpfsTailnetKb` | {'int': 2691} |
| `tmpfsTotalUsedKb` | {'int': 2691} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2691} |
| `boundedLogPssKb` | {'int': 2691} |
| `boxNodeOtherPssKb` | {'int': 2691} |
| `boxSystemPssKb` | {'int': 2691} |
| `cookiePersistPssKb` | {'int': 2691} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2691} |
| `desktopOtherPssKb` | {'int': 2691} |
| `egressTunnelPssKb` | {'int': 2691} |
| `execDaemonPrimaryPssKb` | {'int': 2691} |
| `execDaemonWindowProcesses` | {'int': 2691} |
| `execDaemonWindowPssKb` | {'int': 2691} |
| `exitWatchPssKb` | {'int': 2691} |
| `kind` | {'str': 2691} |
| `memoryTuning` | {'bool': 2691} |
| `memoryWatchPssKb` | {'int': 2691} |
| `picomPssKb` | {'int': 2691} |
| `playwrightServerPssKb` | {'int': 2691} |
| `playwrightWorkerPssKb` | {'int': 2691} |
| `sandHostPssKb` | {'int': 2691} |
| `sessionSyncPssKb` | {'int': 2691} |
| `storeFusePssKb` | {'int': 2691} |
| `supervisorPssKb` | {'int': 2691} |
| `systemdJournaldPssKb` | {'int': 2691} |
| `systemdOtherPssKb` | {'int': 2691} |
| `trustAnchorsPssKb` | {'int': 2691} |
| `uaGovernorPssKb` | {'int': 2691} |
| `unrecognizedNodeProcesses` | {'int': 2691} |
| `unrecognizedNodePssKb` | {'int': 2691} |
| `unrecognizedOtherPssKb` | {'int': 2691} |
| `webBotAuthPssKb` | {'int': 2691} |
| `websockifyPssKb` | {'int': 2691} |
| `windowRouterPssKb` | {'int': 2691} |
| `x11vncPssKb` | {'int': 2691} |
| `xfcePanelPssKb` | {'int': 2691} |
| `xfwm4PssKb` | {'int': 2691} |
| `xvfbPssKb` | {'int': 2691} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2691 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
