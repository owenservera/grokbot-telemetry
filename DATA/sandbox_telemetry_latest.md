# sandbox_telemetry_parse — 2026-12-30 09:08:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2870284 lines=4072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1853 |
| `process_role_sample` | 1853 |
| `store_fuse_start` | 358 |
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
| `chromeBrowserPssKb` | {'int': 1853} |
| `chromeGpuPssKb` | {'int': 1853} |
| `chromeOtherPssKb` | {'int': 1853} |
| `chromeProcesses` | {'int': 1853} |
| `chromeProfiles` | {'int': 1853} |
| `chromeRendererMaxPssKb` | {'int': 1853} |
| `chromeRendererPssKb` | {'int': 1853} |
| `chromeRenderers` | {'int': 1853} |
| `chromeTabs` | {'int': 1853} |
| `chromeTabsProbedProfiles` | {'int': 1853} |
| `chromeUtilityPssKb` | {'int': 1853} |
| `desktopPssKb` | {'int': 1853} |
| `hostPssKb` | {'int': 1853} |
| `initMode` | {'str': 1853} |
| `kind` | {'str': 1853} |
| `memAvailableKb` | {'int': 1853} |
| `memTotalKb` | {'int': 1853} |
| `memoryTuning` | {'bool': 1853} |
| `otherPssKb` | {'int': 1853} |
| `processes` | {'int': 1853} |
| `pssFallbackProcesses` | {'int': 1853} |
| `pssShmemKb` | {'int': 1853} |
| `shmemKb` | {'int': 1853} |
| `systemdProcesses` | {'int': 1853} |
| `systemdPssKb` | {'int': 1853} |
| `tmpfsDevShmKb` | {'int': 1853} |
| `tmpfsOtherKb` | {'int': 1853} |
| `tmpfsRunKb` | {'int': 1853} |
| `tmpfsRunUserKb` | {'int': 1853} |
| `tmpfsTailnetKb` | {'int': 1853} |
| `tmpfsTotalUsedKb` | {'int': 1853} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1853} |
| `boundedLogPssKb` | {'int': 1853} |
| `boxNodeOtherPssKb` | {'int': 1853} |
| `boxSystemPssKb` | {'int': 1853} |
| `cookiePersistPssKb` | {'int': 1853} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1853} |
| `desktopOtherPssKb` | {'int': 1853} |
| `egressTunnelPssKb` | {'int': 1853} |
| `execDaemonPrimaryPssKb` | {'int': 1853} |
| `execDaemonWindowProcesses` | {'int': 1853} |
| `execDaemonWindowPssKb` | {'int': 1853} |
| `exitWatchPssKb` | {'int': 1853} |
| `kind` | {'str': 1853} |
| `memoryTuning` | {'bool': 1853} |
| `memoryWatchPssKb` | {'int': 1853} |
| `picomPssKb` | {'int': 1853} |
| `playwrightServerPssKb` | {'int': 1853} |
| `playwrightWorkerPssKb` | {'int': 1853} |
| `sandHostPssKb` | {'int': 1853} |
| `sessionSyncPssKb` | {'int': 1853} |
| `storeFusePssKb` | {'int': 1853} |
| `supervisorPssKb` | {'int': 1853} |
| `systemdJournaldPssKb` | {'int': 1853} |
| `systemdOtherPssKb` | {'int': 1853} |
| `trustAnchorsPssKb` | {'int': 1853} |
| `uaGovernorPssKb` | {'int': 1853} |
| `unrecognizedNodeProcesses` | {'int': 1853} |
| `unrecognizedNodePssKb` | {'int': 1853} |
| `unrecognizedOtherPssKb` | {'int': 1853} |
| `webBotAuthPssKb` | {'int': 1853} |
| `websockifyPssKb` | {'int': 1853} |
| `windowRouterPssKb` | {'int': 1853} |
| `x11vncPssKb` | {'int': 1853} |
| `xfcePanelPssKb` | {'int': 1853} |
| `xfwm4PssKb` | {'int': 1853} |
| `xvfbPssKb` | {'int': 1853} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 358} |
| `kind` | {'str': 358} |
| `source` | {'str': 358} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1853 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
