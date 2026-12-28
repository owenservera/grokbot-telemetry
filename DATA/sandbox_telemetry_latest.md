# sandbox_telemetry_parse — 2026-12-28 15:16:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=64170 lines=97
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 41 |
| `process_role_sample` | 41 |
| `store_fuse_start` | 7 |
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
| `chromeBrowserPssKb` | {'int': 41} |
| `chromeGpuPssKb` | {'int': 41} |
| `chromeOtherPssKb` | {'int': 41} |
| `chromeProcesses` | {'int': 41} |
| `chromeProfiles` | {'int': 41} |
| `chromeRendererMaxPssKb` | {'int': 41} |
| `chromeRendererPssKb` | {'int': 41} |
| `chromeRenderers` | {'int': 41} |
| `chromeTabs` | {'int': 41} |
| `chromeTabsProbedProfiles` | {'int': 41} |
| `chromeUtilityPssKb` | {'int': 41} |
| `desktopPssKb` | {'int': 41} |
| `hostPssKb` | {'int': 41} |
| `initMode` | {'str': 41} |
| `kind` | {'str': 41} |
| `memAvailableKb` | {'int': 41} |
| `memTotalKb` | {'int': 41} |
| `memoryTuning` | {'bool': 41} |
| `otherPssKb` | {'int': 41} |
| `processes` | {'int': 41} |
| `pssFallbackProcesses` | {'int': 41} |
| `pssShmemKb` | {'int': 41} |
| `shmemKb` | {'int': 41} |
| `systemdProcesses` | {'int': 41} |
| `systemdPssKb` | {'int': 41} |
| `tmpfsDevShmKb` | {'int': 41} |
| `tmpfsOtherKb` | {'int': 41} |
| `tmpfsRunKb` | {'int': 41} |
| `tmpfsRunUserKb` | {'int': 41} |
| `tmpfsTailnetKb` | {'int': 41} |
| `tmpfsTotalUsedKb` | {'int': 41} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 41} |
| `boundedLogPssKb` | {'int': 41} |
| `boxNodeOtherPssKb` | {'int': 41} |
| `boxSystemPssKb` | {'int': 41} |
| `cookiePersistPssKb` | {'int': 41} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 41} |
| `desktopOtherPssKb` | {'int': 41} |
| `egressTunnelPssKb` | {'int': 41} |
| `execDaemonPrimaryPssKb` | {'int': 41} |
| `execDaemonWindowProcesses` | {'int': 41} |
| `execDaemonWindowPssKb` | {'int': 41} |
| `exitWatchPssKb` | {'int': 41} |
| `kind` | {'str': 41} |
| `memoryTuning` | {'bool': 41} |
| `memoryWatchPssKb` | {'int': 41} |
| `picomPssKb` | {'int': 41} |
| `playwrightServerPssKb` | {'int': 41} |
| `playwrightWorkerPssKb` | {'int': 41} |
| `sandHostPssKb` | {'int': 41} |
| `sessionSyncPssKb` | {'int': 41} |
| `storeFusePssKb` | {'int': 41} |
| `supervisorPssKb` | {'int': 41} |
| `systemdJournaldPssKb` | {'int': 41} |
| `systemdOtherPssKb` | {'int': 41} |
| `trustAnchorsPssKb` | {'int': 41} |
| `uaGovernorPssKb` | {'int': 41} |
| `unrecognizedNodeProcesses` | {'int': 41} |
| `unrecognizedNodePssKb` | {'int': 41} |
| `unrecognizedOtherPssKb` | {'int': 41} |
| `webBotAuthPssKb` | {'int': 41} |
| `websockifyPssKb` | {'int': 41} |
| `windowRouterPssKb` | {'int': 41} |
| `x11vncPssKb` | {'int': 41} |
| `xfcePanelPssKb` | {'int': 41} |
| `xfwm4PssKb` | {'int': 41} |
| `xvfbPssKb` | {'int': 41} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 7} |
| `kind` | {'str': 7} |
| `source` | {'str': 7} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=41 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
