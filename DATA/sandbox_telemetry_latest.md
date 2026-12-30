# sandbox_telemetry_parse — 2026-12-30 05:21:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2609102 lines=3708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1684 |
| `process_role_sample` | 1684 |
| `store_fuse_start` | 332 |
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
| `chromeBrowserPssKb` | {'int': 1684} |
| `chromeGpuPssKb` | {'int': 1684} |
| `chromeOtherPssKb` | {'int': 1684} |
| `chromeProcesses` | {'int': 1684} |
| `chromeProfiles` | {'int': 1684} |
| `chromeRendererMaxPssKb` | {'int': 1684} |
| `chromeRendererPssKb` | {'int': 1684} |
| `chromeRenderers` | {'int': 1684} |
| `chromeTabs` | {'int': 1684} |
| `chromeTabsProbedProfiles` | {'int': 1684} |
| `chromeUtilityPssKb` | {'int': 1684} |
| `desktopPssKb` | {'int': 1684} |
| `hostPssKb` | {'int': 1684} |
| `initMode` | {'str': 1684} |
| `kind` | {'str': 1684} |
| `memAvailableKb` | {'int': 1684} |
| `memTotalKb` | {'int': 1684} |
| `memoryTuning` | {'bool': 1684} |
| `otherPssKb` | {'int': 1684} |
| `processes` | {'int': 1684} |
| `pssFallbackProcesses` | {'int': 1684} |
| `pssShmemKb` | {'int': 1684} |
| `shmemKb` | {'int': 1684} |
| `systemdProcesses` | {'int': 1684} |
| `systemdPssKb` | {'int': 1684} |
| `tmpfsDevShmKb` | {'int': 1684} |
| `tmpfsOtherKb` | {'int': 1684} |
| `tmpfsRunKb` | {'int': 1684} |
| `tmpfsRunUserKb` | {'int': 1684} |
| `tmpfsTailnetKb` | {'int': 1684} |
| `tmpfsTotalUsedKb` | {'int': 1684} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1684} |
| `boundedLogPssKb` | {'int': 1684} |
| `boxNodeOtherPssKb` | {'int': 1684} |
| `boxSystemPssKb` | {'int': 1684} |
| `cookiePersistPssKb` | {'int': 1684} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1684} |
| `desktopOtherPssKb` | {'int': 1684} |
| `egressTunnelPssKb` | {'int': 1684} |
| `execDaemonPrimaryPssKb` | {'int': 1684} |
| `execDaemonWindowProcesses` | {'int': 1684} |
| `execDaemonWindowPssKb` | {'int': 1684} |
| `exitWatchPssKb` | {'int': 1684} |
| `kind` | {'str': 1684} |
| `memoryTuning` | {'bool': 1684} |
| `memoryWatchPssKb` | {'int': 1684} |
| `picomPssKb` | {'int': 1684} |
| `playwrightServerPssKb` | {'int': 1684} |
| `playwrightWorkerPssKb` | {'int': 1684} |
| `sandHostPssKb` | {'int': 1684} |
| `sessionSyncPssKb` | {'int': 1684} |
| `storeFusePssKb` | {'int': 1684} |
| `supervisorPssKb` | {'int': 1684} |
| `systemdJournaldPssKb` | {'int': 1684} |
| `systemdOtherPssKb` | {'int': 1684} |
| `trustAnchorsPssKb` | {'int': 1684} |
| `uaGovernorPssKb` | {'int': 1684} |
| `unrecognizedNodeProcesses` | {'int': 1684} |
| `unrecognizedNodePssKb` | {'int': 1684} |
| `unrecognizedOtherPssKb` | {'int': 1684} |
| `webBotAuthPssKb` | {'int': 1684} |
| `websockifyPssKb` | {'int': 1684} |
| `windowRouterPssKb` | {'int': 1684} |
| `x11vncPssKb` | {'int': 1684} |
| `xfcePanelPssKb` | {'int': 1684} |
| `xfwm4PssKb` | {'int': 1684} |
| `xvfbPssKb` | {'int': 1684} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 332} |
| `kind` | {'str': 332} |
| `source` | {'str': 332} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1684 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
