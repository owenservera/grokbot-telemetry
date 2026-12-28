# sandbox_telemetry_parse — 2026-12-28 22:21:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=536990 lines=774
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 346 |
| `process_role_sample` | 346 |
| `store_fuse_start` | 74 |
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
| `chromeBrowserPssKb` | {'int': 346} |
| `chromeGpuPssKb` | {'int': 346} |
| `chromeOtherPssKb` | {'int': 346} |
| `chromeProcesses` | {'int': 346} |
| `chromeProfiles` | {'int': 346} |
| `chromeRendererMaxPssKb` | {'int': 346} |
| `chromeRendererPssKb` | {'int': 346} |
| `chromeRenderers` | {'int': 346} |
| `chromeTabs` | {'int': 346} |
| `chromeTabsProbedProfiles` | {'int': 346} |
| `chromeUtilityPssKb` | {'int': 346} |
| `desktopPssKb` | {'int': 346} |
| `hostPssKb` | {'int': 346} |
| `initMode` | {'str': 346} |
| `kind` | {'str': 346} |
| `memAvailableKb` | {'int': 346} |
| `memTotalKb` | {'int': 346} |
| `memoryTuning` | {'bool': 346} |
| `otherPssKb` | {'int': 346} |
| `processes` | {'int': 346} |
| `pssFallbackProcesses` | {'int': 346} |
| `pssShmemKb` | {'int': 346} |
| `shmemKb` | {'int': 346} |
| `systemdProcesses` | {'int': 346} |
| `systemdPssKb` | {'int': 346} |
| `tmpfsDevShmKb` | {'int': 346} |
| `tmpfsOtherKb` | {'int': 346} |
| `tmpfsRunKb` | {'int': 346} |
| `tmpfsRunUserKb` | {'int': 346} |
| `tmpfsTailnetKb` | {'int': 346} |
| `tmpfsTotalUsedKb` | {'int': 346} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 346} |
| `boundedLogPssKb` | {'int': 346} |
| `boxNodeOtherPssKb` | {'int': 346} |
| `boxSystemPssKb` | {'int': 346} |
| `cookiePersistPssKb` | {'int': 346} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 346} |
| `desktopOtherPssKb` | {'int': 346} |
| `egressTunnelPssKb` | {'int': 346} |
| `execDaemonPrimaryPssKb` | {'int': 346} |
| `execDaemonWindowProcesses` | {'int': 346} |
| `execDaemonWindowPssKb` | {'int': 346} |
| `exitWatchPssKb` | {'int': 346} |
| `kind` | {'str': 346} |
| `memoryTuning` | {'bool': 346} |
| `memoryWatchPssKb` | {'int': 346} |
| `picomPssKb` | {'int': 346} |
| `playwrightServerPssKb` | {'int': 346} |
| `playwrightWorkerPssKb` | {'int': 346} |
| `sandHostPssKb` | {'int': 346} |
| `sessionSyncPssKb` | {'int': 346} |
| `storeFusePssKb` | {'int': 346} |
| `supervisorPssKb` | {'int': 346} |
| `systemdJournaldPssKb` | {'int': 346} |
| `systemdOtherPssKb` | {'int': 346} |
| `trustAnchorsPssKb` | {'int': 346} |
| `uaGovernorPssKb` | {'int': 346} |
| `unrecognizedNodeProcesses` | {'int': 346} |
| `unrecognizedNodePssKb` | {'int': 346} |
| `unrecognizedOtherPssKb` | {'int': 346} |
| `webBotAuthPssKb` | {'int': 346} |
| `websockifyPssKb` | {'int': 346} |
| `windowRouterPssKb` | {'int': 346} |
| `x11vncPssKb` | {'int': 346} |
| `xfcePanelPssKb` | {'int': 346} |
| `xfwm4PssKb` | {'int': 346} |
| `xvfbPssKb` | {'int': 346} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 74} |
| `kind` | {'str': 74} |
| `source` | {'str': 74} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=346 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
