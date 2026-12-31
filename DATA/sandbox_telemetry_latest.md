# sandbox_telemetry_parse — 2026-12-31 06:15:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4250486 lines=6048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2743 |
| `process_role_sample` | 2743 |
| `store_fuse_start` | 550 |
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
| `chromeBrowserPssKb` | {'int': 2743} |
| `chromeGpuPssKb` | {'int': 2743} |
| `chromeOtherPssKb` | {'int': 2743} |
| `chromeProcesses` | {'int': 2743} |
| `chromeProfiles` | {'int': 2743} |
| `chromeRendererMaxPssKb` | {'int': 2743} |
| `chromeRendererPssKb` | {'int': 2743} |
| `chromeRenderers` | {'int': 2743} |
| `chromeTabs` | {'int': 2743} |
| `chromeTabsProbedProfiles` | {'int': 2743} |
| `chromeUtilityPssKb` | {'int': 2743} |
| `desktopPssKb` | {'int': 2743} |
| `hostPssKb` | {'int': 2743} |
| `initMode` | {'str': 2743} |
| `kind` | {'str': 2743} |
| `memAvailableKb` | {'int': 2743} |
| `memTotalKb` | {'int': 2743} |
| `memoryTuning` | {'bool': 2743} |
| `otherPssKb` | {'int': 2743} |
| `processes` | {'int': 2743} |
| `pssFallbackProcesses` | {'int': 2743} |
| `pssShmemKb` | {'int': 2743} |
| `shmemKb` | {'int': 2743} |
| `systemdProcesses` | {'int': 2743} |
| `systemdPssKb` | {'int': 2743} |
| `tmpfsDevShmKb` | {'int': 2743} |
| `tmpfsOtherKb` | {'int': 2743} |
| `tmpfsRunKb` | {'int': 2743} |
| `tmpfsRunUserKb` | {'int': 2743} |
| `tmpfsTailnetKb` | {'int': 2743} |
| `tmpfsTotalUsedKb` | {'int': 2743} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2743} |
| `boundedLogPssKb` | {'int': 2743} |
| `boxNodeOtherPssKb` | {'int': 2743} |
| `boxSystemPssKb` | {'int': 2743} |
| `cookiePersistPssKb` | {'int': 2743} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2743} |
| `desktopOtherPssKb` | {'int': 2743} |
| `egressTunnelPssKb` | {'int': 2743} |
| `execDaemonPrimaryPssKb` | {'int': 2743} |
| `execDaemonWindowProcesses` | {'int': 2743} |
| `execDaemonWindowPssKb` | {'int': 2743} |
| `exitWatchPssKb` | {'int': 2743} |
| `kind` | {'str': 2743} |
| `memoryTuning` | {'bool': 2743} |
| `memoryWatchPssKb` | {'int': 2743} |
| `picomPssKb` | {'int': 2743} |
| `playwrightServerPssKb` | {'int': 2743} |
| `playwrightWorkerPssKb` | {'int': 2743} |
| `sandHostPssKb` | {'int': 2743} |
| `sessionSyncPssKb` | {'int': 2743} |
| `storeFusePssKb` | {'int': 2743} |
| `supervisorPssKb` | {'int': 2743} |
| `systemdJournaldPssKb` | {'int': 2743} |
| `systemdOtherPssKb` | {'int': 2743} |
| `trustAnchorsPssKb` | {'int': 2743} |
| `uaGovernorPssKb` | {'int': 2743} |
| `unrecognizedNodeProcesses` | {'int': 2743} |
| `unrecognizedNodePssKb` | {'int': 2743} |
| `unrecognizedOtherPssKb` | {'int': 2743} |
| `webBotAuthPssKb` | {'int': 2743} |
| `websockifyPssKb` | {'int': 2743} |
| `windowRouterPssKb` | {'int': 2743} |
| `x11vncPssKb` | {'int': 2743} |
| `xfcePanelPssKb` | {'int': 2743} |
| `xfwm4PssKb` | {'int': 2743} |
| `xvfbPssKb` | {'int': 2743} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 550} |
| `kind` | {'str': 550} |
| `source` | {'str': 550} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2743 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
