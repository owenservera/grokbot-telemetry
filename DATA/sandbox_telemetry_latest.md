# sandbox_telemetry_parse — 2026-12-30 15:28:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3287264 lines=4666
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2122 |
| `process_role_sample` | 2122 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 2122} |
| `chromeGpuPssKb` | {'int': 2122} |
| `chromeOtherPssKb` | {'int': 2122} |
| `chromeProcesses` | {'int': 2122} |
| `chromeProfiles` | {'int': 2122} |
| `chromeRendererMaxPssKb` | {'int': 2122} |
| `chromeRendererPssKb` | {'int': 2122} |
| `chromeRenderers` | {'int': 2122} |
| `chromeTabs` | {'int': 2122} |
| `chromeTabsProbedProfiles` | {'int': 2122} |
| `chromeUtilityPssKb` | {'int': 2122} |
| `desktopPssKb` | {'int': 2122} |
| `hostPssKb` | {'int': 2122} |
| `initMode` | {'str': 2122} |
| `kind` | {'str': 2122} |
| `memAvailableKb` | {'int': 2122} |
| `memTotalKb` | {'int': 2122} |
| `memoryTuning` | {'bool': 2122} |
| `otherPssKb` | {'int': 2122} |
| `processes` | {'int': 2122} |
| `pssFallbackProcesses` | {'int': 2122} |
| `pssShmemKb` | {'int': 2122} |
| `shmemKb` | {'int': 2122} |
| `systemdProcesses` | {'int': 2122} |
| `systemdPssKb` | {'int': 2122} |
| `tmpfsDevShmKb` | {'int': 2122} |
| `tmpfsOtherKb` | {'int': 2122} |
| `tmpfsRunKb` | {'int': 2122} |
| `tmpfsRunUserKb` | {'int': 2122} |
| `tmpfsTailnetKb` | {'int': 2122} |
| `tmpfsTotalUsedKb` | {'int': 2122} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2122} |
| `boundedLogPssKb` | {'int': 2122} |
| `boxNodeOtherPssKb` | {'int': 2122} |
| `boxSystemPssKb` | {'int': 2122} |
| `cookiePersistPssKb` | {'int': 2122} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2122} |
| `desktopOtherPssKb` | {'int': 2122} |
| `egressTunnelPssKb` | {'int': 2122} |
| `execDaemonPrimaryPssKb` | {'int': 2122} |
| `execDaemonWindowProcesses` | {'int': 2122} |
| `execDaemonWindowPssKb` | {'int': 2122} |
| `exitWatchPssKb` | {'int': 2122} |
| `kind` | {'str': 2122} |
| `memoryTuning` | {'bool': 2122} |
| `memoryWatchPssKb` | {'int': 2122} |
| `picomPssKb` | {'int': 2122} |
| `playwrightServerPssKb` | {'int': 2122} |
| `playwrightWorkerPssKb` | {'int': 2122} |
| `sandHostPssKb` | {'int': 2122} |
| `sessionSyncPssKb` | {'int': 2122} |
| `storeFusePssKb` | {'int': 2122} |
| `supervisorPssKb` | {'int': 2122} |
| `systemdJournaldPssKb` | {'int': 2122} |
| `systemdOtherPssKb` | {'int': 2122} |
| `trustAnchorsPssKb` | {'int': 2122} |
| `uaGovernorPssKb` | {'int': 2122} |
| `unrecognizedNodeProcesses` | {'int': 2122} |
| `unrecognizedNodePssKb` | {'int': 2122} |
| `unrecognizedOtherPssKb` | {'int': 2122} |
| `webBotAuthPssKb` | {'int': 2122} |
| `websockifyPssKb` | {'int': 2122} |
| `windowRouterPssKb` | {'int': 2122} |
| `x11vncPssKb` | {'int': 2122} |
| `xfcePanelPssKb` | {'int': 2122} |
| `xfwm4PssKb` | {'int': 2122} |
| `xvfbPssKb` | {'int': 2122} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2122 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
