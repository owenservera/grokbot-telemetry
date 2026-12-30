# sandbox_telemetry_parse — 2026-12-30 07:25:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2767984 lines=3926
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1787 |
| `process_role_sample` | 1787 |
| `store_fuse_start` | 344 |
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
| `chromeBrowserPssKb` | {'int': 1787} |
| `chromeGpuPssKb` | {'int': 1787} |
| `chromeOtherPssKb` | {'int': 1787} |
| `chromeProcesses` | {'int': 1787} |
| `chromeProfiles` | {'int': 1787} |
| `chromeRendererMaxPssKb` | {'int': 1787} |
| `chromeRendererPssKb` | {'int': 1787} |
| `chromeRenderers` | {'int': 1787} |
| `chromeTabs` | {'int': 1787} |
| `chromeTabsProbedProfiles` | {'int': 1787} |
| `chromeUtilityPssKb` | {'int': 1787} |
| `desktopPssKb` | {'int': 1787} |
| `hostPssKb` | {'int': 1787} |
| `initMode` | {'str': 1787} |
| `kind` | {'str': 1787} |
| `memAvailableKb` | {'int': 1787} |
| `memTotalKb` | {'int': 1787} |
| `memoryTuning` | {'bool': 1787} |
| `otherPssKb` | {'int': 1787} |
| `processes` | {'int': 1787} |
| `pssFallbackProcesses` | {'int': 1787} |
| `pssShmemKb` | {'int': 1787} |
| `shmemKb` | {'int': 1787} |
| `systemdProcesses` | {'int': 1787} |
| `systemdPssKb` | {'int': 1787} |
| `tmpfsDevShmKb` | {'int': 1787} |
| `tmpfsOtherKb` | {'int': 1787} |
| `tmpfsRunKb` | {'int': 1787} |
| `tmpfsRunUserKb` | {'int': 1787} |
| `tmpfsTailnetKb` | {'int': 1787} |
| `tmpfsTotalUsedKb` | {'int': 1787} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1787} |
| `boundedLogPssKb` | {'int': 1787} |
| `boxNodeOtherPssKb` | {'int': 1787} |
| `boxSystemPssKb` | {'int': 1787} |
| `cookiePersistPssKb` | {'int': 1787} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1787} |
| `desktopOtherPssKb` | {'int': 1787} |
| `egressTunnelPssKb` | {'int': 1787} |
| `execDaemonPrimaryPssKb` | {'int': 1787} |
| `execDaemonWindowProcesses` | {'int': 1787} |
| `execDaemonWindowPssKb` | {'int': 1787} |
| `exitWatchPssKb` | {'int': 1787} |
| `kind` | {'str': 1787} |
| `memoryTuning` | {'bool': 1787} |
| `memoryWatchPssKb` | {'int': 1787} |
| `picomPssKb` | {'int': 1787} |
| `playwrightServerPssKb` | {'int': 1787} |
| `playwrightWorkerPssKb` | {'int': 1787} |
| `sandHostPssKb` | {'int': 1787} |
| `sessionSyncPssKb` | {'int': 1787} |
| `storeFusePssKb` | {'int': 1787} |
| `supervisorPssKb` | {'int': 1787} |
| `systemdJournaldPssKb` | {'int': 1787} |
| `systemdOtherPssKb` | {'int': 1787} |
| `trustAnchorsPssKb` | {'int': 1787} |
| `uaGovernorPssKb` | {'int': 1787} |
| `unrecognizedNodeProcesses` | {'int': 1787} |
| `unrecognizedNodePssKb` | {'int': 1787} |
| `unrecognizedOtherPssKb` | {'int': 1787} |
| `webBotAuthPssKb` | {'int': 1787} |
| `websockifyPssKb` | {'int': 1787} |
| `windowRouterPssKb` | {'int': 1787} |
| `x11vncPssKb` | {'int': 1787} |
| `xfcePanelPssKb` | {'int': 1787} |
| `xfwm4PssKb` | {'int': 1787} |
| `xvfbPssKb` | {'int': 1787} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 344} |
| `kind` | {'str': 344} |
| `source` | {'str': 344} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1787 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
