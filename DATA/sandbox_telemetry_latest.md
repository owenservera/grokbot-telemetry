# sandbox_telemetry_parse — 2026-12-30 06:53:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2730849 lines=3874
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1763 |
| `process_role_sample` | 1763 |
| `store_fuse_start` | 340 |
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
| `chromeBrowserPssKb` | {'int': 1763} |
| `chromeGpuPssKb` | {'int': 1763} |
| `chromeOtherPssKb` | {'int': 1763} |
| `chromeProcesses` | {'int': 1763} |
| `chromeProfiles` | {'int': 1763} |
| `chromeRendererMaxPssKb` | {'int': 1763} |
| `chromeRendererPssKb` | {'int': 1763} |
| `chromeRenderers` | {'int': 1763} |
| `chromeTabs` | {'int': 1763} |
| `chromeTabsProbedProfiles` | {'int': 1763} |
| `chromeUtilityPssKb` | {'int': 1763} |
| `desktopPssKb` | {'int': 1763} |
| `hostPssKb` | {'int': 1763} |
| `initMode` | {'str': 1763} |
| `kind` | {'str': 1763} |
| `memAvailableKb` | {'int': 1763} |
| `memTotalKb` | {'int': 1763} |
| `memoryTuning` | {'bool': 1763} |
| `otherPssKb` | {'int': 1763} |
| `processes` | {'int': 1763} |
| `pssFallbackProcesses` | {'int': 1763} |
| `pssShmemKb` | {'int': 1763} |
| `shmemKb` | {'int': 1763} |
| `systemdProcesses` | {'int': 1763} |
| `systemdPssKb` | {'int': 1763} |
| `tmpfsDevShmKb` | {'int': 1763} |
| `tmpfsOtherKb` | {'int': 1763} |
| `tmpfsRunKb` | {'int': 1763} |
| `tmpfsRunUserKb` | {'int': 1763} |
| `tmpfsTailnetKb` | {'int': 1763} |
| `tmpfsTotalUsedKb` | {'int': 1763} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1763} |
| `boundedLogPssKb` | {'int': 1763} |
| `boxNodeOtherPssKb` | {'int': 1763} |
| `boxSystemPssKb` | {'int': 1763} |
| `cookiePersistPssKb` | {'int': 1763} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1763} |
| `desktopOtherPssKb` | {'int': 1763} |
| `egressTunnelPssKb` | {'int': 1763} |
| `execDaemonPrimaryPssKb` | {'int': 1763} |
| `execDaemonWindowProcesses` | {'int': 1763} |
| `execDaemonWindowPssKb` | {'int': 1763} |
| `exitWatchPssKb` | {'int': 1763} |
| `kind` | {'str': 1763} |
| `memoryTuning` | {'bool': 1763} |
| `memoryWatchPssKb` | {'int': 1763} |
| `picomPssKb` | {'int': 1763} |
| `playwrightServerPssKb` | {'int': 1763} |
| `playwrightWorkerPssKb` | {'int': 1763} |
| `sandHostPssKb` | {'int': 1763} |
| `sessionSyncPssKb` | {'int': 1763} |
| `storeFusePssKb` | {'int': 1763} |
| `supervisorPssKb` | {'int': 1763} |
| `systemdJournaldPssKb` | {'int': 1763} |
| `systemdOtherPssKb` | {'int': 1763} |
| `trustAnchorsPssKb` | {'int': 1763} |
| `uaGovernorPssKb` | {'int': 1763} |
| `unrecognizedNodeProcesses` | {'int': 1763} |
| `unrecognizedNodePssKb` | {'int': 1763} |
| `unrecognizedOtherPssKb` | {'int': 1763} |
| `webBotAuthPssKb` | {'int': 1763} |
| `websockifyPssKb` | {'int': 1763} |
| `windowRouterPssKb` | {'int': 1763} |
| `x11vncPssKb` | {'int': 1763} |
| `xfcePanelPssKb` | {'int': 1763} |
| `xfwm4PssKb` | {'int': 1763} |
| `xvfbPssKb` | {'int': 1763} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 340} |
| `kind` | {'str': 340} |
| `source` | {'str': 340} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1763 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
