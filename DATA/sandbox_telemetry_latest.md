# sandbox_telemetry_parse — 2026-12-29 11:27:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1424530 lines=2031
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 919 |
| `process_role_sample` | 919 |
| `store_fuse_start` | 185 |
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
| `chromeBrowserPssKb` | {'int': 919} |
| `chromeGpuPssKb` | {'int': 919} |
| `chromeOtherPssKb` | {'int': 919} |
| `chromeProcesses` | {'int': 919} |
| `chromeProfiles` | {'int': 919} |
| `chromeRendererMaxPssKb` | {'int': 919} |
| `chromeRendererPssKb` | {'int': 919} |
| `chromeRenderers` | {'int': 919} |
| `chromeTabs` | {'int': 919} |
| `chromeTabsProbedProfiles` | {'int': 919} |
| `chromeUtilityPssKb` | {'int': 919} |
| `desktopPssKb` | {'int': 919} |
| `hostPssKb` | {'int': 919} |
| `initMode` | {'str': 919} |
| `kind` | {'str': 919} |
| `memAvailableKb` | {'int': 919} |
| `memTotalKb` | {'int': 919} |
| `memoryTuning` | {'bool': 919} |
| `otherPssKb` | {'int': 919} |
| `processes` | {'int': 919} |
| `pssFallbackProcesses` | {'int': 919} |
| `pssShmemKb` | {'int': 919} |
| `shmemKb` | {'int': 919} |
| `systemdProcesses` | {'int': 919} |
| `systemdPssKb` | {'int': 919} |
| `tmpfsDevShmKb` | {'int': 919} |
| `tmpfsOtherKb` | {'int': 919} |
| `tmpfsRunKb` | {'int': 919} |
| `tmpfsRunUserKb` | {'int': 919} |
| `tmpfsTailnetKb` | {'int': 919} |
| `tmpfsTotalUsedKb` | {'int': 919} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 919} |
| `boundedLogPssKb` | {'int': 919} |
| `boxNodeOtherPssKb` | {'int': 919} |
| `boxSystemPssKb` | {'int': 919} |
| `cookiePersistPssKb` | {'int': 919} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 919} |
| `desktopOtherPssKb` | {'int': 919} |
| `egressTunnelPssKb` | {'int': 919} |
| `execDaemonPrimaryPssKb` | {'int': 919} |
| `execDaemonWindowProcesses` | {'int': 919} |
| `execDaemonWindowPssKb` | {'int': 919} |
| `exitWatchPssKb` | {'int': 919} |
| `kind` | {'str': 919} |
| `memoryTuning` | {'bool': 919} |
| `memoryWatchPssKb` | {'int': 919} |
| `picomPssKb` | {'int': 919} |
| `playwrightServerPssKb` | {'int': 919} |
| `playwrightWorkerPssKb` | {'int': 919} |
| `sandHostPssKb` | {'int': 919} |
| `sessionSyncPssKb` | {'int': 919} |
| `storeFusePssKb` | {'int': 919} |
| `supervisorPssKb` | {'int': 919} |
| `systemdJournaldPssKb` | {'int': 919} |
| `systemdOtherPssKb` | {'int': 919} |
| `trustAnchorsPssKb` | {'int': 919} |
| `uaGovernorPssKb` | {'int': 919} |
| `unrecognizedNodeProcesses` | {'int': 919} |
| `unrecognizedNodePssKb` | {'int': 919} |
| `unrecognizedOtherPssKb` | {'int': 919} |
| `webBotAuthPssKb` | {'int': 919} |
| `websockifyPssKb` | {'int': 919} |
| `windowRouterPssKb` | {'int': 919} |
| `x11vncPssKb` | {'int': 919} |
| `xfcePanelPssKb` | {'int': 919} |
| `xfwm4PssKb` | {'int': 919} |
| `xvfbPssKb` | {'int': 919} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 185} |
| `kind` | {'str': 185} |
| `source` | {'str': 185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=919 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
