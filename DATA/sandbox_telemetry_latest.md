# sandbox_telemetry_parse — 2026-12-31 15:37:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4861340 lines=6921
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3137 |
| `process_role_sample` | 3137 |
| `store_fuse_start` | 635 |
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
| `chromeBrowserPssKb` | {'int': 3137} |
| `chromeGpuPssKb` | {'int': 3137} |
| `chromeOtherPssKb` | {'int': 3137} |
| `chromeProcesses` | {'int': 3137} |
| `chromeProfiles` | {'int': 3137} |
| `chromeRendererMaxPssKb` | {'int': 3137} |
| `chromeRendererPssKb` | {'int': 3137} |
| `chromeRenderers` | {'int': 3137} |
| `chromeTabs` | {'int': 3137} |
| `chromeTabsProbedProfiles` | {'int': 3137} |
| `chromeUtilityPssKb` | {'int': 3137} |
| `desktopPssKb` | {'int': 3137} |
| `hostPssKb` | {'int': 3137} |
| `initMode` | {'str': 3137} |
| `kind` | {'str': 3137} |
| `memAvailableKb` | {'int': 3137} |
| `memTotalKb` | {'int': 3137} |
| `memoryTuning` | {'bool': 3137} |
| `otherPssKb` | {'int': 3137} |
| `processes` | {'int': 3137} |
| `pssFallbackProcesses` | {'int': 3137} |
| `pssShmemKb` | {'int': 3137} |
| `shmemKb` | {'int': 3137} |
| `systemdProcesses` | {'int': 3137} |
| `systemdPssKb` | {'int': 3137} |
| `tmpfsDevShmKb` | {'int': 3137} |
| `tmpfsOtherKb` | {'int': 3137} |
| `tmpfsRunKb` | {'int': 3137} |
| `tmpfsRunUserKb` | {'int': 3137} |
| `tmpfsTailnetKb` | {'int': 3137} |
| `tmpfsTotalUsedKb` | {'int': 3137} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3137} |
| `boundedLogPssKb` | {'int': 3137} |
| `boxNodeOtherPssKb` | {'int': 3137} |
| `boxSystemPssKb` | {'int': 3137} |
| `cookiePersistPssKb` | {'int': 3137} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3137} |
| `desktopOtherPssKb` | {'int': 3137} |
| `egressTunnelPssKb` | {'int': 3137} |
| `execDaemonPrimaryPssKb` | {'int': 3137} |
| `execDaemonWindowProcesses` | {'int': 3137} |
| `execDaemonWindowPssKb` | {'int': 3137} |
| `exitWatchPssKb` | {'int': 3137} |
| `kind` | {'str': 3137} |
| `memoryTuning` | {'bool': 3137} |
| `memoryWatchPssKb` | {'int': 3137} |
| `picomPssKb` | {'int': 3137} |
| `playwrightServerPssKb` | {'int': 3137} |
| `playwrightWorkerPssKb` | {'int': 3137} |
| `sandHostPssKb` | {'int': 3137} |
| `sessionSyncPssKb` | {'int': 3137} |
| `storeFusePssKb` | {'int': 3137} |
| `supervisorPssKb` | {'int': 3137} |
| `systemdJournaldPssKb` | {'int': 3137} |
| `systemdOtherPssKb` | {'int': 3137} |
| `trustAnchorsPssKb` | {'int': 3137} |
| `uaGovernorPssKb` | {'int': 3137} |
| `unrecognizedNodeProcesses` | {'int': 3137} |
| `unrecognizedNodePssKb` | {'int': 3137} |
| `unrecognizedOtherPssKb` | {'int': 3137} |
| `webBotAuthPssKb` | {'int': 3137} |
| `websockifyPssKb` | {'int': 3137} |
| `windowRouterPssKb` | {'int': 3137} |
| `x11vncPssKb` | {'int': 3137} |
| `xfcePanelPssKb` | {'int': 3137} |
| `xfwm4PssKb` | {'int': 3137} |
| `xvfbPssKb` | {'int': 3137} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 635} |
| `kind` | {'str': 635} |
| `source` | {'str': 635} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3137 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
