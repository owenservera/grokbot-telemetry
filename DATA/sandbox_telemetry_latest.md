# sandbox_telemetry_parse — 2026-12-30 14:17:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3211432 lines=4560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2073 |
| `process_role_sample` | 2073 |
| `store_fuse_start` | 406 |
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
| `chromeBrowserPssKb` | {'int': 2073} |
| `chromeGpuPssKb` | {'int': 2073} |
| `chromeOtherPssKb` | {'int': 2073} |
| `chromeProcesses` | {'int': 2073} |
| `chromeProfiles` | {'int': 2073} |
| `chromeRendererMaxPssKb` | {'int': 2073} |
| `chromeRendererPssKb` | {'int': 2073} |
| `chromeRenderers` | {'int': 2073} |
| `chromeTabs` | {'int': 2073} |
| `chromeTabsProbedProfiles` | {'int': 2073} |
| `chromeUtilityPssKb` | {'int': 2073} |
| `desktopPssKb` | {'int': 2073} |
| `hostPssKb` | {'int': 2073} |
| `initMode` | {'str': 2073} |
| `kind` | {'str': 2073} |
| `memAvailableKb` | {'int': 2073} |
| `memTotalKb` | {'int': 2073} |
| `memoryTuning` | {'bool': 2073} |
| `otherPssKb` | {'int': 2073} |
| `processes` | {'int': 2073} |
| `pssFallbackProcesses` | {'int': 2073} |
| `pssShmemKb` | {'int': 2073} |
| `shmemKb` | {'int': 2073} |
| `systemdProcesses` | {'int': 2073} |
| `systemdPssKb` | {'int': 2073} |
| `tmpfsDevShmKb` | {'int': 2073} |
| `tmpfsOtherKb` | {'int': 2073} |
| `tmpfsRunKb` | {'int': 2073} |
| `tmpfsRunUserKb` | {'int': 2073} |
| `tmpfsTailnetKb` | {'int': 2073} |
| `tmpfsTotalUsedKb` | {'int': 2073} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2073} |
| `boundedLogPssKb` | {'int': 2073} |
| `boxNodeOtherPssKb` | {'int': 2073} |
| `boxSystemPssKb` | {'int': 2073} |
| `cookiePersistPssKb` | {'int': 2073} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2073} |
| `desktopOtherPssKb` | {'int': 2073} |
| `egressTunnelPssKb` | {'int': 2073} |
| `execDaemonPrimaryPssKb` | {'int': 2073} |
| `execDaemonWindowProcesses` | {'int': 2073} |
| `execDaemonWindowPssKb` | {'int': 2073} |
| `exitWatchPssKb` | {'int': 2073} |
| `kind` | {'str': 2073} |
| `memoryTuning` | {'bool': 2073} |
| `memoryWatchPssKb` | {'int': 2073} |
| `picomPssKb` | {'int': 2073} |
| `playwrightServerPssKb` | {'int': 2073} |
| `playwrightWorkerPssKb` | {'int': 2073} |
| `sandHostPssKb` | {'int': 2073} |
| `sessionSyncPssKb` | {'int': 2073} |
| `storeFusePssKb` | {'int': 2073} |
| `supervisorPssKb` | {'int': 2073} |
| `systemdJournaldPssKb` | {'int': 2073} |
| `systemdOtherPssKb` | {'int': 2073} |
| `trustAnchorsPssKb` | {'int': 2073} |
| `uaGovernorPssKb` | {'int': 2073} |
| `unrecognizedNodeProcesses` | {'int': 2073} |
| `unrecognizedNodePssKb` | {'int': 2073} |
| `unrecognizedOtherPssKb` | {'int': 2073} |
| `webBotAuthPssKb` | {'int': 2073} |
| `websockifyPssKb` | {'int': 2073} |
| `windowRouterPssKb` | {'int': 2073} |
| `x11vncPssKb` | {'int': 2073} |
| `xfcePanelPssKb` | {'int': 2073} |
| `xfwm4PssKb` | {'int': 2073} |
| `xvfbPssKb` | {'int': 2073} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 406} |
| `kind` | {'str': 406} |
| `source` | {'str': 406} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2073 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
