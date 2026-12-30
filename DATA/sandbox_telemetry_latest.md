# sandbox_telemetry_parse — 2026-12-30 11:07:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2995967 lines=4253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1934 |
| `process_role_sample` | 1934 |
| `store_fuse_start` | 377 |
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
| `chromeBrowserPssKb` | {'int': 1934} |
| `chromeGpuPssKb` | {'int': 1934} |
| `chromeOtherPssKb` | {'int': 1934} |
| `chromeProcesses` | {'int': 1934} |
| `chromeProfiles` | {'int': 1934} |
| `chromeRendererMaxPssKb` | {'int': 1934} |
| `chromeRendererPssKb` | {'int': 1934} |
| `chromeRenderers` | {'int': 1934} |
| `chromeTabs` | {'int': 1934} |
| `chromeTabsProbedProfiles` | {'int': 1934} |
| `chromeUtilityPssKb` | {'int': 1934} |
| `desktopPssKb` | {'int': 1934} |
| `hostPssKb` | {'int': 1934} |
| `initMode` | {'str': 1934} |
| `kind` | {'str': 1934} |
| `memAvailableKb` | {'int': 1934} |
| `memTotalKb` | {'int': 1934} |
| `memoryTuning` | {'bool': 1934} |
| `otherPssKb` | {'int': 1934} |
| `processes` | {'int': 1934} |
| `pssFallbackProcesses` | {'int': 1934} |
| `pssShmemKb` | {'int': 1934} |
| `shmemKb` | {'int': 1934} |
| `systemdProcesses` | {'int': 1934} |
| `systemdPssKb` | {'int': 1934} |
| `tmpfsDevShmKb` | {'int': 1934} |
| `tmpfsOtherKb` | {'int': 1934} |
| `tmpfsRunKb` | {'int': 1934} |
| `tmpfsRunUserKb` | {'int': 1934} |
| `tmpfsTailnetKb` | {'int': 1934} |
| `tmpfsTotalUsedKb` | {'int': 1934} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1934} |
| `boundedLogPssKb` | {'int': 1934} |
| `boxNodeOtherPssKb` | {'int': 1934} |
| `boxSystemPssKb` | {'int': 1934} |
| `cookiePersistPssKb` | {'int': 1934} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1934} |
| `desktopOtherPssKb` | {'int': 1934} |
| `egressTunnelPssKb` | {'int': 1934} |
| `execDaemonPrimaryPssKb` | {'int': 1934} |
| `execDaemonWindowProcesses` | {'int': 1934} |
| `execDaemonWindowPssKb` | {'int': 1934} |
| `exitWatchPssKb` | {'int': 1934} |
| `kind` | {'str': 1934} |
| `memoryTuning` | {'bool': 1934} |
| `memoryWatchPssKb` | {'int': 1934} |
| `picomPssKb` | {'int': 1934} |
| `playwrightServerPssKb` | {'int': 1934} |
| `playwrightWorkerPssKb` | {'int': 1934} |
| `sandHostPssKb` | {'int': 1934} |
| `sessionSyncPssKb` | {'int': 1934} |
| `storeFusePssKb` | {'int': 1934} |
| `supervisorPssKb` | {'int': 1934} |
| `systemdJournaldPssKb` | {'int': 1934} |
| `systemdOtherPssKb` | {'int': 1934} |
| `trustAnchorsPssKb` | {'int': 1934} |
| `uaGovernorPssKb` | {'int': 1934} |
| `unrecognizedNodeProcesses` | {'int': 1934} |
| `unrecognizedNodePssKb` | {'int': 1934} |
| `unrecognizedOtherPssKb` | {'int': 1934} |
| `webBotAuthPssKb` | {'int': 1934} |
| `websockifyPssKb` | {'int': 1934} |
| `windowRouterPssKb` | {'int': 1934} |
| `x11vncPssKb` | {'int': 1934} |
| `xfcePanelPssKb` | {'int': 1934} |
| `xfwm4PssKb` | {'int': 1934} |
| `xvfbPssKb` | {'int': 1934} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 377} |
| `kind` | {'str': 377} |
| `source` | {'str': 377} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1934 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
