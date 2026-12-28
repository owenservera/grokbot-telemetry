# sandbox_telemetry_parse — 2026-12-28 14:28:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=11438 lines=23
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7 |
| `process_role_sample` | 7 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |
| `store_fuse_start` | 1 |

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
| `chromeBrowserPssKb` | {'int': 7} |
| `chromeGpuPssKb` | {'int': 7} |
| `chromeOtherPssKb` | {'int': 7} |
| `chromeProcesses` | {'int': 7} |
| `chromeProfiles` | {'int': 7} |
| `chromeRendererMaxPssKb` | {'int': 7} |
| `chromeRendererPssKb` | {'int': 7} |
| `chromeRenderers` | {'int': 7} |
| `chromeTabs` | {'int': 7} |
| `chromeTabsProbedProfiles` | {'int': 7} |
| `chromeUtilityPssKb` | {'int': 7} |
| `desktopPssKb` | {'int': 7} |
| `hostPssKb` | {'int': 7} |
| `initMode` | {'str': 7} |
| `kind` | {'str': 7} |
| `memAvailableKb` | {'int': 7} |
| `memTotalKb` | {'int': 7} |
| `memoryTuning` | {'bool': 7} |
| `otherPssKb` | {'int': 7} |
| `processes` | {'int': 7} |
| `pssFallbackProcesses` | {'int': 7} |
| `pssShmemKb` | {'int': 7} |
| `shmemKb` | {'int': 7} |
| `systemdProcesses` | {'int': 7} |
| `systemdPssKb` | {'int': 7} |
| `tmpfsDevShmKb` | {'int': 7} |
| `tmpfsOtherKb` | {'int': 7} |
| `tmpfsRunKb` | {'int': 7} |
| `tmpfsRunUserKb` | {'int': 7} |
| `tmpfsTailnetKb` | {'int': 7} |
| `tmpfsTotalUsedKb` | {'int': 7} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7} |
| `boundedLogPssKb` | {'int': 7} |
| `boxNodeOtherPssKb` | {'int': 7} |
| `boxSystemPssKb` | {'int': 7} |
| `cookiePersistPssKb` | {'int': 7} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 7} |
| `desktopOtherPssKb` | {'int': 7} |
| `egressTunnelPssKb` | {'int': 7} |
| `execDaemonPrimaryPssKb` | {'int': 7} |
| `execDaemonWindowProcesses` | {'int': 7} |
| `execDaemonWindowPssKb` | {'int': 7} |
| `exitWatchPssKb` | {'int': 7} |
| `kind` | {'str': 7} |
| `memoryTuning` | {'bool': 7} |
| `memoryWatchPssKb` | {'int': 7} |
| `picomPssKb` | {'int': 7} |
| `playwrightServerPssKb` | {'int': 7} |
| `playwrightWorkerPssKb` | {'int': 7} |
| `sandHostPssKb` | {'int': 7} |
| `sessionSyncPssKb` | {'int': 7} |
| `storeFusePssKb` | {'int': 7} |
| `supervisorPssKb` | {'int': 7} |
| `systemdJournaldPssKb` | {'int': 7} |
| `systemdOtherPssKb` | {'int': 7} |
| `trustAnchorsPssKb` | {'int': 7} |
| `uaGovernorPssKb` | {'int': 7} |
| `unrecognizedNodeProcesses` | {'int': 7} |
| `unrecognizedNodePssKb` | {'int': 7} |
| `unrecognizedOtherPssKb` | {'int': 7} |
| `webBotAuthPssKb` | {'int': 7} |
| `websockifyPssKb` | {'int': 7} |
| `windowRouterPssKb` | {'int': 7} |
| `x11vncPssKb` | {'int': 7} |
| `xfcePanelPssKb` | {'int': 7} |
| `xfwm4PssKb` | {'int': 7} |
| `xvfbPssKb` | {'int': 7} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
