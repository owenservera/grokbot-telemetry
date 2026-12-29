# sandbox_telemetry_parse — 2026-12-29 04:20:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=949191 lines=1358
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 612 |
| `process_role_sample` | 612 |
| `store_fuse_start` | 126 |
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
| `chromeBrowserPssKb` | {'int': 612} |
| `chromeGpuPssKb` | {'int': 612} |
| `chromeOtherPssKb` | {'int': 612} |
| `chromeProcesses` | {'int': 612} |
| `chromeProfiles` | {'int': 612} |
| `chromeRendererMaxPssKb` | {'int': 612} |
| `chromeRendererPssKb` | {'int': 612} |
| `chromeRenderers` | {'int': 612} |
| `chromeTabs` | {'int': 612} |
| `chromeTabsProbedProfiles` | {'int': 612} |
| `chromeUtilityPssKb` | {'int': 612} |
| `desktopPssKb` | {'int': 612} |
| `hostPssKb` | {'int': 612} |
| `initMode` | {'str': 612} |
| `kind` | {'str': 612} |
| `memAvailableKb` | {'int': 612} |
| `memTotalKb` | {'int': 612} |
| `memoryTuning` | {'bool': 612} |
| `otherPssKb` | {'int': 612} |
| `processes` | {'int': 612} |
| `pssFallbackProcesses` | {'int': 612} |
| `pssShmemKb` | {'int': 612} |
| `shmemKb` | {'int': 612} |
| `systemdProcesses` | {'int': 612} |
| `systemdPssKb` | {'int': 612} |
| `tmpfsDevShmKb` | {'int': 612} |
| `tmpfsOtherKb` | {'int': 612} |
| `tmpfsRunKb` | {'int': 612} |
| `tmpfsRunUserKb` | {'int': 612} |
| `tmpfsTailnetKb` | {'int': 612} |
| `tmpfsTotalUsedKb` | {'int': 612} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 612} |
| `boundedLogPssKb` | {'int': 612} |
| `boxNodeOtherPssKb` | {'int': 612} |
| `boxSystemPssKb` | {'int': 612} |
| `cookiePersistPssKb` | {'int': 612} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 612} |
| `desktopOtherPssKb` | {'int': 612} |
| `egressTunnelPssKb` | {'int': 612} |
| `execDaemonPrimaryPssKb` | {'int': 612} |
| `execDaemonWindowProcesses` | {'int': 612} |
| `execDaemonWindowPssKb` | {'int': 612} |
| `exitWatchPssKb` | {'int': 612} |
| `kind` | {'str': 612} |
| `memoryTuning` | {'bool': 612} |
| `memoryWatchPssKb` | {'int': 612} |
| `picomPssKb` | {'int': 612} |
| `playwrightServerPssKb` | {'int': 612} |
| `playwrightWorkerPssKb` | {'int': 612} |
| `sandHostPssKb` | {'int': 612} |
| `sessionSyncPssKb` | {'int': 612} |
| `storeFusePssKb` | {'int': 612} |
| `supervisorPssKb` | {'int': 612} |
| `systemdJournaldPssKb` | {'int': 612} |
| `systemdOtherPssKb` | {'int': 612} |
| `trustAnchorsPssKb` | {'int': 612} |
| `uaGovernorPssKb` | {'int': 612} |
| `unrecognizedNodeProcesses` | {'int': 612} |
| `unrecognizedNodePssKb` | {'int': 612} |
| `unrecognizedOtherPssKb` | {'int': 612} |
| `webBotAuthPssKb` | {'int': 612} |
| `websockifyPssKb` | {'int': 612} |
| `windowRouterPssKb` | {'int': 612} |
| `x11vncPssKb` | {'int': 612} |
| `xfcePanelPssKb` | {'int': 612} |
| `xfwm4PssKb` | {'int': 612} |
| `xvfbPssKb` | {'int': 612} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 126} |
| `kind` | {'str': 126} |
| `source` | {'str': 126} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=612 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
