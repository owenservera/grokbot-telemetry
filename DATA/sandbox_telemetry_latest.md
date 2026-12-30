# sandbox_telemetry_parse — 2026-12-30 15:02:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3259339 lines=4626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2104 |
| `process_role_sample` | 2104 |
| `store_fuse_start` | 410 |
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
| `chromeBrowserPssKb` | {'int': 2104} |
| `chromeGpuPssKb` | {'int': 2104} |
| `chromeOtherPssKb` | {'int': 2104} |
| `chromeProcesses` | {'int': 2104} |
| `chromeProfiles` | {'int': 2104} |
| `chromeRendererMaxPssKb` | {'int': 2104} |
| `chromeRendererPssKb` | {'int': 2104} |
| `chromeRenderers` | {'int': 2104} |
| `chromeTabs` | {'int': 2104} |
| `chromeTabsProbedProfiles` | {'int': 2104} |
| `chromeUtilityPssKb` | {'int': 2104} |
| `desktopPssKb` | {'int': 2104} |
| `hostPssKb` | {'int': 2104} |
| `initMode` | {'str': 2104} |
| `kind` | {'str': 2104} |
| `memAvailableKb` | {'int': 2104} |
| `memTotalKb` | {'int': 2104} |
| `memoryTuning` | {'bool': 2104} |
| `otherPssKb` | {'int': 2104} |
| `processes` | {'int': 2104} |
| `pssFallbackProcesses` | {'int': 2104} |
| `pssShmemKb` | {'int': 2104} |
| `shmemKb` | {'int': 2104} |
| `systemdProcesses` | {'int': 2104} |
| `systemdPssKb` | {'int': 2104} |
| `tmpfsDevShmKb` | {'int': 2104} |
| `tmpfsOtherKb` | {'int': 2104} |
| `tmpfsRunKb` | {'int': 2104} |
| `tmpfsRunUserKb` | {'int': 2104} |
| `tmpfsTailnetKb` | {'int': 2104} |
| `tmpfsTotalUsedKb` | {'int': 2104} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2104} |
| `boundedLogPssKb` | {'int': 2104} |
| `boxNodeOtherPssKb` | {'int': 2104} |
| `boxSystemPssKb` | {'int': 2104} |
| `cookiePersistPssKb` | {'int': 2104} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2104} |
| `desktopOtherPssKb` | {'int': 2104} |
| `egressTunnelPssKb` | {'int': 2104} |
| `execDaemonPrimaryPssKb` | {'int': 2104} |
| `execDaemonWindowProcesses` | {'int': 2104} |
| `execDaemonWindowPssKb` | {'int': 2104} |
| `exitWatchPssKb` | {'int': 2104} |
| `kind` | {'str': 2104} |
| `memoryTuning` | {'bool': 2104} |
| `memoryWatchPssKb` | {'int': 2104} |
| `picomPssKb` | {'int': 2104} |
| `playwrightServerPssKb` | {'int': 2104} |
| `playwrightWorkerPssKb` | {'int': 2104} |
| `sandHostPssKb` | {'int': 2104} |
| `sessionSyncPssKb` | {'int': 2104} |
| `storeFusePssKb` | {'int': 2104} |
| `supervisorPssKb` | {'int': 2104} |
| `systemdJournaldPssKb` | {'int': 2104} |
| `systemdOtherPssKb` | {'int': 2104} |
| `trustAnchorsPssKb` | {'int': 2104} |
| `uaGovernorPssKb` | {'int': 2104} |
| `unrecognizedNodeProcesses` | {'int': 2104} |
| `unrecognizedNodePssKb` | {'int': 2104} |
| `unrecognizedOtherPssKb` | {'int': 2104} |
| `webBotAuthPssKb` | {'int': 2104} |
| `websockifyPssKb` | {'int': 2104} |
| `windowRouterPssKb` | {'int': 2104} |
| `x11vncPssKb` | {'int': 2104} |
| `xfcePanelPssKb` | {'int': 2104} |
| `xfwm4PssKb` | {'int': 2104} |
| `xvfbPssKb` | {'int': 2104} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 410} |
| `kind` | {'str': 410} |
| `source` | {'str': 410} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2104 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
