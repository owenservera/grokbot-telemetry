# sandbox_telemetry_parse — 2026-12-31 03:40:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4076984 lines=5802
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2631 |
| `process_role_sample` | 2631 |
| `store_fuse_start` | 528 |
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
| `chromeBrowserPssKb` | {'int': 2631} |
| `chromeGpuPssKb` | {'int': 2631} |
| `chromeOtherPssKb` | {'int': 2631} |
| `chromeProcesses` | {'int': 2631} |
| `chromeProfiles` | {'int': 2631} |
| `chromeRendererMaxPssKb` | {'int': 2631} |
| `chromeRendererPssKb` | {'int': 2631} |
| `chromeRenderers` | {'int': 2631} |
| `chromeTabs` | {'int': 2631} |
| `chromeTabsProbedProfiles` | {'int': 2631} |
| `chromeUtilityPssKb` | {'int': 2631} |
| `desktopPssKb` | {'int': 2631} |
| `hostPssKb` | {'int': 2631} |
| `initMode` | {'str': 2631} |
| `kind` | {'str': 2631} |
| `memAvailableKb` | {'int': 2631} |
| `memTotalKb` | {'int': 2631} |
| `memoryTuning` | {'bool': 2631} |
| `otherPssKb` | {'int': 2631} |
| `processes` | {'int': 2631} |
| `pssFallbackProcesses` | {'int': 2631} |
| `pssShmemKb` | {'int': 2631} |
| `shmemKb` | {'int': 2631} |
| `systemdProcesses` | {'int': 2631} |
| `systemdPssKb` | {'int': 2631} |
| `tmpfsDevShmKb` | {'int': 2631} |
| `tmpfsOtherKb` | {'int': 2631} |
| `tmpfsRunKb` | {'int': 2631} |
| `tmpfsRunUserKb` | {'int': 2631} |
| `tmpfsTailnetKb` | {'int': 2631} |
| `tmpfsTotalUsedKb` | {'int': 2631} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2631} |
| `boundedLogPssKb` | {'int': 2631} |
| `boxNodeOtherPssKb` | {'int': 2631} |
| `boxSystemPssKb` | {'int': 2631} |
| `cookiePersistPssKb` | {'int': 2631} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2631} |
| `desktopOtherPssKb` | {'int': 2631} |
| `egressTunnelPssKb` | {'int': 2631} |
| `execDaemonPrimaryPssKb` | {'int': 2631} |
| `execDaemonWindowProcesses` | {'int': 2631} |
| `execDaemonWindowPssKb` | {'int': 2631} |
| `exitWatchPssKb` | {'int': 2631} |
| `kind` | {'str': 2631} |
| `memoryTuning` | {'bool': 2631} |
| `memoryWatchPssKb` | {'int': 2631} |
| `picomPssKb` | {'int': 2631} |
| `playwrightServerPssKb` | {'int': 2631} |
| `playwrightWorkerPssKb` | {'int': 2631} |
| `sandHostPssKb` | {'int': 2631} |
| `sessionSyncPssKb` | {'int': 2631} |
| `storeFusePssKb` | {'int': 2631} |
| `supervisorPssKb` | {'int': 2631} |
| `systemdJournaldPssKb` | {'int': 2631} |
| `systemdOtherPssKb` | {'int': 2631} |
| `trustAnchorsPssKb` | {'int': 2631} |
| `uaGovernorPssKb` | {'int': 2631} |
| `unrecognizedNodeProcesses` | {'int': 2631} |
| `unrecognizedNodePssKb` | {'int': 2631} |
| `unrecognizedOtherPssKb` | {'int': 2631} |
| `webBotAuthPssKb` | {'int': 2631} |
| `websockifyPssKb` | {'int': 2631} |
| `windowRouterPssKb` | {'int': 2631} |
| `x11vncPssKb` | {'int': 2631} |
| `xfcePanelPssKb` | {'int': 2631} |
| `xfwm4PssKb` | {'int': 2631} |
| `xvfbPssKb` | {'int': 2631} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 528} |
| `kind` | {'str': 528} |
| `source` | {'str': 528} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2631 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
