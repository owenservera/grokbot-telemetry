# sandbox_telemetry_parse — 2026-12-29 03:40:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=905950 lines=1298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 584 |
| `process_role_sample` | 584 |
| `store_fuse_start` | 122 |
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
| `chromeBrowserPssKb` | {'int': 584} |
| `chromeGpuPssKb` | {'int': 584} |
| `chromeOtherPssKb` | {'int': 584} |
| `chromeProcesses` | {'int': 584} |
| `chromeProfiles` | {'int': 584} |
| `chromeRendererMaxPssKb` | {'int': 584} |
| `chromeRendererPssKb` | {'int': 584} |
| `chromeRenderers` | {'int': 584} |
| `chromeTabs` | {'int': 584} |
| `chromeTabsProbedProfiles` | {'int': 584} |
| `chromeUtilityPssKb` | {'int': 584} |
| `desktopPssKb` | {'int': 584} |
| `hostPssKb` | {'int': 584} |
| `initMode` | {'str': 584} |
| `kind` | {'str': 584} |
| `memAvailableKb` | {'int': 584} |
| `memTotalKb` | {'int': 584} |
| `memoryTuning` | {'bool': 584} |
| `otherPssKb` | {'int': 584} |
| `processes` | {'int': 584} |
| `pssFallbackProcesses` | {'int': 584} |
| `pssShmemKb` | {'int': 584} |
| `shmemKb` | {'int': 584} |
| `systemdProcesses` | {'int': 584} |
| `systemdPssKb` | {'int': 584} |
| `tmpfsDevShmKb` | {'int': 584} |
| `tmpfsOtherKb` | {'int': 584} |
| `tmpfsRunKb` | {'int': 584} |
| `tmpfsRunUserKb` | {'int': 584} |
| `tmpfsTailnetKb` | {'int': 584} |
| `tmpfsTotalUsedKb` | {'int': 584} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 584} |
| `boundedLogPssKb` | {'int': 584} |
| `boxNodeOtherPssKb` | {'int': 584} |
| `boxSystemPssKb` | {'int': 584} |
| `cookiePersistPssKb` | {'int': 584} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 584} |
| `desktopOtherPssKb` | {'int': 584} |
| `egressTunnelPssKb` | {'int': 584} |
| `execDaemonPrimaryPssKb` | {'int': 584} |
| `execDaemonWindowProcesses` | {'int': 584} |
| `execDaemonWindowPssKb` | {'int': 584} |
| `exitWatchPssKb` | {'int': 584} |
| `kind` | {'str': 584} |
| `memoryTuning` | {'bool': 584} |
| `memoryWatchPssKb` | {'int': 584} |
| `picomPssKb` | {'int': 584} |
| `playwrightServerPssKb` | {'int': 584} |
| `playwrightWorkerPssKb` | {'int': 584} |
| `sandHostPssKb` | {'int': 584} |
| `sessionSyncPssKb` | {'int': 584} |
| `storeFusePssKb` | {'int': 584} |
| `supervisorPssKb` | {'int': 584} |
| `systemdJournaldPssKb` | {'int': 584} |
| `systemdOtherPssKb` | {'int': 584} |
| `trustAnchorsPssKb` | {'int': 584} |
| `uaGovernorPssKb` | {'int': 584} |
| `unrecognizedNodeProcesses` | {'int': 584} |
| `unrecognizedNodePssKb` | {'int': 584} |
| `unrecognizedOtherPssKb` | {'int': 584} |
| `webBotAuthPssKb` | {'int': 584} |
| `websockifyPssKb` | {'int': 584} |
| `windowRouterPssKb` | {'int': 584} |
| `x11vncPssKb` | {'int': 584} |
| `xfcePanelPssKb` | {'int': 584} |
| `xfwm4PssKb` | {'int': 584} |
| `xvfbPssKb` | {'int': 584} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 122} |
| `kind` | {'str': 122} |
| `source` | {'str': 122} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=584 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
