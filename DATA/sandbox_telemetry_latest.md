# sandbox_telemetry_parse — 2026-12-30 08:38:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2843907 lines=4034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1836 |
| `process_role_sample` | 1836 |
| `store_fuse_start` | 354 |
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
| `chromeBrowserPssKb` | {'int': 1836} |
| `chromeGpuPssKb` | {'int': 1836} |
| `chromeOtherPssKb` | {'int': 1836} |
| `chromeProcesses` | {'int': 1836} |
| `chromeProfiles` | {'int': 1836} |
| `chromeRendererMaxPssKb` | {'int': 1836} |
| `chromeRendererPssKb` | {'int': 1836} |
| `chromeRenderers` | {'int': 1836} |
| `chromeTabs` | {'int': 1836} |
| `chromeTabsProbedProfiles` | {'int': 1836} |
| `chromeUtilityPssKb` | {'int': 1836} |
| `desktopPssKb` | {'int': 1836} |
| `hostPssKb` | {'int': 1836} |
| `initMode` | {'str': 1836} |
| `kind` | {'str': 1836} |
| `memAvailableKb` | {'int': 1836} |
| `memTotalKb` | {'int': 1836} |
| `memoryTuning` | {'bool': 1836} |
| `otherPssKb` | {'int': 1836} |
| `processes` | {'int': 1836} |
| `pssFallbackProcesses` | {'int': 1836} |
| `pssShmemKb` | {'int': 1836} |
| `shmemKb` | {'int': 1836} |
| `systemdProcesses` | {'int': 1836} |
| `systemdPssKb` | {'int': 1836} |
| `tmpfsDevShmKb` | {'int': 1836} |
| `tmpfsOtherKb` | {'int': 1836} |
| `tmpfsRunKb` | {'int': 1836} |
| `tmpfsRunUserKb` | {'int': 1836} |
| `tmpfsTailnetKb` | {'int': 1836} |
| `tmpfsTotalUsedKb` | {'int': 1836} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1836} |
| `boundedLogPssKb` | {'int': 1836} |
| `boxNodeOtherPssKb` | {'int': 1836} |
| `boxSystemPssKb` | {'int': 1836} |
| `cookiePersistPssKb` | {'int': 1836} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1836} |
| `desktopOtherPssKb` | {'int': 1836} |
| `egressTunnelPssKb` | {'int': 1836} |
| `execDaemonPrimaryPssKb` | {'int': 1836} |
| `execDaemonWindowProcesses` | {'int': 1836} |
| `execDaemonWindowPssKb` | {'int': 1836} |
| `exitWatchPssKb` | {'int': 1836} |
| `kind` | {'str': 1836} |
| `memoryTuning` | {'bool': 1836} |
| `memoryWatchPssKb` | {'int': 1836} |
| `picomPssKb` | {'int': 1836} |
| `playwrightServerPssKb` | {'int': 1836} |
| `playwrightWorkerPssKb` | {'int': 1836} |
| `sandHostPssKb` | {'int': 1836} |
| `sessionSyncPssKb` | {'int': 1836} |
| `storeFusePssKb` | {'int': 1836} |
| `supervisorPssKb` | {'int': 1836} |
| `systemdJournaldPssKb` | {'int': 1836} |
| `systemdOtherPssKb` | {'int': 1836} |
| `trustAnchorsPssKb` | {'int': 1836} |
| `uaGovernorPssKb` | {'int': 1836} |
| `unrecognizedNodeProcesses` | {'int': 1836} |
| `unrecognizedNodePssKb` | {'int': 1836} |
| `unrecognizedOtherPssKb` | {'int': 1836} |
| `webBotAuthPssKb` | {'int': 1836} |
| `websockifyPssKb` | {'int': 1836} |
| `windowRouterPssKb` | {'int': 1836} |
| `x11vncPssKb` | {'int': 1836} |
| `xfcePanelPssKb` | {'int': 1836} |
| `xfwm4PssKb` | {'int': 1836} |
| `xvfbPssKb` | {'int': 1836} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 354} |
| `kind` | {'str': 354} |
| `source` | {'str': 354} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1836 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
